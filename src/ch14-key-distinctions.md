# 篇　14　关键易混淆概念辨析：SHA、ref 与上下文

**本章核心问题**：**`github.sha`、`head.sha`、`workflow_sha`……一次运行里冒出这么多 SHA 和 ref，到底谁是谁？为什么 checkout 默认拿到的不是 PR 提议的代码？**

跨越整条链路，最容易栽跟头的往往不是某个机制，而是一组长得很像、却各有所指的标识：`github.sha` 和 `head.sha`、`github.ref` 和 `head_ref`、`github.sha` 和 `workflow_sha`。它们只差几个字，取值却可能指向完全不同的 commit——配错一个，轻则 checkout 到错误的代码，重则在 PR 场景埋下安全漏洞。本章不引入新机制，而是把散落在前面各章的这些标识集中起来，一次辨清。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| 一次 PR 运行里同时存在的四个 SHA | 14.1 |
| `github.sha` 为什么不是我 PR 的代码 | 14.1 |
| ref 家族：github.ref / head_ref / base_ref / merge ref / head ref | 14.2 |
| workflow 自己的来源：workflow_sha / workflow_ref | 14.3 |
| 各事件场景 SHA / ref 取值总表 | 14.4 |
| status/conclusion、outcome、run_id 等其他易混淆 | 14.5 |

前置依赖：篇 2（ref 与定义来源）、篇 3（预合并机制、3.11 上下文字段）、篇 5（github 上下文随事件取值）、篇 11（可重用工作流跨边界）。本章是这些章里 SHA / ref 概念的集中辨析，遇到具体机制会指回对应节。

## 14.1 一次 PR 运行里的四个 SHA

Pull Request 是 SHA 混淆的重灾区，因为同一时刻有四个不同的 commit 并存：

![图 14-1](pic/ch14-key-distinctions/fig-01.png)

读图指引：四个 SHA 的关系一目了然——`merge-base` 是 head 与 base 的分叉点；`base.sha`、`head.sha` 各是两条线的最新提交；而 `github.sha` 是平台把 head 试合并进 base 生成的**预合并提交**，不在原有任何一条线上。`actions/checkout` 默认检出的正是这个预合并提交，所以 step 看到的是"合并后的样子"，而非 PR 提议的原始代码。

四个 SHA 的职责：

| 字段 | 指向 | 典型用途 |
|---|---|---|
| `github.sha`（`GITHUB_SHA`） | 预合并提交（`refs/pull/N/merge`） | actions/checkout 默认检出的就是它——"合并后的样子" |
| `github.event.pull_request.head.sha` | PR 来源分支最新提交 | "提议方的代码本身"；要测 head 用它 |
| `github.event.pull_request.base.sha` | PR 目标分支最新提交 | 合并的目标 |
| merge-base | head 与 base 最近共同祖先 | paths 三点比较的基准（3.7） |

**最关键的一条**：pull_request 事件下，`github.sha` 不是你 PR 提交的那个 commit，而是平台试合并生成的预合并提交。`actions/checkout` 默认检出 `github.sha`，所以 step 拿到的是"合并后的世界"。要检出 PR 提议的原始代码，显式指定 head SHA：

```yaml
- uses: actions/checkout@v4
  with:
    ref: ${{ github.event.pull_request.head.sha }}   # 检出 PR 提议的代码本身
```

为什么默认是预合并而非 head？因为 CI 要验证的是"合并之后会怎样"，而不是孤立的 head——否则会出现"PR 上绿、合入后立刻红"。机制见 3.1.4，设计原因见 2.6。

> 复现要点：要自己实现一套兼容流水线，PR 场景必须在后台维护一个 `refs/pull/N/merge` 引用并据此运行，同时在 payload 里暴露 head/base 的真实 SHA 供用户显式检出——两者缺一，要么验证不到合并效果，要么用户无法测原始代码。

## 14.2 ref 家族：五个"引用"分清楚

SHA 是 commit 的指纹，ref 是指向 commit 的"名字"。PR 场景同样有一组易混的 ref：

| 字段 / 引用 | 值的形态 | 含义 |
|---|---|---|
| `github.ref` | 完整引用路径 | 当前运行的 ref；PR 下是 `refs/pull/N/merge` |
| `github.ref_name` | 纯名字 | `github.ref` 的短名；PR 下是 `N/merge` |
| `github.head_ref` | 纯分支名（无前缀） | PR 来源分支，如 `feature/x`；仅 pull_request / pull_request_target 有值 |
| `github.base_ref` | 纯分支名 | PR 目标分支，如 `main`；仅 pull_request / pull_request_target 有值 |
| `refs/pull/N/merge`（merge ref） | Git 引用 | 预合并提交所在的引用 |
| `refs/pull/N/head`（head ref） | Git 引用 | PR 来源分支最新提交所在的引用 |

辨析要点：

- **`github.ref` vs `github.head_ref`**：PR 下前者是 `refs/pull/N/merge`（指向预合并），后者是 head 分支的纯名字 `feature/x`。想按来源分支名做条件（如 `startsWith(github.head_ref, 'feature/')`），用 head_ref，不要用 github.ref（见 3.5）。
- **merge ref vs head ref**：merge 是"合并后的样子"，head 是"提议方代码本身"——和 14.1 的 `github.sha` vs `head.sha` 是同一组区别的引用版（见 3.10.1）。
- **head_ref / base_ref 仅 pull_request / pull_request_target 有值**：其他事件（含 pull_request_review / review_comment）下它们为空，用在这些事件的表达式里只会得到空字符串（见 3.11.2）。

## 14.3 workflow 自己的来源：workflow_sha 与 workflow_ref

前两节的 SHA / ref 都在回答"这次运行处理的是哪份代码"。还有一组容易被忽略的字段，回答的是另一个问题——"正在执行的这个 workflow 文件，自己来自哪里"：

| 字段 | 含义 |
|---|---|
| `github.workflow_sha` | 当前正在执行的 workflow 文件所在的 commit SHA |
| `github.workflow_ref` | 当前 workflow 文件的完整引用路径，如 `owner/repo/.github/workflows/x.yml@refs/heads/main` |

普通场景下，workflow 文件就在事件读取的那个 commit 里，`github.workflow_sha` 与 `github.sha` 一致。**区别在可重用工作流场景显现**：

- `github` 上下文在被调用方（callee）里**恒为调用方（caller）的**（见 11.3）——所以 callee 里读 `github.sha`、`github.ref` 拿到的是 caller 那次事件的信息，callee 看不到"我自己是被哪个 ref 引用的"。
- 要让 callee 知道自身来源（哪个仓库、哪个 ref、哪个文件），用 `github.workflow_ref` / `github.workflow_sha`——它们指向 callee 这个 workflow 文件本身的位置。

一句话区分：**`github.sha` 是"这次运行处理的代码在哪"，`workflow_sha` 是"正在跑的这个 workflow 文件在哪"**。普通工作流两者重合，跨边界调用时分道扬镳。

## 14.4 各事件场景 SHA / ref 取值总表

把前三节汇成一张总表（与 3.12、3.13 互补——那两张侧重 yaml 来源与综合行为，这张专列 SHA / ref 家族）：

SHA 族（github.sha / head.sha / base.sha / workflow_sha）：

| 事件 | `github.sha` | `head.sha` | `base.sha` | `workflow_sha` |
|---|---|---|---|---|
| push 分支 | 推送后 commit | — | — | = github.sha |
| push tag / release | tag 指向 commit | — | — | = github.sha |
| pull_request（含 review / review_comment） | **预合并提交** | PR head 最新 | PR base 最新 | = github.sha |
| pull_request_target | base 默认分支 head | PR head 最新 | PR base 最新 | = github.sha |
| schedule | 默认分支 head | — | — | = github.sha |
| workflow_dispatch | 所选 ref head | — | — | = github.sha |
| workflow_run | 默认分支 head | —* | — | = github.sha |
| issue_comment | 默认分支 head | —** | — | = github.sha |
| 可重用工作流（callee 内） | caller 的值 | 随 caller | 随 caller | **callee 文件自身 commit** |

\* workflow_run 的上游代码 SHA 在 `github.event.workflow_run.head_sha`。\*\* issue_comment 的评论 payload 不直接含 PR head/base SHA，需经 `github.event.issue.pull_request` 拿 PR 号再查 API。

ref 族（github.ref / head_ref）：

| 事件 | `github.ref` | `head_ref` |
|---|---|---|
| push 分支 | `refs/heads/<分支>` | — |
| push tag / release | `refs/tags/<标签>` | — |
| pull_request | `refs/pull/N/merge` | 来源分支名（如 `feature/x`） |
| pull_request_review / review_comment | `refs/pull/N/merge` | —（无 head_ref）|
| pull_request_target | `refs/heads/<默认分支>` | 来源分支名 |
| schedule | `refs/heads/<默认分支>` | — |
| workflow_dispatch | 触发时所选 ref（`refs/heads/<分支>` 或 `refs/tags/<标签>`） | — |
| workflow_run | `refs/heads/<默认分支>` | — |
| issue_comment | `refs/heads/<默认分支>` | — |
| 可重用工作流（callee 内） | 同 caller 的值 | 随 caller |

## 14.5 其他易混淆概念速查

除了 SHA / ref，全书还有几组常被混淆的概念。这里集中列出判别要点，详细机制指回对应节（附录 F 另有一句话速查）：

| 概念对 | 一句话判别 | 详见 |
|---|---|---|
| `status` vs `conclusion` | status 是"进行到哪步"（queued/in_progress/completed），conclusion 是"结束的结局"（success/failure/…）；判成败看 conclusion | 1.3.2 |
| `outcome` vs `conclusion`（step） | outcome 是应用 continue-on-error **之前**的原始结果，conclusion 是**之后**的最终结果 | 8.1.3 |
| `run_id` vs `run_number` vs `run_attempt` | run_id 全仓唯一定位、run_number 给人看的第几次、run_attempt 区分重试；前两者重试不变 | 1.4 |
| `pull_request` vs `pull_request_target` | 前者读预合并树、fork 来源只读无密；后者读默认分支、fork 来源仍读写有密（高危） | 3.10.2、10.4 |
| `cache` vs `artifact` | 丢了 job 还能跑用 cache，丢了就出错用 artifact | 12.4 |
| 可重用工作流 vs composite action | job 级封装、独立运行环境 vs step 级封装、共享调用方环境 | 11.4 |
| 过滤跳过 vs `[skip ci]` 跳过 | 两者都留 Pending check、required 时都阻塞合并；区别在决策方——前者是配置的持续规则，后者是提交者对单次提交的弃权 | 3.10.3 |

## 本章要点收束

- pull_request 下有四个 SHA：`github.sha`（预合并提交，默认 checkout 的）、`head.sha`（提议代码）、`base.sha`（目标分支）、merge-base（paths 三点比较基准）。要检出 PR 原始代码用 `head.sha`，不是 `github.sha`。
- ref 家族：`github.ref` 在 PR 下是 `refs/pull/N/merge`，`head_ref`/`base_ref` 是纯分支名且仅 pull_request / pull_request_target 有值；merge ref 与 head ref 是"合并后"与"提议代码"的引用版。
- `github.sha` 回答"处理哪份代码"，`workflow_sha` 回答"workflow 文件自己在哪"——普通场景重合，可重用工作流里 callee 的 `github` 恒为 caller，要取自身来源用 `workflow_sha`/`workflow_ref`。
- status/conclusion、outcome/conclusion、run_id 家族、cache/artifact 等其他易混淆，判别要点见 14.5。

## 高频疑问

**问题 1**：`actions/checkout` 之后，为什么我的 PR 测试跑的不是我提交的代码？
答：pull_request 下 checkout 默认检出 `github.sha`，那是预合并提交（合并后的样子）。要检出 PR 提议的原始代码，`with: ref: ${{ github.event.pull_request.head.sha }}`。详见 14.1。

**问题 2**：`github.head_ref` 在我的 push workflow 里为什么是空的？
答：head_ref/base_ref 仅 pull_request / pull_request_target 有值。push、评审评论等事件下为空，取分支名用 `github.ref_name`。详见 14.2。

**问题 3**：可重用工作流里读 `github.sha`，为什么是调用方的而不是我自己的？
答：github 上下文恒为 caller。要取 callee 自身的来源 commit，用 `github.workflow_sha`；要完整引用路径用 `github.workflow_ref`。详见 14.3、11.3。

**问题 4**：判断一次运行成功，是看 `status == 'success'` 吗？
答：不是。success 是 conclusion 的取值，status 里没有这个值。判成败看 `conclusion`，判是否结束看 `status == 'completed'`。详见 14.5、1.3.2。

---

**范围外说明**：各字段在 GitHub Enterprise Server 上的差异；`github` 上下文的完整字段清单（以官方 Contexts reference 为准）；非 PR 事件下 payload 各自的完整结构。
