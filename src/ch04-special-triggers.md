# 篇 4　特殊触发通道

**本章核心问题**：**push 与 pull_request 之外，schedule、dispatch、workflow_run、评论类事件各自如何工作，它们为什么需要独立的信任规则？**

这几类事件比 push/PR 更容易闹"灵异现象"——cron 设了却不准点、甚至自己停了；在分支上新建的手动触发 workflow，UI 上死活找不到；给上游 workflow 改个名字，下游就再不接力了。它们各有各的脾气，底层却共享一条规则：触发者和代码作者是脱钩的，平台不敢拿触发侧的代码当信任根，只认默认分支、或让你显式选 ref。本章把这五类通道的运行时行为、以及背后这条信任规则逐个讲清。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| schedule 60 天自动停用 / 调度延迟 | 4.3 |
| schedule 调试不便怎么办 | 4.3 |
| workflow_dispatch inputs 上限与类型 | 4.4 |
| dispatch 的 inputs 与 github.event.inputs 区别 | 4.4 |
| repository_dispatch 与 workflow_dispatch 的差异 | 4.5 |
| workflow_run 接力机制 | 4.6 |
| fork PR 安全模式 | 4.6 |
| ChatOps 模式（评论触发部署） | 4.7 |

本章对 CIE 配置管理者尤其关键——schedule 与 dispatch 是运维流水线的主通道。

## 4.1 基础概念

### 4.1.1 cron 与 cron 表达式

cron 是源自 Unix 的定时任务系统。cron 表达式是描述"什么时候跑"的字符串，五个字段分别表示分钟、小时、日、月、星期：

```
* * * * *
| | | | |
| | | | └─ 星期（0-6 或 SUN-SAT）
| | | └─── 月（1-12 或 JAN-DEC）
| | └───── 日（1-31）
| └─────── 小时（0-23）
└───────── 分钟（0-59）
```

操作符：`*` 表任意值，`,` 表值列表，`-` 表区间，`/` 表步长。如 `'30 5 * * 1-5'` 表示工作日 5:30。GitHub Actions 接受 POSIX 标准 cron，详见 [crontab 规范](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/crontab.html#tag_20_25_07)。

### 4.1.2 IANA 时区

时区标识有两套规范：经典缩写（如 EST、CST）和 IANA 时区数据库（如 `America/New_York`、`Asia/Shanghai`）。后者更精确——它处理夏令时（DST）切换、历史时区变化等复杂情况。GitHub Actions 的 timezone 字段使用 IANA 标识，完整列表见 [tz database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

### 4.1.3 ChatOps

ChatOps 是通过聊天或评论触发运维操作的模式——例如在 PR 上评论 `/deploy` 触发部署、`/rerun` 重跑失败的 step。GitHub Actions 通过 issue_comment 与 pull_request_review_comment 事件支持这种模式，详见 4.7。

### 4.1.4 链式触发

链式触发指"一个 workflow 完成后，触发另一个 workflow"。`workflow_run` 事件实现这种接力。链式触发的关键价值是把"不可信代码构建"与"可信凭据处理"拆分到两个 run 中——前者用受限权限，后者跑在默认分支上下文。详见 4.6 与篇 10。

### 4.1.5 概念关系图

```mermaid
flowchart TB
    subgraph 时间驱动
        S[schedule]
    end
    subgraph 人工或外部API驱动
        WD[workflow_dispatch]
        RD[repository_dispatch]
    end
    subgraph 上游驱动
        WR[workflow_run]
    end
    subgraph 仓库元数据驱动
        IC[issue_comment]
        PRC[pull_request_review_comment]
    end
    S -.读默认分支.- DEF[默认分支 yaml]
    WD -.可触发性看默认分支<br/>执行版本看所选 ref.- DEF
    RD -.读默认分支.- DEF
    WR -.读默认分支.- DEF
    IC -.读默认分支.- DEF
    PRC -.读默认分支.- DEF
    classDef def fill:#fff8dc,stroke:#daa520
    class DEF def
```

本章五类事件全部以默认分支为定义读取基准——因为它们的触发者要么不是"正在提交代码的人"（schedule、dispatch、外部 API），要么是"任何人"（评论者），不能用触发侧的代码作为信任根。这是篇 2 三档信任分类中"锁定默认分支档"与"显式指定档"的具体落实。

## 4.2 基础执行链路

本章五类事件共享一条简化的执行链路（与篇 3 的 on/types/skip/branches/paths 五级判定相比，本章事件大多无 branches/paths 过滤）：

```mermaid
flowchart TD
    A[特定条件出现<br/>时刻到 / 用户操作 / API 调用 / 上游完成 / 评论] --> B[读默认分支或所选 ref 的 yaml]
    B --> C{on: 是否含此事件类型?}
    C -- 否 --> X[不触发]
    C -- 是 --> D{是否有 types 过滤?}
    D -- 命中 --> R[创建 workflow run<br/>运行在默认分支或所选 ref 的上下文]
    D -- 否 --> X
```

读图指引：和篇 3 那条五级判定链比，本章事件大多省去了 branches/paths 过滤——只走"事件类型 + types"两关，过了就在默认分支（或所选 ref）的上下文里创建 run。

## 4.3 `on.schedule`：定时触发

**这个定义解决的问题**：让 workflow 在指定时刻自动运行，承接日常巡检、夜间构建、定期维护等任务。

### 一、定义与语法

完整 cron 语法、timezone 字段、5 分钟最短间隔的规则详见篇 3 的 3.8。本节专门讲 schedule 的**运行时行为**——这部分内容篇 3 只是引到本章。

### 二、运行机制

```mermaid
flowchart LR
    A[默认分支上的 cron 声明] -->|注册| B[平台调度器]
    B -->|到点| C{仓库活跃?}
    C -- 否：连续 60 天<br/>无活动 --> D[自动停用<br/>UI 提示可重新启用]
    C -- 是 --> E[以默认分支最新 SHA 创建 run]
    E --> F[高负载时可能延迟<br/>非准时保证]
```

**只认默认分支**。schedule 的定义来源 ref 是默认分支——非默认分支上写的 cron 完全不进入调度器，也不参与运行。详见篇 2 的 2.3。

**非准时保证**。官方说明：高负载时段（含整点）schedule 触发可能延迟乃至偶发丢失，对时效敏感的任务不应依赖 cron 精确性。规避方法：避开整点；任务设计成幂等（错过即可补跑而不出错）；关键任务自带 watchdog 监控"上次成功跑过多久"。具体延迟数值官方未公开 SLA。

**60 天不活跃自动停用**。公开仓库连续 60 天无活动（无 commit、PR、issue 等）后，所有定时 workflow 被自动停用，UI 上显示"This scheduled workflow is disabled because there hasn't been activity in this repository for at least 60 days"。该 workflow 最后修改者会在停用前约 23 天收到邮件通知。来源：[Disabling and enabling a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)。

应对方式：

| 场景 | 应对 |
|---|---|
| 不活跃但希望保留 cron | 定期自动产生活动（pr 评论、commit 等），如开源社区维护用的 keepalive action |
| 长期沉睡的 fork 仓库 | fork 的公开仓库 schedule 默认即被禁用——需手动启用才会跑 |

**调度删除立即生效**。删除默认分支上的 cron 定义 → 调度立即停止，无残留运行。

**调试通道（与 4.4 联动）**。schedule 不能在合并前测试——因为非默认分支的 cron 不生效。研发场景的标准做法是在同一文件里**并挂** `workflow_dispatch`，在 PR 上用手动触发验证 workflow 主体逻辑：

```yaml
on:
  schedule:
    - cron: '0 9 * * 1-5'
  workflow_dispatch:    # 合并前调试用
jobs:
  daily-report: ...
```

### 三、设计原因

锁默认分支：cron 没有"触发者"这一概念——无法按触发内容定信任，只能取仓库的权威版本。同时如果允许所有分支注册 cron，调度表规模随分支数爆炸且充满僵尸任务，平台层面不可承受。代价是 cron 调试不便。

非准时保证：海量仓库的 cron 在整点共振（大量 `0 * * * *` 类表达式），平台必须允许削峰才能稳定运行。代价转嫁给用户：关键任务需自带补偿机制。

60 天自动停用：沉睡仓库的定时任务大概率是被遗忘的浪费——平台主动止损。代价：维护者需关注通知或主动产生活动。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 工作日早晨跑日报 | `cron: '0 9 * * 1-5'` + `timezone: 'Asia/Shanghai'` |
| 每 6 小时巡检（避开整点） | `cron: '17 */6 * * *'`（17 分错开整点共振） |
| 调试 cron workflow | 同 workflow 文件并挂 `workflow_dispatch:`，PR 阶段用手动触发验证 |
| 避免 60 天停用 | 主动定期 commit；或用 keepalive 类 action 自动制造 commit |

### 五、关联与陷阱

- 60 天停用也影响**非定时**触发器：同一 workflow 中其他事件（push 等）也会随之被禁用。监控关键 workflow 时需注意这一点。
- 与 fork 默认禁用联动：从含 schedule 的公开仓库 fork 后，所有定时不自动跑——这是预期行为，避免大量 fork 在原仓库的时间点同时跑同一个 cron。

## 4.4 `on.workflow_dispatch`：人工触发

**这个定义解决的问题**：让 workflow 可以从 UI 或 API 手动触发，支持参数化运行，并作为 schedule 等只能在默认分支跑的事件的合并前调试通道。

### 一、定义与语法

```yaml
on:
  workflow_dispatch:
    inputs:
      log_level:
        description: '日志级别'
        required: true
        default: 'warning'
        type: choice
        options: [info, warning, debug]
      do_deploy:
        description: '是否部署'
        required: true
        type: boolean
      target_env:
        description: '部署目标'
        type: environment
        required: true
```

来源：[Workflow syntax § on.workflow_dispatch](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onworkflow_dispatch) 与 [Workflow syntax § on.workflow_dispatch.inputs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onworkflow_dispatchinputs)。

inputs 支持的类型：`string`、`boolean`、`number`、`choice`、`environment`。**顶层属性上限 25 个，inputs 总 payload 上限 65,535 字符**。

### 二、运行机制

**可触发性与执行版本两步分离**——这是 dispatch 最容易混淆的机制：

```mermaid
sequenceDiagram
    participant U as 用户（UI 或 API）
    participant GH as GitHub
    Note over GH: 第一步 可触发性判定
    GH->>GH: 默认分支上是否有该 workflow 文件，且文件含 on.workflow_dispatch？
    alt 默认分支上不存在
        GH-->>U: UI 看不到该 workflow，API 返回 not found
    else 存在
        U->>GH: 触发，选择 ref（默认是默认分支）
        Note over GH: 第二步 执行版本选择
        GH->>GH: 读所选 ref 树上的 workflow 文件并运行
    end
```

意思是：**判断 workflow 能否被手动触发，看默认分支**；**真正运行的是哪份代码、哪份 yaml，由触发时选的 ref 决定**。

实际含义：在 feature 分支上新写一个带 `workflow_dispatch` 的 workflow，PR 还没合入时——UI 上**根本看不到**这个 workflow，无法手动触发它。要想 PR 阶段就能手动触发该 workflow，必须先把它合入默认分支。这一限制是 dispatch 调试场景的关键阻力。

**inputs 与 github.event.inputs 是两套上下文**——同一输入在两处呈现：

| 上下文 | 类型保留 | 取值示例（boolean 输入） |
|---|---|---|
| `inputs.do_deploy` | 保留原类型 | `true`（真正的布尔） |
| `github.event.inputs.do_deploy` | 一律字符串 | `"true"`（字符串） |

判断布尔值时用 `inputs.do_deploy`（直接当条件用）；用 `github.event.inputs.do_deploy == true` 永远为 false——因为字符串 "true" 不等于布尔 true。这是 dispatch 配置最高频的坑。

**inputs 上限 25 顶层属性、65,535 字符**——超出会被拒绝。choice 类型的 options 列表也算在字符上限内。

**触发需要写权限**。UI 触发要求用户对仓库有 write 权限；API 触发要求 token 具备相应权限。

### 三、设计原因

可触发性与执行版本分离：可触发性必须依赖一份"被仓库管理者认可"的定义——默认分支是这份权威定义的所在；执行版本则允许调用者自选，让它能服务"在分支上测 workflow"这个核心场景。两步分离是兼顾安全与调试性的妥协。

inputs 双上下文的历史包袱：早期 dispatch 只通过 `github.event.inputs` 提供输入，所有取值都是字符串（webhook payload 的天然行为）。后续引入 `inputs` 上下文以保留类型，但保留了 `github.event.inputs` 的兼容性。今天的最佳实践是统一使用 `inputs.*`。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| schedule workflow 在 PR 阶段调试 | 同文件并挂 workflow_dispatch；先把外层结构合入默认分支再调试内部逻辑 |
| 手动部署到指定环境 | input 类型用 `environment`，UI 上自动显示环境下拉框 |
| 布尔开关 | input 类型用 boolean；判断用 `inputs.flag`（不要用 `github.event.inputs.flag == true`） |
| 长字符串参数 | 注意 65,535 字符总上限 |

### 五、关联与陷阱

- 新 workflow 文件首次合并入默认分支前 UI 看不到——这是部署调试时最反直觉的一点。变通：合并一个"骨架版"（只含 dispatch 入口）到默认分支，后续在 PR 中迭代具体内容。
- 与 workflow_call 的 inputs 同形不同义——详见篇 11。

## 4.5 `on.repository_dispatch`：外部 API 触发

**这个定义解决的问题**：让外部系统（监控、制品库、跨仓编排）通过 REST API 触发 workflow，支持自定义事件类型与任意 JSON payload。

### 一、定义与语法

```yaml
on:
  repository_dispatch:
    types: [deploy-trigger, integration-test]   # 自定义事件类型；不写则任何 type 都触发
```

外部触发方式：

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/owner/repo/dispatches \
  -d '{"event_type":"deploy-trigger","client_payload":{"env":"prod","version":"1.2.3"}}'
```

来源：[Events § repository_dispatch](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#repository_dispatch) 与 [REST API: create a repository dispatch event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event)。

### 二、运行机制

**仅默认分支定义生效**。和 schedule 一样，只读默认分支的 yaml，运行在默认分支上下文。

**event_type 用于过滤**。`on.repository_dispatch.types` 列出感兴趣的 event_type；外部调用方在请求体中指定 `event_type` 字段，平台按 types 列表匹配。

**client_payload 进 event 上下文**。请求体中的 `client_payload` 字段（任意 JSON）映射到 `github.event.client_payload`，可在 workflow 中读取：

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: echo "部署到 ${{ github.event.client_payload.env }}"
```

**触发需要 contents: write 或类似权限**——REST API 调用方的 token 必须具备此权限。

### 三、设计原因

与 workflow_dispatch 的核心差异在于"触发模型"：

| 维度 | workflow_dispatch | repository_dispatch |
|---|---|---|
| 触发方 | 人（UI / API） | 机器（API） |
| 输入定义 | 结构化 inputs，UI 自动渲染表单 | 自由 JSON payload，平台不解析 |
| 参数限制 | 25 顶层属性 / 65,535 字符 | 不解析，仅大小限制 |
| ref 选择 | 触发时可选 | 始终默认分支 |
| 适用场景 | 人工运维、调试 | 系统对系统集成 |

repository_dispatch 把 GitHub Actions 接入"外部事件总线"——监控、制品库、跨仓编排器都可以经此一处触发流水线，统一信任根锁在默认分支。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 制品库构建完成后触发部署 | 制品库 webhook → 中间脚本调用 repository_dispatch；workflow 读 client_payload 取版本号 |
| 跨仓编排 | 上游仓库结束时调下游仓库的 repository_dispatch；下游通过 event_type 区分不同上游 |
| 同一仓库不同业务共用入口 | event_type 区分（如 deploy / report / sync） |

### 五、关联与陷阱

- 自定义 `client_payload` 中的字段是**不可信输入**——若来自公开调用源，按"用户输入"处理：不直接拼入 shell 命令、不当成 secret 使用。详见篇 10。

## 4.6 `on.workflow_run`：链式触发

**这个定义解决的问题**：让一个 workflow 完成后接力触发另一个 workflow，最重要的应用是把"不可信代码构建"与"可信凭据处理"拆到两个 run。

### 一、定义与语法

```yaml
on:
  workflow_run:
    workflows: ["Build"]              # 上游 workflow 的 name 字段（必填）
    types: [completed]                # requested / in_progress / completed
    branches: ["main"]                # 可选：上游 workflow 运行所在分支
```

来源：[Events § workflow_run](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) 与 [Workflow syntax § on.workflow_run](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onworkflow_runbranchesbranches-ignore)。

### 二、运行机制

**下游定义必须在默认分支**——和其他锁默认分支档事件一致。

**按上游 name 匹配**。`workflows:` 字段列上游 workflow 的 name（YAML 中的 `name:`）。**改 name 会断链**——这是 workflow_run 最脆弱的点。

**三种触发时机**：
- `requested`：上游 run 刚被创建（还没跑完）
- `in_progress`：上游开始执行
- `completed`：上游结束（成功、失败、取消都算）

最常用是 completed，可通过 `github.event.workflow_run.conclusion` 判断上游成败：

```yaml
jobs:
  on-success:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success'
```

**下游运行在默认分支上下文，但 payload 携带上游元数据**：

| 字段 | 含义 |
|---|---|
| `github.event.workflow_run.head_sha` | 上游 run 处理的代码 SHA |
| `github.event.workflow_run.head_branch` | 上游 run 所在分支 |
| `github.event.workflow_run.conclusion` | 上游结局（success / failure / cancelled 等） |
| `github.event.workflow_run.artifacts_url` | 上游产出的 artifact 列表 API |
| `github.event.workflow_run.event` | 触发上游的事件类型 |

下游不共享上游的文件系统——要拿上游产物必须通过 artifact API 下载。

**branches 过滤对象是上游分支**。`on.workflow_run.branches` 过滤的不是本下游事件的 ref，而是上游 workflow 运行所在的分支——这是篇 3 的 3.13 速查表中标注的特殊情形。

**链深存在上限**。由 workflow_run 触发的 run 再触发下游存在层数限制，防止无限接力。具体层数官方未公开，设计上不应依赖深链。

### 三、设计原因

接力点设计在 run 边界而非 job 边界，是为了让下游在**全新信任上下文**起步——下游读默认分支的 yaml，运行在默认分支语境，与上游的 ref/token/secrets 完全解耦。这正是 fork PR 安全模式的根基：上游接收不可信代码（fork PR）跑无密构建，下游在可信上下文带密处理产物。

只传元数据不传环境，迫使产物交接走 artifact 显式通道，杜绝隐式信任。代价是 name 改名断链的脆弱性。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 上游 PR 构建成功后部署 | 下游 `on: workflow_run: workflows: [Build]; types: [completed]` + job `if: github.event.workflow_run.conclusion == 'success'` |
| fork PR 安全模式 | 上游 pull_request 跑构建（无密只读），下游 workflow_run 带密下载 artifact 处理 |
| 链路里只关心特定分支 | `branches: [main]` 过滤上游运行所在分支 |

### 五、关联与陷阱

- 改上游 name 会断链——把上游 name 视为契约，改名走评审。平台实现层面这一脆弱性短期内不会消除。
- 与 fork PR 安全模式：详见篇 10。

## 4.7 评论类事件：issue_comment、pull_request_review_comment

**这个定义解决的问题**：让仓库元数据动作（评论、审查、加标签）成为 workflow 触发器，实现 ChatOps、PR 协作自动化等。

### 一、定义与语法

```yaml
on:
  issue_comment:
    types: [created]              # created / edited / deleted
```

来源：[Events § issue_comment](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#issue_comment)。

### 二、运行机制

**issue_comment 同时覆盖 Issue 与 PR 评论**。GitHub 在 API 层面把 PR 视为一种 Issue，因此 PR 会话评论也触发 issue_comment 事件。区分方式：

```yaml
jobs:
  on-pr-comment:
    if: github.event.issue.pull_request != null    # 存在则是 PR 评论
```

**锁默认分支**。所有评论类事件都读默认分支的 yaml、运行在默认分支上下文（详见篇 2 的 2.3）。

**payload 携带 PR 元数据**。即便上下文锁默认分支，event 仍下发 PR 的 head/base/merge SHA 与评论者信息，供 workflow 显式取用。如果 ChatOps 流程需要操作 PR 代码，必须显式 checkout：

```yaml
- uses: actions/checkout@v4
  with:
    ref: ${{ github.event.issue.pull_request.head.sha }}
```

**评论者可能是任何人**——尤其在公开仓库。workflow 必须先校验权限：

```yaml
jobs:
  deploy:
    if: |
      github.event.comment.body == '/deploy' &&
      (github.event.comment.author_association == 'OWNER' ||
       github.event.comment.author_association == 'MEMBER' ||
       github.event.comment.author_association == 'COLLABORATOR')
```

`author_association` 字段标识评论者与仓库的关系：OWNER、MEMBER、COLLABORATOR、CONTRIBUTOR、FIRST_TIME_CONTRIBUTOR、NONE 等。

### 三、设计原因

锁默认分支：评论者可能是任何人——若读触发侧的 yaml，等于把"在仓库上下文执行任意代码"的能力交给任意评论者。锁默认分支意味着"想让 ChatOps 命令生效，必须先合入默认分支"，把 Git 评审流变成 ChatOps 配置的强制准入门。

payload 完整下发 PR 信息：锁定的是定义与默认上下文，不是剥夺用户显式访问数据的能力——这给 ChatOps 留出了"自担风险 checkout 不可信代码"的余地。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| `/deploy` 评论触发部署 | issue_comment + 权限校验 + checkout PR head + 调部署 step |
| `/rerun` 评论重跑失败 step | issue_comment + REST API 调 re-run |
| PR 上有人 review approved 后通知 | pull_request_review + types:[submitted] + `if: github.event.review.state == 'approved'` |

### 五、关联与陷阱

- 权限校验必须做：缺校验等于把仓库写权限交给任何评论者。
- 与 environment 审批联动：高风险 ChatOps（部署、删除）应配 environment 审批门禁兜底。详见篇 6 与篇 10。

## 本章要点收束

- 本章五类事件共同特征：触发者与代码作者解耦，因此必须用"不跟随触发内容"的信任策略——锁默认分支（schedule、repository_dispatch、workflow_run、评论类）或允许显式选 ref（workflow_dispatch）。
- schedule 三条硬限：只认默认分支、非准时保证、60 天不活跃自动停用；调试通道是并挂 workflow_dispatch。
- workflow_dispatch 的两步分离：可触发性看默认分支，执行版本看所选 ref——新写的 dispatch workflow 在未合入默认分支前 UI 上看不到。
- workflow_dispatch 的 inputs 与 github.event.inputs 是两个上下文：前者保留类型，后者一律字符串。
- workflow_run 是 run 边界的接力，下游运行在全新信任上下文，仅经 payload 传上游元数据。
- 评论类事件须做权限校验——评论者可能是任何人。

## 高频疑问

**问题 1**：cron 在 feature 分支上为什么不跑？
答：schedule 只认默认分支。并挂 workflow_dispatch 做合并前验证。详见 4.3。

**问题 2**：cron 到点没跑或迟到了十几分钟？
答：官方不承诺准时，高负载时段可能延迟。避开整点、任务设计成幂等、关键任务加 watchdog。详见 4.3。

**问题 3**：我的 schedule workflow 突然停了？
答：检查仓库是否连续 60 天无活动——若是，进入 Actions 页面手动启用。详见 4.3。

**问题 4**：在 feature 分支上新建了带 workflow_dispatch 的 workflow，UI 上看不到？
答：可触发性看默认分支——必须先合入默认分支，UI 才识别该 workflow。详见 4.4。

**问题 5**：dispatch 的 boolean input 判断恒为假？
答：`github.event.inputs.*` 全是字符串。改用 `inputs.*` 取真布尔值。详见 4.4。

**问题 6**：在 PR 里评论 `/deploy`，为什么跑的是默认分支的旧逻辑？
答：评论类事件定义与上下文都在默认分支；要操作 PR 代码需显式 checkout payload 里的 head SHA。详见 4.7。

**问题 7**：工作流改了上游 name 后下游不再触发？
答：workflow_run 按 name 匹配，改名等于断链。把 name 当契约对待。详见 4.6。

---

**范围外说明**：deployment 与 deployment_status 事件通道；merge_group 事件；GitHub App 自定义事件接入；具体的"链深上限"层数。
