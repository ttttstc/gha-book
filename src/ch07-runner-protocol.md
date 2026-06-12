# 篇 7　Runner 派发协议与执行环境

**本章核心问题**：**服务端把 job 决定好了，它是怎么交到 runner 手上的——是服务端推过去，还是 runner 自己来拿？**

这个问题的答案塑造了 GitHub Actions 整个执行侧的形态。runner 可能在 GitHub 的机房，也可能在你公司内网的一台机器上——服务端没法主动连进你的内网。所以这套交接只能是"runner 主动来拉"。理解了这个拉模型，self-hosted runner 的注册、排队、安全边界就都说得通了。本章是序章那条链路里"执行侧"的入口。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| runner 怎么注册、怎么领到 job | 7.2 |
| 服务端为什么不主动推 job | 7.2 |
| 托管 runner 与 self-hosted 的本质差异 | 7.3 |
| job 一直 queued 是怎么回事 | 7.3 |
| 日志怎么实时回传 | 7.4 |
| ARC 弹性 runner | 7.5 |

## 7.1 基础概念

### 7.1.1 runner

runner 是真正执行 job 的程序。它是一个常驻进程，跑在某台机器上，反复向 GitHub 询问"有没有派给我的活"。GitHub 提供两种：托管 runner（GitHub 的机器，每个 job 一台新虚拟机）和 self-hosted runner（你自己的机器，自己装 runner 程序、自己维护）。

### 7.1.2 长轮询（long polling）

长轮询是一种"拉"模型的通信方式：客户端发起请求，服务端如果暂时没数据就把连接挂住（不立即返回），等有数据了再响应。相比反复短轮询，它能近实时拿到新消息又不空耗请求。runner 就是用长轮询向 GitHub 要 job。

### 7.1.3 标签（label）

标签是贴在 runner 上的字符串属性，如 `self-hosted`、`linux`、`x64`、`gpu`。job 的 `runs-on` 列出所需标签，平台把 job 派给标签全部匹配的 runner。托管 runner 的标签由 GitHub 预定义（`ubuntu-latest` 等）。

### 7.1.4 ARC（Actions Runner Controller）

ARC 是在 Kubernetes 上动态伸缩 self-hosted runner 的官方控制器。它让 self-hosted runner 也能"用完即弃"——按需拉起 Pod 当 runner，job 结束销毁，兼得 self-hosted 的网络位置和托管 runner 的干净环境。

### 7.1.5 概念关系图

```mermaid
flowchart LR
    GH[GitHub 服务端] -->|job 入队| Q[job 队列<br/>按标签标注]
    R1[托管 runner<br/>每 job 新机器] -->|长轮询拉取| Q
    R2[self-hosted runner<br/>常驻自有机器] -->|长轮询拉取| Q
    R3[ARC 动态 runner<br/>K8s Pod 按需起] -->|长轮询拉取| Q
    R1 & R2 & R3 -->|执行 + 回传日志状态| GH
```

读图指引：三类 runner（托管、self-hosted、ARC 动态）做的是同一件事——主动向 job 队列长轮询拉活、干完回传。差别只在机器谁提供、用完是否销毁。记住"都是 runner 来拉、不是服务端去推"这一点，后面的注册、排队、安全边界都顺理成章。

## 7.2 派发协议：runner 如何领到 job

**这个机制解决的问题**：在服务端无法主动连接 runner（尤其内网 runner）的前提下，把 job 可靠地交到 runner 手上。

### 一、注册与连接

self-hosted runner 上线要先注册：用一个注册 token 把 runner 登记到仓库、组织或企业，登记时声明它的标签。注册后 runner 进程启动，与 GitHub 建立长连接，开始轮询。

托管 runner 无需用户注册——GitHub 在分配虚拟机时自动完成等价的登记。

### 二、领取 job 的完整时序

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub 服务端
    participant Q as job 队列
    participant RN as runner（常驻轮询）

    Note over GH,Q: 编排期把 job 放入队列，标注所需标签（runs-on）
    GH->>Q: job 入队 [self-hosted, linux]

    loop 长轮询
        RN->>GH: 我在线，标签 [self-hosted, linux, x64]，有活吗
        alt 有匹配的 job
            GH->>RN: 派发该 job（定义 + 上下文快照 + 凭据包）
        else 暂时没有
            GH-->>RN: 挂住连接，有活再返回
        end
    end

    RN->>RN: 准备环境、checkout、逐 step 执行
    loop 执行期间
        RN->>GH: 心跳 + 实时日志分块上传
    end
    RN->>GH: 回传最终状态、step 结论、job outputs
```

几条关键事实：

- **服务端不主动推，runner 主动拉**。这是整套协议的根。原因见设计部分。
- **凭据包随 job 一次性下发**。job 派发时，`GITHUB_TOKEN`、该 job 有权访问的 secrets 已经由服务端铸造/选定好，打包给 runner（详见篇 1 的 1.2、篇 10）。runner 执行中无法再向服务端追加权限。
- **标签是"与"匹配**。runner 必须具备 `runs-on` 列出的全部标签才会被派到该 job。
- **没有匹配 runner 时 job 排队**。job 停在 queued 等待，直到出现标签匹配的空闲 runner。self-hosted runner 全忙或离线，job 就一直排队。

### 三、设计原因

拉模型而非推模型，根本原因是网络方向：self-hosted runner 常在用户内网或防火墙后，服务端无法主动发起到它的连接；反过来，runner 主动向 GitHub 发出站连接则畅通无阻。让 runner 拉，等于把连接发起方固定在能穿透防火墙的一侧。这一个决定连带解决了发现、负载均衡、离线检测——runner 不来拉就是不可用，不需要额外的健康探测协议。

凭据随 job 一次下发、执行中不可追加，是把信任决策锁死在派发前那一刻（呼应篇 1 的服务端/runner 分界）。runner 是不可信侧，给它一个"只够干这个 job"的凭据包，攻破它的损失就被框死在这个 job 的授权范围内。

### 四、关联与陷阱

- job 永久 queued：检查 self-hosted runner 是否在线、标签是否覆盖 `runs-on` 全部标签。详见 7.3。
- runner 拿到的 secrets 仅限该 job 有权的部分——不要指望在 runner 上能读到别的 job 的 secret。详见篇 10。

## 7.3 执行环境：托管 runner 与 self-hosted

**这个区别解决的问题**：在"省心但受限"和"可控但要自己管"之间选执行环境。

### 一、两类 runner 的本质差异

| 维度 | 托管 runner | self-hosted runner |
|---|---|---|
| 机器归属 | GitHub | 用户 |
| 生命周期 | 每 job 一台全新虚拟机，结束销毁 | 常驻，除非用 ARC |
| job 间残留 | 不可能（机器没了） | 存在，用户负责清理 |
| 预装环境 | runner-images 定义的固定镜像 | 用户自定义 |
| 网络位置 | GitHub 网络 | 用户网络（可访问内网资源） |
| 计费 | 按分钟计费（私有库） | 机器自费，Actions 不另计分钟 |
| 适合 | 通用 CI、公开仓库 fork PR | 需内网访问、特殊硬件（GPU）、长缓存 |

### 二、self-hosted 的"残留"问题

托管 runner 每个 job 都是干净的新机器，self-hosted 不是——上一个 job 留下的进程、临时文件、环境变量、checkout 出来的代码，下一个 job 可能还看得见。

```mermaid
flowchart LR
    subgraph 托管
        J1[job1 新机器] -->|销毁| GONE[彻底清除]
        J2[job2 又一台新机器] 
    end
    subgraph selfhosted["self-hosted"]
        K1[job1] -->|残留文件/进程| SAME[同一台机器]
        SAME -->|可能被读到| K2[job2]
    end
```

这带来两类风险：功能上，上次的 `node_modules`、缓存可能让这次构建"假成功"或"假失败"；安全上，上次 job 落盘的临时 token、`.env` 可能被这次 job 误读。应对：workflow 开头显式清理工作目录，或改用 ARC 让 runner 用完即弃。

### 三、为什么公开仓库 fork PR 不该用 self-hosted

fork PR 携带的是外部贡献者的代码。如果它跑在你的 self-hosted runner 上，等于让陌生人的代码在你的机器、你的网络里执行——能扫内网、能读残留、能驻留后门。托管 runner 因为用完即弃且在 GitHub 隔离网络，风险小得多。这条是 self-hosted 安全的红线，详见篇 10。

### 四、设计原因

两类 runner 是"省心"与"可控"的权衡。托管 runner 把环境维护、隔离、清理全包了，代价是你不能定制底层、不能访问内网、私有库要按分钟付费。self-hosted 把控制权全交给你——能进内网、能上 GPU、能留大缓存，代价是干净隔离要自己保证。"每 job 新机器"是托管 runner 隔离性的来源，也正是 self-hosted 默认不具备、需要 ARC 补上的东西。

### 五、关联与陷阱

- self-hosted 残留导致的"构建偶发失败"极难排查——优先怀疑环境不干净。
- 私有库托管 runner 有每月免费分钟额度，超出计费；公开库免费。具体额度以官方计费页为准。

## 7.4 日志与状态回传

**这个机制解决的问题**：让你在 job 还在跑时就能实时看到日志，跑完拿到结构化结论。

### 一、运行机制

runner 执行期间持续把日志分块上传，并周期性发心跳。你在 Actions 页面看到的"实时滚动日志"，就是这些日志块近实时呈现的结果。

```mermaid
sequenceDiagram
    participant RN as runner
    participant GH as 服务端
    participant UI as 你的浏览器
    loop 每个 step 执行中
        RN->>GH: 上传日志块 + 心跳
        GH->>UI: 推送增量日志（实时滚动）
    end
    RN->>GH: step 结束 → 上报该 step 的 outcome/conclusion
    RN->>GH: job 结束 → 上报 job 结论 + outputs
    GH->>GH: 日志落盘归档，进入保留期
```

几条事实：

- **日志有保留期**。超过保留期后日志被清除，此后无法再重跑该 run（重跑依赖原始日志/状态）。保留期可在仓库设置调整。
- **心跳兼做存活检测**。runner 长时间不发心跳，服务端判定它掉线，job 可能被标记失败。
- **outputs 回传**。job 的 outputs 在 job 结束时回传服务端，供下游 needs 读取——这是跨 job 数据通道的服务端侧（详见篇 9）。

### 二、设计原因

日志流式上传而非跑完一次性传，是为了实时性——CI 用户盯着日志看进度，等 job 跑完才出日志体验太差。日志归档后有保留期，是存储成本与可追溯性的平衡：无限留存代价太高，留一段时间够大多数排查。

### 三、关联与陷阱

- 日志过期后不能重跑——需要重跑的旧 run 要在保留期内操作。详见 7.4 与篇 8 的重试。
- `GITHUB_STEP_SUMMARY` 写的 Markdown 摘要走的也是这条回传通道，呈现在 run 摘要页（详见篇 9）。

## 7.5 ARC：弹性 self-hosted runner

**这个机制解决的问题**：既要 self-hosted 的网络位置和硬件，又要托管 runner 的干净隔离与弹性伸缩。

### 一、运行机制

ARC 是跑在 Kubernetes 上的官方控制器。它监听 GitHub 的 job 需求，按需拉起 Pod 作为 runner，job 结束就销毁 Pod。

```mermaid
flowchart LR
    GH[GitHub job 队列] -->|有 job 待处理| ARC[ARC 控制器]
    ARC -->|拉起| P1[runner Pod 1]
    ARC -->|拉起| P2[runner Pod 2]
    P1 & P2 -->|领 job 执行| GH
    P1 -->|job 完成| DEL1[销毁 Pod]
    P2 -->|job 完成| DEL2[销毁 Pod]
```

效果：每个 job 都是干净的新 Pod（解决残留问题），数量随负载自动伸缩（解决固定 runner 闲置或不够用），又在用户自己的 K8s 集群里（保留网络位置和硬件控制）。

### 二、设计原因

ARC 是对"self-hosted 默认不弹性、不干净"这两个痛点的回应。固定数量的 self-hosted runner，要么闲置浪费、要么高峰不够；常驻又带来残留问题。把 runner 放进 K8s 做成"按需 Pod"，一举解决伸缩和隔离——本质是把托管 runner 的"用完即弃"模式搬到用户自己的基础设施上。

### 三、关联与陷阱

- ARC 需要 K8s 运维能力，不是开箱即用——小团队权衡投入产出。
- 仍是 self-hosted，公开仓库 fork PR 的安全红线依然适用。详见篇 10。

## 本章要点收束

- 派发是"拉"模型：runner 长轮询主动来要 job，服务端不主动推。根本原因是 self-hosted runner 在用户网络里，服务端连不进去。
- 凭据包（GITHUB_TOKEN + 该 job 的 secrets）在派发时一次性下发，runner 执行中不能追加——信任决策锁在派发前。
- 托管 runner 每 job 新机器、用完即弃；self-hosted 常驻、有残留问题，需用户清理或上 ARC。
- 公开仓库 fork PR 不要用 self-hosted——等于让外部代码在你的机器和网络里跑。
- 日志流式回传供实时查看，归档后有保留期，过期不能重跑。
- ARC 把"用完即弃"搬到用户自己的 K8s，兼得隔离与网络位置。

## 高频疑问

**问题 1**：job 一直 queued 不动？
答：self-hosted 场景查 runner 是否在线、标签是否覆盖 `runs-on` 全部标签；托管场景可能撞账户并发上限。详见 7.2、7.3。

**问题 2**：self-hosted 上构建偶发失败、换台机器就好？
答：优先怀疑环境残留——上个 job 留下的文件/缓存污染了本次。workflow 开头清理工作目录，或上 ARC。详见 7.3。

**问题 3**：能不能用自己的 runner 跑开源项目的 PR？
答：公开仓库 fork PR 不要用 self-hosted——外部代码会在你的机器和网络里执行。用托管 runner。详见 7.3、篇 10。

**问题 4**：旧的失败 run 想重跑，提示不能重跑？
答：日志过了保留期就不能重跑。需要重跑要在保留期内操作。详见 7.4、篇 8。

---

**范围外说明**：runner 与服务端之间的具体协议字段、加密细节（官方未完整公开，可参考开源 runner 与社区逆向实现，见附录 C）；账户并发上限与计费的具体数值（以官方计费页为准）；ARC 的 K8s 部署细节。
