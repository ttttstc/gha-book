# 篇 3（上）　触发判定总流程：事件订阅与活动类型

> 篇 3 内容较长，按判定链路拆为上、中、下三章，小节编号 3.x 在三章间连续不重置。上章讲判定骨架与"订阅层"（`on`、`types`）；中章讲"过滤层"（`branches`、`tags`、`paths`、`schedule`）；下章讲跳过机制、概念辨析与行为速查。三章可顺序读，也可按下方索引直接跳查。

**本章核心问题**：**事件到达后，平台靠哪几道关卡决定一个 workflow 跑不跑？第一道关——事件类型与活动类型——是怎么判的？**

`on: push` 写上去就一定会跑吗？未必——加了 label 没反应、明明 push 了却没触发、PR 改了 base 两边都不跑，这些都是卡在判定链的某一道关上。本（上）章先讲最前面两道关：事件类型（`on`）与活动类型（`types`），也就是"这个事件够不够格进入判定"。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| 预合并是什么、什么时候重算 | 3.1.4 |
| 触发判定五级决策树总览 | 3.2 |
| `on:` 怎么写、单事件多事件混用 | 3.3 |
| activity type 与默认集合 | 3.4 |
| branches / paths / tags 过滤 | 中章 3.5–3.7 |
| `[skip ci]` 写法、各事件行为速查 | 下章 3.9、3.13 |

本章对全部读者都关键。普通开发者从 3.1 与 3.2 看起；平台开发者重点看每个定义条目的"运行机制"段。

## 3.1 基础概念

### 3.1.1 仓库、分支、默认分支

仓库是 Git 代码库。分支是一条可移动的提交线，本质是指向某个 commit 的指针，名为 `refs/heads/分支名`。每个仓库有一个**默认分支**（default branch），通常是 main 或 master，由仓库设置指定。默认分支在 GitHub Actions 中具有特殊地位——很多事件类型一律以它为定义读取来源（详见篇 2）。

### 3.1.2 ref 与 SHA

ref 是 Git 引用，是分支、标签、特殊指针的统一抽象。常见形态：

- `refs/heads/main`：分支引用
- `refs/tags/v1.0`：标签引用
- `refs/pull/15/head`：PR 编号 15 的来源分支最新提交
- `refs/pull/15/merge`：PR 编号 15 的**预合并提交**（见 3.1.4）

每个 ref 指向一个 commit SHA（40 位十六进制哈希），SHA 唯一且不可变地标识一份代码快照。

### 3.1.3 事件与 payload

事件是仓库中发生的、能被 GitHub Actions 感知的动作。GitHub Actions 直接复用 GitHub 平台的 Webhook 事件体系——`push` 事件即 push webhook 事件，`pull_request` 事件即 pull_request webhook 事件。workflow 通过 `github.event.*` 访问到的 payload 与 webhook 收到的 payload 是同一份数据，所以官方 [Webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads) 文档中关于某事件 payload 字段的全部记载，在 workflow 中同样可访问。

### 3.1.4 PR 与预合并机制（本章关键概念）

Pull Request 是请求把一个分支（head 分支，可来自同仓或 fork）的代码合入另一个分支（base 分支，通常在主仓）的提议。

为了让 CI 能验证"如果现在合并会发生什么"而不是仅"head 分支当前长什么样"，GitHub 在 PR 打开后会在后台做一件事：**把 head 分支的最新提交与 base 分支的最新提交做一次试合并**，无冲突则生成一个临时的合并提交，并挂在引用 `refs/pull/N/merge` 下（N 是 PR 编号）。这个临时合并提交就是**预合并提交**，对应的引用称为 **merge ref**。

`refs/pull/N/head` 则是另一个引用，它指向 head 分支的最新提交本身。两者用途不同：前者是"合并后的样子"，后者是"提议方的代码本身"。

**预合并的触发时机**——下面这张时序图把 head 推进、base 推进、Update branch 三种情况下平台是否重算预合并讲清：

```mermaid
sequenceDiagram
    participant U as PR 作者
    participant B as base 分支 维护方
    participant GH as GitHub
    Note over GH: PR 打开时
    U->>GH: 创建 PR（head→base）
    GH->>GH: 试合并 head+base → 生成 refs/pull/N/merge
    GH->>GH: 触发 pull_request.opened，跑 workflow（基于 merge ref）

    Note over U,GH: 情形一：head 分支推进
    U->>GH: 向 head 分支 push
    GH->>GH: 重算预合并 → 更新 refs/pull/N/merge
    GH->>GH: 触发 pull_request.synchronize，重跑 workflow

    Note over B,GH: 情形二：base 分支推进
    B->>GH: 向 base 分支 push（与本 PR 无关的提交）
    GH-->>GH: **不重算**预合并，refs/pull/N/merge 不变
    GH-->>GH: **不触发**任何 pull_request 活动
    Note right of GH: PR 上 CI 不会自动重跑<br/>UI 可能提示 "base 已更新"

    Note over U,GH: 情形三：手动更新 base
    U->>GH: 点击 "Update branch" 按钮
    GH->>GH: 把 base 合入 head（产生 head 上一个新 commit）
    GH->>GH: 触发 synchronize → 重算预合并、重跑 workflow
```

这张图带来两个研发场景中频繁遇到的直接后果：

1. PR 没改动，但 base 分支被别人合入了新代码——预合并基准已过期，但 CI 不会自动重跑。要拿到"基于当前 base 的合并视图"，需要点 "Update branch" 或主动 push 一个 commit（哪怕空 commit），触发 synchronize。
2. 一个 PR 在打开时预合并成功，base 演进后可能潜在地变成冲突——这种冲突状态会在 PR 页面被显式提示，但只有在下一次 synchronize 时才真正阻塞触发 workflow。

冲突时的行为：head 与 base 当前存在合并冲突 → GitHub 无法生成预合并提交 → `refs/pull/N/merge` 不可用 → pull_request 事件的 workflow 不触发，所有关联 check 停留在创建前的状态，UI 提示该分支需要先解决冲突。

### 3.1.5 check 与 required check

每个 workflow run 会在相关的 commit 或 PR 上生成对应的 check（检查项），其状态包括 in_progress、completed 等（详见篇 1 的 1.3）。仓库的分支保护规则（branch protection）可把某些 check 设为 required——PR 上的 required check 不通过则不能合并。

本章后文提到"check 停留在 Pending 状态导致 PR 阻塞"：当过滤器跳过 workflow 时，对应 check 既不会被标为成功也不会被标为失败，而是停在等待状态，触发 required check 的合并阻塞。这是设计行为，3.5 与 3.7 会展开。

### 3.1.6 activity type

同一事件下可发生多种不同的动作，称为 activity type。例如 pull_request 事件包括 opened、synchronize、closed、labeled 等二十余种活动类型。`on:` 中可用 `types:` 显式声明感兴趣的活动；不声明时各事件有官方规定的默认集合（详见 3.4）。

### 3.1.7 概念关系图

```mermaid
flowchart LR
    EV[事件 push / PR / tag / 评论 / 定时...] -->|平台分发| PL[event payload<br/>含 ref、SHA、触发者、activity type]
    PL --> ON["workflow 的 on: 配置<br/>（本章主角）"]
    ON -->|判定通过| RUN[创建 workflow run]
    RUN --> CK[在 PR 或 commit 上生成 check]
    PR[Pull Request] -->|平台试合并| MR["refs/pull/N/merge<br/>预合并提交"]
    MR -.pull_request 事件基于此运行.-> RUN
```

## 3.2 基础执行链路：判定决策树

一个事件从发生到产生 run，完整判定链如下。3.3 至 3.9 各定义条目对应这条链上不同关卡的详解。

```mermaid
flowchart TD
    A[事件发生] --> B["平台按事件类型确定<br/>定义来源 ref（详见篇 2），<br/>读取该树下 .github/workflows/ 的所有 yaml"]
    B --> C{"步骤一：on: 是否含此事件类型？（3.3）"}
    C -- 否 --> X[不触发；无任何痕迹]
    C -- 是 --> D{"步骤二：types 是否命中？（3.4）<br/>未写 types 时使用默认集合"}
    D -- 否 --> X
    D -- 是 --> E{"步骤三：提交信息是否含 skip 标记？（3.9）<br/>仅 push / pull_request 评估此步"}
    E -- 是 --> Y[跳过；与过滤器跳过的 check 行为不同]
    E -- 否 --> F{"步骤四：branches / tags 过滤是否通过？（3.5 / 3.6）<br/>PR 的 branches 比对 base 分支名"}
    F -- 否 --> Z["跳过；相关 check 留 Pending 状态<br/>若为 required 会阻塞 PR 合并"]
    F -- 是 --> G{"步骤五：paths 过滤是否通过？（3.7）<br/>对 diff 出的变更文件集判定"}
    G -- 否 --> Z
    G -- 是 --> R[创建 workflow run]
```

读这条链路要抓两个要点：

- 步骤一、二判断"事件类型够不够格"；步骤三是"提交者主动声明这次不要 CI"；步骤四、五对范围做收窄。
- 步骤四与步骤五的跳过留 Pending check，步骤三的 skip 标记在合并判定上由平台做了专门处理——两种"没跑"在 PR 合并门禁上的表现不同，详见 3.9。

branches 与 paths 同时定义时是**与**的关系（必须都通过），不是或——这一点容易被理解为或，是配置错误的常见来源。

事件命中 `on:` 但被 concurrency 取消或排队时，用户感知上也是"没触发"——这种情形不属于本章过滤范畴，详见篇 6 的 concurrency 节。

## 3.3 `on`：事件订阅入口

**这个定义解决的问题**：声明工作流对哪些事件感兴趣，把工作流接入 GitHub 的事件分发系统。

### 一、定义与语法

```yaml
on: push                          # 形式一：单事件，无配置
on: [push, fork]                  # 形式二：多事件数组，任一发生即触发
on:                               # 形式三：映射形式，对每个事件单独配置 types / 过滤器
  label:
    types: [created]
  push:
    branches: [main]
  page_build:                     # 即使无配置，映射形式下也必须带冒号
```

来源：[Workflow syntax § on](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#on)。事件清单约 40 种，详见 [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)。

### 二、运行机制

**事件来源是 GitHub 平台的内部 webhook 体系**。GitHub Actions 不为自己另建事件总线，平台原本就把仓库内的所有动作发布到 webhook 通道，Actions 服务从这个通道订阅。workflow 通过 `github.event.*` 访问到的 payload 与 webhook 收到的 payload 是同一份数据。

**多事件同时发生时各自创建独立 run**。如果一个 workflow 同时声明了 push 和 pull_request，那么"向同一分支 push 一个 commit"可能产生两个独立的 run——push 事件触发一个，若该分支正好是某个 PR 的 head 分支，pull_request.synchronize 会触发另一个。两个 run 之间没有关联、不会去重。这是为什么团队常配合 `branches:` 把 push 限定到主干分支以避免双跑。

**`on` 区域不支持表达式**。`on` 下任何字段（事件名、branches、paths、cron、workflow_dispatch 的 inputs 定义）都不接受 `${{ }}` 表达式语法。在 `on.schedule.cron` 中写 `${{ vars.SCHEDULE }}` 会被 YAML 当作字面字符串解析，cron 注册失败，UI 上看不到下次运行时间。原因详见三段。

**Actions 以一个 GitHub App 身份运行**：workflow 内的 `GITHUB_TOKEN` 由这个 App 在每次 run 启动时铸造，并按 workflow 中的 `permissions:` 配置进行收敛（详见篇 10）。

### 三、设计原因

`on` 是声明式而非命令式订阅：工作流文件中声明对哪些事件感兴趣，由平台主动分发，而不是工作流主动监听事件队列。这种选择让平台可以预先把仓库内所有 workflow 文件解析一遍、建立"事件类型 → 订阅 workflow"的索引——事件到达时按索引派发，时间复杂度可控；可以做静态审计，安全工具能扫描出哪些 workflow 订阅了 pull_request_target 这类高危事件。代价是动态订阅（运行时改触发条件）不可能，需要这类灵活性时用 repository_dispatch 在外部驱动（详见篇 4）。

不支持表达式的原因：触发判定发生在任何 run 存在之前——此时没有 run 上下文、没有 step 输出、secrets 也未注入，根本没有 `${{ }}` 可消费的对象。另一层是工程理由：如果 `on` 接受表达式，"哪些 workflow 订阅了什么事件"就成了运行时才能确定的动态量，平台无法预建索引、无法静态审计。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 任何 push 都跑一遍 | `on: push` |
| push 和 PR 各跑一套 | `on: [push, pull_request]`，并在 push 上加 `branches: [main]` 限定避免 PR 双跑 |
| 仅手动触发 | `on: workflow_dispatch:`（详见篇 4） |
| 仅被其他 workflow 调用 | `on: workflow_call:`（详见篇 11） |
| 上游 workflow 完成后接力 | `on: workflow_run:`（详见篇 4） |

### 五、关联与陷阱

- 与篇 5 联动：`on` 不支持表达式是表达式分阶段求值模型的体现——`on` 比"编排期"还早，根本没有可消费的上下文。
- 与篇 6 联动：事件命中 `on` 但被 concurrency 取消时，用户感知为"没触发"——排查时区分清是过滤跳过、skip 标记跳过，还是 concurrency 取消。

## 3.4 `on.<event_name>.types`：活动类型细分

**这个定义解决的问题**：把订阅范围从"该事件的所有活动"收窄到"指定活动"，避免无谓触发。

### 一、定义与语法

多数事件下有多种 activity type；`types:` 数组把订阅收窄到指定活动。当某事件只有一种活动类型时无需此键。

```yaml
on:
  label:
    types: [created, edited]
```

来源：[Workflow syntax § on.event_name.types](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onevent_nametypes)。

不写 types 时各事件有默认集合，例如 pull_request 的默认集合是 `opened, synchronize, reopened`——明显不含 labeled、closed、edited 等。"加了 label 为什么 workflow 没反应"几乎都源于此。

### 二、运行机制

**多活动同时发生时分别派发**。官方明确的例子：一个 issue 在打开时同时被打了两个标签，且工作流声明 `types: [opened, labeled]`，会产生**三个独立的 workflow run**——一个对应 opened，两个分别对应每个 labeled。

**pull_request 各 activity type 行为细目**：

| activity type | 何时发生 | payload 关键字段 | 备注 |
|---|---|---|---|
| `opened` | PR 创建 | head/base 当前 SHA | 默认集合 |
| `reopened` | 关闭后重开 | head/base 当前 SHA | 默认集合 |
| `synchronize` | head 分支收到新 push | `before` 与 `after`：head 推进前后的 SHA | 默认集合；**预合并在此时重算**（见 3.1.4） |
| `edited` | 标题、描述或 base 分支被改 | `changes` 字段说明改了什么 | 改 base 引起预合并重算；UI 上选错 base 修正后依赖此活动重触发 |
| `closed` | PR 被关闭（含合并） | — | 判"真合并"用 `github.event.pull_request.merged == true`；仅看 closed 区分不出合并与放弃 |
| `labeled` / `unlabeled` | 加/去标签 | — | 用于 ChatOps 模式（加 deploy 标签触发部署） |
| `ready_for_review` | 草稿转可评审 | — | 配合"草稿 PR 不跑 CI"模式 |
| `converted_to_draft` | 可评审转回草稿 | — | 同上 |
| `assigned` / `unassigned` | 指派变更 | — | 元数据驱动场景使用 |
| `review_requested` / `review_request_removed` | 评审请求变更 | — | 同上 |

**没有专门的"merged"活动**。`pull_request` 事件下不存在 merged 类型——合并仅以 `closed` 活动出现，必须通过 payload 的 `pull_request.merged` 字段区分。官方推荐的标准写法：

```yaml
on:
  pull_request:
    types: [closed]
jobs:
  if_merged:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - run: echo "PR 已合并"
```

**合并到 main 时收到 push 而非 pull_request 的真实原因**：PR 被合并时，从 base 分支视角看确实发生了一次 push（合并提交被推入 main），这次 push 触发订阅了 push 的工作流；同时 PR 本身收到 closed 活动，触发订阅了 pull_request.closed 的工作流。两者并存，开发者需要明确想要哪条路径。

### 三、设计原因

默认集合的选择反映"代码内容变化"原则。pull_request 的默认 types 三件套（opened、synchronize、reopened）的共同点是：均代表 PR 内代码发生变化。其他活动（labeled、assigned 等）只改元数据不改代码——CI 的主任务是验证代码，所以默认不为元数据触发，避免无谓消耗算力。要让元数据驱动行为，必须显式声明对应 types。

不为合并设专门活动。官方把"PR 关闭"作为统一事件，合并与否经 payload 区分。好处是：研发若想在"合并或放弃"两种结局上都做事（如清理资源），用同一个 closed 活动加 if 即可分流；坏处是很多人不熟悉这一惯例，常误以为有 merged 事件。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| PR 真正合入后做发布 | `pull_request: types:[closed]` + `if: github.event.pull_request.merged == true` |
| 加 deploy 标签时部署 | `types:[labeled]` + `if: github.event.label.name == 'deploy'` |
| 草稿 PR 不跑 CI | 默认 types + `if: '!github.event.pull_request.draft'`，或 types 改为 ready_for_review |
| issue 被打 bug 标签通知 | `issues: types:[labeled]` + `if: github.event.label.name == 'bug'` |

### 五、关联与陷阱

- 默认集合与篇 5 的上下文联动：types 命中后才进入触发，github.event 才有具体值——某些 activity 才有的字段（如 `pull_request.merged`）只在对应 type 下读得到。
- 与 fork PR 联动：fork 来源的 PR 在 labeled 活动里 token 行为不同——详见篇 10。

## 上章小结

判定链的前两道关卡到此讲完——`on` 回答"这个事件类型订阅了没"，`types` 回答"这个活动类型够不够格"。两关都通过，事件才进入过滤层：分支、标签与路径过滤，见篇 3（中）的 3.5–3.7。
