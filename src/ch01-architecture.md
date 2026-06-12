# 篇 1　架构与执行模型总览

**本章核心问题**：**GitHub Actions 把一次自动化拆成 workflow → job → step 三层，并把编排放在服务端、执行下放到 Runner——这套架构的隔离边界在哪里、状态如何流转、对象如何识别？**

这套四层结构（workflow、run、job、step），加上"服务端编排、Runner 执行"的分工，是 GitHub Actions 所有行为的骨架。后面几乎每一个让人意外的现象——上一个 job 装的工具下一个 job 用不了、在 PR 里改 `permissions` 不生效、`secrets` 不能写在 `runs-on` 里——追到底，都是这副骨架里某条隔离边界、或某个"谁说了算"的分界在起作用。本章先把骨架立清楚，后面每遇到一个反直觉行为，都能回到这里找归处。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| workflow / run / job / step 各是什么 | 1.1 |
| 服务端与 Runner 各管什么 | 1.2 |
| run 与 job 的状态流转 | 1.3 |
| status 与 conclusion 的区别 | 1.3 |
| run_id / run_number / run_attempt 用哪个 | 1.4 |
| 拿到 job 的数字 ID | 1.4 |
| GitHub 托管 Runner 与 self-hosted Runner 行为差异 | 1.5 |

本章对全部读者都是地基。后续每一篇的反直觉行为，最终都能回到本章的"对象模型 + 状态机 + 服务端/Runner 分界"三组概念来解释。

## 1.1 基础概念：四级对象模型

为什么非要拆成四级，不能一个脚本跑到底？因为这四级各自对应一种"隔离"——workflow 之间互不感知、job 之间各占一台机器、step 之间共享文件却各是独立进程。把这四层边界先认清，后面"上一个 job 装好的工具，下一个 job 怎么就没了"这类困惑，自然就有了归处。

GitHub Actions 用四级对象组织一次自动化执行。每级对象有明确的隔离边界与标识方式。

### 1.1.1 对象层级

| 对象 | 含义 | 隔离边界 | 主要标识 |
|---|---|---|---|
| workflow | 一个 YAML 文件定义的自动化流程；放在仓库的 `.github/workflows/` 目录下 | 文件级；不同 workflow 文件之间默认互不感知 | 文件路径，YAML 中可选的 `name:` |
| workflow run | workflow 的一次执行实例；每次事件命中触发就产生一个 run | 一次 run 内部各对象共享同一事件上下文 | `run_id`（仓库内唯一不变）；`run_number`（同 workflow 内递增）；`run_attempt`（重试次数） |
| job | run 内的一个执行单元；一个 run 可以有多个 job | **每个 job 都在一台独立的全新机器或容器上运行**；job 之间默认不共享文件系统或环境变量 | YAML 中的 key（环境变量 `GITHUB_JOB` 暴露此值）；REST API 另有数字 id |
| step | job 内的一个动作，可以是 `run` 脚本或 `uses` 调用 action | 同 job 内 step **共享文件系统和工作目录**，但每个 step 是独立进程 | 可选 `id:`，供其他 step 引用输出 |

来源：[官方 Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) 与 [Variables reference](https://docs.github.com/en/actions/reference/workflows-and-actions/variables)。

### 1.1.2 包含关系图

```mermaid
flowchart TB
    W[workflow<br/>一个 yaml 文件] -->|事件触发| R1[workflow run 第一次]
    W -->|事件再触发| R2[workflow run 第二次]
    R1 --> J1[job: build]
    R1 --> J2[job: test]
    J1 --> S11[step 1: checkout]
    J1 --> S12[step 2: build]
    J2 --> S21[step 1: checkout]
    J2 --> S22[step 2: test]

    classDef boundary fill:#fff,stroke:#888,stroke-dasharray: 5 5
    class J1,J2 boundary
```

虚线框表示隔离边界——两个 job 默认在两台不同机器上跑，互不可见。这条边界是后续两条规则的来源：

- **job 之间共享必须显式**：用 job outputs 传小数据、用 artifact 传文件（详见篇 9 与篇 12）。"上一个 job 装了工具，下一个 job 怎么没了"问的就是这条边界。
- **step 之间环境变量传递必须经协议**：进程环境在子进程启动时就固化了，不能回写父进程；要让下一个 step 看到上一个 step 设的变量，必须经 `GITHUB_ENV` 文件协议（详见篇 9）。

## 1.2 基础执行链路：服务端与 Runner 的职责分界

GitHub Actions 是分离架构。理解这条分界，是理解后续大量行为的钥匙。

```mermaid
flowchart TB
    subgraph Server["GitHub 服务端 编排侧"]
        A[事件接收与 workflow 发现] --> B[触发判定]
        B --> C[run 创建与编排期表达式求值]
        C --> D[Job DAG 调度与排队]
        D --> E[权限决断<br/>铸造 GITHUB_TOKEN<br/>选定 secrets]
    end
    subgraph Runner["Runner 执行侧"]
        F[长轮询领取 job] --> G[准备环境、checkout]
        G --> H[逐 step 执行]
        H --> I[日志、状态、输出回传]
    end
    E -->|派发 job：定义 + 上下文 + 凭据包| F
    I -->|状态| D
```

服务端做的事，可以总结为"决定跑什么、什么时候跑、给什么权限"；Runner 做的事就一句话："按服务端的指示去跑"。

**最关键的一条**：权限决断、`GITHUB_TOKEN` 铸造、要注入哪些 secrets——这一切**都在服务端在派发 job 之前完成**。Runner 拿到的是已经盖了戳的凭据包，无法在执行过程中要求服务端追加权限或追加 secret。

这一点解释了三类常见困惑：

| 困惑 | 真实原因 |
|---|---|
| 在 PR 里改 `permissions` 字段为什么不生效（fork PR 场景）| 权限决断在服务端做，依据的是被信任的那份 workflow 定义（base 分支或预合并视图），PR 改完 yaml 也无法回拨这个决断（详见篇 10） |
| self-hosted Runner 被攻破，能不能拿到所有 secrets | 不能。Runner 只能拿到分配给当前 job 的那部分 secret；其他 workflow、其他 job 的 secret 服务端根本没派发下来 |
| 为什么 `secrets` 不能写在 `runs-on` 里 | `runs-on` 在编排期就要求值——那时机器还没分配、secret 也还没注入，整个机制时序上不允许（详见篇 5） |

## 1.3 状态流转：run 与 job 的生命周期

### 1.3.1 状态机

```mermaid
stateDiagram-v2
    [*] --> queued: 创建
    queued --> waiting: 命中 environment 审批门禁<br/>或 deployment 保护规则
    waiting --> queued: 审批通过
    queued --> in_progress: runner 领取
    in_progress --> completed
    waiting --> completed: 拒绝审批
    queued --> completed: 取消 / 跳过
    in_progress --> completed: 完成 / 取消 / 超时

    state completed {
        [*] --> success: 全部通过
        [*] --> failure: 至少一步失败
        [*] --> cancelled: 被取消
        [*] --> timed_out: 超时
        [*] --> skipped: if 不满足或上游失败导致跳过
        [*] --> action_required: 需要外部动作
        [*] --> neutral: 中性结果
    }
```

读这张图抓两层：外层是 `status`（queued、waiting、in_progress、completed）——run 或 job 此刻走到哪一步；completed 框里那层才是 `conclusion`（success、failure、cancelled……）——结束时的结局。一个还没跑完的 run 没有 conclusion。下一节就专讲这两层为什么必须分开看。

来源：[REST API workflow runs](https://docs.github.com/en/rest/actions/workflow-runs)（status 取值），[Using the REST API to interact with checks](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks)（status 与 conclusion 取值集）。

### 1.3.2 status 与 conclusion 的关键区别

REST API 返回每个 run 或 job 时给两个字段，初学者最容易混。**两个字段不是同一信息的两种叫法，而是两个不同概念**：

| 字段 | 描述 | 取值 |
|---|---|---|
| `status` | 当前进行到哪一步——是排队、等审批、运行中，还是已结束 | `queued`、`waiting`、`in_progress`、`completed`（另有 `requested`、`pending` 等少见取值，仅 GitHub 内部使用） |
| `conclusion` | 仅在 `status` 等于 `completed` 时才有意义——结束的结局是什么 | `success`、`failure`、`cancelled`、`timed_out`、`skipped`、`action_required`、`neutral`；`status` 未到 `completed` 时 `conclusion` 为 `null` |

直接含义：判断一次 run 是否还在跑，看 `status`；判断它跑的结果好不好，看 `conclusion`。把 `status == "success"` 当成功条件是常见错误——`success` 是 conclusion 的取值，status 里不存在这个值。

### 1.3.3 waiting 状态的来源

`waiting` 是 job 级别的状态，发生在 job 即将开始执行但被 environment 的保护规则挡住时——通常是需要人工审批的部署 job。审批通过则进入 `queued`，被拒绝或超时则进入 `completed/cancelled`。详细机制见篇 6 的 environment 节。

## 1.4 标识体系：四个 ID 各管什么

一次 run 涉及多个标识，研发常在 API 调用、日志拼接、监控聚合时混用。下表把每个标识的职责钉清：

| 需求 | 用哪个标识 | 取值方式 | 重要性质 |
|---|---|---|---|
| 在整个仓库内唯一定位一次运行（拼 URL、调 API） | `run_id` | `github.run_id` 或环境变量 `GITHUB_RUN_ID` | 重试不变；仓库内唯一 |
| 让人看的"第几次跑" | `run_number` | `github.run_number` | 同一 workflow 内递增；**重试不变**——所以重试时 run_number 不会变大 |
| 区分第几次重试 | `run_attempt` | `github.run_attempt` | 从 1 起；重试时递增 |
| 当前 job 在 YAML 中的 key | `github.job` 或 `GITHUB_JOB` | 上下文与环境变量 | 不是数字 ID，是 YAML 里写的那个名字 |
| 用 REST API 操作单个 job（如查单 job 日志、取消单 job） | job 的数字 id | **环境变量里不直接提供**——需要先调 `GET /repos/{owner}/{repo}/actions/runs/{run_id}/jobs`，从返回列表中按 `name` 字段匹配 | 这是 GitHub Actions 标识体系中最反直觉的一点：你能直接拿到 run 的数字 id，但拿不到 job 的数字 id |

来源：[Variables reference 默认环境变量](https://docs.github.com/en/actions/reference/workflows-and-actions/variables#default-environment-variables) 与 [REST API list jobs for a workflow run](https://docs.github.com/en/rest/actions/workflow-jobs)。

一个常见误用：拿 `github.run_id` 拼日志查询时，重试场景下需要叠加 `github.run_attempt` 才能区分同一 run 的不同次尝试——两次重试的所有 step 共享同一个 run_id，但 run_attempt 不同。

## 1.5 GitHub 托管 Runner 与 self-hosted Runner

`jobs.<id>.runs-on` 决定 job 跑在哪种 Runner 上。两类 Runner 在执行环境与安全模型上有结构性差异：

| 维度 | GitHub 托管 Runner | self-hosted Runner |
|---|---|---|
| 提供方 | GitHub 维护 | 用户自己维护 |
| 生命周期 | 每个 job 一台**全新虚拟机**，job 结束销毁 | 长期存在的机器（除非用 ARC 动态弹性，详见篇 7） |
| job 间残留 | 不可能——机器都没了 | **存在**——用户自己负责清理工作目录、临时文件 |
| 预装工具 | 见 [actions/runner-images](https://github.com/actions/runner-images) | 由用户决定 |
| 网络位置 | GitHub 的网络 | 用户自己的网络 |
| 安全建议 | 公开仓库的 fork PR 默认就跑在托管 Runner 上 | **不推荐**用于公开仓库 fork PR 接收——攻击者提交的代码会在你的网络里执行（详见篇 10） |

来源：[About GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners) 与 [About self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners)。

self-hosted Runner 的"长期存在"性质带来一类隐性问题：上一个 job 的进程、临时文件、shell 历史可能影响下一个 job 的行为，这在托管 Runner 上根本不会发生。配置 self-hosted Runner 时需要在 workflow 里显式清理工作目录，或使用 ARC（Actions Runner Controller）让 Runner 也变成"用完即弃"。

## 1.6 设计原因

**三层模型而非单脚本**。把一次执行拆成 workflow、job、step 三层，对应三种不同的隔离粒度：workflow 是订阅与并发的单位（不同 workflow 的 run 互不影响）；job 是机器与失败的单位（一台机器死了不连坐其他 job）；step 是动作与复用的单位（每个 step 就是一个可被外部 action 实现的工作单元）。把三件不同的事拆成三层的代价是：跨 job 共享要走显式通道，配置者需要理解隔离边界——但这换来了 matrix 这种"同一份 step 在不同环境并行跑"的能力，以及"一个 job 失败不影响其他 job"的失败隔离。

**编排集中在服务端、执行下放 Runner**。Runner（尤其 self-hosted）是不可信执行环境，而调度、权限、secret 决断必须发生在可信侧。把"决定给什么"与"实际去用"分离后，攻破 Runner 的收益被限制在单个 job 已获授的范围内——这是 GitHub Actions 安全模型的基石。代价是 Runner 与服务端之间的一切交互都要走协议（取 job、回传日志、领 token），协议层成为复杂度集中地（详见篇 7）。

**status 与 conclusion 两字段拆分**。复用了 GitHub Checks API 的状态约定——一个 check 的"现在在哪一步"与"结束的结局"本来就是两件事，不能塞进一个枚举值里。GitHub Actions 沿用了这个约定，让一次 run 的状态查询与 PR 上的 check 状态共享同一套模型。代价是初学者会混淆，必须像 1.3.2 节那样讲清。

## 1.7 关联与陷阱

- **job 间共享**：默认每个 job 一台新机器，跨 job 共享小数据用 `outputs`（详见篇 6）、共享文件用 artifact（详见篇 12），不能假设上一个 job 的环境还在。
- **status 与 conclusion 误用**：在 webhook 处理或监控聚合时，应判断 `status == "completed" && conclusion == "success"` 两个条件，单凭 `status` 判不出成败。
- **run_number 用作版本号需谨慎**：重试不递增。如果用 `github.run_number` 作为构建版本号，重试构建会复用上次的版本号——同一版本号对应不同产物。要绝对唯一应叠加 `run_attempt`。
- **self-hosted Runner 的清理责任**：上次 job 留下的 `.env`、`node_modules`、临时 token 文件等，可能被下一次 job 的工作误用或意外读到，配置时需要专门清理 step。

## 本章要点收束

- GitHub Actions 是四级对象模型：workflow（文件）→ run（一次执行）→ job（一台机器上的任务）→ step（机器上的一个动作）。
- 服务端做编排（决策权限、调度 job、铸 token），Runner 做执行（拉代码、跑 step、回传日志）。Runner 拿到的是已经定死的凭据包，无法回拨。
- 一个 run 或 job 的运行状态由 `status` 描述（queued、waiting、in_progress、completed），结束的结局由 `conclusion` 描述（success、failure、cancelled、timed_out、skipped 等）；两个字段不可混。
- 标识体系：跨仓库唯一定位用 `run_id`，对人展示用 `run_number`，区分重试用 `run_attempt`，job 在 YAML 中用 key（`github.job`），用 REST API 操作单 job 要先查列表拿数字 id。
- 托管 Runner 每次新机器，self-hosted Runner 长期存活，后者跨 job 残留是需要用户处理的隐性问题。

## 高频疑问

**问题 1**：到底哪个才是 job 的 ID？
答：`GITHUB_JOB` 是 YAML 里的 key，不是数字。REST API 用的 job 数字 id 在环境变量里**不直接提供**，需要按 `run_id` 调列表 API 再按 name 匹配。详见 1.4。

**问题 2**：上一个 job 装的环境为什么下一个 job 用不了？
答：每个 job 默认在独立机器上跑，这是隔离边界而非故障。跨 job 复用工具走 cache（详见篇 12）；跨 job 传产物走 artifact。

**问题 3**：监控里只看 `status` 为什么收不到失败告警？
答：`status` 只到 `completed` 就停了，成败要看 `conclusion`。监控规则应判 `status == "completed" && conclusion == "failure"`。详见 1.3.2。

**问题 4**：重试构建为什么版本号没变？
答：`run_number` 重试不递增。要每次尝试都唯一应组合 `run_number + run_attempt`。详见 1.4。

**问题 5**：self-hosted Runner 出现"为什么我的 step 拿到了上一次的临时文件"？
答：self-hosted Runner 长期存在，工作目录由用户负责清理。在 workflow 开头加显式清理 step，或迁移到 ARC（Runner 也变成用完即弃）。详见 1.5。

---

**范围外说明**：本章不覆盖 `neutral` 与 `stale` 等罕见 conclusion 的具体触发条件；不覆盖 GitHub Enterprise Server 与 github.com 的拓扑差异；不覆盖服务端内部调度算法（不可观测）。
