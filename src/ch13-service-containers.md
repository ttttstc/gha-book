# 篇 13　服务容器：job 旁的附属服务

**本章核心问题**：**集成测试要连 Postgres、Redis，怎么让这些服务随 job 自动起、随 job 自动灭？为什么连接地址有时是 `localhost`、有时是服务名？**

服务容器（service container）把"测试依赖的后端服务"做成 job 的附属容器，由平台随 job 生命周期托管。它解决集成测试的老问题：测试需要一个真实数据库，但你不想在 runner 上手动装、手动起、手动清。

**本章定义索引**

| 想查 | 节号 |
|---|---|
| 服务容器是什么、和 job 容器什么关系 | 13.1 |
| 从启动到销毁的完整时序 | 13.2 |
| step 用什么地址连服务（两种网络模式）| 13.3 |
| 健康检查怎么配、平台等不等就绪 | 13.4 |
| `services` 完整语法与字段 | 13.5 |
| Postgres + Redis 完整可运行示例 | 13.6 |
| 常见陷阱（连不上、端口、私有镜像）| 13.7 |

前置依赖：篇 7（Runner 派发协议与执行环境）、篇 8（Step 执行）。本章是"job 执行环境"在附属服务方向的展开——服务容器跑在哪、谁来清理，根子都在篇 7 的托管 runner 模型。

## 13.1 基础概念

### 13.1.1 什么是服务容器

服务容器是声明在 `jobs.<job_id>.services` 下的一组 Docker 容器，在 job 开始执行前由 runner 启动、在 job 结束后由 runner 停止并移除。它们与 job 的 step 共享同一次 job 的生命周期，典型用途是为测试提供数据库（Postgres、MySQL）、缓存（Redis、Memcached）、消息队列等后端依赖。

服务容器必须是容器镜像——它不是"在 runner 上装一个 Postgres 进程"，而是"给平台一个镜像，由它替你起一个容器"。镜像来自 Docker Hub 或其他 registry，私有镜像通过 `credentials` 提供拉取凭据。

一条关键边界：**服务容器依赖 runner 上的 Docker**。GitHub 托管的 Ubuntu runner 开箱即用；Windows 与 macOS 托管 runner 不提供这种开箱即用的服务容器支持；self-hosted runner 需自行安装并运行 Docker。换言之，服务容器在实践中是 Linux runner 的能力。

### 13.1.2 服务容器 vs job 容器

这两个概念都涉及"容器"，但角色不同，是本章第一个要分清的地方：

| 维度 | job 容器（`jobs.<id>.container`）| 服务容器（`jobs.<id>.services`）|
|---|---|---|
| 角色 | job 的 step 在它里面执行 | job 旁边的附属服务，step 连它 |
| 数量 | 每 job 至多一个 | 每 job 可多个（一个数据库 + 一个缓存）|
| 里面跑的进程 | 你的 step（run 脚本 / action）| 服务自身（postgres 守护进程等）|
| 是否必需 | 可选；不配则 step 直接在 runner 宿主机上跑 | 可选；按测试需要配 |

关键联动：**有没有配 job 容器，决定了 step 用什么地址连服务容器**。这是 13.3 的核心，也是"为什么有时 localhost、有时服务名"的根源。

### 13.1.3 概念关系图

```mermaid
flowchart TB
    RUNNER["runner（篇 7）"]
    subgraph JOB["一个 job 的生命周期内"]
        direction TB
        NET["job 专属 Docker 网络"]
        STEP["step 执行体<br/>run 脚本 / action"]
        SVC1["服务容器 postgres"]
        SVC2["服务容器 redis"]
        STEP -->|连接| SVC1
        STEP -->|连接| SVC2
        SVC1 -.->|同网络| NET
        SVC2 -.->|同网络| NET
        STEP -.->|同网络| NET
    end
    RUNNER -->|job 开始时启动| SVC1
    RUNNER -->|job 开始时启动| SVC2
    RUNNER -->|job 结束时整体销毁| JOB
```

读图指引：抓三点——①服务容器和 step 在同一次 job 内、同一个 Docker 网络里；②启动与销毁都由 runner 按 job 边界托管，你不写任何清理逻辑；③step 与服务之间是"连接"关系，连接地址取决于 step 跑在哪（见 13.3）。

## 13.2 基础执行链路：从启动到销毁

服务容器的完整时序，从 job 拿到 runner 那一刻开始：

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub 服务端
    participant RN as Runner
    participant SVC as 服务容器
    participant ST as step 执行体
    GH-->>RN: 派发 job（含 services 定义，篇 7）
    RN->>SVC: 按 image 拉镜像、创建专属网络
    RN->>SVC: 启动服务容器，应用 ports / env / options
    loop 健康检查（若配了 --health-cmd）
        RN->>SVC: 执行 health-cmd
        SVC-->>RN: 健康 / 未就绪
    end
    Note over RN,SVC: 健康检查通过前，step 不开始
    RN->>ST: 启动 step
    ST->>SVC: 连接服务（localhost 或 服务名，见 13.3）
    ST-->>RN: step 结束
    RN->>SVC: 停止并移除服务容器、删除网络
    RN-->>GH: 上报 job 结论
```

读图指引：①第 5–8 步的健康检查是"step 不会连到一个还没起好的数据库"的保证，但仅在配了健康检查时成立（13.4）；②服务容器在第一个 step 之前就已启动，不是"用到时才起"；③销毁发生在 job 结束，与 step 成败无关——失败的 job 同样会清理服务容器。

## 13.3 网络拓扑：step 用什么地址连服务

这是服务容器最易踩坑的地方。**step 跑在哪，决定连接地址的形式**，分两种情况：

| job 配置 | step 运行位置 | 连服务的地址 | 端口要求 |
|---|---|---|---|
| 配了 `container:` | job 容器内 | `服务名:容器端口`（如 `postgres:5432`）| 无需 `ports` 映射，Docker 网络内端口直达 |
| 没配 `container:` | runner 宿主机 | `localhost:宿主端口`（如 `localhost:5432`）| 必须用 `ports` 把容器端口映射到宿主 |

原因在 Docker 网络模型：

- **job 跑在容器里**：runner 把 job 容器和服务容器接到同一个用户自定义 Docker 网络。这种网络支持按容器名做 DNS 解析，所以 step 用服务名当 hostname、直接连容器端口，不需要端口映射。
- **job 跑在 runner 宿主机上**：step 进程不在那个 Docker 网络里，无法用服务名解析。只能让服务容器把端口映射到宿主机（`ports: 5432:5432`），step 通过 `localhost` 加映射后的宿主端口访问。

两种情况的拓扑对照：

```mermaid
flowchart LR
    subgraph A["情况一：job 配了 container"]
        direction LR
        JC["job 容器<br/>step 在此"] -->|"postgres:5432"| PGA["postgres 容器"]
    end
    subgraph B["情况二：job 在 runner 宿主机"]
        direction LR
        HOST["runner 宿主机<br/>step 在此"] -->|"localhost:5432"| MAP["宿主端口 5432"]
        MAP -->|ports 映射| PGB["postgres 容器"]
    end
```

读图指引：只看一个判断点——你的 job 有没有 `container:`。有就用服务名连、不必映射端口；没有就用 `localhost` 连、且服务必须写 `ports`。把这两种情况记反，是"测试连不上数据库"的头号原因。

## 13.4 健康检查：让 step 等到服务就绪

服务容器启动不等于服务就绪。Postgres 容器进程起来了，但数据库可能还在初始化，此时 step 连过去会被拒。健康检查让平台"等服务真正能用了再跑 step"。

健康检查通过 service 的 `options` 传给 Docker：

```yaml
services:
  postgres:
    image: postgres:16
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

运行机制：

- 配了 `--health-cmd` 时，runner 反复执行该命令，直到判定健康才开始跑 step；健康检查耗时计入 job 时长。
- 没配 `--health-cmd`、且镜像自身没有 `HEALTHCHECK` 指令时，runner 不等待——服务容器一启动就放行 step。这种情况下若服务初始化慢，第一个 step 可能连不上，需要在 step 里自己重试。
- 健康判定的阈值（间隔、超时、重试次数）由 `--health-interval`、`--health-timeout`、`--health-retries` 决定；官方示例普遍把它们显式写出，不依赖隐式默认。

各服务的健康命令不同：Postgres 用 `pg_isready`，MySQL 用 `mysqladmin ping`，Redis 用 `redis-cli ping`。

## 13.5 `jobs.<job_id>.services`：定义与语法

**这个定义解决的问题**：声明 job 需要哪些附属服务，以及它们的镜像、端口、环境与健康检查。

### 一、定义与语法

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:                 # 服务名；在容器型 job 中同时是 hostname
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432           # 宿主:容器；宿主机型 job 必需
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
```

来源：[Workflow syntax § jobs.<job_id>.services](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idservices)。

字段速览：

| 字段 | 作用 |
|---|---|
| `image` | 服务镜像（必填）；如 `postgres:16`、`redis:7` |
| `credentials` | 拉取私有镜像的 `username` / `password` |
| `env` | 注入服务容器的环境变量（如 `POSTGRES_PASSWORD`）|
| `ports` | 端口映射数组；宿主机型 job 必需 |
| `volumes` | 卷挂载，格式 `源:目标` |
| `options` | 传给 `docker create` 的额外参数，健康检查 `--health-*` 在此 |

### 二、运行机制

**生命周期等于 job 生命周期**：服务容器在 job 第一个 step 前启动、在 job 结束后销毁，不跨 job、不跨 run 复用。需要把数据带到下一个 job，用 artifact（篇 12），不要指望服务容器留存状态。

**`ports` 的两种写法**：

- `5432:5432`——固定映射到宿主同名端口，step 连 `localhost:5432`。
- 只写 `5432`——映射到一个随机宿主端口，避免端口冲突；step 用 `${{ job.services.postgres.ports['5432'] }}` 取实际宿主端口再连。

**`job.services.<id>` 上下文**：运行期可读每个服务的 `id`、`network`、`ports` 等信息，随机端口场景靠它取值。

### 三、设计原因

把后端依赖做成"平台托管的容器"，而不是"runner 预装的服务"，与篇 7 托管 runner"每 job 新机器、用完即弃"的哲学一致：服务版本由 workflow 显式声明（`postgres:16` 写在 YAML 里），不依赖 runner 镜像里恰好装了哪个版本；隔离由容器保证，job 之间不会串数据；清理由平台按 job 边界负责，作者不写任何 teardown。代价是只能跑容器化的服务、且依赖 runner 的 Docker（13.1.1 的边界即由此而来）。

### 四、场景速查

| 需求 | 推荐配置 |
|---|---|
| 测试连 Postgres（job 在宿主机）| `services.postgres` + `ports: [5432:5432]`，连 `localhost:5432` |
| 测试连 Redis（job 在宿主机）| `services.redis` + `ports: [6379:6379]`，连 `localhost:6379` |
| job 本身在容器里跑 | services 不写 `ports`，step 连 `postgres:5432` |
| 多个测试 job 并行怕端口冲突 | `ports: ['5432']` 随机映射 + 读 `job.services.*.ports` |
| 服务初始化慢导致首个 step 连不上 | 配 `--health-cmd` 让平台等就绪 |

## 13.6 完整示例：Postgres + Redis + 迁移 + 测试

job 不配 `container:`，step 在 runner 宿主机上跑，因此服务写 `ports` 映射、step 用 `localhost` 连：

```yaml
name: integration-test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: <DB_PASSWORD>      # 见占位说明
          POSTGRES_DB: appdb
        ports:
          - 5432:5432                            # 宿主机型 job 必须映射
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgres://app:<DB_PASSWORD>@localhost:5432/appdb
      REDIS_URL: redis://localhost:6379
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - name: 数据库迁移
        run: npm run migrate                     # 读 DATABASE_URL，连 localhost:5432
      - name: 跑集成测试
        run: npm test                            # 同时用 Postgres 与 Redis
```

占位说明：`<DB_PASSWORD>` 为测试库口令，可直接用字面量（测试库非生产数据）或引 `${{ secrets.TEST_DB_PASSWORD }}`。

逐块拆解：

- `services.postgres` / `services.redis`：声明两个附属服务，平台在 step 前启动、job 后销毁（原理见 13.2）。
- `ports: [5432:5432]` / `[6379:6379]`：宿主机型 job 必须映射，step 才能用 `localhost` 连（13.3）。
- `options: --health-cmd ...`：让平台等到 Postgres、Redis 真正就绪再跑迁移与测试，避免首个 step 连接被拒（13.4）。
- job 级 `env.DATABASE_URL` / `REDIS_URL`：把连接串集中成环境变量，迁移与测试两个 step 共用（环境协议见篇 9）。

## 13.7 关联与陷阱

- 与 13.3 的网络模式：**连不上数据库**九成是 localhost 与服务名用反——先确认 job 有没有 `container:`。
- 与篇 10 安全：fork 来源的 PR 拿不到 secrets，因此用 `credentials` 拉私有镜像的服务容器在 fork PR 中会失败；fork PR 的集成测试应使用公开镜像。
- 与篇 12 制品：服务容器不跨 job 留存数据，跨 job 传数据用 artifact，不要把状态寄存在服务容器里。
- 与 13.1.1 的边界：Windows / macOS 托管 runner 不提供开箱即用的服务容器，跨平台矩阵里把集成测试限定在 Linux runner。

## 本章要点收束

- 服务容器是 job 级附属容器，随 job 启停、由 runner 托管清理，专为集成测试提供数据库、缓存等后端依赖。
- 连接地址取决于 step 跑在哪：job 容器内用 `服务名:容器端口`、不必映射；runner 宿主机上用 `localhost:宿主端口`、必须写 `ports`。
- 健康检查（`--health-cmd` 等）让平台等服务就绪再跑 step；不配则不等待，慢启动服务需 step 内自行重试。
- 服务容器依赖 Docker，是 Linux runner 的能力；不跨 job 留存状态。

## 高频疑问

**问题 1**：step 连数据库报 connection refused，配置看着没错？
答：先看 job 有没有 `container:`。宿主机型 job 必须用 `localhost:映射端口` 且服务写了 `ports`；容器型 job 用 `服务名:容器端口`。两者记反就连不上。详见 13.3。

**问题 2**：第一个 step 偶发连不上、重跑就好？
答：服务还没就绪 step 就开始了。配 `--health-cmd`（Postgres 用 `pg_isready`、Redis 用 `redis-cli ping`）让平台等就绪。详见 13.4。

**问题 3**：服务容器能在 Windows runner 上用吗？
答：不能开箱即用。服务容器依赖 runner 的 Docker，实践中是 Linux runner 的能力。跨平台矩阵把集成测试限定在 Ubuntu。详见 13.1.1。

**问题 4**：上一个 job 写进数据库的数据，下一个 job 读不到？
答：服务容器不跨 job 留存，每个 job 是全新实例。跨 job 传数据用 artifact（篇 12），或在同一 job 内完成依赖链。详见 13.5。

---

**范围外说明**：本章不覆盖 Windows / macOS runner 上自行安装 Docker 后的服务容器用法；不覆盖 MinIO、Elasticsearch、RabbitMQ 等具体服务的镜像参数细节（按本章网络与健康检查的通用模型类推即可，具体环境变量查各镜像官方文档）；不覆盖服务容器的 `volumes` 持久化高级用法。
