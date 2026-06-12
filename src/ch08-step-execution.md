# 篇 8　Step 执行与失败/重试语义

**本章核心问题**：**一个 step 失败了，后面的 step 还跑不跑？整个 job 算失败吗？重跑的时候，跑的是当时那份代码还是最新代码？**

step 是真正干活的最小单位，也是失败语义最密集的地方。`continue-on-error`、`if` 的几个状态函数、`timeout`、退出码——这些组合起来决定了"哪一步挂了之后会发生什么"。配错了，要么该停的没停（带病继续部署），要么该继续的停了（清理步骤没跑、资源泄露）。重试则有一个反直觉的硬规则：它跑的永远是原始那次触发的代码。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| step 执行顺序、默认 shell | 8.2 |
| 退出码与失败的关系 | 8.2 |
| continue-on-error 和 if 的组合结果 | 8.3 |
| success() failure() always() cancelled() | 8.3 |
| timeout-minutes | 8.4 |
| 重试跑的是哪份代码 | 8.5 |
| 重跑单个 job 会不会带依赖 | 8.5 |
| action 三种类型怎么加载 | 8.6 |
| pre / main / post 钩子 | 8.6 |

## 8.1 基础概念

### 8.1.1 step 的两种形态

step 有两种：`run`（执行一段 shell 脚本）和 `uses`（调用一个 action）。同一个 job 里两种可以混用，按书写顺序串行执行。

```yaml
steps:
  - uses: actions/checkout@v4        # uses 形态：调 action
  - run: npm ci                      # run 形态：跑脚本
  - run: npm test
```

### 8.1.2 退出码

退出码是进程结束时返回的整数，0 表示成功，非 0 表示失败。`run` step 的成败由它执行的 shell 进程退出码决定——这是 Unix 的标准约定，GitHub Actions 直接沿用。

### 8.1.3 outcome 与 conclusion

一个 step 有两个结果字段：`outcome` 是应用 continue-on-error 之前的原始结果，`conclusion` 是应用之后的最终结果。区别在于：一个设了 continue-on-error 的 step 即使脚本失败，outcome 是 failure，但 conclusion 会被改写成 success——让 job 继续。这对"step 失败了但我想知道它本来失败了没"很有用。

### 8.1.4 action 的三种类型

action 是可复用的执行单元，有三种实现：JavaScript action（Node 跑）、Docker container action（容器里跑）、composite action（把多个 step 打包成一个）。三者加载方式不同，详见 8.6。

### 8.1.5 概念关系图

```mermaid
flowchart TB
    JOB[job] --> S1[step 1: uses action]
    JOB --> S2[step 2: run 脚本]
    JOB --> S3[step 3: uses action]
    S2 -->|退出码| EC{0?}
    EC -->|是| OK[step 成功]
    EC -->|非0| F{continue-on-error?}
    F -->|false 默认| STOP[job 失败，后续 step 默认跳过]
    F -->|true| CONT[conclusion 改写为 success，继续]
```

读图指引：一个 step 跑完先看退出码，0 就成功；非 0 才看 continue-on-error——没设就让 job 失败、后续 step 默认跳过，设了就把结果改写成 success 接着走。这条"退出码 → continue-on-error"的主干，8.3 会细化成完整的真值表和决策树。

### 8.1.6 step 的四类执行路径

step 按"是 run 还是 uses 哪种 action"走四条不同的执行路径，但最终都收敛到同一个 conclusion：

```mermaid
flowchart TD
    STEP{step 类型判定} -->|run| RUN["shell 进程执行脚本<br/>→ 进程退出码"]
    STEP -->|"uses: JS action"| JS["runner 上 Node 直接执行<br/>→ 进程退出码"]
    STEP -->|"uses: Docker action"| DK["拉镜像 → 容器内执行<br/>→ 容器退出码"]
    STEP -->|"uses: composite"| CP["展开为多个子 step<br/>→ 串联各子 step 结果"]
    RUN --> CONC["应用 continue-on-error / if<br/>得到 step conclusion"]
    JS --> CONC
    DK --> CONC
    CP --> CONC
```

读图指引：抓两点——①四条路径的差别只在"由谁执行、看谁的退出码"（shell 进程、Node、容器、子 step 串联），run 与 JS/Docker action 最终都归结为一个退出码；②无论走哪条路径，结果都汇入同一套失败语义（8.3 的 continue-on-error 与 if）。三种 action 类型的加载细节见 8.6。

## 8.2 step 的执行：顺序、shell、退出码

**这个机制解决的问题**：定义一个 job 内每一步怎么跑、用什么解释器、何为成功。

### 一、执行顺序与 shell

step 严格按书写顺序串行，前一个不结束后一个不开始。`run` 默认 shell 因平台而异：Linux/macOS 用 bash，Windows 用 PowerShell。可用 `shell:` 显式指定。

```yaml
steps:
  - run: echo hello              # 默认 shell
  - run: |                       # 多行脚本
      echo line1
      echo line2
    shell: bash                  # 显式指定
```

`defaults.run` 可在 workflow 或 job 级统一设置 shell 和工作目录，省得每个 step 重复写（覆盖规则见篇 5 的 5.7）。

来源：[Workflow syntax § jobs.<job_id>.steps](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idsteps)。

### 二、退出码与默认失败行为

`run` step 的成败看 shell 进程退出码：0 成功，非 0 失败。一个 step 失败后，**默认中止整个 job 的后续 step**——它们不会跑，job 结论为 failure。

bash 的一个细节：GitHub 默认给 `run` 的 bash 加了 `set -e`（遇错即停）和管道失败检测等选项，所以脚本里任意一条命令失败，整个 step 就失败——不需要自己在脚本末尾检查。

### 三、设计原因

step 串行而非并行，对应"一个 job 是一串有先后的工序"这一心智——checkout 必须在 build 之前，build 必须在 test 之前。要并行的是 job（篇 6），不是 step。沿用退出码作为成败信号，是因为 step 跑的本来就是进程，进程的成败 Unix 早有标准答案，没必要另造一套。

### 四、关联与陷阱

- 默认 `set -e` 意味着脚本中间某条命令失败会整步失败——想"允许某条命令失败"要显式 `|| true`。
- Windows 默认 PowerShell，跨平台脚本要么统一指定 `shell: bash`，要么用 `runner.os` 分支。

## 8.3 失败控制：continue-on-error 与 if 状态函数

**这个机制解决的问题**：精细控制"某步失败后，这一步、后续步、整个 job 各自怎么办"。

### 一、continue-on-error：允许失败

`continue-on-error: true` 让一个失败的 step（或 job）不再中止流程——它的 conclusion 被改写成 success，后续继续。

```yaml
steps:
  - run: flaky-optional-check
    continue-on-error: true       # 这步失败也不影响 job 成败
  - run: echo "照样会跑"
```

### 二、if 状态函数：按前序结果决定跑不跑

step 的 `if` 默认隐含 `success()`——只有前面所有 step 都成功才跑。四个状态函数改写这个默认：

| 函数 | 含义 |
|---|---|
| `success()` | 前序全部成功才跑（默认） |
| `failure()` | 前序有失败才跑（典型：失败时收集诊断） |
| `always()` | 无论前序成败、甚至被取消都跑（典型：清理资源） |
| `cancelled()` | job 被取消时才跑 |

```yaml
steps:
  - run: build
  - run: collect-logs
    if: failure()                 # 仅在前面失败时收集日志
  - run: cleanup
    if: always()                  # 无论如何都清理
```

### 三、组合行为矩阵

把 step 的退出码、continue-on-error、if 三者组合，结果如下。这张表是本章最该收藏的部分——大多数"为什么这步跑了/没跑"都能在这里查到。

| step 退出码 | continue-on-error | 该 step conclusion | 对后续默认 step（if: success） | 对 if: always() 的 step |
|---|---|---|---|---|
| 0（成功） | 任意 | success | 继续跑 | 跑 |
| 非0（失败） | false（默认） | failure | 跳过 | 跑 |
| 非0（失败） | true | success（被改写） | 继续跑 | 跑 |

读这张表抓两点：

- continue-on-error 把 failure 改写成 success——所以它后面的默认 step（隐含 if: success）会继续跑，因为"前序看起来成功了"。
- `if: always()` 不受前序成败影响，永远跑——这正是放清理逻辑的地方。

同一套逻辑用决策树看更直观——从 step 退出码出发，走到"后续 step 跑不跑"：

```mermaid
flowchart TD
    EXIT{step 退出码} -->|0 成功| SUCC["conclusion = success"]
    EXIT -->|非 0 失败| COE{continue-on-error?}
    COE -->|true| REWRITE["conclusion 改写为 success"]
    COE -->|false 默认| FAIL["conclusion = failure"]
    SUCC --> NEXT["后续默认 step（if: success）继续跑"]
    REWRITE --> NEXT
    FAIL --> SKIP["后续默认 step 跳过"]
    FAIL --> ALW["if: always() / failure() 的 step 仍跑"]
```

读图指引：顺着退出码往下走——只有"失败且未设 continue-on-error"这一条路径会让后续默认 step 跳过；continue-on-error 把 failure 改写成 success，等于把这条路径接回主干；而 `if: always()` 始终在右下那条独立分支上，不受前面任何判定影响。

job 级也有 `continue-on-error`——一个失败的 job 设了它，不会让整个 run 失败，下游 needs 它的 job 仍按它"成功"对待。

### 四、设计原因

把"失败后怎么办"拆成 continue-on-error（这一步允不允许失败）和 if 状态函数（后续步按什么前序条件跑），是两个正交维度。前者管"单点容错"，后者管"流程编排"。分开之后，"允许这步失败但失败了要记一笔""无论如何都要清理"这类需求都能精确表达。outcome 与 conclusion 两个字段并存，正是为了在 continue-on-error 改写结果后，仍能查到"它原本到底成没成"。

### 五、关联与陷阱

- continue-on-error 后面的 step 会照跑（因为结果被改写成 success）——如果你本意是"这步失败就别往下走"，别用 continue-on-error。
- 清理逻辑务必加 `if: always()`，否则前面一失败，清理步被当作默认 if: success 跳过，资源泄露。

## 8.4 timeout-minutes：超时控制

**这个机制解决的问题**：防止卡住的 step 或 job 无限占用 runner、烧钱。

### 一、定义与语法

```yaml
jobs:
  build:
    timeout-minutes: 30           # job 级：整个 job 上限 30 分钟
    steps:
      - run: long-task
        timeout-minutes: 10       # step 级：这一步上限 10 分钟
```

### 二、运行机制

超时后该 step/job 被强制终止，结论是 failure（在状态机里表现为 timed_out，详见篇 1）。job 级默认上限是 360 分钟（6 小时）——不设也不会无限跑。step 超时按失败处理，是否中止后续遵循 8.3 的规则。

### 三、设计原因

默认 6 小时上限是兜底：卡死的 job 不设限会一直占机器、一直计费。把超时做成 step 和 job 两级，是因为"单步卡住"和"整体太久"是两种问题——单步超时能精准定位是哪一步卡了，整体超时是总闸。

### 四、关联与陷阱

- 超时是 failure，会触发 `if: failure()` 和 `if: always()` 的 step——可借此在超时后做清理。
- 默认 6 小时常被忽略，长任务要主动设更短的 timeout 避免烧满额度。

## 8.5 重试：re-run 的粒度与"时间冻结"

**这个机制解决的问题**：只重跑失败的部分，省掉已成功的工作；同时保证重跑的可复现性。

### 一、三种重试粒度

| 操作 | 跑什么 |
|---|---|
| Re-run all jobs | 整个 run 全部 job 重跑 |
| Re-run failed jobs | 只重跑失败的 job 及其下游依赖；成功的 job 复用原结果 |
| Re-run a specific job | 重跑指定 job 及其下游；其他 job 复用原 output |

重跑单个 job 时，它的下游（needs 它的 job）也会跟着重跑；上游成功的 job 不重跑，直接复用原来的 output 和 artifact。

### 二、关键规则：重试用原始那次的代码

这是重试最反直觉、也最重要的一条：

```mermaid
sequenceDiagram
    participant E as 原始事件（commit A）
    participant R1 as 首次运行
    participant R2 as 重跑
    E->>R1: 触发，GITHUB_SHA = A
    Note over R1: 失败
    Note over R2: 几天后点 Re-run
    R2->>R2: 仍用 GITHUB_SHA = A、GITHUB_REF = 原始 ref
    Note over R2: 即使分支已经前进到 commit C，<br/>重跑的也是 A，不是 C
```

确切行为，全部出自官方文档：

- **重跑使用原始事件的 `GITHUB_SHA` 和 `GITHUB_REF`**——分支后来推进了也没用，重跑的还是当时那个 commit。
- **重跑使用最初触发者的权限**，不是点重跑那个人的权限。
- **重跑有时限**：初次运行后 30 天内可重跑；日志过保留期后不能再重跑。
- **一个 run 最多重跑 50 次**（含全量重跑和子集重跑）。
- 重跑时之前通过的部署保护规则（environment 审批）自动视为通过，不用再批一次。

### 三、设计原因

重试冻结在原始 SHA，是为了**可复现性**——重跑的语义是"把当时那次没跑成的再跑一遍"，不是"用最新代码跑一遍"。如果重跑取最新代码，那它就不是重试而是新的运行，调试时根本对不上号。用原始触发者权限同理：重跑是原事件的延续，权限应当和原事件一致，不能让点重跑的人借此提权。

只重跑失败 job + 复用成功结果，是省时省钱——大矩阵里挂了一个组合，没必要把另外二十个成功的重跑一遍。

### 四、关联与陷阱

- 想用最新代码跑——不要用 Re-run，要重新触发（push 空 commit 或 workflow_dispatch）。
- 重跑读不到分支最新状态——依赖"分支当前 HEAD"的逻辑在重跑时会拿到旧值。
- 矩阵 + 可重用工作流的重跑有已知边界：某些嵌套场景下"重跑失败 job"可能不带依赖一起跑——遇到异常重跑行为时全量重跑更稳妥。

## 8.6 action 的三种类型与 pre/main/post 钩子

**这个机制解决的问题**：把可复用逻辑封装成 action，并允许它在主体前后插入准备和清理。

### 一、三种 action 类型

| 类型 | 怎么跑 | 特点 |
|---|---|---|
| JavaScript action | runner 上的 Node 直接执行 | 启动快，跨平台，最常见 |
| Docker container action | 拉镜像、在容器里跑 | 环境完全自带，仅 Linux runner，启动慢 |
| composite action | 把多个 step 打包成一个 action | 无独立运行时，就是 step 的封装 |

`uses` 的写法决定加载来源：

```yaml
steps:
  - uses: actions/checkout@v4           # 公开仓库的 action，@后是版本/分支/SHA
  - uses: ./.github/actions/my-action   # 本仓库本地 action
  - uses: docker://alpine:3.18          # 直接用 Docker 镜像
```

来源：[Workflow syntax § jobs.<job_id>.steps[*].uses](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idstepsuses)。

### 二、pre / main / post 钩子

JavaScript 与 Docker action 可声明三个阶段：`pre`（job 内所有 step 开始前）、`main`（轮到这个 step 时）、`post`（job 内所有 step 结束后，逆序执行）。

```mermaid
flowchart LR
    PRE["所有 action 的 pre<br/>（按声明顺序）"] --> S1[step1 main] --> S2[step2 main] --> S3[step3 main] --> POST["所有 action 的 post<br/>（逆序）"]
```

最典型的例子是 `actions/checkout` 和缓存类 action：pre 阶段做准备，main 阶段干主活，post 阶段做清理或保存缓存。post 逆序执行，保证"先准备的后清理"——和资源获取/释放的栈式语义一致。

### 三、设计原因

三种 action 类型对应三种封装需求：JS action 要快和跨平台，Docker action 要环境完全可控（自带依赖），composite 只是把一串 step 收拢成一个名字。pre/main/post 把 action 从"单点执行"升级成"有生命周期的单元"——缓存类 action 正是靠 post 钩子在 job 末尾自动保存缓存，用户不用手写保存步骤。post 逆序是栈式释放：后获取的资源先释放，避免依赖倒挂。

### 四、关联与陷阱

- `uses` 的版本钉到 SHA 比钉到 tag 安全——tag 可被移动，SHA 不可变，供应链加固的关键（详见篇 10）。
- Docker container action 仅在 Linux runner 可用，跨平台 workflow 慎用。
- composite action 与 reusable workflow 容易混——前者是 step 级封装、共享 job 环境；后者是 job 级封装、独立运行。详见篇 11。

## 本章要点收束

- step 按书写顺序串行；`run` 的成败看退出码（0 成功），默认一步失败中止 job 后续。
- continue-on-error 把失败改写成 success 让流程继续；if 的四个状态函数（success/failure/always/cancelled）控制后续步按什么前序条件跑。清理逻辑要 `if: always()`。
- timeout-minutes 防卡死，job 级默认上限 6 小时，超时按 failure 处理。
- 重试冻结在原始 SHA 和原始触发者权限——重跑的是当时那份代码，不是最新代码；30 天内、最多 50 次；只重跑失败 job 并复用成功结果。
- action 三类型：JS（快、跨平台）、Docker（环境自带、仅 Linux）、composite（step 封装）；pre/main/post 给 action 生命周期，post 逆序执行做清理。

## 高频疑问

**问题 1**：一个 step 失败，后面的 step 为什么全不跑了？
答：默认一步失败中止 job 后续。要后续照跑用 continue-on-error；要"无论如何都跑"（如清理）用 `if: always()`。详见 8.3。

**问题 2**：清理步骤为什么没执行？
答：它大概用了默认 if（隐含 success），前面一失败就被跳过。清理步必须加 `if: always()`。详见 8.3。

**问题 3**：重跑的是最新代码吗？
答：不是。重跑冻结在原始触发的 SHA 和 ref，哪怕分支已经前进。要用最新代码请重新触发（push 或 dispatch）。详见 8.5。

**问题 4**：重跑用谁的权限？
答：最初触发者的权限，不是点重跑那个人的。详见 8.5。

**问题 5**：旧 run 重跑不了？
答：超过 30 天或日志过保留期就不能重跑。详见 8.5、7.4。

**问题 6**：把 action 版本写成 `@v4` 还是写 SHA？
答：安全优先写 SHA——tag 可被移动，SHA 不可变。供应链加固的关键。详见 8.6、篇 10。

---

**范围外说明**：各 shell 的完整默认参数（以官方 defaults.run 文档为准）；矩阵嵌套可重用工作流重跑的全部边界情形（存在已知 issue，行为可能变化）；action 的 `runs` 元数据完整字段。
