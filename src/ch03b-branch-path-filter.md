# 篇 3（中）　过滤层：分支、标签、路径与定时

> 本章承接上章的判定决策树（3.2）。事件通过 `on` 与 `types` 两关后进入过滤层——`branches`、`tags`、`paths` 三族过滤器与 `schedule` 定时订阅，决定"够格的事件这一次要不要被收窄掉"。小节编号延续篇 3 的 3.x。

**本章核心问题**：**事件类型已经匹配，平台靠 branches / paths / tags 把触发范围收窄到什么程度？为什么常出现"配了却不触发"或"删了某行全停"？**

**本章定义索引**

| 想查 | 节号 |
|---|---|
| PR 的 branches 匹配 head 还是 base | 3.5 |
| 只配了 `tags:` 为什么分支 push 全停了 | 3.6 |
| paths 过滤的 diff 计算与三条边界 | 3.7 |
| schedule cron 语法与默认分支限制 | 3.8 |

承上：判定链已走到决策树（3.2）的第四、五级；前置的事件类型、活动类型判定见上章 3.3、3.4。

## 3.5 `on.<pull_request|pull_request_target>.<branches|branches-ignore>`：按目标分支过滤

**这个定义解决的问题**：让 workflow 只为"合入特定 base 分支"的 PR 触发，与代码来自哪个 head 分支无关。

### 一、定义与语法

PR 事件按 **PR 的目标（base）分支**做过滤。两个关键字：`branches` 用于包含（可借 `!` 同时排除部分模式）；`branches-ignore` 仅用于排除。两者不能同时用于同一事件。glob 支持 `*` `**` `+` `?` `!`；要字面匹配这些字符需 `\` 转义。

```yaml
on:
  pull_request:
    branches:
      - 'releases/**'
      - '!releases/**-alpha'   # 顺序敏感的取反
```

来源：[Workflow syntax § on.pull_request.branches](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpull_requestpull_request_targetbranchesbranches-ignore)。

### 二、运行机制

**匹配对象是 PR 的 base 分支名**，不是代码所在的 head 分支名。直接验证方式：从名为 `feature/a` 的 head 分支向 main 发起 PR，workflow 写 `branches: [main]` 会触发；写 `branches: ['feature/*']` 不会触发。含义：PR 上的 branches 过滤回答的问题是"合入到谁的 PR 需要本工作流检查"，不是"代码来自哪个分支"。

**按来源分支做条件的标准做法**。既然 branches 不能按来源分支判定，要按 head 分支区分行为应在 job 或 step 级用 if 条件配合 github 上下文：

```yaml
jobs:
  build:
    if: startsWith(github.head_ref, 'feature/')
    runs-on: ubuntu-latest
```

`github.head_ref` 仅在 pull_request 与 pull_request_target 事件下有值，其他事件下为空。

**取反顺序敏感**。匹配按 patterns 列表的顺序逐条评估，最后一个匹配决定结果：

```yaml
branches:
  - 'releases/**'          # 第一条：releases/10 → 包含
  - '!releases/**-alpha'   # 第二条：releases/10-alpha → 被这条覆盖，排除
```

互换顺序（先 `!releases/**-alpha` 再 `releases/**`），则 releases/10-alpha 会因后面那条正模式而被重新包含。**含 `!` 的列表必须至少有一条不带 `!` 的正模式**，否则配置无效——只想排除应使用 branches-ignore。

**与 paths 同时定义时是与关系**。同一 pull_request 事件下若既有 branches 又有 paths，必须**两者都通过**才触发。这点常被误以为或，导致排错方向错误。

**跳过时 check 留 Pending**。当 PR 的 base 分支不在 branches 模式中，平台跳过此 workflow，**对应的 check 不会被创建为成功或失败，而是停留 Pending 状态**。如果该 check 被分支保护规则设为 required，PR 就无法合并。这一行为写在官方 branches 过滤器文档说明里。

**PR 修改 base 分支时的行为**。开发者偶尔先把 PR 的 base 选错、再通过"Edit"修改 PR 的 base——此时 GitHub 触发 pull_request.edited 活动。如果当前 workflow 的默认 types 集合不含 edited，则该 workflow 不会因 base 变更而重跑（即使新 base 在 branches 模式中）。这是"PR 改 base 后两边 workflow 都不跑"的根因。

### 三、设计原因

过滤的对象是"被保护的资产"，不是"代码来源"。CI 的策略含义是"这条线（base 分支）的合入需要哪些检查"——检查的存在应由"被保护的分支"决定，而非由"提议方任意命名的来源分支"决定。head 分支名是贡献者自定义的字符串，没有策略含义；让过滤匹配 head 等于把策略权交给了提议方。代价是与直觉相反，但这是设计的必然结果。

Pending 而非自动绿灯是 fail-closed 取向。**fail-closed**：失效时进入更安全的状态（不通过、不放行）。如果"过滤跳过 = check 自动成功"，攻击者只需精心构造一次不命中 paths/branches 的变更，就能绕过 required check 强行合入。Pending 是 fail-closed 的体现：宁可让用户多花精力配置占位 workflow，也不允许"无 check 等于通过"成为绕过质量门的捷径。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 只检查合入 main 的 PR | `branches: [main]` |
| release 全线检查但跳过 alpha 后缀 | `branches: ['releases/**', '!releases/**-alpha']` |
| 除 experimental 分支外都检查 | `branches-ignore: ['experimental/**']` |
| 按来源分支区分行为 | 去掉 branches 过滤，用 job 级 if + `github.head_ref` |
| paths 跳过场景下不阻塞 PR 合并 | 配同名占位 workflow，恒成功；分支保护按名匹配后自动满足 |

### 五、关联与陷阱

- 与 3.7 paths 过滤的"与"关系：两个过滤器必须都通过；任一不通过都留 Pending。
- 与 PR 选错 base 的双盲态：若新 base 不在 branches 模式且 types 不含 edited，PR 修正 base 后依然不跑。

## 3.6 `on.push.<branches|tags|branches-ignore|tags-ignore>`：按分支与标签过滤 push

**这个定义解决的问题**：把 push CI 与 tag 发布在同一仓库里清晰分流。

### 一、定义与语法

push 事件同时支持两族过滤——分支名（branches / branches-ignore）与标签名（tags / tags-ignore）。同族内 include 与 ignore 不能并用；glob 语法与 3.5 一致。

```yaml
on:
  push:
    branches: [main, 'releases/**']   # 与 refs/heads/* 比对
    tags: [v2, 'v1.*']                # 与 refs/tags/* 比对
```

来源：[Workflow syntax § on.push.branches/tags](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushbranchestagsbranches-ignoretags-ignore)。

### 二、运行机制

**一次 push 只属于分支推或 tag 推之一**，平台按 ref 的形态（refs/heads/* 或 refs/tags/*）分发到对应族判定。

**只写一类定义即关闭另一类定义**。文档明确给出但常被忽视的行为：只定义了 `tags:` 而没有 `branches:` 时，分支 push 一律不触发该 workflow；同理只写 `branches:` 时 tag push 不触发。两族都不写才是"分支和 tag push 都触发"。"加了 tags 过滤后平时 push 全不跑了"的所有抱怨都源于此。

**tag push 不评估 paths 过滤**。即使 workflow 同时配了 paths 过滤，tag push 不会按变更文件判定，paths 配置对 tag 推送无效。原因：tag 通常是版本快照，"tag 包含什么文件变更"在语义上不清晰，平台直接跳过 paths 评估。

**与 branches 互斥规则同样适用于 tags**。tags 与 tags-ignore 不能同用；要"含某些 tag 但排除某些 tag"，用 tags 配合 `!` 模式。

### 三、设计原因

分支与 tag 双轨分离，因为语义截然不同：分支 push 是持续集成信号——"代码在演进，跑测试看看"；tag push 是发布信号——"这一刻定型，做产物"。把两者混在同一过滤器里无法表达"我只做发布工作流"或"我只做 CI"。代价是两族中只写一族时另一族自动关闭——是为了让"我配了 tags 就专做发布"的用户得到精确效果，副作用是误以为"加了 tags 是新增能力而非互斥"的用户会困惑。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 仅正式版 tag 触发发布 | `tags: ['v[0-9]+.[0-9]+.[0-9]+']` |
| 主干 push 跑 CI、tag 跑发布 | **拆成两个 workflow**，各写一族（不要在一个 workflow 同时管两件事） |
| 同一 workflow 同时响应 main push 与任意 v 开头 tag | 同一事件下两族都写：`branches: [main]` + `tags: ['v*']` |

### 五、关联与陷阱

- 与 release 事件的关系：tag push 与 release 事件可二选一作为发布入口；前者更原始，后者要求显式创建 release——大多数场景用 tag push 就够。详见 3.13 与篇 4。

## 3.7 `on.<push|pull_request|pull_request_target>.<paths|paths-ignore>`：按变更路径过滤

**这个定义解决的问题**：让 monorepo 中"只跑相关项目的 CI"，节省时间与算力。

### 一、定义与语法

paths / paths-ignore 按本次事件**变更的文件路径**过滤。两者不能同时用于同一事件；通配符仅 `*` 与 `**`（注意：**没有 `+` `?`**，与 branches 不同——这一差异是大量"为什么我的模式不工作"问题的来源）。

```yaml
on:
  push:
    paths:
      - 'sub-project/**'
      - '!sub-project/docs/**'   # 顺序敏感的取反
```

来源：[Workflow syntax § paths](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore)。

### 二、运行机制

paths 过滤分两层：判定规则与变更集计算。

**判定规则**：

| 配置 | 触发条件 |
|---|---|
| `paths` | 变更文件中**至少有一个**命中模式 → 触发 |
| `paths-ignore` | 变更文件**全部**命中 ignore 模式 → 不触发；任一文件未命中 → 触发 |
| 没有任何文件变更 | 不触发 |

**变更集计算**：

| 事件场景 | diff 方式 | 比较两端 |
|---|---|---|
| Pull Request | **三点比较**（three-dot） | head 最新提交 vs head 与 base **最近一次同步点**（merge-base） |
| 推已有分支 | 两点比较（two-dot） | 推送前 SHA（before）vs 推送后 SHA（after） |
| 推新分支 | 两点比较 | 与"所推最深 commit 的祖先之父"比较 |

三点比较 vs 两点比较的视觉解释：

```mermaid
gitGraph
    commit id: "base-1"
    commit id: "base-2"
    branch feature
    commit id: "f-1"
    commit id: "f-2"
    checkout main
    commit id: "base-3 别人合入"
    checkout feature
    commit id: "f-3 你的最新"
```

- **三点比较（PR 用）**：feature 的 f-3 vs **base-2**（feature 与 main 分叉处，即 merge-base）。度量"feature 这条线上自己改了什么"——f-1、f-2、f-3 这三个 commit 的总变化。"别人合入"的 base-3 不在变更集里。
- **两点比较（推已有分支用）**：直接比较两个 SHA，例如向 main push 时比较 base-2 vs base-3。

三点比较是 PR 场景的关键：它度量"PR 自身贡献的变更"，而不是"head 与 base 当前的差异"。假设别人合入了 main 的新文件 X，但 X 不在你的 PR 里——若 paths 用两点比较 head vs main 最新，X 也会被算进"变更集"，导致 PR 因别人的修改而触发或不触发。三点比较取 merge-base 作为基准，保证 PR 的变更集稳定等于"作者自己改的东西"。

**三条硬边界**，全部出自官方文档：

1. **超过 1000 commits 的推送，或 GitHub 因超时无法生成 diff** → 平台直接跳过过滤、让 workflow 跑（fail-open）。这是"宁多跑不漏跑"的保守取向，针对"算不动"的失效情形。
2. **diff 列表截断在 300 文件**：变更文件超过 300 时，平台只取前 300 个用于 paths 评估。命中模式的文件若排在 300 之外，workflow 不触发。官方对此给出的建议是把过滤模式写得更精确，让目标文件更可能落入前 300。**这与第 1 条方向相反**：第 1 条放行不算账，第 2 条则可能漏触发。
3. **tag push 不评估 paths**（与 3.6 一致）。

**跳过的 check 行为**：与 branches 过滤相同——跳过留 Pending check，required 阻塞合并。

### 三、设计原因

PR 用三点比较，是为让"这个 PR 的变更集"稳定等于"作者自己改了什么"，不被 base 演进所污染。1000 commits 上限做 fail-open 与 300 文件截断做 fail-closed 的不对称，反映平台对两类失效模式的不同态度——"算不动"时倾向放行（让 CI 自己去判断），"列表过长"时信任前 300 文件的代表性。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| monorepo 只在 service-a 变更时跑构建 | `paths: ['services/a/**']` + 配套占位 workflow 防 required check 卡死 |
| 纯文档改动不跑 CI | `paths-ignore: ['docs/**', '**.md']` |
| 改了构建脚本必跑全量 | paths 加 `.github/workflows/**` 及构建配置路径 |
| 大规模 monorepo 且变更涉及大量文件 | paths 模式写得尽量精确，避免命中文件排到 300 截断之外 |

### 五、关联与陷阱

- 与 3.5 同步陷阱：branches + paths 是与关系。
- 与 3.1.4 预合并联动：PR 上 paths 触发判定基于 merge-base 而非 base head——base 演进不会改变 PR 的变更集判定。

## 3.8 `on.schedule`：定时触发 cron 语法

**这个定义解决的问题**：让 workflow 在指定时刻自动运行，用于日常巡检、夜间构建等。

### 一、定义与语法

POSIX cron 五字段语法。默认 UTC 时区，可通过 timezone 字段指定 IANA 时区。最短间隔为 5 分钟。可在同一 workflow 配置多条 cron，运行时通过 `github.event.schedule` 区分是哪条 cron 触发的。

```yaml
on:
  schedule:
    - cron: '30 5 * * 1-5'              # 工作日 5:30
      timezone: "America/New_York"
    - cron: '30 17 * * 2,4'             # 周二、周四 17:30 UTC
```

cron 字段含义、操作符示例、与 timezone 的语法细节全部见 [Workflow syntax § on.schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onschedule)。本节不复述。

### 二、运行机制

仅默认分支最新提交上的 cron 定义被注册并使用——非默认分支上的 cron 不进入调度器。这一行为与 schedule 事件的执行上下文统一：执行也在默认分支上下文（GITHUB_REF 与 GITHUB_SHA 指向默认分支 head）。

DST 春令跳变时，落入"被跳过小时"内的计划顺延到下一个有效时刻（如本来 2:30 应跑，DST 跳过 2 点，则顺延为 3:00）。

实际调度延迟、不活跃自动停用机制详见篇 4 的 schedule 节。

### 三、设计原因

timezone 是后增能力。在很长一段时间里 cron 只支持 UTC，用户需要在头脑里把业务时间换算成 UTC，且 DST 跳变需要自己处理。timezone 字段加入后，业务时间表达权交还用户，平台统一处理 DST 跳变语义——把"时区与 DST 这种历法复杂度"从用户脑中移到平台规范里。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 工作日早晨跑日报 | `cron: '0 9 * * 1-5'` + `timezone: 'Asia/Shanghai'` |
| 每 6 小时巡检一次 | `cron: '0 */6 * * *'` |
| 每天午夜 + 中午各跑一次 | 两条 cron：`'0 0 * * *'` 与 `'0 12 * * *'`，用 `github.event.schedule` 区分 |

### 五、关联与陷阱

- 调试不便：cron 改动必须合入默认分支才生效——并挂 `workflow_dispatch` 提供合并前的手动验证通道。详见篇 4。
- 60 天不活跃自动停用：公开仓库 60 天无活动后定时 workflow 自动停用，详见篇 4。

## 本章小结

三族过滤器各有脾气：`branches` 在 PR 上匹配 base 而非 head；push 的 branches/tags "只写一族即关闭另一族"；`paths` 用三点比较，且有"1000 commits fail-open、300 文件截断、tag 不评估"三条硬边界。它们与下章跳过机制（3.9）的本质区别是：过滤跳过留 Pending check，而提交者主动 `[skip ci]` 平台另有豁免处理。下章收束全篇 3 的速查与高频疑问。
