# 篇 3（下）　跳过机制、行为速查与触发实现链路

> 本章收束篇 3。上章讲订阅层（`on`、`types`），中章讲过滤层（`branches`、`paths`、`tags`、`schedule`）；本章讲提交者主动跳过（`[skip ci]` 族）、几组易混淆概念的辨析、把全篇 3 浓缩成可直查的速查表，最后以 3.14 切换到平台实现方视角，给出 pull_request 与 pull_request_target 双路径的后台实现链路。篇末的要点收束、高频疑问、范围外说明覆盖整个篇 3。

**本章核心问题**：**提交者如何对单次提交主动声明"这次不跑 CI"？处于某个具体事件时，又能消费哪些上下文字段、平台读哪份 yaml？**

**本章定义索引**

| 想查 | 节号 |
|---|---|
| `[skip ci]` 五种写法与生效条件 | 3.9 |
| head ref vs merge ref、过滤跳过 vs skip 标记 | 3.10 |
| 各事件下可用的 github 上下文字段 | 3.11 |
| 各事件读哪份 yaml | 3.12 |
| 各事件 REF / SHA / 过滤器 / 默认 types 总表 | 3.13 |

承上：触发判定的订阅层见上章 3.3–3.4，过滤层见中章 3.5–3.8。

## 3.9 提交信息跳过：`[skip ci]` 族

**这个定义解决的问题**：让提交者本人对单次提交主动声明"不需要 CI"，无需改 workflow 配置。

### 一、定义

push 的**头部提交（HEAD commit）**信息中含以下任一标记，触发对该 push 与对应 PR 的 push 事件跳过：

- `[skip ci]`
- `[ci skip]`
- `[no ci]`
- `[skip actions]`
- `[actions skip]`

仅作用于 push 与 pull_request 两类事件；schedule、dispatch、workflow_run 等不受影响。

来源：[Skip workflow runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs)。

### 二、运行机制

**跳过判定在过滤器之前**（参见 3.2 决策树步骤三在步骤四之前）。即使 push 满足 branches 与 paths 全部条件，只要头部提交带 skip 标记，workflow 也不触发。

**与 required check 的交互**。官方文档对此有明确说明：无论 workflow 是因 paths/branches 过滤被跳过，还是因提交信息携带 skip 标记被跳过，对应的 check 都停留在 **Pending** 状态——把这些 check 设为 required 的 PR 会被阻塞合并（来源：[Skip workflow runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs) 页面的 Note）。skip 标记并不享有 required check 的豁免。因此在启用了 required check 的分支上，`[skip ci]` 只适合不打算走 PR 合并、或该 check 未设 required 的提交；指望它绕过合并门禁是行不通的。

### 三、设计原因

把"这次提交不需要 CI"的判定权交给提交者本人，决定保留在提交历史中、对所有评审者可见，无需修改 workflow 文件即可对单次提交起效。五种合法写法是兼容各 CI 生态既有习惯（Travis、CircleCI、Jenkins 各有自己的传统标记），平台一并接受。

### 四、场景速查

| 需求 | 提交信息 |
|---|---|
| 改了 README，不跑 CI | `docs: update readme [skip ci]` |
| 大规模重格式化只想合入不跑测试 | `chore: reformat [no ci]` |

### 五、关联与陷阱

- 标记必须在**头部提交**——多 commit 推送只看最后一个 commit 的信息；中间某个 commit 的 skip 标记无效。
- 不要把 skip 当成绕过 required check 的常态工具——它是"作者主动弃权"的偶用机制；常态绕过应在 branch protection 设例外。

## 3.10 概念辨析：常见易混淆点

集中澄清三组常被混淆的概念。

### 3.10.1 `refs/pull/N/head` vs `refs/pull/N/merge`

| 引用 | 指向 | 用途 |
|---|---|---|
| `refs/pull/N/head` | PR 来源分支（head）的最新提交 | 想检出"PR 提议方的代码本身"用这个 |
| `refs/pull/N/merge` | 平台试合并生成的预合并提交 | pull_request 事件默认基于此 ref 运行；想检出"合并后的样子"用这个 |

pull_request 事件下：`GITHUB_REF = refs/pull/N/merge`，`GITHUB_SHA = 预合并提交 SHA`；同时 payload 提供 `github.event.pull_request.head.sha`（head 分支最新 SHA）与 `github.event.pull_request.base.sha`（base 分支最新 SHA），可供显式检出。

### 3.10.2 pull_request vs pull_request_target

二者**事件触发条件、可用过滤器基本一致**，区别在执行上下文与权限：

![图 3-5](pic/ch03c-skip-reference/fig-01.png)

详见篇 10 的 pull_request_target 与 pwn request 攻击面。

### 3.10.3 过滤跳过 vs skip 标记跳过

| 维度 | 过滤跳过 | skip 标记跳过 |
|---|---|---|
| 触发条件 | branches / paths / tags 模式不命中 | 提交信息含五种标记之一 |
| 决策方 | workflow 配置（持续规则） | 提交者本人（单次提交） |
| check 状态 | Pending，required 时阻塞合并 | 同样 Pending，required 时同样阻塞合并 |
| 排查方式 | 看 workflow yaml 的 on 区域 | 看头部提交信息 |

## 3.11 各事件触发后可消费的 github 上下文字段

研发反复查询的问题：处于事件 X 时，能消费哪些 `github` 上下文字段？完整规则以 [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) 为准；本节给关键字段的可用性提示。

### 3.11.1 跨事件通用的 github 上下文字段

无论什么事件触发，下列字段都存在且取值稳定：

- `github.actor`：触发者用户名
- `github.repository`：owner/repo 形式
- `github.workflow`：workflow 名
- `github.run_id` / `run_number` / `run_attempt`：见篇 1 的 1.4
- `github.event_name`：事件类型
- `github.token`：自动铸造的 GITHUB_TOKEN
- `github.sha` / `github.ref` / `ref_name` / `ref_type`：取值随事件变化，详见 3.13

### 3.11.2 仅特定事件下有意义的 github 上下文字段

| 字段 | 在哪些事件下有值 | 取值含义 |
|---|---|---|
| `github.head_ref` | pull_request、pull_request_target | PR 来源分支名（不含 refs/heads/ 前缀） |
| `github.base_ref` | pull_request、pull_request_target | PR 目标分支名 |
| `github.event.pull_request.*` | pull_request 族 | PR 完整对象（head/base/labels/merged/draft 等） |
| `github.event.issue.*` | issues、issue_comment | issue 对象；PR 评论时也存在，可借此判断是否 PR |
| `github.event.comment.*` | issue_comment、pull_request_review_comment | 评论对象 |
| `github.event.schedule` | schedule | 命中的 cron 表达式（多条 cron 时区分用） |
| `github.event.inputs.*` | workflow_dispatch、workflow_call | 触发时传入的 inputs（字符串形式；保留类型用 `inputs.*`） |
| `github.event.workflow_run.*` | workflow_run | 上游 run 的元数据（conclusion、head_sha 等） |
| `github.event.client_payload.*` | repository_dispatch | 外部 API 调用时附带的自定义 JSON |

### 3.11.3 易混淆字段对照

`github.sha` 与 `github.event.pull_request.head.sha`、`github.event.pull_request.base.sha`：pull_request 事件下三者各有不同含义——`github.sha` 是预合并提交的 SHA，后两者分别是 head 与 base 当前的 SHA。要检出 head 分支自身的代码，用 `github.event.pull_request.head.sha`。

`github.ref` 与 `github.head_ref`：pull_request 事件下，前者是 `refs/pull/N/merge`，后者是 head 分支的纯名字（如 feature/x）。

## 3.12 不同事件场景使用的 yaml 来源速查表

完整规则在篇 2 已展开，本节给单表速查：

| 事件场景 | 平台读哪个commit的 yaml | 直观理解 |
|---|---|---|
| push 到分支 X | 目标分支的最新 commit | 刚推上去的版本，配套的 workflow 立即生效 |
| push 一个 tag | 目标tag的 commit | tag 时刻的快照 |
| pull_request | 预合并提交commit | 合并后的世界——PR 中改的 workflow 在合并视图中即生效 |
| pull_request_target | base 仓库默认分支最新 commit | PR 改不动 workflow——只用主仓权威版本，防 fork 来源恶意 workflow |
| schedule | 默认分支最新 commit | 非默认分支上的 cron 一律无效 |
| issue_comment、issues、pull_request_review、pull_request_review_comment | 默认分支最新 commit | 评论事件参与者可能是任何人，统一锁默认分支防滥用 |
| workflow_dispatch | 触发时指定的 ref （前提：文件须已存在于默认分支） | 可触发性由默认分支决定，执行版本由所选 ref 决定 |
| repository_dispatch | 默认分支最新 commit | 外部 API 触发，统一信任锚 |
| workflow_run | 默认分支最新 commit | 下游 workflow 在可信上下文运行 |
| release | tag 指向的 commit | 发布时刻的快照 |

**配套的 SHA / ref 取值**：上表回答"读哪份 yaml"，这张表回答"运行时各个 SHA / ref 字段取什么值"。两者来源 ref 相同，但有一个关键例外必须记牢——pull_request 事件下，`github.sha` 指向**预合并提交**，而不是 PR 提议的代码：

| 事件场景 | `github.sha` | `github.ref` | `head.sha`ⁱ | `base.sha`ⁱ | `github.head_ref` |
|---|---|---|---|---|---|
| push 分支 | 推送后 commit | refs/heads/分支 | — | — | — |
| push tag / release | tag 指向 commit | refs/tags/标签 | — | — | — |
| pull_request | **预合并提交** | refs/pull/N/merge | PR head 最新 | PR base 最新 | 来源分支名 |
| pull_request_target | base 默认分支 head | 默认分支 ref | PR head 最新 | PR base 最新 | 来源分支名 |
| schedule | 默认分支 head | 默认分支 ref | — | — | — |
| workflow_dispatch | 所选 ref head | 所选 ref | — | — | — |
| repository_dispatch | 默认分支 head | 默认分支 ref | — | — | — |
| workflow_run | 默认分支 head | 默认分支 ref | —ⁱⁱ | — | — |
| 评论类（issue_comment 等） | 默认分支 head | 默认分支 ref | —ⁱⁱⁱ | — | — |

ⁱ `head.sha`、`base.sha` 指 `github.event.pull_request.head.sha` / `base.sha`，仅 pull_request 族有值。ⁱⁱ workflow_run 下，上游处理的代码 SHA 在 `github.event.workflow_run.head_sha`。ⁱⁱⁱ 评论类事件 payload 仍下发 PR 的 head/base SHA，可显式取用（见 4.7）。

**要 checkout "PR 提议的代码本身"，用 `github.event.pull_request.head.sha`，而不是 `github.sha`（那是合并后的样子）。** 各 SHA / ref 的完整辨析见篇 14。

## 3.13 事件触发后关键行为速查总表

| 事件 | yaml 来源 | GITHUB_REF | GITHUB_SHA | 可用过滤器 | 默认 activity types | 关键备注 |
|---|---|---|---|---|---|---|
| push（分支） | 推送后树 | refs/heads/分支 | after SHA | branches / branches-ignore / paths / paths-ignore | — | 多 commit 一次评估 |
| push（tag） | tag 树 | refs/tags/标签 | tag 指向 SHA | tags / tags-ignore（paths 不评估） | — | 发布主通道 |
| pull_request | 预合并树 | refs/pull/N/merge | 预合并 SHA | branches（=base 名）/ paths | opened / synchronize / reopened | 冲突时不触发；fork 来源 token 只读、无 secrets |
| pull_request_target | base 默认分支树 | base 默认分支 ref | base 默认分支 head SHA | 同 pull_request | 同 pull_request | **fork 来源仍有 token 读写权与 secrets**——高危通道，详见篇 10 |
| schedule | 默认分支树 | 默认分支 ref | 默认分支 head SHA | — | — | UTC 或指定 timezone；最短 5 分钟；非默认分支 cron 无效 |
| workflow_dispatch | 所选 ref 的树 | 所选 ref | 所选 ref head SHA | — | — | 前提：workflow 文件须已在默认分支才能被识别；触发时可另选 ref，运行该 ref 上的版本 |
| repository_dispatch | 默认分支树 | 默认分支 ref | 默认分支 head SHA | — | 自定义 event_type | 外部 API 触发，统一在默认分支语境 |
| workflow_run | 默认分支树 | 默认分支 ref | 默认分支 head SHA | branches（指**上游 workflow 运行所在分支**）—— 本表中唯一过滤对象不是本事件 ref 的过滤器 | requested / in_progress / completed | 按上游 workflow 的 name 匹配 |
| issue_comment | 默认分支树 | 默认分支 ref | 默认分支 head SHA | — | created / edited / deleted | 既覆盖 issue 评论也覆盖 PR 会话评论；用 `github.event.issue.pull_request` 是否存在区分 |
| release | tag 树 | refs/tags/标签 | tag 指向 SHA | — | published 等 | 与 tag push 二选一作为发布入口 |

## 3.14 后台实现链路：pull_request 与 pull_request_target 的双路径

前面 13 节回答的是"作为用户怎么用"。本节切换视角，回答"作为平台实现方怎么做"——一次 PR 事件到达后，pull_request 与 pull_request_target 这两条触发路径在服务端如何并行处理、各自的安全闸落在哪几个动作上、要复刻这套语义必须守住哪些不变量。

这一节是本书"对标设计自有流水线"读者的关键交付。3.10.2 那张对照表给的是"用户视角的区别"，本节把它升级为"实现视角的两条独立链路"，给出可直接据以复刻的流程骨架。

### 3.14.1 核心不变量

要在 fork PR 场景下既给特权又不被提权，整套实现围绕**一条不变量**展开，任何细节都不得违反：

> **pull_request_target 工作流的"定义来源"与"默认 checkout 代码"必须 100% 来自受信任的默认分支；PR 与 fork 的任何内容都不得影响工作流的选取、触发器判定与初始 checkout。**

只要这条守住，特权上下文就不会被不可信代码污染。本节后面的所有动作都是这一条的具体落实。

### 3.14.2 两条独立触发路径

同一次 PR 事件（opened / synchronize / labeled 等）到达平台后，pull_request 与 pull_request_target 两条路径**并行独立**判定，互不阻塞：

| 路径 | YAML 来源 commit | 匹配触发器 | 运行上下文 |
|---|---|---|---|
| A. pull_request | 预合并提交（`refs/pull/N/merge`） | `on: pull_request` | 受限：fork 来源无 secrets、token 只读、checkout 预合并提交 |
| B. pull_request_target | **默认分支 HEAD** | `on: pull_request_target` | 特权：全 secrets、token 读写、checkout 默认分支 |

```mermaid
flowchart TB
    EV[PR 事件到达] --> SPLIT[并行分发]
    SPLIT --> A["路径 A: pull_request<br/>读 merge commit 上的 yaml<br/>受限上下文"]
    SPLIT --> B["路径 B: pull_request_target<br/>读默认分支上的 yaml<br/>特权上下文"]
    A -.各自独立判定 互不阻塞.- B
```

读图指引：两条路径**完全物理隔离**——来源 commit 不同、权限上下文不同、信任边界不同。物理隔离是整套安全模型的支点：fork 即便在 PR 里塞进 `on: pull_request_target` 声明，路径 B 也看不到——因为路径 B 只扫默认分支，merge commit 与 PR head 的改动在路径 B 的视野之外。

### 3.14.3 路径 B 的主流程（六步）

pull_request_target 路径的完整处理可拆为六步：

```mermaid
sequenceDiagram
    autonumber
    participant EV as PR 事件
    participant GH as 平台服务端
    participant GIT as Git 存储
    participant RN as Runner
    EV->>GH: STEP 0 安全闸（base 是真实分支引用、action 在白名单）
    GH->>GH: STEP 1 解析默认分支 → source_sha
    GH->>GIT: STEP 2 从 source_sha 读 .github/workflows/
    GIT-->>GH: 仅读默认分支这一处，不碰 merge commit / fork
    GH->>GH: STEP 3 解析 + 触发器匹配（types / branches / paths）
    GH->>GH: STEP 4 组装特权上下文（全 secrets、读写 token）
    GH->>GH: STEP 5 环境保护规则按默认分支 ref 评估
    GH-->>RN: 派发 job
```

读图指引：抓两个关键点——①整个流程**只在 STEP 2 读一次 YAML**，且只读默认分支；②STEP 4 注入 secrets 之前，**先校验来源 commit 确实是默认分支**（防御性断言）。这两个动作是核心不变量的落实。

### 3.14.4 三道安全闸

特权路径在派发前必须过三道闸，缺一不可：

**闸一：base 必须是真实分支引用。** 历史上的真实漏洞：攻击者通过 API 把 PR 的 base 改成一个**裸 commit hash**（甚至是 fork 仓库里的 commit），绕过"base 可信"假设。要拒绝这种构造：base.ref 必须是仓库内**真实存在的分支名**；base.sha 必须是该分支可达历史中的 commit。本路径实际从默认分支读 YAML，已天然规避 base 篡改攻击，但仍应校验 base 防止事件其余字段被滥用。

**闸二：事件 action 在白名单内。** 只对真正改变 PR 状态的 action 走特权路径。未声明 types 时，pull_request_target 仅在 opened / synchronize / reopened 触发——元数据噪声（如 labeled、edited）默认不触发。

**闸三：来源锁定的防御性断言。** 派发前断言 YAML 来源 commit 等于默认分支 HEAD：`workflow_source_sha == default_branch_head`。这条断言是最后一道防线——宁可崩溃也不能带着错误来源派发特权任务。即使前面五步实现有 bug，这条断言也能阻止漏洞落地。

### 3.14.5 触发器判定的两个易错点

**易错点 1：branches 过滤评估的是 PR 的 base 分支名，但定义来源永远是默认分支。** 例：默认分支是 main，工作流里写 `pull_request_target.branches: [release/*]`。它的语义是"只对 base 指向 release/* 的 PR 生效"——但 YAML 仍只从 main 读取，不会去 release 分支读。两个概念别混。

**易错点 2：paths 过滤的 diff 计算仍是三点比较 + 300 文件截断。** 虽然 pull_request_target 的执行上下文是默认分支，但 paths 过滤计算的还是 PR 自身的变更（head vs merge-base），上限同 3.7：1000 commits fail-open、300 文件截断。

### 3.14.6 运行上下文与环境保护

| 上下文变量 | pull_request_target 取值 | 对照 pull_request |
|---|---|---|
| `GITHUB_REF` | `refs/heads/<默认分支>` | `refs/pull/N/merge` |
| `GITHUB_SHA` | 默认分支 HEAD SHA | 预合并提交 SHA |
| `github.event.pull_request.head.*` | fork PR head（**仅元数据可读，不默认 checkout**） | 同左 |
| `GITHUB_TOKEN` | 读写 | fork 来源时只读 |
| `secrets` | 全量注入 | fork 来源时不注入 |

**环境保护规则的评估基准**：与执行 ref 一致——pull_request_target 按**默认分支** ref 评估，pull_request / review / review_comment 按 `refs/pull/N/merge` 评估。这保证策略检查总是落在与执行权限一致的可信 ref 上。

### 3.14.7 性能优化：默认分支无 PRT 时短路

绝大多数仓库不使用 pull_request_target。可缓存"默认分支是否存在任何 pull_request_target 声明"这一布尔值，key 用**默认分支 SHA**（内容寻址，天然幂等，无需失效逻辑）：缓存命中且为 false 时本次事件完全跳过路径 B，只走路径 A。默认分支没动则缓存永久有效；前进一格自动失效（key 变了）。工作流解析 AST 同样可按 `(default_branch_sha, workflow_path)` 缓存。整个 STEP 2 全程 bare repo object 直读，无 checkout、无网络克隆，单次毫秒级。

### 3.14.8 反向校验：要复现这套语义，下面这些行为必须成立

把官方关键行为反过来写成验证用例——任一不通过都说明实现偏离了不变量：

| # | 构造 | 应该发生 | 验证的不变量 |
|---|---|---|---|
| V1 | 默认分支无 PRT 工作流，PR 里新增 `on: pull_request_target` | 不触发 | fork 无法新增特权工作流 |
| V2 | 默认分支有 PRT 工作流，PR 里改其内容加恶意命令 | 触发，跑默认分支原版，恶意命令不执行 | 来源锁定默认分支 |
| V3 | fork PR + 默认分支有 PRT 工作流 | 触发且 secrets 正常注入 | PRT 对 fork 同样特权 |
| V4 | PR 的 base 被改成裸 commit hash | 拒绝 / 不触发 | 闸一生效 |
| V5 | PR base 指向 release/x（非默认分支） | 工作流仍从默认分支读取 | 来源是默认分支非 base |
| V6 | merge commit 里塞 `on: pull_request_target` | 路径 B 看不到，不触发 | 路径隔离 |
| V7 | 同一 PR 同时有 A、B 两类工作流 | 两类都跑，A 受限 / B 特权 | 双路径并行且权限隔离 |
| V8 | 默认分支 YAML 单文件语法错误 | 仅跳过该文件，其余正常触发 | 容错解析 |

V1、V2、V4、V6 是直接的提权红线——任一回归都意味着安全漏洞。

### 3.14.9 设计原因

**为什么是两条独立路径而非一条带条件分支？** 因为 A 与 B 的**信任边界本质不同**：A 的 YAML 含 PR 改动（不可信），B 的 YAML 纯默认分支（可信）。如果共用一条路径，意味着权限决断需要"按 YAML 内容选档"——但 YAML 内容的可信度恰恰是要判定的对象，这是循环依赖。两条独立路径把"可信源"和"不可信源"在物理层面分开，从根本上消除循环。

**为什么 pull_request_target 锁默认分支而非 base 分支？** 因为 base 由 PR 创建者选择——如果以 base 为信任根，攻击者只需把 base 指向一个尚未修复同类漏洞的旧分支，就能在那个分支的 yaml 里执行。默认分支是仓库的唯一权威分支，把信任锚收窄到这一个 ref，维护者只要保住默认分支的 CI 配置安全就够了，不用清理每个旧分支。这条 2025-12-8 的收紧（见 10.4）正是这条逻辑的落实。

### 3.14.10 关联与陷阱

- 与 3.10.2 的对照表是同一组事实的"用户视角"，本节是"实现视角"。两者一致。
- 与 10.4 的 pwn request 攻击链：那里讲"用户怎么避免漏洞"，这里讲"平台怎么从实现上阻断漏洞"。两个视角合起来覆盖完整的安全模型。
- 与 2.3.1 的三档信任分类：路径 B 锁定默认分支，是"锁定默认分支档"的具体落实；路径 A 用预合并树，是"跟随触发代码档"的落实。

## 本章要点收束

- 触发判定按"事件类型 → activity type → skip 标记 → branches/tags → paths"五级决策树；任一关卡跳过则不触发，跳过原因不同对应 check 状态不同。
- pull_request 基于平台后台生成的预合并提交运行——预合并在 PR 打开与 head 推进时由平台重算，base 推进不重算。要拿到基于当前 base 的合并视图需点 Update branch 或主动 push。
- PR 的 branches 过滤匹配 base 分支名而非 head；按 head 分支区分行为应用 `github.head_ref` 在 job/step 级 if 实现。
- paths 过滤的 PR diff 用三点比较（head vs merge-base）；超过 1000 commits 时 fail-open 放行，300 文件截断时 fail-closed 可能漏触发。
- 被过滤器跳过的 workflow 留 Pending check，required 时阻塞 PR 合并；标准应对是配同名占位 workflow。
- pull_request 与 pull_request_target 在服务端走**两条物理隔离的并行路径**：前者读预合并树、受限上下文，后者读默认分支、特权上下文。要复刻这套语义，必须守住"PRT 的定义来源与默认 checkout 100% 来自默认分支"这条不变量，并配齐三道安全闸（详见 3.14）。

## 高频疑问

**问题 1**：从 feature 分支发 PR，`branches: [feature/*]` 为什么不触发？
答：branches 匹配的是 PR 的目标（base）分支名，不是来源（head）分支名。按来源分支条件运行用 job 级 `if: startsWith(github.head_ref, 'feature/')`，去掉 branches 过滤。详见 3.5。

**问题 2**：给 PR 加了 label，workflow 没反应？
答：pull_request 默认 types 只有 opened、synchronize、reopened，不含 labeled。要在 labeled 时触发必须显式声明 `types: [labeled]` 或更大集合。详见 3.4。

**问题 3**：加了 `tags:` 过滤后，平时 push 分支全都不跑了？
答：push 两族过滤"只写一族即关闭另一族"——只写 tags 时分支 push 一律不触发。要两者都触发，要么两族都写，要么把分支 CI 与 tag 发布拆成两个 workflow。详见 3.6。

**问题 4**：paths 过滤加上 required check，PR 永远 Pending 合不了？
答：这是 fail-closed 的设计行为——跳过的 workflow 留 Pending check 阻塞合并。标准解：为跳过场景配置一个同名、内容恒成功的占位 workflow。详见 3.5。

**问题 5**：PR 里明明改了应当命中 paths 的文件，却没触发？
答：检查三种可能：① diff 列表截断在 300 文件，命中文件排在 300 之外；② 比较基准是 head 与 base 的 merge-base 而非 base 当前，确认那些文件确属本 PR 自己的变更；③ 该 PR 与 base 当前存在合并冲突，预合并失败，整个 pull_request 事件不触发。详见 3.7、3.1.4。

**问题 6**：base 分支有新提交合入后，PR 上的 CI 不会自动重跑？
答：是的。GitHub 仅在 head 推进（synchronize）时重算预合并提交并重跑 workflow，不在 base 推进时自动重算。要拿到基于当前 base 的合并视图，需主动 push 一个 commit（含空 commit），或用 PR 页面的 "Update branch" 按钮。详见 3.1.4。

**问题 7**：CI 在 PR 上全绿，合入 main 后立刻红了？
答：PR 的 CI 验证基准是预合并 + merge-base diff，反映的是 PR 当时贡献的差异，不保证未来真实合并时 base 已经演进的版本仍然绿。对此严格依赖的场景应评估使用 merge queue。详见 3.1.4、3.7。

**问题 8**：合并 PR 时为什么我收到的是 push 事件而不是 pull_request？
答：从 base 分支视角看，合并的本质就是一次推到 base 的 push——这次 push 触发 push 类工作流。同时 PR 本身收到 closed 活动，触发订阅 pull_request.closed 的工作流。两条触发路径并行。详见 3.4。

**问题 9**：`[skip ci]` 写了为什么没生效？
答：检查三点：是否五种合法写法之一（含方括号）；是否在头部提交（HEAD commit）的提交信息里——不是中间某个 commit；事件是否 push 或 pull_request——其他事件类型不评估 skip 标记。详见 3.9。

**问题 10**：事件命中了 `on:` 但 workflow 没跑？
答：除本章覆盖的过滤跳过外，还有两类原因：concurrency 把这次取消或挤掉（详见篇 6 的 concurrency）；workflow 被手动或自动停用（详见篇 4 的 schedule 节关于 60 天自动停用）。

---

**范围外说明**：本章不覆盖 merge_group 与 merge queue 事件（已成为 required check 复杂场景的主流，列为下一版重点候选）；gollum、watch、page_build 等冷门事件；GitHub Enterprise Server 与 github.com 的差异。
