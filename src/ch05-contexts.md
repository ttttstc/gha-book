# 篇　5　Run 初始化、作用域与上下文体系

**本章核心问题**：**为什么 `secrets` 能写进 step 的 env，却不能写进 `runs-on`？**

这个问题看似刁钻，却是理解 GitHub Actions 表达式系统的钥匙。答案不在"哪个字段允许哪个上下文"的清单里，而在一个更底层的事实——`${{ }}` 不是到处可用的字符串替换，它是绑定在**求值时刻**上的访问机制。

同一个 `${{ secrets.TOKEN }}`，写在 `runs-on` 里求值会失败，写在 `run` 里求值会成功，差别只是这两处的求值发生在不同的时刻、在不同的机器上。把"时刻"这条主线抓住，本章所有规则都顺理成章。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| 表达式什么时候、在哪台机器上求值 | 5.2 |
| 12 个上下文各是什么、何时就绪 | 5.4 |
| vars / env / inputs / secrets / outputs 怎么区分 | 5.5 |
| 同一个 github.ref 在不同事件下取什么值 | 5.6 |
| secrets 不能用在哪些字段 | 5.3 |
| env / permissions 的覆盖规则 | 5.7 |
| 哪个字段能用哪些上下文 | 5.8 |

## 5.1 基础概念

### 5.1.1 表达式

表达式是 `${{ }}` 包裹的一小段求值逻辑。它能引用上下文、调用内置函数、做比较和逻辑运算：

```yaml
if: ${{ github.ref == 'refs/heads/main' && needs.build.result == 'success' }}
```

在大多数 YAML 值位置，`${{ }}` 可以省略外层包裹（`if:` 后直接写表达式），但在字符串拼接、需要消除歧义时仍要显式写出。

### 5.1.2 上下文

上下文是一组结构化只读数据对象，是表达式能访问的全部信息来源。GitHub Actions 提供 12 个上下文：github、env、vars、secrets、inputs、job、jobs、steps、runner、strategy、matrix、needs。每个上下文是一个对象，用点号取属性：`github.actor`、`runner.os`、`steps.build.outputs.id`。

引用不存在的属性，求值结果是空字符串，不报错——这个"静默返回空"的特性是大量"我的变量怎么是空的"问题的根源。

### 5.1.3 求值的两个时刻

一次 run 里，表达式不是一次性全部求值的。它分两个时刻：

- **编排期**：GitHub 服务端创建 run、决定每个 job 去哪台机器、给什么权限的阶段。此时还没有任何 runner，没有 step 输出，secrets 也还没发出去。
- **运行期**：job 已经派发到 runner、step 正在执行的阶段。此时机器、环境、上游结果、secrets 全部就位。

一个字段属于哪个时刻，由"它的值必须在何时确定"决定。`runs-on` 决定 job 去哪台机器——必须在派发前定，属编排期；`run` 是机器上要执行的脚本——机器都有了才谈得上跑，属运行期。

### 5.1.4 作用域

env、defaults、permissions 这三个配置可以写在 workflow、job、step 三个层级，内层覆盖外层。这套层级关系是 5.7 节的主题。

### 5.1.5 概念关系图

![图 5-1](pic/ch05-contexts/fig-01.png)

读图指引：左边 12 个上下文按"何时就绪"分两拨，右边字段按"何时求值"分两拨。一个表达式能不能用，就看这两拨在时间上对不对得上——编排期的字段去引用运行期才就绪的上下文（比如 `runs-on` 引用 `secrets`），必然落空。这是全章的总纲。

## 5.2 一次 run 的初始化：表达式在哪里、什么时候求值

把序章那张全生命周期时序图聚焦到表达式求值这一段，能清楚看到 `${{ }}` 在两个时刻、两台主体之间是怎么被处理的。官方文档对这个过程有一句直白的描述：if 判断由 GitHub Actions 处理，结果为真时 job 才被派发到 runner；job 到了 runner 之后，step 才执行、才引用 runner 上的 `$GITHUB_REF`。这句话就是下面这张图的文字版。

![图 5-2](pic/ch05-contexts/fig-02.png)

这张图解释了本章开头的问题。`runs-on` 在第 2 步求值——那一刻 secrets 还在服务端的保险箱里，根本没发往任何地方，所以 `runs-on: ${{ secrets.X }}` 拿不到值。`run` 在派发之后求值——secrets 已经随凭据包到了 runner，所以 `run: deploy --token ${{ secrets.X }}` 能拿到值。

同一份 `${{ secrets.X }}`，命运由它所在字段的求值时刻决定。记住这条，后面 5.3、5.8 两节的所有限制都不必死背。

## 5.3 secrets 为什么进不了调度类字段

把 secrets 能用和不能用的字段并排放，规律一眼可见。

| secrets 不可用 | secrets 可用 |
|---|---|
| `runs-on` | step 的 `run` |
| job 级 `if` | step 的 `with` |
| `strategy` / `matrix` | step / job 的 `env` |
| `concurrency` | `container` 的镜像凭据 |
| `environment` 名 | job 的 `services` 凭据 |

左列全是编排期字段，右列全是运行期字段。这不是巧合，是 5.2 那张图的直接推论：secrets 在 job 派发后才注入 runner，编排期根本不存在 secrets 这份数据，引用它只能得到空。

但"时序上拿不到"只是表面原因，底下还有一层安全设计。编排类字段的求值结果会变成**可旁路观测的元数据**——runs-on 的标签名会出现在调度日志里，concurrency 的组名会出现在并发面板上，matrix 的维度值会出现在 job 名称上。如果允许 secret 流进这些字段，等于把 secret 拼进了平台到处展示的元数据。把 secret 的注入时刻死死推到"job 落到哪台机器、以什么身份运行都已确定之后"，就堵死了这条泄露通道。

需要"根据某个 secret 是否存在来决定走不走某条分支"时，标准做法是中转：

```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    outputs:
      has_token: ${{ steps.probe.outputs.has_token }}
    steps:
      - id: probe
        env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}    # 运行期，secrets 可用
        run: echo "has_token=${TOKEN:+true}" >> "$GITHUB_OUTPUT"
  deploy:
    needs: check
    if: needs.check.outputs.has_token == 'true'  # 编排期，但读的是普通 output 不是 secret
    runs-on: ubuntu-latest
    steps: ...
```

在运行期的 step 里读 secret、把"有没有"这个布尔结果写进 output，再让下游 job 的 if 去判断这个 output。secret 本身从不进入编排类字段，规避了限制。

## 5.4 12 个上下文：来源、就绪时刻、作用范围

下表把 12 个上下文一次说清。"就绪时刻"列尤其重要——它决定了某个上下文能不能用在某个字段里。

| 上下文 | 数据来源 | 就绪时刻 | 作用范围 | 关键点 |
|---|---|---|---|---|
| `github` | 事件 payload + 平台元数据 | 编排期即全量 | 整个 run 恒定 | 取值随事件类型大变（5.6）；含 `github.token` |
| `vars` | 仓库 / 组织 / 环境配置变量 | 编排期 | 全 run | 明文；同名优先级 环境 > 仓库 > 组织 |
| `secrets` | 平台加密存储 + 自动的 GITHUB_TOKEN | 派发后注入 runner | 运行类字段 | 加密、日志打码；调度类字段不可用（5.3） |
| `inputs` | workflow_call / workflow_dispatch 传参 | 编排期 | 本 run | 保留类型（boolean/number 不退化成字符串） |
| `env` | workflow/job/step 的 env: + 运行时 GITHUB_ENV | 运行期 | 仅声明的作用域内可见（workflow 级覆盖整 run、job 级仅本 job、step 级仅本 step） | **job 级 if 里读不到**——见下方说明 |
| `job` | 当前 job 运行态（status、container、services） | 运行期 | 本 job | |
| `jobs` | reusable workflow 的对外 outputs 汇总 | 上游完成后 | 仅 workflow_call 出口 | 只在 on.workflow_call.outputs 处可用 |
| `steps` | 已完成 step 的 outputs / outcome / conclusion | 运行期逐步填充 | 本 job | 需 step 有 id |
| `runner` | 执行机信息（os / arch / temp / debug） | 运行期 | 本 job | runner.os 是跨平台脚本的常用判断 |
| `strategy` | fail-fast / max-parallel / job-index / job-total | 编排期 | 本 job | |
| `matrix` | 当前组合的各维取值 | 编排期（展开时） | 本 job 实例 | 每个组合一个独立 job |
| `needs` | 上游 job 的 result / outputs | 上游完成后 | 有依赖边才可见 | 不声明 needs 就拿不到 |

最容易栽的一条：**env 上下文在 job 级 if 里读不到**。job 级 if 在编排期求值，而 env 要到运行期才注入进程环境，时序对不上。想在 job 级 if 里判断一个值，用 vars、inputs 或 github，不要用 env。

## 5.5 vars、env、inputs、secrets、outputs：五个"变量"的区别

这五个东西都像"变量"，行为却各不相同。混用是配置错误的最大单一来源。下表把它们摊开对比。

| 维度 | vars | env | inputs | secrets | outputs |
|---|---|---|---|---|---|
| 定义位置 | 平台 Settings（仓库/组织/环境） | YAML 的 env: 或运行时写 GITHUB_ENV | 调用方的 with: 或 dispatch 表单 | 平台 Settings（同 vars 三级） | step/job 内显式写出 |
| 进入方式 | 自动可引用 | 按作用域注入进程环境 | 显式声明 + 显式传入 | 显式引用才出现在该处 | 写 `$GITHUB_OUTPUT` 文件 |
| 加密 | 否（明文） | 否 | 否 | 是（存储加密 + 日志打码） | 否 |
| 不改代码能改值 | 能（平台改） | 不能（改 YAML；GITHUB_ENV 是运行时） | 调用方改 | 能（平台改） | — |
| 跨 step | 能 | env: 按作用域；GITHUB_ENV 下一 step 起 | 能 | 能 | 经 steps.<id>.outputs |
| 跨 job | 能 | 不能 | 能 | 能 | 经 job outputs + needs |
| 跨 workflow_call 边界 | 取 caller 仓库的 vars | workflow 级 env 不透传 | 显式传递的唯一正道 | inherit 或逐个显式，仅一层 | 经 on.workflow_call.outputs |
| 典型用途 | 非密配置（环境名、开关） | 进程环境（PATH、构建参数） | 参数化复用 | 凭据 | step/job 间传结果 |

一句话判别：

- 要加密 → **secrets**
- 平台改、不动代码 → **vars**
- 调用方逐次给 → **inputs**
- 进程要直接读 `$VAR` → **env**
- 执行过程产出的结果 → **outputs**

env 和 vars 最易混。它们服务两个不同的世界：env 服务"进程环境"这一 Unix 原语，脚本里 `$VAR` 直接读；vars 服务"平台配置面"，不改代码就能改值、还能分环境覆盖。把两者合并必然牺牲其一——要么改配置必须改代码，要么所有平台变量都污染进程环境。GitHub 选择双轨并存，代价就是这张对比表必须存在。

## 5.6 同一个 github 上下文，不同事件取不同值

github 上下文在每个事件下都全量就绪，但**字段取值随事件大变**。最常被取值差异坑到的是 `github.ref` 和 `github.sha`。

| 事件 | github.ref | github.sha | 说明 |
|---|---|---|---|
| push | refs/heads/分支 | 推送后 commit | 多 commit push 时 sha 取最后一个（payload `after`） |
| pull_request（含 review / review_comment 同族） | refs/pull/N/merge | 预合并提交 | head/base 经 github.event.pull_request.head.sha / base.sha 取 |
| pull_request_target | 默认分支 | 默认分支 head | 锁定默认分支防 fork 提权（详见篇 10） |
| schedule / issue_comment / workflow_run / repository_dispatch | 默认分支 | 默认分支 head | issue_comment 才读默认分支；review / review_comment 属上一行 PR 族 |
| workflow_dispatch | 所选 ref | 所选 ref head | 触发时可在 UI/API 选 ref（前提：workflow 文件须已在默认分支） |
| tag push / release | refs/tags/标签 | tag 指向 commit | 用于发布流水线，定义钉在 tag 时刻的快照 |
| workflow_call 内 | **caller 的取值** | **caller 的取值** | 被调方自身的 ref 要经 github.workflow_ref / workflow_sha 取（详见篇 11） |

pull_request 这一行是高频坑：`github.sha` 是预合并提交，不是 PR 提议方那份代码的 SHA。要 checkout 提议方代码本身，用 `github.event.pull_request.head.sha`（详见篇 3 的 3.10）。

## 5.7 env、defaults、permissions 的作用域与覆盖

这三个配置都能写在 workflow、job、step 三层（permissions 不能写 step 级）。覆盖规则有两种，不能混为一谈。

![图 5-3](pic/ch05-contexts/fig-03.png)

**env 是同名键覆盖、其余继承**。job 级 env 定义了 `FOO`，覆盖 workflow 级的 `FOO`；workflow 级还有个 `BAR` 没被 job 重定义，job 里照样能读到 `BAR`。这是常规的就近覆盖。

**permissions 是整组替换，不是逐键合并**。这点反直觉且影响安全。一旦在 job 级写了 permissions，哪怕只写一行 `contents: read`，这个 job 里**其余所有权限一律归零**——不是"在 workflow 级基础上加一条 read"，而是"丢弃 workflow 级整组、只保留你列出的这些"。

```yaml
permissions:
  contents: read
  pull-requests: write   # workflow 级：两项
jobs:
  build:
    permissions:
      contents: read     # job 级只写一项 → pull-requests 变成 none！
    runs-on: ubuntu-latest
```

上面这个 build job 拿不到 pull-requests 权限——它被整组替换清掉了。想保留就得在 job 级把要的权限全列出来。这个"整组替换"是刻意的最小权限设计：逐键合并会让人以为"我只加了一项"，实际却继承了一堆没意识到的权限；整组替换强迫你把这个 job 需要的全集写明，看得见才管得住。

## 5.8 字段能用哪些上下文：规律比清单更重要

官方的 Context availability 表逐字段列出了可用上下文，内容很长。但与其背表，不如记住一条规律：**字段求值越早，能用的上下文越少；secrets 永远进不了编排期字段**。

下面几个高频字段足以覆盖大部分场景：

| 字段 | 求值时刻 | 能用的上下文要点 |
|---|---|---|
| `jobs.<id>.if` | 编排期 | github、needs、vars、inputs；**无 env、无 secrets、无 steps、无 matrix 结果** |
| `jobs.<id>.runs-on` | 编排期 | github、needs、strategy、matrix、vars、inputs；无 secrets |
| `concurrency` | 编排期 | github、vars、inputs；无 secrets |
| `steps.*.if` | 运行期 | 在上面基础上加 env、steps、job、runner；仍无 secrets |
| `steps.*.run` / `with` / `env` | 运行期 | 几乎全量，含 secrets |

判断一个表达式能不能写在某个字段里，问两个问题：这个字段什么时候求值？我引用的上下文那时候就绪了吗？两个时刻对得上就能用，对不上就是空字符串或报错。完整权威以官方 [Contexts reference 的 Context availability](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#context-availability) 为准。

## 5.9 设计原因

**两阶段求值**。把"决定在哪跑、给什么权限"和"实际执行"在时序上彻底分开，是整套设计的轴心。编排期的输出（机器标签、并发组、矩阵维度）是平台要拿去调度、展示、审计的元数据；运行期才碰得到的 secrets 绝不能流进这层元数据。两阶段不是为了限制用户，是为了让"调度决策"和"敏感数据"物理隔离。代价是用户得理解"字段有求值时刻"这件事——本章存在的理由。

**可用性用白名单而非黑名单**。没列进官方表的字段一律不支持表达式，新增字段默认关闭。和 secrets 调度期禁入同源，都是 fail-closed：宁可少给能力，不可默认放开一个没评估过安全影响的口子。

**env 与 vars 双轨**。env 锚定 Unix 进程环境模型，vars 锚定平台配置面。两个不同的抽象层，硬合并会两头不讨好。保留双轨，把区分的认知成本用一张对比表（5.5）承接。

**permissions 整组替换**。最小权限的工程化保障。逐键合并对安全是慢性毒药——继承来的权限看不见、也就管不住。整组替换把"这个 job 要什么"逼成一份显式清单。

## 5.10 关联与陷阱

- **job 级 if 引用 env 恒空**：env 运行期才就绪，job if 编排期求值。改用 vars / inputs / github。
- **`if: secrets.X != ''` 不工作**：secrets 进不了 if。用 5.3 的 output 中转模式。
- **permissions 写一项丢一片**：job 级 permissions 整组替换，要的权限全列出来。
- **github.sha 在 PR 下不是 head**：是预合并提交；要 head 用 `github.event.pull_request.head.sha`。
- **引用拼错属性静默返回空**：`${{ steps.bild.outputs.x }}`（build 拼错）不报错，只给空字符串——查"变量为空"先查拼写和 id。

## 5.11 实现机制解析：上下文与两阶段求值

从实现方看，本章的"求值时机"不是一个比喻——它对应两个物理上分离的求值器。把这两个求值器、它们各自能看见的上下文、以及之间的快照传递讲清楚，整套上下文系统的行为就有了实现层的解释。仍区分两类信息：**可观测行为**与**实现取舍**。

![图 5-4](pic/ch05-contexts/fig-04.png)

读图指引：两个求值器分处两侧——服务端编排期求值器管 runs-on、if、strategy、concurrency、environment、container；Runner 运行期求值器管 run、with、env、name、step 级 if。中间一道上下文可用性白名单（没列入即不可用），secrets 绝不进编排期、只随凭据包在 Runner 侧注入。

**一、两个求值器、两个时机。** 编排期求值在服务端、运行期求值在 runner——这是可观测的：runs-on、job 级 if 在 runner 分配前就已决出结果（不满足的 job 直接 skipped、不占机器），而 run、step 级 if 要到 step 执行时才生效。实现上据此切成两个求值器：服务端求值器处理 runs-on、if、strategy、concurrency、environment、container；runner 求值器处理 run、with、env、name、step 级 if。一个字段归哪个求值器，由"它的值必须在何时确定"决定。

**二、上下文可用性是一张白名单。** 哪个字段在哪个时机能访问哪些上下文，实现上应做成一张显式白名单、而非反向黑名单。可观测行为是 fail-closed：没列入的组合一律按不可用处理（求值得空或报错），新增字段默认关闭。这条与 secrets 的调度期禁用同源——宁可少给，不可默认放开一个没评估过安全影响的口子。

**三、secrets 的注入时机是安全红线。** 编排期求值器**绝不能**看见 secrets。原因是可观测的：编排期字段的求值结果会变成可旁路观测的元数据——runs-on 的标签进调度日志、concurrency 组名进并发面板、matrix 维度值进 job 名。实现上必须把 secrets 的注入推迟到"job 落到哪台机器、以什么身份运行都已确定之后"，只随凭据包下发到 runner 侧求值器。这正是"secrets 不能写在 runs-on 里"的机制根因。

**四、上下文快照随 job 派发。** 服务端为每个 job 实例构建一份上下文快照——github（本次事件全量）、该实例的 matrix 取值、已完成上游的 needs 结果与 outputs、选定的 vars——连同凭据包一起下发。runner 侧求值器以这份快照为基底，再在执行中逐步填充运行期才有的 steps、job、runner 上下文。这一层要维护的状态，就是"每个 job 实例一份快照"。

**五、跨 workflow_call 边界的求值归属。** 可重用工作流里 github 上下文恒为 caller——这是可观测行为。机制上把 callee 当作 caller 这次运行的一部分来求值：事件还是那一个事件，所以 github 不换；要让 callee 知道自身来源，单独提供 workflow_ref / workflow_sha 两个字段指向 callee 文件本身（详见 11.3、14.3）。

**六、求值器本身有开源参照。** 运行期求值器有官方开源依据——actions/runner 仓库内含表达式求值的实现（函数、上下文访问、类型规则都在其中），是理解运行期求值最直接的参照。编排期求值器属服务端闭源部分，但其外部行为（哪些字段、能访问哪些上下文）由官方 Context availability 文档给定，按那张表实现即可。

**归纳：上下文系统在实现上要维护的状态**——两个求值器（按求值时机分派字段）、一张上下文可用性白名单、每个 job 实例一份上下文快照、secrets 推迟到 runner 侧注入。把 secrets 注入时机这条守住，整个安全模型的"调度决策与敏感数据物理隔离"就立住了。

## 本章要点收束

- 上下文系统在实现上是两个求值器（服务端编排期、runner 运行期）＋ 一张可用性白名单 ＋ 每个 job 一份上下文快照 ＋ secrets 推迟到 runner 注入（5.11）。
- `${{ }}` 的可用性由求值时刻决定，不是一张要背的清单。问两件事：字段何时求值、上下文何时就绪。
- 编排期（服务端，定机器/权限）与运行期（runner，跑 step）是表达式系统的分水岭。secrets 在派发后才注入，所以进不了任何编排期字段。
- 12 个上下文按就绪时刻分两拨：github/vars/secrets/inputs/strategy/matrix 编排期可用，env/job/steps/runner/needs 运行期才填充。
- vars/env/inputs/secrets/outputs 五者的判别：加密用 secrets，平台改用 vars，调用方给用 inputs，进程读用 env，产出用 outputs。
- permissions 在 job 级是整组替换，写一项等于把其余权限清零——这是最小权限的强制手段。

## 高频疑问

**问题 1**：cron 或 branches 为什么不能用 `${{ }}` 动态生成？
答：`on:` 比编排期还早，那一刻 run 都不存在，没有任何上下文可消费。动态调度走外部系统 + repository_dispatch。详见 3.3 与 4.5。

**问题 2**：`if: secrets.DEPLOY_KEY != ''` 报错或恒假？
答：secrets 进不了 job 级 if 这类编排期字段。用前置 step 读 secret、写 output，下游 if 判 output。详见 5.3。

**问题 3**：vars、env、inputs、secrets 到底用哪个？
答：5.5 表一句话——加密 secrets、平台改 vars、调用方给 inputs、进程读 env、产出 outputs。

**问题 4**：job 级 if 里 env 读不到？
答：env 运行期才就绪，job if 编排期求值，时序对不上。改用 vars / inputs / github。详见 5.4。

**问题 5**：permissions 只写了 `contents: read`，怎么连别的权限都没了？
答：job/workflow 级 permissions 是整组替换，未列出的全归 none。要保留就全列出来。详见 5.7。

**问题 6**：dispatch 的 boolean 输入判断恒为假？
答：`github.event.inputs.*` 一律字符串，`== true` 永远不成立。用 `inputs.*`，它保留布尔类型。详见 4.4 与 5.4。

---

**范围外说明**：本章不逐个详解表达式内置函数（contains / hashFiles / fromJSON 等——在各自使用处讲解）；不复制官方 Context availability 全表（以官方页为权威）；不覆盖 GitHub Enterprise Server 差异。
