# 篇 12　缓存与制品机制

**本章核心问题**：**缓存和制品（artifact）都是"把文件存起来下次用"，到底有什么区别，什么时候用哪个？**

混用这两者是常见错误：用 cache 传构建产物，结果某次缓存被逐出，部署拿到空文件；用 artifact 当依赖缓存，结果每次都全量上传下载，慢且占额度。它们的本质不同——cache 是"可丢失的加速层"，artifact 是"有保证的交付物"。本章讲清两者的机制、各自的边界，以及 cache 一个容易被忽略的安全特性：分支作用域。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| cache 的 key / restore-keys 怎么匹配 | 12.2 |
| 缓存为什么别的分支读不到 | 12.2 |
| 缓存怎么被逐出 | 12.2 |
| artifact 怎么跨 job / 跨 run 传 | 12.3 |
| artifact 保留多久 | 12.3 |
| cache 和 artifact 到底用哪个 | 12.4 |

## 12.1 基础概念

### 12.1.1 缓存（cache）

缓存是"把不常变的东西存起来加速下次"——典型是依赖包目录（node_modules、~/.m2）。下次 job 跑时，如果缓存命中就直接还原，省去重新下载安装。缓存的核心特征：**可以丢失**。缓存没命中、被逐出了，job 照样能跑，只是慢一点重新装一遍。

### 12.1.2 制品（artifact）

artifact 是 workflow 主动产出、要保留下来的文件——构建出的二进制、测试报告、部署包。它的核心特征：**有保留保证**。在保留期内，artifact 一定能被下载到，不会无故消失。

### 12.1.3 概念关系图

```mermaid
flowchart TB
    subgraph CACHE["cache：加速层"]
        C1["key 命中 → 还原依赖"]
        C2["未命中 → 重新装（照样能跑）"]
        C3["可被逐出"]
    end
    subgraph ART["artifact：交付物"]
        A1["上传产出文件"]
        A2["保留期内保证可下载"]
        A3["跨 job / 跨 run 取用"]
    end
```

读图指引：左右两栏就是 cache 和 artifact 的性格写照——cache 那栏的关键词是"命中/未命中/可被逐出"（丢了能扛），artifact 那栏是"保留期内保证可下载"（丢了要命）。记住这一栏对一栏的反差，12.4 的选型判据"丢了 job 还能不能跑"就是从这里来的。

## 12.2 缓存：key 匹配与分支作用域

**这个机制解决的问题**：把依赖、构建中间产物存起来，让后续运行跳过重复下载/编译。

### 一、定义与语法

```yaml
steps:
  - uses: actions/cache@v4
    with:
      path: ~/.npm
      key: npm-${{ hashFiles('package-lock.json') }}
      restore-keys: |
        npm-
```

来源：[Caching dependencies to speed up workflows](https://docs.github.com/en/actions/how-tos/manage-workflow-runs-and-deployments/manage-workflow-runs/cache-dependencies)。

### 二、运行机制

**key 精确匹配，restore-keys 前缀回退**：

```mermaid
flowchart TD
    START["job 开始，查缓存"] --> EXACT{key 精确命中?}
    EXACT -->|是| HIT["还原该缓存（hit）"]
    EXACT -->|否| PREFIX{restore-keys 前缀匹配?}
    PREFIX -->|有| PARTIAL["还原最近的前缀匹配缓存（partial hit）"]
    PREFIX -->|无| MISS["未命中，job 照常跑"]
    HIT --> RUN[执行]
    PARTIAL --> RUN
    MISS --> RUN
    RUN --> SAVE{key 在本次未命中?}
    SAVE -->|是| WRITE["job 成功结束时，<br/>用 key 保存新缓存"]
```

- key 用 `hashFiles(lock 文件)` 是标准做法——锁文件变了 key 就变，自动失效旧缓存。
- restore-keys 提供前缀回退：精确 key 没命中时，用 `npm-` 前缀找最近的一个缓存还原，至少不用从零装。
- 缓存在 job 成功结束、且该 key 之前不存在时写入。

**分支作用域（关键的安全特性）**：

缓存不是仓库级全局共享的，它有分支作用域。一个 feature 分支创建的缓存，**其他 feature 分支读不到**。缓存的可见范围是：当前分支 + base 分支 / 默认分支。

```mermaid
flowchart TB
    DEF["默认分支 main 的缓存"] --> FA["feature-A 能读 main 的缓存"]
    DEF --> FB["feature-B 能读 main 的缓存"]
    FA -.feature-A 自己存的缓存.-> FAX["feature-B 读不到"]
    FB -.feature-B 自己存的缓存.-> FBX["feature-A 读不到"]
```

这是防缓存投毒的安全设计：如果缓存全仓库共享，一个恶意 PR 就能往缓存里塞被污染的依赖，毒害其他所有分支的构建。分支作用域把缓存隔离开，PR 分支的缓存影响不到主干。

**逐出**：缓存有总容量上限（仓库级），超出后按最久未使用逐出；缓存有未访问的过期时限，长期不用会被清。这就是"缓存可能丢失"的来源——任何依赖缓存一定存在的逻辑都是错的。

### 三、设计原因

key 精确匹配 + restore-keys 前缀回退，是"理想命中"与"次优命中"的两级策略：锁文件没变就完全命中，变了就退而用旧缓存做增量。分支作用域是安全压倒便利的取舍——全局共享缓存更省，但开了缓存投毒的口子；隔离到分支牺牲一点复用率，换来 PR 无法污染主干。容量上限与逐出是成本控制，代价是缓存不保证持久——这正是它和 artifact 的根本分界。

### 四、关联与陷阱

- 别用 cache 传构建产物——缓存可能被逐出，下游拿到空。产物用 artifact。
- key 不带 lock 文件 hash → 依赖更新了缓存还用旧的，构建出错。
- PR 分支跑得到主干缓存，但存的缓存留不给别的 PR——别指望跨 PR 共享。

## 12.3 制品：跨 job 与跨 run 传递

**这个机制解决的问题**：把 workflow 产出的文件保留下来，供后续 job、其他 run、或人工下载。

### 一、定义与语法

```yaml
# 上传
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/
# 另一个 job 下载
- uses: actions/download-artifact@v4
  with:
    name: build-output
```

来源：[Storing and sharing data from a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs-and-deployments/manage-workflow-runs/store-and-share-data)。

### 二、运行机制

```mermaid
flowchart LR
    J1["build job<br/>upload-artifact"] -->|存到 run 级存储| STORE[(artifact 存储)]
    STORE -->|同 run 内| J2["deploy job<br/>download-artifact"]
    STORE -->|跨 run，经 API| OTHER["其他 run / workflow_run 下游"]
    STORE -->|保留期内| HUMAN["人工从 UI 下载"]
```

- **跨 job**：build job 上传，deploy job（同一 run）下载——这是 job 间传文件的标准方式（job 不共享文件系统，篇 1）。
- **跨 run**：通过 API 或 workflow_run 的 `artifacts_url` 取上游 run 的 artifact——fork PR 安全模式靠这条（篇 4、篇 10）。
- **保留期**：artifact 有保留期（默认 90 天，可调），保留期内保证可下载，过期清除。
- **保证可下载**：与 cache 不同，artifact 在保留期内不会被逐出——这是"交付物"和"加速层"的本质差异。

### 三、设计原因

artifact 的核心承诺是"保留期内一定在"——因为它存的是交付物（要部署的包、要归档的报告），丢了就出问题。所以它不像 cache 那样可被逐出，代价是占用计费存储、有明确保留期。跨 run 取用经 API 而非共享文件系统，是因为 run 之间天然隔离，必须显式下载——这也保证了 fork PR 场景下产物交接是受控的。

### 四、关联与陷阱

- artifact 不是缓存——每次都实打实上传下载，别拿它当依赖缓存（慢且占额度）。
- 保留期默认 90 天，重要产物要归档到外部存储，别只靠 artifact。
- 上传的 artifact 会占用存储计费——大文件、高频构建注意额度。

## 12.4 cache 还是 artifact：一表定夺

**这个区别解决的问题**：面对"要把文件存下来"的需求，选对工具。

| 维度 | cache | artifact |
|---|---|---|
| 本质 | 加速层 | 交付物 |
| 能否丢失 | 能（逐出、过期） | 保留期内不能 |
| 典型内容 | 依赖包、编译中间产物 | 构建产物、测试报告、部署包 |
| 命中机制 | key + restore-keys | 按 name 下载 |
| 作用域 | 当前分支 + base/默认分支 | run 级，可跨 run 取 |
| 不存在时 | job 照样跑（重新装） | 下游拿不到，出错 |
| 选它当 | "省时间，丢了也行" | "必须拿到，不能丢" |

一句话判别：**这东西丢了 job 还能不能正常跑？能 → cache；不能 → artifact。** 依赖缓存丢了无非重装一遍，用 cache；构建产物丢了部署就拿不到东西，用 artifact。

### 设计原因

把"加速"和"交付"做成两套机制，是因为两者对"持久性"的要求相反。加速层要的是省成本，所以允许逐出、不保证持久；交付物要的是可靠，所以保留期内保证存在、不可逐出。硬塞进一套机制必然两头不讨好——要么交付物会丢，要么加速层占满存储。分成两套，各自优化各自的目标。

### 关联与陷阱

- 最常见的错配：cache 传产物（会丢）、artifact 做缓存（慢）。按"丢了能不能跑"判别。
- fork PR 安全模式里，跨 run 传产物用 artifact（篇 4、篇 10），不用 cache。

## 本章要点收束

- cache 是可丢失的加速层，artifact 是保留期内保证可下载的交付物——这是两者的根本区别。
- cache 用 key 精确匹配 + restore-keys 前缀回退；key 常用 `hashFiles(lock 文件)` 自动失效。
- cache 有分支作用域：当前分支 + base/默认分支可见，PR 分支间互相隔离——这是防缓存投毒的安全设计。
- cache 会因容量上限和过期被逐出，任何"依赖缓存一定在"的逻辑都是错的。
- artifact 跨 job（job 不共享文件系统时传文件）、跨 run（经 API，fork PR 安全模式用）传递，默认保留 90 天。
- 选型判据：丢了 job 还能跑用 cache，丢了就出错用 artifact。

## 高频疑问

**问题 1**：cache 和 artifact 到底用哪个？
答：丢了 job 还能正常跑（重装一遍）用 cache；丢了下游就拿不到、会出错用 artifact。详见 12.4。

**问题 2**：别的 feature 分支为什么读不到我存的缓存？
答：cache 有分支作用域，可见范围是当前分支 + base/默认分支，PR 分支间隔离——这是防缓存投毒。详见 12.2。

**问题 3**：缓存有时命中有时不命中？
答：缓存会因容量上限和长期未访问被逐出，本就不保证持久。所以 job 不能依赖缓存一定在。详见 12.2。

**问题 4**：用 cache 传了构建产物，下游有时拿到空？
答：cache 可能被逐出，不该用来传产物。产物用 artifact（保留期内保证在）。详见 12.4。

**问题 5**：artifact 能当依赖缓存用吗？
答：能但不该——它每次实打实上传下载，慢且占存储额度。依赖缓存用 cache。详见 12.3、12.4。

**问题 6**：artifact 存了一段时间不见了？
答：artifact 默认保留 90 天，过期清除。重要产物要归档到外部存储。详见 12.3。

---

**范围外说明**：cache 总容量上限与未访问过期的精确数值（以官方文档当期值为准）；artifact 保留期的组织/仓库级配置；跨仓库共享 cache 的高级用法。
