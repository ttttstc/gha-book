# 篇 6　Job 编排与调度

**本章核心问题**：**一个 run 里有多个 job，谁先跑谁后跑、谁跟谁并行、一个失败了其余怎么办——这套调度是按什么规则展开的？**

run 创建之后、step 落到 runner 之前，中间是 job 编排。这一层决定了并行度、依赖顺序、失败传播、并发去重。它全部发生在服务端，是序章那条"服务端编排"链路的核心环节。配置写错的代价很直接：要么该并行的串行了拖慢流水线，要么该串行的并行了互相踩踏。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| needs 怎么定义依赖、DAG 怎么跑 | 6.2 |
| 上游失败下游会不会跑 | 6.2 |
| matrix 怎么展开、上限多少 | 6.3 |
| include / exclude 的合并规则 | 6.3 |
| fail-fast 默认值与行为 | 6.4 |
| max-parallel 限制并发 | 6.4 |
| concurrency 排队还是取消 | 6.5 |
| environment 审批门禁（waiting 状态） | 6.6 |
| runs-on 怎么匹配 runner | 6.7 |

## 6.1 基础概念

### 6.1.1 DAG（有向无环图）

DAG 是"有方向、无环"的依赖图。job 之间用 needs 声明依赖，整体构成一张 DAG：箭头从被依赖者指向依赖者，不允许出现环（A 依赖 B、B 又依赖 A）。GitHub 按这张图的拓扑顺序推进——没有未完成依赖的 job 就可以开跑。

### 6.1.2 矩阵（matrix）

矩阵是"一份 job 定义、多组参数、生成多个 job 实例"的机制。声明两个维度 `os: [linux, windows]` 和 `node: [18, 20]`，平台展开成 2×2=4 个 job 实例，每个实例拿到一组具体参数并行跑。它把"为每种组合复制一遍 job"压缩成一处定义。

### 6.1.3 并发组（concurrency group）

并发组是一个命名的"令牌"。同一个组名同一时刻只允许一个 run 或 job 持有令牌；后来者要么排队、要么把前者挤掉。用来防止"同一分支的两次部署同时跑"这类互相踩踏。

### 6.1.4 environment（部署环境）

environment 是平台层面的一个命名环境（如 production、staging），可以挂保护规则——人工审批、等待计时、分支限制、专属 secrets。job 声明 `environment: production` 后，受该环境的保护规则约束。

### 6.1.5 概念关系图

```mermaid
flowchart TB
    RUN[workflow run] --> DAG["job DAG（needs 构成）"]
    DAG --> J1[job A]
    DAG --> J2[job B]
    J1 -->|matrix 展开| M["A 的多个实例<br/>A(linux,18) A(linux,20)<br/>A(win,18) A(win,20)"]
    J2 -->|environment| ENV[受保护环境<br/>可能进入 waiting 等审批]
    M -->|runs-on 匹配| R1[runner]
    ENV -->|审批通过后 runs-on 匹配| R2[runner]
    CONC[concurrency 组] -.约束.-> RUN
    CONC -.约束.-> J1
```

读图指引：一个 run 进来，先按 needs 摊成一张 job 依赖图（DAG）；图上的 job 各自可能再经 matrix 展成多个实例、或经 environment 进入等待；最后每个实例靠 runs-on 匹配到一台 runner。concurrency 是悬在外面的一道闸，约束整个 run 或单个 job。本章就沿这条线逐个拆。

## 6.2 jobs.<id>.needs：依赖图与拓扑推进

**这个定义解决的问题**：声明 job 之间的先后依赖，让构建产物、测试结论按顺序流转。

### 一、定义与语法

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]
  test:
    needs: build              # test 等 build 成功后才跑
    runs-on: ubuntu-latest
    steps: [...]
  deploy:
    needs: [build, test]      # 等 build 和 test 都成功
    runs-on: ubuntu-latest
    steps: [...]
```

来源：[Workflow syntax § jobs.<job_id>.needs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds)。

### 二、运行机制

没有 needs 关系的 job **默认全部并行**。声明 needs 后，下游 job 必须等全部上游进入完成状态、且结论都是成功，才会开始。

```mermaid
flowchart LR
    B[build] --> T[test]
    B --> L[lint]
    T --> D[deploy]
    L --> D
    style B fill:#e8f5e9
    style D fill:#ffebee
```

上图：build 先跑；build 成功后 test 和 lint 并行；两者都成功后 deploy 才跑。这就是拓扑推进——平台不断寻找"所有上游已成功"的 job 放行。

**上游失败时下游默认跳过**。build 失败，test、lint、deploy 全部被跳过，结论是 skipped。但这有一个重要例外：下游用 `if` 配合状态函数可以改写这个行为。

```yaml
  notify:
    needs: [build, test]
    if: always()              # 无论上游成败都跑
    runs-on: ubuntu-latest
```

`if: always()` 让 notify 在上游失败、甚至被取消时也照跑——常用于"无论成败都发通知 / 清理资源"。其他状态函数：`success()`（默认，全成功才跑）、`failure()`（有上游失败才跑）、`cancelled()`（被取消时跑）。

**needs 还打通了数据通道**。下游通过 `needs.<job>.outputs.<name>` 读上游 job 的输出，通过 `needs.<job>.result` 读上游结论。没有 needs 边就读不到——依赖边同时是数据边。

```yaml
  deploy:
    needs: build
    if: needs.build.outputs.should_deploy == 'true'
```

**环会被拒绝**。A needs B、B needs A 这种循环依赖在校验阶段就报错，run 根本不会创建。

### 三、设计原因

把"执行依赖"和"数据依赖"统一到同一张 DAG 上，是一个关键简化。下游既靠 needs 决定何时跑，又靠 needs 读上游数据——平台只需维护一张图，就同时解决了顺序和传值两件事。代价是想读上游数据就必须建立执行依赖，哪怕逻辑上只想要数据不想要顺序约束——但这种场景罕见，统一带来的简洁远大于代价。

上游失败默认跳过下游，是 fail-closed 的体现：构建失败还硬跑部署没有意义。把"失败也要跑"的决定权交给 `if: always()`，让它成为显式选择而非默认。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| 构建后测试、测试后部署 | 链式 needs |
| 多个独立检查并行，全过后合并 | 多个无依赖 job + 一个 `needs: [all...]` 的汇总 job |
| 无论成败都发通知 | `needs: [...]` + `if: always()` |
| 仅在上游失败时告警 | `if: failure()` |
| 读上游 job 的输出 | `needs.<job>.outputs.<name>`（上游 job 须声明 outputs） |

### 五、关联与陷阱

- 上游是 matrix 时，下游 needs 它等的是**整组 matrix 全部成功**——任一组合失败，下游不跑（除非 if 改写）。
- job 的 outputs 必须在 job 级 `outputs:` 显式导出，仅在 step 里写 `$GITHUB_OUTPUT` 不够；详见篇 9。

## 6.3 jobs.<id>.strategy.matrix：矩阵展开

**这个定义解决的问题**：用一份 job 定义覆盖多操作系统、多版本、多参数的组合，避免复制粘贴。

### 一、定义与语法

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [18, 20]
        include:
          - os: ubuntu-latest
            node: 22
            experimental: true       # 给特定组合追加变量 / 追加组合
        exclude:
          - os: windows-latest
            node: 18                  # 删掉这个组合
```

来源：[Workflow syntax § jobs.<job_id>.strategy](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstrategy)。

### 二、运行机制

**笛卡尔积展开**。上例 os(2) × node(2) = 4 个组合，减去 exclude 一个、加上 include 一个，最终 4 个 job 实例并行跑。**矩阵最多生成 256 个 job 实例**——超过会报错。

```mermaid
flowchart TB
    DEF["matrix:<br/>os: [ubuntu, windows]<br/>node: [18, 20]"] --> EXP[笛卡尔积展开]
    EXP --> C1["ubuntu, 18"]
    EXP --> C2["ubuntu, 20"]
    EXP --> C3["windows, 18"]
    EXP --> C4["windows, 20"]
    C3 -.exclude 删除.-> X[✗]
    EXP --> ADD["include 追加：ubuntu, 22, experimental"]
    C1 & C2 & C4 & ADD --> RUN[各成一个独立 job 实例并行]
```

**每个组合是一个完全独立的 job**——独立机器、独立环境，互不共享。matrix 不是"一个 job 跑多次"，是"展开成多个 job"。

**include 与 exclude 的合并顺序**。先算原始笛卡尔积，再应用 exclude 删除匹配的组合，最后应用 include。include 有两种作用：如果它的键值能匹配上某个已有组合，就给那个组合**追加变量**；如果匹配不上，就**追加一个新组合**。这个"先排除后包含"的顺序意味着 include 能把 exclude 删掉的组合再加回来。

**matrix 上下文注入**。每个 job 实例通过 `matrix.os`、`matrix.node` 读到自己那组参数，常用于 `runs-on: ${{ matrix.os }}`、job 名称、step 参数。

### 三、设计原因

矩阵的本质是"参数化的 job 模板"。把"4 个平台 × 5 个版本"写成 20 个独立 job 是维护灾难——改一处要改 20 处。矩阵让定义只有一份，组合由平台展开。256 上限是防止"组合爆炸"——多维矩阵相乘很容易失控，一个 4×5×4×3 就是 240 个 job，账单和排队都会失控。

先 exclude 后 include 的顺序给了精细控制：先用乘积覆盖大面，用 exclude 抠掉不需要的，再用 include 补特例——这套组合拳能精确描述"几乎所有组合，但去掉这两个，再单独加一个特殊配置"。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| 多平台多版本测试 | `matrix: {os: [...], version: [...]}` |
| 排除某个不兼容组合 | `exclude:` 列出该组合 |
| 给某个组合加特殊参数 | `include:` 匹配该组合并追加变量 |
| 加一个不在乘积里的特例 | `include:` 一个全新组合 |
| 动态矩阵（运行时算组合） | 前置 job 生成 JSON → `matrix: ${{ fromJSON(needs.x.outputs.m) }}` |

### 五、关联与陷阱

- matrix job 的 job 名形如 `test (ubuntu-latest, 18)`——括号里是各维取值，这是 1.4 节"REST API 按 name 匹配 job"时要对上的名字。
- 动态矩阵用 `fromJSON` + 上游 output，是绕开"matrix 不支持直接写表达式生成组合"的标准模式。

## 6.4 strategy.fail-fast 与 max-parallel：矩阵的失败与并发控制

**这个定义解决的问题**：控制矩阵中"一个失败是否拖垮全组"以及"同时最多跑几个"。

### 一、定义与语法

```yaml
strategy:
  fail-fast: false      # 默认 true
  max-parallel: 2       # 不设则尽可能并行
  matrix: {...}
```

### 二、运行机制

**fail-fast 默认 true**。任一 matrix 实例失败，GitHub 立即取消同组中所有进行中和排队中的实例。设为 false，则某个实例失败不影响其他，全组各自跑完——调试时常设 false 以一次看清所有失败原因。

```mermaid
flowchart TB
    subgraph FT["fail-fast: true（默认）"]
        A1[组合1 ✗失败] -->|立即取消| A2[组合2 进行中→取消]
        A1 -->|立即取消| A3[组合3 排队→取消]
    end
    subgraph FF["fail-fast: false"]
        B1[组合1 ✗失败] -.不影响.-> B2[组合2 跑完]
        B1 -.不影响.-> B3[组合3 跑完]
    end
```

**max-parallel 限制同时并发数**。不设时平台尽可能多地并行（受账户并发上限约束）。设为 2，则无论矩阵展开多少实例，同一时刻最多 2 个在跑，跑完一个补一个。用于 runner 资源有限、或下游服务有速率限制的场景。

### 三、设计原因

fail-fast 默认 true 是成本优先：CI 的常见目的是"快速发现问题"，一个组合挂了往往意味着公共问题，没必要把其余组合跑完烧钱。但调试时这恰恰碍事——你想一次看全所有平台的失败，所以提供 false 开关。

max-parallel 把"并发度"从平台默认的"尽可能多"收回到用户手里，应对的是外部约束：self-hosted runner 数量有限、第三方 API 有 QPS 限制、数据库连接池会被打满。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| 一个失败立刻停全组省钱 | 默认（fail-fast: true） |
| 调试想看全部失败 | `fail-fast: false` |
| runner 资源有限 | `max-parallel: N` |
| 部署类矩阵逐个来防踩踏 | `max-parallel: 1` |

### 五、关联与陷阱

- fail-fast 取消的是**同一 matrix 内**的实例，不影响其他 job。要跨 job 取消用 concurrency。
- 部署矩阵慎用默认 fail-fast：一个区域部署失败把其他区域进行中的部署取消，可能留下半完成状态。

## 6.5 concurrency：并发去重与取消

**这个定义解决的问题**：保证"同一个东西"同一时刻只跑一个——同一分支的 CI、同一环境的部署，不要互相踩踏或浪费。

### 一、定义与语法

```yaml
# workflow 级（整个 run 加入并发组）
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  deploy:
    # job 级（单个 job 加入并发组）
    concurrency:
      group: deploy-prod
      cancel-in-progress: false
```

来源：[Control the concurrency of workflows and jobs](https://docs.github.com/en/actions/concepts/workflows-and-actions/control-the-concurrency-of-workflows-and-jobs)。

### 二、运行机制

同一并发组同一时刻只允许一个 run/job 进行。新成员到来时的行为由 `cancel-in-progress` 决定：

```mermaid
flowchart TD
    NEW[新 run 进入并发组] --> Q{组内有进行中的?}
    Q -- 没有 --> GO[直接开跑]
    Q -- 有 --> C{cancel-in-progress?}
    C -- "true" --> CANCEL[取消进行中的<br/>新的接替]
    C -- "false 默认" --> WAIT[新的排队 pending]
    WAIT --> R{又来一个新的?}
    R -- 是 --> REPLACE[默认取消正在排队的那个<br/>最新的占据排队位]
```

几条确定行为：

- **默认 cancel-in-progress 为 false**：组内有进行中的，新来的排队（pending）。
- **排队位只留最新**：组内已有一个在排队，又来一个新的，默认把正在排队的那个取消、新的占据排队位——同组里"进行中 1 个 + 排队 1 个"是稳态。
- **组名大小写不敏感**：`prod` 和 `Prod` 是同一组。
- **FIFO 但不保证**：同组按"开始等待的时间"先进先出处理，但由于实际开始时间有抖动，顺序不保证严格。
- **`queue: max` 与 `cancel-in-progress: true` 互斥**：同时写会校验报错。

**cancel-in-progress: true 的典型用途**：PR 上连续 push，旧的 CI 立即取消、只跑最新提交——省算力、出结果快。

```yaml
concurrency:
  group: ci-${{ github.head_ref || github.ref }}
  cancel-in-progress: true
```

### 三、设计原因

并发控制本质是"互斥锁"。CI 场景要的是 cancel-in-progress（旧结果没意义，取消省钱）；部署场景要的是排队（旧部署不能半途取消，否则环境状态损坏）。两种需求方向相反，所以 cancel-in-progress 做成开关，默认取保守的"排队"。

排队位只留最新，是因为中间那些排队的提交都已经过时——只有最新的值得跑。这与 cancel-in-progress 的取消逻辑同源：过时的不值得跑。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| PR 新 push 取消旧 CI | `group: ci-${{ github.head_ref }}` + `cancel-in-progress: true` |
| 同环境部署排队不取消 | `group: deploy-prod` + `cancel-in-progress: false`（默认） |
| 同分支只跑最新一次 | `group: ${{ github.workflow }}-${{ github.ref }}` + cancel |
| 部署绝不并发 | job 级 concurrency 锁同一组名 |

### 五、关联与陷阱

- concurrency 取消会让用户感知"workflow 没触发"——排查"没跑"时记得查并发组（呼应 3.14 问题 10）。
- group 表达式不能用 secrets（编排期字段，详见 5.3）。
- 部署 job 用 cancel-in-progress: true 有风险——可能取消进行到一半的部署，留下不一致状态。部署默认用排队。

## 6.6 environment：部署环境与审批门禁

**这个定义解决的问题**：给部署 job 加保护——人工审批、等待计时、限定分支、专属 secrets，把"谁能部署到生产"管起来。

### 一、定义与语法

```yaml
jobs:
  deploy:
    environment:
      name: production
      url: https://example.com      # 部署完成后 UI 显示的链接
    runs-on: ubuntu-latest
    steps: [...]
```

保护规则（审批人、等待时间、可部署分支）在仓库 Settings 的 Environments 里配置，不写在 YAML。

来源：[Managing environments for deployment](https://docs.github.com/en/actions/how-tos/manage-environments)。

### 二、运行机制

job 声明 environment 后，进入执行前先过该环境的保护规则。如果配了必需审批人，job 会停在 **waiting** 状态等人点批准——这正是篇 1 状态机里 waiting 的来源。

```mermaid
sequenceDiagram
    participant GH as GitHub 服务端
    participant A as 审批人
    participant RN as Runner
    GH->>GH: deploy job 就绪，声明 environment: production
    GH->>GH: 检查保护规则：需要审批
    Note over GH: job 进入 waiting 状态
    GH->>A: 通知待审批
    alt 批准
        A->>GH: 点击 Approve
        GH->>RN: 派发 job 执行
    else 拒绝 / 超时
        A->>GH: Reject（或等待超时）
        GH->>GH: job 结束，conclusion = cancelled
    end
```

几条要点：

- **waiting 计时**：保护规则可设"等待 N 分钟再执行"，用于给紧急叫停留窗口。
- **专属 secrets**：environment 可挂自己的 secrets，只有声明了该 environment 的 job 能读到——这是 secret 分级的关键机制（详见篇 10）。
- **分支限制**：可限定"只有 main 分支的 run 能部署到 production"，从平台层面挡住其他分支。
- **environment 名可用表达式但不能用 secrets**：它是编排期字段。

### 三、设计原因

把部署保护做成"环境"这一平台实体，而不是写在 workflow 里，是为了职责分离：开发者写 workflow 声明"我要部署到 production"，但"谁能批准、等多久、哪些分支允许"由仓库管理员在环境设置里定——开发者改不动审批规则。这把"部署门禁"的控制权从 workflow 作者手里上移到了管理员手里，符合最小权限。

waiting 状态独立于 queued，是因为"等人"和"等机器"是两件事：等机器是资源问题，等人是治理问题，状态机把它们分开才能准确反映 job 卡在哪。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| 生产部署需人工批准 | environment 配必需审批人 |
| 部署前留 5 分钟叫停窗口 | environment 配 wait timer |
| 只允许 main 部署生产 | environment 配 deployment branches 限制 |
| 生产密钥与测试隔离 | 把生产 secret 挂在 production environment 上 |

### 五、关联与陷阱

- environment 的专属 secrets 是 secret 分级的核心——比仓库级 secret 更安全，详见篇 10。
- waiting 的 job 占用并发名额——大量 job 等审批时注意账户并发上限。

## 6.7 jobs.<id>.runs-on：runner 匹配与派发

**这个定义解决的问题**：指定 job 跑在什么样的机器上——GitHub 托管的某种 OS，还是自己的 self-hosted runner。

### 一、定义与语法

```yaml
jobs:
  a:
    runs-on: ubuntu-latest          # GitHub 托管
  b:
    runs-on: [self-hosted, linux, x64]   # 按标签匹配 self-hosted
  c:
    runs-on:
      group: my-group               # 按 runner 组匹配
      labels: [gpu]
```

来源：[Workflow syntax § jobs.<job_id>.runs-on](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idruns-on)。

### 二、运行机制

runs-on 在编排期求值（所以不能用 secrets，可用 matrix），结果是一组标签。平台据此匹配 runner：

```mermaid
sequenceDiagram
    participant GH as 服务端
    participant Pool as runner 池
    participant RN as 匹配上的 runner
    GH->>GH: 编排期求值 runs-on → 得到标签集
    GH->>Pool: job 入队，标注所需标签
    loop runner 长轮询
        RN->>Pool: 我是 [self-hosted,linux,x64]，有活吗
        Pool->>RN: 有匹配标签的 job，拿去
    end
    RN->>GH: 领取 job，开始执行
```

- **托管 runner**：写 `ubuntu-latest`、`windows-latest`、`macos-latest` 等，平台分配全新虚拟机，用完销毁。
- **self-hosted**：写一组标签，平台把 job 派给标签全部匹配的空闲 runner（标签是"与"关系，runner 必须具备所有列出的标签）。
- **数组语义**：`[self-hosted, linux, x64]` 要求 runner 同时有这三个标签。
- **排队等待**：没有匹配的空闲 runner 时，job 停在 queued 等待——self-hosted runner 全忙或离线时，job 会一直排队。

### 三、设计原因

runner 用"标签匹配 + 长轮询拉取"而非"服务端推送"，是因为 self-hosted runner 在用户自己的网络里，服务端无法主动连接它——只能由 runner 主动来拉。标签做成"与"关系（必须全部具备），让用户能精确描述硬件要求（既要 GPU 又要 linux），代价是标签写多了容易匹配不到任何 runner 而无限排队。

### 四、场景速查

| 需求 | 配置 |
|---|---|
| 标准 Linux 构建 | `runs-on: ubuntu-latest` |
| 需要 GPU 的自有机器 | `runs-on: [self-hosted, gpu]` |
| 指定 runner 组 | `runs-on: { group: ..., labels: [...] }` |
| 跨平台测试 | `runs-on: ${{ matrix.os }}` + matrix |

### 五、关联与陷阱

- 标签写太细导致无 runner 匹配 → job 永久排队。检查 self-hosted runner 是否在线且标签齐全。
- self-hosted runner 的安全隐患见篇 1 的 1.5 与篇 10——不要用于公开仓库 fork PR。

## 本章要点收束

- 无 needs 的 job 默认全并行；needs 构成 DAG，平台按拓扑顺序推进。上游失败默认跳过下游，`if: always()` 等状态函数可改写。
- needs 同时是执行依赖和数据依赖——下游靠它定顺序、也靠它读 `needs.<job>.outputs`。
- matrix 笛卡尔积展开，最多 256 个实例；每个组合是完全独立的 job。include/exclude 顺序是"先排除后包含"。
- fail-fast 默认 true（一个失败取消全组）；max-parallel 限制同时并发数。
- concurrency 是互斥锁：cancel-in-progress 默认 false（排队），true 时新的取消旧的；CI 用取消、部署用排队。
- environment 把部署门禁做成平台实体——审批让 job 进入 waiting 状态；专属 secrets 是 secret 分级基础。
- runs-on 编排期求值成标签集，runner 长轮询按标签"与"匹配拉取 job。

## 高频疑问

**问题 1**：上游 job 失败，下游为什么直接 skipped？
答：needs 默认上游全成功才放行下游。要"无论成败都跑"用 `if: always()`，"仅失败时跑"用 `if: failure()`。详见 6.2。

**问题 2**：matrix 一个组合挂了，其他全被取消？
答：fail-fast 默认 true。调试时设 `fail-fast: false` 看全部失败。详见 6.4。

**问题 3**：同一分支连续 push，旧的 CI 还在跑浪费算力？
答：用 `concurrency` + `cancel-in-progress: true`，新 push 自动取消旧 run。详见 6.5。

**问题 4**：部署 job 卡在 waiting 不动？
答：它声明的 environment 配了必需审批——等审批人点批准。详见 6.6。

**问题 5**：job 一直 queued 不开始？
答：self-hosted 场景下大概率没有匹配 runs-on 全部标签的在线空闲 runner；托管场景下可能撞到账户并发上限。详见 6.7。

**问题 6**：matrix 想根据上一步结果动态生成组合？
答：matrix 不支持直接写生成逻辑。前置 job 算出 JSON 数组写进 output，本 job `matrix: ${{ fromJSON(needs.x.outputs.m) }}`。详见 6.3。

---

**范围外说明**：账户级并发上限的具体数值随计划变化（以官方 Usage limits 为准）；runner 组的精细权限配置；deployment API 与 environment 的底层关联细节。
