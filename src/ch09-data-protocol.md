# 篇 9　数据传递、Workflow Commands 与环境协议

**本章核心问题**：**写进 `GITHUB_ENV` 的变量，为什么当前 step 读不到，要到下一个 step 才生效？**

这个问题的答案藏在进程模型里，而进程模型又牵出一段安全往事——GitHub 当年为什么把数据传递从"往日志里打命令"改成了"往文件里写"。本章讲清 step 之间、job 之间怎么传数据，以及这套文件协议背后的设计。把"进程环境在子进程启动时就固化了"这条记住，本章大半内容自然成立。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| GITHUB_ENV 当前 step 为什么读不到 | 9.2 |
| GITHUB_PATH 怎么加 PATH | 9.3 |
| step / job 之间传值（outputs） | 9.4 |
| 多行值怎么写 | 9.2 |
| GITHUB_STEP_SUMMARY 写报告 | 9.5 |
| workflow 命令（::error:: 等） | 9.6 |
| 为什么从命令改成写文件 | 9.6 |
| run_id / run_number / run_attempt 区别 | 9.7 |

## 9.1 基础概念

### 9.1.1 进程环境

每个进程启动时，从父进程**复制**一份环境变量。这是关键：复制发生在启动那一刻，之后父进程改自己的环境，已启动的子进程看不到——环境是启动时的快照，不是实时共享的。这条 Unix 事实是本章 9.2 那个反直觉行为的根源。

### 9.1.2 文件协议

GitHub Actions 让 step 之间传数据的方式是"往一个特定文件追加内容"。runner 在每个 step 启动前，把若干临时文件的路径塞进环境变量（`GITHUB_ENV`、`GITHUB_PATH`、`GITHUB_OUTPUT`、`GITHUB_STEP_SUMMARY`）。step 往这些文件写，runner 在 step 结束后读取并据此动作。这套"写文件"机制就是文件协议。

### 9.1.3 workflow 命令

workflow 命令是 step 通过标准输出（stdout）打印特定格式的字符串，让 runner 执行某个动作——例如 `::error::出错了` 让日志里出现一条错误标注。它是文件协议之外的另一条 runner 通信通道，详见 9.6。

### 9.1.4 概念关系图

```mermaid
flowchart TB
    subgraph STEP1["step 1 执行中"]
        W1["写 $GITHUB_ENV<br/>写 $GITHUB_OUTPUT<br/>写 $GITHUB_PATH"]
        C1["打印 ::error:: 等命令到 stdout"]
    end
    W1 -->|step 结束后| RUNNER[runner 读取这些文件]
    RUNNER -->|下一 step 启动时注入| STEP2["step 2<br/>读到新 env / PATH"]
    C1 -->|实时解析| LOG[日志标注 / 分组 / 打码]
```

读图指引：step 之间传数据有两条道——往 `GITHUB_ENV`/`OUTPUT`/`PATH` 这些文件里写（runner 在下一个 step 启动时读出来注入），以及往 stdout 打 `::error::` 这类命令（runner 实时解析）。前者是本章主角、也是后面那段"安全往事"的主角；后者只做日志标注。

## 9.2 GITHUB_ENV：传环境变量给后续 step

**这个机制解决的问题**：让一个 step 设的环境变量，被同 job 的后续 step 读到。

### 一、定义与语法

```yaml
steps:
  - run: echo "BUILD_ID=$(date +%s)" >> "$GITHUB_ENV"
  - run: echo "上一步设的：$BUILD_ID"      # 这里能读到
```

多行值用定界符语法：

```yaml
  - run: |
      {
        echo "NOTES<<EOF"
        echo "line 1"
        echo "line 2"
        echo "EOF"
      } >> "$GITHUB_ENV"
```

来源：[Workflow commands § Setting an environment variable](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#setting-an-environment-variable)。

### 二、运行机制：为什么当前 step 读不到

```mermaid
sequenceDiagram
    participant S1 as step 1 进程
    participant RN as runner
    participant S2 as step 2 进程
    S1->>S1: echo "X=1" >> $GITHUB_ENV（写文件）
    Note over S1: 此刻 step 1 自己的环境里没有 X<br/>它的进程环境是启动时复制的快照
    S1->>RN: step 1 结束
    RN->>RN: 读取 $GITHUB_ENV 文件，解析出 X=1
    RN->>S2: 启动 step 2 进程，把 X=1 注入它的环境
    S2->>S2: 读到 $X = 1
```

核心事实：写进 `GITHUB_ENV` 的变量，**当前 step 自己读不到，下一个 step 才能读到**。原因是进程环境在 step 进程启动时就复制固化了——step 1 往文件里写，改不了自己这个已经在跑的进程的环境。runner 要等 step 1 结束、读完文件，才能在启动 step 2 时把新变量注入进去。

作用范围：同 job 的后续 step。**不跨 job**——job 在不同机器上，进程环境天然不共享。跨 job 传值要用 outputs（9.4）。

### 三、设计原因

为什么用"写文件"而不是"在 step 里直接 export"？因为 `export X=1` 只改当前 shell 进程的环境，step 一结束这个 shell 就没了，下一个 step 是全新进程，根本继承不到。文件协议绕开了这个限制：把要传的变量落到文件，由 runner 这个"父进程"在启动下一个 step 时注入——利用的正是"子进程复制父进程环境"这条规则。当前 step 读不到不是 bug，是进程模型的必然。

### 四、关联与陷阱

- 同一个 step 内 `echo >> $GITHUB_ENV` 后立刻 `$X` 读，读到的是旧值（多半是空）——要在本 step 用，直接 shell 变量即可，不必经 GITHUB_ENV。
- 多行值不用定界符语法会出错——单行 `KEY=value` 只适合单行值。

## 9.3 GITHUB_PATH：给后续 step 加 PATH

**这个机制解决的问题**：一个 step 装了工具，让后续 step 的 `PATH` 包含它。

### 一、定义与语法

```yaml
steps:
  - run: echo "$HOME/.local/bin" >> "$GITHUB_PATH"
  - run: mytool --version       # 后续 step 的 PATH 已含该目录
```

来源：[Workflow commands § Adding a system path](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#adding-a-system-path)。

### 二、运行机制

往 `$GITHUB_PATH` 追加一个目录，runner 在后续 step 启动时把它**前置**到 PATH。前置意味着新加的目录优先级高于系统原有同名命令。和 GITHUB_ENV 一样，当前 step 不生效、下一 step 起生效，且不跨 job。

### 三、设计原因

前置而非追加，对应典型用例："我装了某工具的新版本，希望它盖过系统自带的旧版"。前置才能让新装的优先被找到。机制与 GITHUB_ENV 同源——都是 runner 在启动下一 step 时据文件内容调整其环境。

### 四、关联与陷阱

- 前置可能意外覆盖系统命令——调 PATH 问题先查是不是这里加了同名目录。

## 9.4 GITHUB_OUTPUT：step 与 job 之间传值

**这个机制解决的问题**：让 step 产出一个命名值，被后续 step 引用，或经 job outputs 跨 job 传递。

### 一、定义与语法

step 输出：

```yaml
steps:
  - id: vars
    run: echo "version=1.2.3" >> "$GITHUB_OUTPUT"
  - run: echo "拿到 ${{ steps.vars.outputs.version }}"
```

跨 job 输出（需在 job 级显式导出）：

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.vars.outputs.version }}    # 导出到 job 级
    steps:
      - id: vars
        run: echo "version=1.2.3" >> "$GITHUB_OUTPUT"
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "部署 ${{ needs.build.outputs.version }}"
```

来源：[Workflow commands § Setting an output parameter](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#setting-an-output-parameter)。

### 二、运行机制

```mermaid
flowchart LR
    SA["step 写 $GITHUB_OUTPUT<br/>version=1.2.3"] -->|同 job| SB["后续 step 读<br/>steps.id.outputs.version"]
    SA -->|job 级 outputs: 导出| JO[job 的 outputs]
    JO -->|经 needs| DJ["下游 job 读<br/>needs.build.outputs.version"]
```

两个层级：

- **同 job**：step 写 `$GITHUB_OUTPUT`，后续 step 用 `steps.<id>.outputs.<name>` 读。step 必须有 `id`。
- **跨 job**：仅写 `$GITHUB_OUTPUT` 不够，必须在 job 级 `outputs:` 把它导出，下游 job 经 `needs.<job>.outputs.<name>` 读——依赖边即数据边（呼应篇 6 的 needs）。

多行值同样用定界符语法。

### 三、设计原因

step 级和 job 级两层，对应两种作用域。同 job 内 step 共享文件系统，传值简单；跨 job 在不同机器，必须把数据显式"抬"到 job 级、经依赖图传递。要求跨 job 必须走 needs，是因为下游读取的前提是上游已完成且输出已落库——没有依赖边，平台无法保证读取时机。这把数据依赖和执行依赖统一到一张图上（篇 6 的设计主线）。

### 四、关联与陷阱

- step 忘了写 `id` → `steps.<id>.outputs` 引用不到。
- 跨 job 漏了 job 级 `outputs:` 导出 → `needs.X.outputs.Y` 为空。
- output 会出现在日志里——别把 secret 往 output 写（要传敏感值另想办法，且注意 masking，见 9.6）。

## 9.5 GITHUB_STEP_SUMMARY：写作业摘要

**这个机制解决的问题**：让 step 在 run 的摘要页展示一段 Markdown 报告，而不是淹没在日志里。

### 一、定义与语法

```yaml
steps:
  - run: |
      echo "## 测试结果" >> "$GITHUB_STEP_SUMMARY"
      echo "- 通过：42" >> "$GITHUB_STEP_SUMMARY"
      echo "- 失败：0" >> "$GITHUB_STEP_SUMMARY"
```

来源：[Workflow commands § Adding a job summary](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#adding-a-job-summary)。

### 二、运行机制

往 `$GITHUB_STEP_SUMMARY` 写 Markdown，runner 收集后渲染在 run 的摘要面板。多个 step 的写入按序聚合。内容有大小上限，超出截断。这条数据走的是篇 7 的日志/状态回传通道。

### 三、设计原因

给 action 一个"面向人看的结构化输出"通道，与"面向调试的日志流"分开。沿用文件协议主线，无需新增 API，且天然免疫 9.6 要讲的 stdout 命令注入问题——往文件写不会被日志里的恶意内容触发。

### 四、关联与陷阱

- 往 summary 塞大量日志会触发截断——它是给人看的摘要，不是日志转储。

## 9.6 Workflow 命令与一段安全往事

**这个机制解决的问题**：让 step 通过打印特定字符串，指挥 runner 做日志标注、分组、打码等动作。

### 一、命令族

```yaml
steps:
  - run: |
      echo "::error file=app.js,line=10::出错了"
      echo "::warning::这是警告"
      echo "::notice::一条提示"
      echo "::group::展开这一组"
      echo "组内日志"
      echo "::endgroup::"
      echo "::add-mask::secret-value"      # 让该值在日志里被打码
      echo "::debug::调试信息（需开 debug 才显示）"
```

来源：[Workflow commands for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands)。

### 二、运行机制与那段往事

runner 会**解析每个 step 打印到 stdout 的每一行**，找以 `::` 开头的命令并执行。这个"解析每一行 stdout"的设计，正是一段安全往事的起点。

早期，设置环境变量和加 PATH 也是用 stdout 命令（`::set-env::`、`::add-path::`）。问题来了：runner 既然解析每一行 stdout，那么任何把不可信内容打到 stdout 的 step 都可能被注入——比如一个 action 打印了用户提交的 PR 标题，而标题里塞了 `::set-env::PATH::/evil`，runner 就会照单全收，攻击者借此改环境变量、改 PATH，进而执行任意代码。这就是 CVE-2020-15228。

修复方式就是本章前几节讲的文件协议：把"设置环境变量""加 PATH"从 stdout 命令改成往 `GITHUB_ENV`、`GITHUB_PATH` 文件写。往文件写是一个**显式动作**，日志里回显不可信内容不再能触发它——传数据和打日志这两条通道被彻底分开。

```mermaid
flowchart TB
    subgraph OLD["旧设计（已废弃，有 CVE-2020-15228）"]
        A["step 打印 ::set-env::X::1 到 stdout"] -->|runner 解析每行 stdout| B[设置环境变量]
        EVIL["回显不可信内容<br/>（PR 标题里藏 ::set-env::）"] -->|也被解析| B
    end
    subgraph NEW["新设计（文件协议）"]
        C["step 写 $GITHUB_ENV 文件"] -->|runner 读文件| D[设置环境变量]
        SAFE["回显不可信内容"] -.无法触发.-> D
    end
```

废弃的 `::set-env::`、`::add-path::` 默认被 runner 拒绝，只有设了环境变量 `ACTIONS_ALLOW_UNSECURE_COMMANDS=true` 才放行——这个开关存在只为兼容老 action，不应在新配置里用。

### 三、设计原因

把数据传递从 stdout 命令迁到文件，本质是把"传数据"和"打日志"两条职责解耦。stdout 是给人看日志的通道，让它同时承担"指挥 runner 改环境"的职责，就给了"日志内容影响执行"的口子——这正是注入的温床。文件协议让传数据成为不依赖 stdout 的显式动作，关上了这个口子。`::error::`、`::add-mask::` 这类纯标注命令保留用 stdout，因为它们不改变执行环境，注入它们的危害有限。

### 四、关联与陷阱

- 别在新配置里用 `ACTIONS_ALLOW_UNSECURE_COMMANDS`——等于把 CVE-2020-15228 请回来。
- `::add-mask::` 是日志打码，不是安全边界——它防误泄，不防恶意提取（详见篇 10）。

## 9.7 标识体系：run_id、run_number、run_attempt

**这个机制解决的问题**：在 API 调用、日志聚合、版本号生成时，准确引用"哪一次运行、哪一次尝试"。

### 一、三个标识的区别

篇 1 的 1.4 已列过，这里聚焦它们在数据场景的用法：

| 标识 | 含义 | 重试时 | 典型用途 |
|---|---|---|---|
| `github.run_id` | 仓库内唯一定位一次运行 | 不变 | 拼 run 的 URL、调 API |
| `github.run_number` | 同 workflow 内递增的序号 | 不变 | 给人看的"第几次" |
| `github.run_attempt` | 第几次尝试 | 递增 | 区分重试 |

### 二、运行机制要点

- run_id 在整个仓库唯一，重试不变——所以同一次 run 的多次重试共享一个 run_id。
- run_number 重试不递增——拿它当构建版本号时，重试构建会复用同一版本号。要每次尝试都唯一，组合 `run_number` 和 `run_attempt`。
- job 的数字 ID 不在环境变量里，要经 REST API 按 run_id 查 jobs 列表再按 name 匹配（详见篇 1）。

### 三、关联与陷阱

- 用 run_number 作版本号 + 有重试场景 → 版本号可能重复。叠加 run_attempt。
- 日志聚合查询要带 run_attempt 才能区分同一 run 的不同尝试。

## 本章要点收束

- step 之间传数据走"文件协议"：往 `GITHUB_ENV`/`GITHUB_PATH`/`GITHUB_OUTPUT`/`GITHUB_STEP_SUMMARY` 写，runner 读后动作。
- 写进 GITHUB_ENV 的变量当前 step 读不到、下一 step 才生效——进程环境启动时复制固化，这是进程模型的必然，不是 bug。env、PATH 都不跨 job。
- 跨 job 传值用 outputs：step 写 `$GITHUB_OUTPUT`，job 级 `outputs:` 导出，下游经 `needs.<job>.outputs` 读。
- 文件协议的由来是安全：早期 stdout 命令（::set-env::）因 runner 解析每行 stdout 而可被注入（CVE-2020-15228），改成写文件后把传数据和打日志解耦。
- 废弃命令默认被拒，`ACTIONS_ALLOW_UNSECURE_COMMANDS` 才放行——新配置不要用。
- run_id 唯一定位、run_number 给人看、run_attempt 区分重试；run_number 重试不变，作版本号要叠加 run_attempt。

## 高频疑问

**问题 1**：`echo X=1 >> $GITHUB_ENV` 后同一步读 `$X` 是空？
答：GITHUB_ENV 写的变量当前 step 读不到，下一 step 才生效。本 step 要用直接用 shell 变量。详见 9.2。

**问题 2**：上一个 job 设的环境变量下一个 job 读不到？
答：env 不跨 job（job 在不同机器）。跨 job 用 outputs + needs。详见 9.4。

**问题 3**：`needs.build.outputs.x` 为空？
答：两种漏配——上游 step 没写 `id`，或 job 级没写 `outputs:` 导出。详见 9.4。

**问题 4**：多行值写进 GITHUB_ENV 出错？
答：多行必须用定界符（heredoc）语法，单行 `KEY=value` 只适合单行。详见 9.2。

**问题 5**：老教程里的 `::set-env::` 为什么不工作了？
答：因 CVE-2020-15228 被废弃，改用 `GITHUB_ENV` 文件。默认拒绝，除非开 `ACTIONS_ALLOW_UNSECURE_COMMANDS`（不建议）。详见 9.6。

**问题 6**：用 run_number 当版本号，重试后版本号重复？
答：run_number 重试不递增。叠加 `run_attempt` 保证唯一。详见 9.7。

---

**范围外说明**：GITHUB_STEP_SUMMARY 的精确大小上限字节数（以官方文档当期值为准）；workflow 命令的完整参数列表（以官方 Workflow commands 页为准）；artifact 与 cache 的数据传递（独立成篇 12）。
