# 篇　2　事件接收与 workflow 发现

**本章核心问题**：**一个事件发生后，GitHub 从哪里、按什么规则找到要运行的 workflow 定义？**

别看这个问题基础，一连串高频困惑都从它而来——"我改了 workflow 文件怎么没生效""别的分支的 workflow 会不会误触发我""fork PR 带来的新 workflow 为什么不跑"。它们的答案其实是同一件事：每个事件到底去读哪棵代码树上的 `.github/workflows/`。GitHub Actions 没有一张"流水线注册表"，一个 workflow 算不算数、用哪个版本，全由"事件类型 + 它绑定的那个 ref"决定。本章就把这套"按事件找定义"的规则讲透。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| ref、SHA、定义来源 ref 是什么 | 2.1 |
| 不同事件类型读哪棵代码树的 yaml | 2.3 |
| pull_request 用 head 还是合并树 | 2.3 |
| pull_request_target 为什么读 base 默认分支 | 2.3 |
| fork PR 中新增 workflow 为什么不触发 | 2.4 |
| "幽灵流水线"现象 | 2.5 |
| 平台是否会跨分支扫描 yaml | 2.2 |

本章是触发链路的第一步，后续篇 3 的过滤判定建立在本章定位出的 yaml 之上。

## 2.1 基础概念

### 2.1.1 仓库、分支、默认分支

仓库是 Git 代码库。分支是一条可移动的提交线，本质是一个指向 commit 的指针，名为 `refs/heads/分支名`。每个仓库有一个**默认分支**（default branch），通常是 main 或 master，由仓库设置指定。

默认分支在 GitHub Actions 中具有特殊地位：schedule、issue_comment、workflow_run、repository_dispatch 等许多事件一律以默认分支为定义读取来源——下文 2.3 的矩阵会逐条说明。

### 2.1.2 ref 与 SHA

ref（reference）是 Git 引用，是分支、标签等的统一抽象。常见形态：

- `refs/heads/main`：分支引用
- `refs/tags/v1.0`：标签引用
- `refs/pull/15/head`：PR 编号 15 的来源分支最新提交
- `refs/pull/15/merge`：PR 编号 15 的预合并提交（详见篇 3 的 3.1.4）

每个 ref 指向一个 commit SHA（40 位十六进制哈希），SHA 唯一且不可变地标识一份代码快照。

### 2.1.3 workflow 定义与定义来源 ref

**workflow 定义**：仓库中 `.github/workflows/` 目录下的单个 YAML 文件。它不是平台中的注册实体，而是 Git 树里的普通 blob——这一点是 GitHub Actions 与传统流水线平台（Jenkins、GitLab CI）最大的结构差异之一。

**定义来源 ref**：某次事件发生时，GitHub 用来读取 workflow 文件树的那个 Git 引用。**不同事件类型绑定不同的定义来源 ref，这是本章的核心概念**。

**定位三元组**：一条 workflow 定义的某个具体版本由 `(仓库, commit SHA, 文件路径)` 唯一确定。分支名、tag 名最终都解析为 commit SHA；SHA 是 Git 内容寻址的，所以同一 SHA 下定义内容永远不变。

### 2.1.4 概念关系图

![图 2-1](pic/ch02-event-discovery/fig-01.png)

读图指引：高亮的两步是关键——先按事件类型选定 ref，再读那个 ref 对应的代码树。整个发现流程就是"选树 → 读树 → 解析 on"，后面会把"选哪棵树"的规则铺成完整矩阵。

## 2.2 基础执行链路

事件到达 GitHub Actions 后，发现阶段的完整动作如下：

![图 2-2](pic/ch02-event-discovery/fig-02.png)

发现阶段有两条贯穿性质：

**单树原则**：一次事件只读**一个** ref 解析出的**一棵**树。GitHub 不跨分支收集所有 workflow 文件逐个评估——不在这棵树里的 yaml，无论 `on:` 写了什么，都不在评估范围内。这条性质是多分支隔离的根基：feature 分支上写的 workflow，在向 main 推送时根本不会被考虑。

**每事件重新发现**：每次事件都重新走一遍"解析 ref → 读树 → 解析"，不复用上一次的匹配结果。每次事件的上下文都不同，命中关系也可能不同。

## 2.3 各事件的定义来源 ref：完整矩阵

这张矩阵是本章核心交付物。它回答的问题是：当事件 X 发生时，GitHub 究竟去读哪棵代码树里的 yaml？

| 事件类型 | 定义来源 ref | 解析得到的树 | 直观理解 |
|---|---|---|---|
| `push` | 推送后的目标 commit（payload 的 `after` 字段） | 被推分支的最新树 | 同一次 push 里改的 workflow 立即生效 |
| `pull_request`（含 review / review_comment 同族）| PR 的预合并 ref `refs/pull/N/merge` | head 合并进 base 之后的合并树 | PR 中改的 workflow 在合并视图中即生效；存在合并冲突时预合并 ref 无法生成，事件不触发 |
| `pull_request_target` | base 仓库**默认分支** | 默认分支最新树 | PR 改动 workflow 完全不生效——只用主仓的权威版本 |
| `schedule` | 默认分支 | 默认分支最新树 | 非默认分支上写 cron 完全不生效 |
| `workflow_dispatch` | 触发时**用户指定的 ref**（默认是默认分支）；**前提**：workflow 文件须已存在于默认分支，否则事件不被接收 | 指定 ref 的树 | "可触发性"与"执行版本"两步分离——可触发性由默认分支决定，执行版本由所选 ref 决定 |
| `repository_dispatch` | 默认分支 | 默认分支最新树 | 外部 API 触发统一走默认分支 |
| `issue_comment` | 默认分支 | 默认分支最新树 | 含 PR 会话评论；不读 PR 分支的定义。注意 pull_request_review / review_comment 属上面 PR 族、读预合并树 |
| `workflow_run` | 默认分支 | 默认分支最新树 | 链式触发的下游必须先合入默认分支 |
| `workflow_call` | 调用方 `uses:` 中指定的 `@ref` | 被引用仓库该 ref 的树 | 定位逻辑同样是 repo + ref + path 三元组 |
| `release`、tag push | tag 对应的 commit | tag 指向的树 | 发布流水线以 tag 时点的定义为准 |

来源：[官方 Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)。

### 2.3.1 三档信任分类

把矩阵里的 10 类事件按"定义来源 ref 的语义"重新归类，会发现它们其实分成三档：

![图 2-3](pic/ch02-event-discovery/fig-03.png)

读图指引：顺着"触发者是谁"往下分三条路——有写权限的人（push、PR）、可能是任何人（评论、定时、外部 API）、已验证写权限的人（dispatch、call），分别落到"直接信任、最高保守、用户负责"三档。抓住这个分法，十类事件该读哪棵树就有了统一逻辑。

### 2.3.2 push：定义跟随推送内容

判定步骤：取 payload 的 `after` SHA → 读该树 → 解析。

边界场景：

| 场景 | 行为 |
|---|---|
| 同一次 push 推多个 commit | 按最终 `after` 一次评估，不对每个 commit 单独触发 |
| 分支删除（payload `deleted=true`）| 目标树不存在，不进入发现流程 |
| 新分支首推（payload `before` 为全零 SHA）| 发现流程正常（树存在）；影响的是篇 3 的 paths 过滤变更集计算 |

### 2.3.3 pull_request：定义来自预合并树

PR 事件下，GitHub 在后台先把 head 合并进 base 生成预合并提交，挂到 `refs/pull/N/merge`，workflow 的执行上下文就基于这棵合并树（详见篇 3 的 3.1.4）。

直接含义：PR 中对 workflow 的修改，**会经由合并树反映出来**——这就是"同仓 PR 可以预览 CI 配置改动效果"的来源。但若 base 上同一文件也有变更，预合并视图看到的是合并后的版本，而不是 head 上的原貌。

合并冲突时：head 与 base 存在冲突 → 预合并 ref 无法生成 → 该 PR 的 pull_request workflow 不会启动，PR 页面提示先解决冲突。

fork PR 在此基础上叠加安全收口，见 2.4。

### 2.3.4 默认分支锁定族

`schedule`、`issue_comment`、`workflow_run`、`repository_dispatch` 都属于这一档（pull_request_review / review_comment 虽是评论，却属 PR 族、读预合并 ref，不在此列）。共同行为：定义来源 ref 是默认分支，运行时 `GITHUB_REF` 和 `GITHUB_SHA` 也指向默认分支最新提交。

各自要点：

| 事件 | 关键行为 |
|---|---|
| `schedule` | feature 分支上的 cron 定义是无效配置；调试期标准做法是同一文件并挂 `workflow_dispatch`（详见篇 4）|
| `issue_comment` | payload 只给 PR 链接（`issue.pull_request` 是 URL，无 SHA）；要 checkout PR 代码用 `refs/pull/N/head`，自担风险（应配合 environment 审批）|
| `workflow_run` | 上游 run 完成才触发；下游定义必须已在默认分支 |

### 2.3.5 workflow_dispatch：可触发性与执行版本两步分离

`workflow_dispatch` 是矩阵中唯一一个"每次触发都允许用户选 ref"的事件。它的判定分两步：

![图 2-4](pic/ch02-event-discovery/fig-04.png)

也就是说：判断这个 workflow 能不能被手动触发，看默认分支；真正运行的是哪份代码、哪份 yaml，由触发时选的 ref 决定。

## 2.4 fork PR 中新增 workflow 的发现收口

fork PR 触发 `pull_request` 时，发现流程主体不变（仍走预合并 ref），但叠加两条收口：

| 收口 | 含义 |
|---|---|
| **新增 workflow 不触发** | PR 中新增的 workflow 文件不会被识别——可被触发的 workflow 必须已存在于 base 分支。这阻断了"PR 自带恶意 workflow"的攻击路径。 |
| **首次贡献者需审批** | 来自首次贡献者的 PR 默认需要仓库维护者点一下批准，workflow 才会运行。详见篇 10 |
| **凭据收紧** | 即使触发，secrets 不注入，`GITHUB_TOKEN` 强制只读。详见篇 10 |

来源：[Approving workflow runs from public forks](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks)。

## 2.5 "无注册模型"及其可见后果

GitHub Actions 没有"创建流水线"的入口——没有注册按钮、没有流水线实体表。一个 workflow 是否"算数"，完全由"事件时点 + 来源 ref 上的文件存在性"决定。这套模型派生出三个常被研发提及的现象：

| 现象 | 解释 |
|---|---|
| 幽灵流水线 | yaml 存在但从未被任何事件命中——UI 上几乎不可见（仅带 `workflow_dispatch` 的会出现手动触发入口）。原因：UI 显示的 workflow 列表本质是"曾经跑过的 run 聚合"，没跑过就没条目 |
| 名称漂移 | 改 `name:` 字段后，旧 run 与新 run 在 UI 上的展示可能出现"两个名字下分别有历史"的分裂感。原因：UI 按 name 聚合 |
| 删除残留 | 删除 yaml 文件后，历史 run 仍留在列表中——因为 run 是已经发生的事件，删除文件不影响历史 |

这三个现象都不是缺陷，而是"无注册实体 + 文件驱动"模型的代价。理解这个模型，可以避免在排查时把这些现象当成 bug。

## 2.6 设计原因

**定义即文件，无注册实体**。流水线配置与代码同生命周期——分支、评审、回滚、审计全部复用 Git 既有机制，平台不维护额外状态。这套模型的好处是：配置漂移不可能发生（定义钉在 SHA 上）；多分支天然隔离；不需要为流水线另造管控点。代价是 2.5 节列出的三个可见现象，以及"按流水线挂权限"这类管理操作不存在——GitHub 把这类管控点上移到仓库与 environment 层（branch protection、environments），不为流水线另设实体。

**每事件按信任分档读 ref**。三档分类的本质是**信任模型**：

- *跟随触发代码档*（push、PR 合并树）：触发者对该代码本就有写入或提议权，让其修改的 CI 立即可验证，是开发体验的核心；
- *锁定默认分支档*（schedule、评论类等）：这些事件的触发者可能是**任何人**——任何人都能评论公开仓库的 issue。若读触发侧的定义，等于把"在仓库上下文执行任意代码"的能力交给任意评论者。锁定默认分支意味着想让定义生效必须先通过合并评审——把 Git 评审流变成了 CI 配置的强制准入门。这是 `pull_request_target` 官方文档明确说明的设计动机：防止 PR head 中的不安全代码执行、防 secret 窃取（[官方说明](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request_target)）；
- *显式指定档*（dispatch、workflow_call）：触发者本身已通过写权限校验，可承担自选 ref 的责任。

代价是直觉一致性丧失："改了 yaml 为什么没生效"在不同事件下答案不同，成为最高频困惑——这也是本书存在的理由之一。

**pull_request 用预合并树而非 head 树**。CI 验证的应是"合并之后"的世界，而非孤立的 head——否则 PR 上绿灯、合入后立刻红灯的情况会频发。代价是冲突分支自动"静默"（预合并 ref 建不出来），社区长期痛点；标准解法是用 `workflow_dispatch` 或显式 checkout `github.event.pull_request.head.sha` 来单独验证 head（详见篇 3）。

**SHA 内容寻址作为定位的统一根基**。定位三元组中的 SHA 同时解决了版本唯一性与存储去重——Git 对象模型天然内容寻址，同样内容不重复存储。平台无需为"定义缓存一致性"做任何额外设计。

## 2.7 关联与陷阱

- **schedule 调试**：本章的"schedule 锁默认分支"意味着 cron 改动无法在 PR 上测试。标准做法是在同一文件并挂 `workflow_dispatch`，合并前用手动触发验证逻辑；详见篇 4。
- **fork PR 安全模式**：对于公开仓库需要在 fork PR 上跑带密构建（如发布制品），不要直接用 `pull_request_target`（高危），而应用"`pull_request` 无密构建 + `workflow_run` 接力带密处理"的两段式模式；详见篇 4 与篇 10。
- **PR 选错 base 的双盲态**：PR 的目标分支选错时，可能出现"两边 workflow 都不跑"——预合并树里那个 workflow 的 branches 不匹配实际 base，而匹配的那个版本不在这棵树里；详见篇 3 的 3.5。
- **数字 job ID 不在环境变量里**：当需要 API 操作单个 job 时（取日志、取消单 job），不能直接用环境变量拿到，需要按 run_id 查 jobs 列表再按 name 匹配；详见篇 1 的 1.4。

## 2.8 发现层的实现机制解析

把视角从"使用者"切到"平台实现方"：给定一个事件，怎么确定性地、又安全地找到要运行的 workflow 定义？前面几节描述的外部行为，落到实现上是六个必须做对的动作。下面区分两类信息——**可观测行为**指官方明确或沙箱可复现的事实，**实现取舍**指机制层面的设计选择，不代表 GitHub 内部就这么实现。

![图 2-5](pic/ch02-event-discovery/fig-05.png)

读图指引：发现层把一个事件确定地、安全地变成"要跑的 workflow 定义"——归一化事件 → 按类型查来源 ref 决策表 → ref 解析成 SHA（PR 先试合并）→ 从 Git 存储直读 yaml blob → 单文件容错解析 → fork 安全收口。整条链不上执行机、按 SHA 缓存。下面六点逐一拆。

**一、事件归一化。** 入口五花八门——Git 推送、PR 操作、定时器到点、外部 API、评论。实现上先把它们归一成统一的内部事件结构，至少含 `event_type`、`repo`、触发侧的 ref 与 SHA、`actor`、原始 `payload`；后续判定只认这个结构，不再回看原始来源。

**二、定义来源 ref 决策表（核心状态）。** 发现层最该显式维护的状态，是一张"事件类型 → 来源 ref 策略"的表。可观测行为把所有事件归为三档：

| 策略档 | 来源 ref | 代表事件 |
|---|---|---|
| 跟随触发 | 触发侧 ref（push 用推送后树，PR 用预合并树） | push、pull_request |
| 锁定默认分支 | 仓库默认分支 HEAD | schedule、repository_dispatch、workflow_run、issue_comment、pull_request_target |
| 所选 ref | 触发时显式指定的 ref（须已存在于默认分支） | workflow_dispatch、workflow_call |

这张表是发现层的根本——它决定"哪份代码里的 workflow 定义说了算"。实现取舍是把它做成一处显式配置、而非散落在各事件分支里：pull_request 与 pull_request_target 的双路径，本质就是这张表相邻两行被赋予了截然不同的信任级别，一旦两行混用就是提权漏洞（实现链路见 3.14）。

**三、ref 解析为 SHA。** 把来源 ref（分支名 / tag / 预合并 ref）解析成确定的 commit SHA，后续读取、缓存、审计都以它为锚。PR 场景这一步要先在后台试合并 head 与 base、生成预合并提交并挂到 `refs/pull/N/merge`，提议方只能看到结果——预合并 ref 的存在与语义是可观测的。

**四、读树，纯 object、不上执行机。** 一个可观测的事实是：发现在 runner 分配之前就完成——事件命中后排队中的 run 立即出现，此刻尚无执行机。据此，实现取舍是按 SHA 从 Git 存储侧用 bare repo 的 object 直读 `.github/workflows/` 下的 blob，不 checkout、不占执行机：单次毫秒级，且从根上避免了"在不可信代码的工作区里读定义"。

**五、容错解析。** 可观测行为是：一个 workflow 文件语法错误，只让那一个失效，同目录其他 workflow 照常触发。实现时解析器必须捕获单文件异常、跳过并继续，绝不能一个文件解析失败就中断整个发现流程。

**六、安全收口与缓存。** 两条可观测的安全收口：fork PR 中**新增**的 workflow 文件不被识别——可触发的 workflow 必须已存在于来源树；首次贡献者的 fork PR 默认需维护者批准才运行。性能上的实现取舍：按 `(repo_id, source_sha)` 缓存解析结果，SHA 内容寻址、不变则缓存永久有效、无需失效逻辑。

**这一层要维护的状态归纳起来就四样**：一张事件类型决策表、一套 ref→SHA 解析（含 PR 预合并生成）、一层按 SHA 的解析缓存、两条 fork 安全收口。做对这四样，发现层就既确定又安全。命中的 workflow 接下来进入 `on` 过滤判定，那是篇 3 的主题；其中 pull_request_target 的完整实现链路见 3.14。

## 本章要点收束

- 发现层的实现可归纳为四样要维护的状态：事件类型决策表、ref→SHA 解析（含 PR 预合并）、按 SHA 的解析缓存、两条 fork 安全收口（2.8）。
- workflow 不是平台中的注册实体，而是 `.github/workflows/` 目录下的 YAML 文件。它的"算不算数"由"事件 + 来源 ref 上的文件存在性"决定。
- 不同事件类型绑定不同的定义来源 ref（2.3 矩阵）；按信任程度分三档：跟随触发代码、锁定默认分支、显式指定。
- pull_request 走预合并树——这是 PR 中改 CI 配置能预览效果的原因；冲突时 workflow 不触发，是冲突信号而非故障。
- fork PR 中新增的 workflow 不会被触发——这是阻断"PR 自带恶意流水线"的硬性收口。
- 无注册模型的三个可见现象（幽灵流水线、名称漂移、删除残留）不是 bug，是文件驱动的代价。

## 高频疑问

**问题 1**：我改了 workflow 文件，什么时候生效？
答：取决于事件类型——push 立即生效（读 after 树）；pull_request 经预合并树生效；schedule、issue_comment 等必须合入默认分支才生效。详见 2.3 矩阵。

**问题 2**：别的分支的 workflow 会不会被我的事件误触发？
答：不会。一次事件只评估一棵树，别的分支的 yaml 根本不在评估范围。详见 2.2。

**问题 3**：为什么我的新 workflow 在页面上看不到？
答：UI 列表按"跑过的 run"聚合，没跑过就近乎不可见；挂一个 `workflow_dispatch` 即可现身并可手动验证。详见 2.5。

**问题 4**：fork PR 带上新 workflow 为什么不跑？
答：可触发的 workflow 必须已存在于 base 分支，这是阻断"PR 自带恶意流水线"的硬性收口。详见 2.4。

**问题 5**：feature 分支上写的 cron 为什么从来不跑？
答：schedule 事件的定义来源 ref 是默认分支，非默认分支上的 cron 完全不生效。合并前测 cron 用并挂的 `workflow_dispatch`。详见 2.3 与篇 4。

**问题 6**：合并到 main 后，原来手动触发的 workflow 怎么从 UI 上消失了？
答：检查文件路径或 `name:` 是否变了。UI 按文件路径 + name 聚合展示；改名会产生 2.5 描述的"名称漂移"。

---

**范围外说明**：本章不覆盖服务端内部解析缓存的实现（不可观测）；不覆盖 `merge_group`、`gollum`、`watch`、`page_build` 等非主流事件；不覆盖 GitHub Enterprise Server 与 github.com 的拓扑差异。
