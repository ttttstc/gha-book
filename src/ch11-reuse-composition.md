# 篇 11　可重用工作流、组合与上下文跨边界传递

**本章核心问题**：**调用一个可重用工作流时，`github` 上下文是谁的、`env` 传不传过去、secrets 怎么过去？**

可重用工作流和 composite action 让你把流水线逻辑封装复用，但跨过这道封装边界时，上下文的传递规则非常不直观——有的自动带过去，有的完全不传，有的只传一层。本章把这些边界规则一张表说清。记住一句话：**跨边界的上下文，默认不透传，要传就得显式传**。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| 可重用工作流怎么定义和调用 | 11.2 |
| github 上下文是 caller 的还是 callee 的 | 11.3 |
| env 会不会传给被调用方 | 11.3 |
| secrets 怎么传、inherit 传几层 | 11.3 |
| vars 用谁的 | 11.3 |
| 被调用方怎么知道自己的 ref | 11.3 |
| 可重用工作流 vs composite action | 11.4 |
| 嵌套深度上限 | 11.2 |

## 11.1 基础概念

### 11.1.1 可重用工作流（reusable workflow）

可重用工作流是一个能被其他 workflow 当作"一个 job"调用的完整 workflow。它声明 `on: workflow_call`，定义自己的 inputs/secrets/outputs，调用方用 `uses:` 引它。复用粒度是 **job 级**。

### 11.1.2 composite action

composite action 是把多个 step 打包成一个 action。调用方在某个 step 用 `uses:` 引它，它展开成那几个 step。复用粒度是 **step 级**。两者都叫"复用"，但层级不同，详见 11.4。

### 11.1.3 caller 与 callee

caller 是发起调用的一方（调用可重用工作流的那个 workflow），callee 是被调用的一方（可重用工作流本身）。跨边界传递讨论的就是 caller 的上下文有多少能到 callee。

### 11.1.4 概念关系图

```mermaid
flowchart TB
    CALLER["caller workflow"] -->|uses: org/repo/.github/workflows/x.yml@ref| CALLEE["callee（可重用工作流）"]
    CALLER -->|with: 显式传| IN[inputs → callee 可读]
    CALLER -->|secrets: inherit 或逐个| SEC[secrets → callee 可读]
    CALLER -. workflow 级 env 不透传 .-> X[callee 读不到 caller 的 env]
    CALLEE -->|on.workflow_call.outputs| OUT[outputs → caller 可读]
```

读图指引：注意箭头的虚实——实线（inputs、secrets、outputs）是能过边界的，且都得显式声明；那条虚线（顶层 env）是过不去的。这张图就是本章一句话总纲"默认不透传、要传就显式传"的图解，11.3 会把每种上下文的具体行为列成全表。

## 11.2 可重用工作流：定义与调用

**这个机制解决的问题**：把一段完整的 job 逻辑（构建、部署流程）封装成可被多个 workflow 复用的单元。

### 一、定义与语法

被调用方（callee）声明 workflow_call 并定义接口：

```yaml
# .github/workflows/deploy.yml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
    secrets:
      deploy_key:
        required: true
    outputs:
      url:
        value: ${{ jobs.deploy.outputs.url }}
jobs:
  deploy:
    runs-on: ubuntu-latest
    outputs:
      url: ${{ steps.d.outputs.url }}
    steps:
      - id: d
        run: echo "url=https://..." >> "$GITHUB_OUTPUT"
```

调用方（caller）把它当一个 job 用：

```yaml
jobs:
  call-deploy:
    uses: my-org/my-repo/.github/workflows/deploy.yml@v1
    with:
      environment: production
    secrets:
      deploy_key: ${{ secrets.DEPLOY_KEY }}
```

来源：[Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)。

### 二、运行机制

- **定位是 repo + ref + path 三元组**：`uses:` 指向某仓库某 ref 上的 workflow 文件，和篇 2 的定义定位逻辑一致。
- **嵌套有深度上限**：可重用工作流可以再调用可重用工作流，但有层数限制（官方限定的最大嵌套层数，以官方 Reusing workflows 文档当期值为准）。
- **被调用方作为一个 job 出现在 caller 的图里**：caller 用 needs 可以依赖它，它的 outputs 经声明可被 caller 读。

### 三、设计原因

复用粒度定在 job 级，是因为可重用工作流要能独立调度、独立分配 runner——它本质是"一组 job 的模板"。嵌套深度上限防止无限递归调用导致的展开爆炸。定位用 repo+ref+path，让复用能跨仓库、能钉版本（@v1、@SHA），和 action 的版本管理一致。

### 四、关联与陷阱

- 钉 ref 到 SHA 比钉 tag 安全（同 action，详见篇 10）。
- 被调用方的 outputs 必须在 `on.workflow_call.outputs` 显式声明才能被 caller 读。

## 11.3 跨边界的上下文传递：一张全表

**这个机制解决的问题**：搞清楚 caller 的哪些上下文能到 callee、怎么到。

这是本章的核心。下表把每种上下文跨 workflow_call 边界的行为列全：

| 上下文 | 跨边界行为 | 含义 |
|---|---|---|
| `github` | **恒为 caller 的** | callee 里读 `github.*` 拿到的是调用方的事件信息；callee 不知道自己被哪个 ref 引用 |
| 顶层 `env` | **不透传** | caller 在 workflow 级定义的 env，callee 完全读不到 |
| `inputs` | 经 `with:` 显式传 | 这是给 callee 传数据的唯一正道 |
| `secrets` | `inherit` 全传，或逐个显式传，**仅一层** | A→B→C 链中，C 拿不到 A 的 secret，除非 B 再显式传 |
| `vars` | 取 **caller 仓库**的 vars | callee 自己仓库的 vars 不生效 |
| `outputs` | callee 经 `on.workflow_call.outputs` 导出，caller 读 | 反向传递 |

```mermaid
flowchart TB
    subgraph CALLER["caller"]
        G1["github: 本次事件"]
        E1["env: FOO=bar"]
        V1["vars: caller 仓库的"]
        S1["secrets: caller 的"]
    end
    subgraph CALLEE["callee（可重用工作流）"]
        G2["github = caller 的（恒等）"]
        E2["env: 读不到 caller 的 FOO"]
        V2["vars = caller 仓库的"]
        S2["secrets: 仅 inherit 或显式传来的"]
        IN2["inputs: caller 经 with 传来的"]
    end
    G1 ==>|恒为 caller| G2
    E1 -. 不透传 .-> E2
    V1 ==>|用 caller 仓库的| V2
    S1 ==>|inherit/显式，一层| S2
    CALLER ==>|with| IN2
```

逐条要点：

**github 恒为 caller**。callee 里的 `github.ref`、`github.sha`、`github.event` 全是调用方那次事件的——callee 看不到"我自己是被哪个 ref 引用的"。要知道 callee 自身的引用信息，用 `github.workflow_ref` 和 `github.workflow_sha`（这两个字段专门提供"正在执行的 workflow 文件的来源"）。

**env 不透传**。caller 在 workflow 顶层定义的 env，callee 一概读不到。要把值传给 callee，只能走 inputs。这是最常被坑的一条——以为 env 像继承一样自动下传。

**secrets 只传一层**。`secrets: inherit` 把 caller 的所有 secrets 传给直接 callee，但**不会自动再往下一层传**。如果 callee 又调了 callee'，要让 callee' 拿到，callee 得再写一次 inherit 或显式传。

**vars 用 caller 仓库的**。callee 里读 `vars.X`，取的是 caller 仓库配置的变量，不是 callee 所在仓库的——跨仓库复用时这点尤其反直觉。

### 设计原因

跨边界默认不透传，是为了**封装的可预测性**。如果 caller 的 env、secrets 全自动流进 callee，那么一个可重用工作流的行为就取决于谁调它、调用方环境里有什么——同一个 callee 在不同 caller 下行为不同，无法复用。要求显式传（inputs、显式 secrets），让 callee 的依赖变成一份明确的接口契约，谁调都一样。github 恒为 caller 是因为执行语义上 callee 就是 caller 这次运行的一部分，事件还是那一个事件。secrets 只传一层是防止 secret 在深层嵌套里无意扩散——每往下传一层都要显式同意。

## 11.4 可重用工作流 vs composite action

**这个区别解决的问题**：该用哪种封装——job 级的可重用工作流，还是 step 级的 composite action。

| 维度 | 可重用工作流 | composite action |
|---|---|---|
| 复用粒度 | 整个 job（可含多 job） | 一组 step |
| 在调用方的位置 | 作为一个 job（`uses:` 在 job 级） | 作为一个 step（`uses:` 在 step 级） |
| 运行环境 | 自己的 runner、自己的 job 上下文 | 与调用它的 job **共享** runner 和文件系统 |
| 能否多 job / 用 matrix | 能 | 不能（它就是 step 集合） |
| secrets 传递 | 经 secrets: inherit/显式 | 不直接接收 secrets，靠 env 传入 |
| 适合 | 封装完整流程（构建+测试+部署） | 封装一段常用 step 序列（装环境+缓存） |

```mermaid
flowchart LR
    subgraph RW["可重用工作流（job 级）"]
        direction TB
        RWJOB["作为独立 job 跑<br/>自己的 runner"]
    end
    subgraph CA["composite action（step 级）"]
        direction TB
        CASTEP["展开成几个 step<br/>共享调用方 job 的 runner"]
    end
```

选择标准：要封装"一整条流程"（多个 job、要 matrix、要独立调度）→ 可重用工作流；要封装"一串常用步骤"（在某个 job 里复用）→ composite action。

### 设计原因

两者粒度不同源于复用的两种需求。有时你想复用"整个部署流程"，它是多 job 的、要独立跑——这是可重用工作流。有时你只想复用"装 Node + 装依赖 + 配缓存"这几步，塞进现有 job 里——这是 composite action。composite 共享调用方 job 的文件系统，因为它本来就是那个 job 的几步；可重用工作流独立 runner，因为它是独立的 job。

### 关联与陷阱

- composite action 拿不到调用方的 secrets 上下文，敏感值要经 `with:`/`env:` 传入（且注意别打进日志）。
- 两者都容易和对方混——记住"job 级用可重用工作流，step 级用 composite"。

## 本章要点收束

- 可重用工作流是 job 级复用（`on: workflow_call`，caller 当一个 job 用）；composite action 是 step 级复用（一组 step 打包）。
- 跨 workflow_call 边界，上下文默认不透传：github 恒为 caller、顶层 env 不透传、vars 取 caller 仓库、secrets 只传一层（inherit 或显式），inputs 是传数据的唯一正道。
- callee 不知道自己被哪个 ref 引用，要用 `github.workflow_ref` / `workflow_sha` 取自身来源。
- secrets `inherit` 只到直接 callee，再往下要重新显式传——防 secret 在嵌套里无意扩散。
- 选型：封装完整流程（多 job/matrix/独立调度）用可重用工作流；封装一串步骤塞进现有 job 用 composite action。

## 高频疑问

**问题 1**：可重用工作流里读 `github.ref` 是被调用方的还是调用方的？
答：调用方的。github 上下文恒为 caller。要拿 callee 自身的引用用 `github.workflow_ref` / `workflow_sha`。详见 11.3。

**问题 2**：caller 设的 env 为什么被调用方读不到？
答：顶层 env 不透传。要传值给 callee 只能走 inputs（`with:`）。详见 11.3。

**问题 3**：secrets: inherit 了，三层嵌套的最里层为什么还是拿不到？
答：inherit 只传一层。每往下一层都要重新 inherit 或显式传。详见 11.3。

**问题 4**：跨仓库复用时，被调用方读 vars 怎么是调用方仓库的值？
答：vars 取 caller 仓库的配置，不是 callee 所在仓库的。详见 11.3。

**问题 5**：该用可重用工作流还是 composite action？
答：复用整条流程（多 job、要 matrix、独立调度）用可重用工作流；复用一串 step 塞进现有 job 用 composite action。详见 11.4。

---

**范围外说明**：可重用工作流嵌套的精确最大层数（以官方 Reusing workflows 文档当期值为准）；composite action 内部再调 action 的细节；可重用工作流与 environment、concurrency 的交互边界。
