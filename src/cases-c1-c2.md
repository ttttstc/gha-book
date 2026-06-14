# C1–C2　CI 基础 / 缓存与提速

每个案例的 YAML 都可直接复制，不省略任何必需行。占位符用尖括号 `<...>` 标出，在拆解里集中说明。每个案例固定六段：适用判断 → 完整配置 → 逐块拆解 → 优秀实践与反模式 → 常见坑 → 对应原理。本章案例的官方出处统一沉淀在第一部分对应节，由每案末尾的对应原理一行给入口，正文不逐句堆链接。

---

## C1　CI 基础

### C1-1　给 PR 跑构建和测试

**适用判断**：向主干提 PR、或推送到主干时，自动构建并测试。这是最基础的 CI，几乎所有项目都需要。**不适用**：需要 secrets 的端到端测试（fork PR 读不到 secrets，见 C5-4）；要覆盖多操作系统或多语言版本（用矩阵，见 C1-2）。

**完整配置**（Node 项目）：

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read                      # 最小权限：跑测试只需读代码
concurrency:
  group: ci-${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: true            # 同一 PR 连续 push 时取消旧跑
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15               # 防卡死，远小于默认 360 分钟
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm                  # 按 package-lock.json 自动缓存
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm run build --if-present
      - run: npm test
```

**逐块拆解**：

- `on` 同时订阅 push 到 main 与 PR 到 main，两者分工不同：PR 到 main 是"合并前在预合并提交上拦一道"——跑的是 head 与 base 试合并后的树，测的是"合并后的样子"而非 head 本身；push 到 main 是"真合进主干后再跑一遍"，兜住那些绕过 PR 直推的提交。push 显式限定 `branches: [main]`，是为了不让功能分支的每次 push 也触发——否则功能分支推一次、提 PR 又一次，同一份代码白跑两遍（呼应 3.3 的双跑问题）。
- `permissions: contents: read` 把这个 workflow 的 GITHUB_TOKEN 收敛为只读。要紧的是它**整组替换**：只要写了 `permissions`，没列出的权限一律变 none，而不是在仓库默认值上叠加（原理见 5.7、10.2）。跑测试只需读代码，只读就够；真要写（发 release、推包）再在那个 job 单独提权，不要在顶层放宽。
- `concurrency` 按"workflow 名 + PR 来源分支"组成并发组键，`cancel-in-progress: true` 让同一 PR 的新 push 自动取消还在跑的旧 run、只留最新一次，省算力也更快出结果（原理见 6.5）。键里 `github.head_ref || github.ref` 是为兼容两类事件：PR 事件有 `head_ref`（来源分支名），push 事件没有、退回用 `github.ref`；不拼上 `github.workflow` 的话，别的 workflow 撞上同名组会误取消本 run。
- `timeout-minutes: 15` 给 job 设硬上限。不写就用默认 360 分钟——一个卡死的 step（等输入、死循环、网络挂起）能白占 runner 六小时、烧光额度（原理见篇 8）。按项目实际耗时设个略有余量的值即可。
- 末尾几个 step 是 CI 主体：`cache: npm` 让 setup-node 按 lockfile 哈希缓存 npm 下载目录，命中就秒级还原（原理见篇 12）；`npm ci` 按 `package-lock.json` 精确安装（不同于 `npm install` 可能解析出新版本），保证每次环境一致、可复现；`npm run lint`/`build` 带 `--if-present`，让没有这两个脚本的项目自动跳过而非报错。任一 step 以非零码退出，job 即失败、后续默认 step 跳过（原理见篇 8）。

**优秀实践与反模式**：

- 实践：显式声明 `permissions`、`timeout-minutes`、`concurrency` 三件套，是任何长期维护的 CI 的基线，缺一个都会在某天出问题（权限过宽、job 卡死、跑队堆积）。
- 实践（可重用性）：把随仓库/团队变化的非敏感值外置到平台 `vars`，写成 `node-version: ${{ vars.NODE_VERSION || '20' }}`——多仓库共用同一份 CI 时，各自在仓库 Settings 配 `NODE_VERSION` 即可，不必改 workflow；若连结构都相同，进一步抽成可重用工作流（见 C6-2）。
- 反模式：`on: [push, pull_request]` 不限 `branches`——功能分支每次 push 都跑、PR 时再跑一遍，双倍消耗，且功能分支的 push 跑往往没意义。
- 反模式：用 `npm install` 而非 `npm ci`——前者可能按 `package.json` 的范围解析出与 lockfile 不同的版本，CI 不可复现。

**常见坑**：

- 不写 `concurrency`：连续 push 时旧跑不取消，排一长串过时的 run，既慢又费。
- 把 `secrets` 用在需要 fork PR 也能跑的测试里：fork PR 读不到 secrets，测试在外部贡献者的 PR 上必失败（见 C5-4 的安全分流）。

**对应原理**：3.3（push/PR 双跑）、5.7 与 10.2（permissions 整组替换）、6.5（concurrency）、篇 8（退出码与 timeout）、篇 12（依赖缓存）。

### C1-2　多操作系统、多版本矩阵测试

**适用判断**：库、CLI 工具、SDK 这类需要保证在多个 OS、多个语言版本下都能跑的项目。**不适用**：只部署到单一已知环境的应用服务（矩阵只会徒增消耗）；组合数会爆炸的场景（先收敛维度，见下方常见坑）。

**完整配置**：

```yaml
name: Matrix CI
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ${{ matrix.os }}
    timeout-minutes: 20
    strategy:
      fail-fast: false                # 调试期：看全所有组合的失败
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [18, 20, 22]
        exclude:
          - os: macos-latest
            node: 18                  # 该组合已不需要覆盖
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm test
```

**逐块拆解**：

- `strategy.matrix` 声明 `os`(3 个值) 与 `node`(3 个值) 两维，平台先算笛卡尔积得 9 个组合，再应用 `exclude` 删掉 `macos+18` 这一个，最终展开成 8 个 job 实例并行（原理见 6.3）。这 8 个是**完全独立**的 job——各自一台机器、各自的环境与缓存，互不共享状态。展开发生在 run 创建时、派发之前，所以 8 个实例的名字（如 `test (ubuntu-latest, 20)`）一开始就全列在 run 页面上。
- `runs-on: ${{ matrix.os }}` 把每个实例落到它那一维指定的系统，`node-version: ${{ matrix.node }}` 注入它的版本号。matrix 的取值在编排期就已确定，所以能用在 `runs-on` 这种编排期字段里（不像 secrets 要等运行期才注入）。
- `fail-fast: false` 关掉默认的"任一组合失败就立即取消同组其余进行中/排队的实例"。调试兼容性时这很关键——你要一次看清"哪些平台/版本挂了、哪些过了"，而不是第一个失败就掐断、只看到一半信息（原理见 6.4）。稳定后可删掉这行回到默认 `true`，让公共失败尽早止损省钱。
- `exclude` 在笛卡尔积之上做减法，删掉不需覆盖的组合（这里假定 macOS 上不再支持 Node 18）。它与 `include`（做加法：追加新组合、或给已有组合补字段）配合，顺序是"先排除后包含"，能精确表达"几乎所有组合，但去掉这两个、再单独加一个特例"（原理见 6.3）。

**优秀实践与反模式**：

- 实践：调试矩阵问题时用 `fail-fast: false` 看全失败；稳定后可去掉该行（默认 `true`），让公共失败尽早止损省钱。
- 实践：用 `include` 给个别组合追加变量（如标记 `experimental: true` 后配合 `continue-on-error`），用 `exclude` 删已知不兼容组合，精确描述"几乎所有组合，但去掉这两个"。
- 实践（可重用性）：把支持矩阵外置到 `vars`（如 `NODE_VERSIONS = '[18,20,22]'`），写成 `node: ${{ fromJSON(vars.NODE_VERSIONS) }}`——组织统一调整支持版本时只改一处。
- 反模式：维度无节制相乘。`4 OS × 5 版本 × 3 数据库 = 60` 个 job，排队和账单都失控；矩阵单次最多 256 个实例，超过直接报错（见 6.3）。

**常见坑**：

- 组合数失控：把覆盖维度控制在必要范围（多数兼容性需求在单矩阵 20 个组合内即可覆盖），用 `exclude` 砍掉低价值组合。
- 误以为 `fail-fast: false` 是默认值：它默认 `true`，不写就是"一个挂全组取消"，调试时常因此看不全失败原因。

**对应原理**：6.3（matrix 展开与 include/exclude）、6.4（fail-fast 与 max-parallel）。

---

## C2　缓存与提速

### C2-1　缓存依赖加速安装

**适用判断**：每次 CI 都重新下载安装依赖很慢。缓存依赖，命中时秒级恢复。**不适用**：依赖极少或安装极快的项目（缓存的存取开销可能得不偿失）；含敏感内容的目录（缓存不放密）。

**完整配置**：

```yaml
name: CI with cache
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm                  # 最省事：按 package-lock.json 自动管理缓存
      - run: npm ci
      - run: npm test
```

**逐块拆解**：

- `cache: npm` 是 setup-node 内置的缓存开关，它替你完成几件事：定位 npm 的下载缓存目录、用 `package-lock.json` 哈希算出 cache key、job 开始时尝试恢复、结束时按需保存（原理见篇 12 的 key 与 restore-keys）。lockfile 没变就命中、秒级还原；一升级依赖、哈希变了、key 不命中，就重新下载并存一份新缓存。
- 它缓存的是 npm 的**下载缓存**（`~/.npm`）而非 `node_modules`，所以恢复后仍要跑 `npm ci`，只是 ci 能直接用本地缓存的包、省掉网络下载——这也是它与"直接缓存 node_modules"（见 C2-4）的分别。
- 内置缓存最省事、最不易出错：key 由 action 替你绑定到 lockfile，不会出现"依赖更新了还命中旧缓存"。要缓存非依赖目录（构建产物、`~/.gradle`、`target/`）时，才上独立的 `actions/cache` 自己管 key（见 C2-4）。

**优秀实践与反模式**：

- 实践：能用 setup-* 内置缓存就别手写——它已经把 key 绑定到 lockfile，最不容易出"依赖更新了还用旧缓存"的错。
- 反模式：缓存里塞 secret 或带凭据的配置文件。缓存可被同仓协作者通过 PR 读取，等于泄露。

**常见坑**：

- 手写缓存时 key 不含 lockfile 哈希：依赖升级后仍命中旧缓存，装的是过期依赖。key 一定要带依赖清单的哈希（见 C2-4）。

**对应原理**：篇 12（cache 的 key、restore-keys 与分支作用域）。

### C2-2　monorepo 按变更动态编排

**适用判断**：一个仓库里有多个相互独立的服务/包，只想在某个服务改动时跑它的 CI，并让分支保护的 required check 在"什么都没改"时也能通过。**不适用**：服务之间强耦合、必须整体测试的仓库；改动检测规则会频繁变动、维护成本高于收益的小仓库。

**完整配置**：

```yaml
name: Monorepo CI
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: monoci-${{ github.head_ref }}
  cancel-in-progress: true
jobs:
  changes:                            # 第一步：算出本次 PR 改了哪些服务
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.filter.outputs.changes }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            api: 'services/api/**'
            web: 'services/web/**'
            worker: 'services/worker/**'
  test:                               # 第二步：只对改动的服务展开矩阵
    needs: changes
    if: needs.changes.outputs.services != '[]'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.changes.outputs.services) }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: services/${{ matrix.service }}/package-lock.json
      - run: npm ci
        working-directory: services/${{ matrix.service }}
      - run: npm test
        working-directory: services/${{ matrix.service }}
  ci-required:                        # 第三步：恒定汇总闸，给分支保护一个稳定的 check
    needs: test
    if: always()
    runs-on: ubuntu-latest
    steps:
      - run: |
          result="${{ needs.test.result }}"
          if [ "$result" = "failure" ] || [ "$result" = "cancelled" ]; then
            echo "有服务测试未通过"; exit 1
          fi
          echo "改动服务全部通过，或本次无改动"
```

**逐块拆解**：

- 流程分三段，对应"先算改了啥、再只测改的、最后给个稳定的合并闸"。`changes` job 用 `dorny/paths-filter@v3` 把 PR 的变更文件按 `filters:` 声明的路径归类，它的 `changes` 输出是"命中了的过滤器名"的 JSON 数组（如 `["api","web"]`），再经 job 级 `outputs:` 暴露给下游（原理见 6.2 的 needs 数据通道、篇 9 的 outputs 导出）。paths-filter 在 PR 上按三点比较算变更集，与 `on.pull_request.paths` 同义（见 3.7）。
- `test` job 用 `fromJSON(needs.changes.outputs.services)` 把那串 JSON 数组喂给 `matrix.service`——matrix 不支持写表达式生成组合，但能吃现成的 JSON 数组，这就是"动态矩阵"（原理见 6.3）。`if: needs.changes.outputs.services != '[]'` 让"什么都没改"时整段 test 跳过、不占机器；`cache-dependency-path` 把每个实例的缓存 key 绑到它那个服务的 lockfile，各服务缓存互不串味；`working-directory` 让命令在对应服务目录下执行。
- `ci-required` 用 `if: always()` 恒定运行，是这套方案的关键：把**它**（而非会被跳过的 `test`）设为分支保护的 required check。test 全跳过时它的 result 是 `skipped`，闸只在 `failure`/`cancelled` 退非零、其余放行——于是"没改任何服务的 PR"也能合并，解开了 paths 过滤下 required check 永远卡 Pending 的死结（呼应 3.5、3.7 的占位策略）。

**优秀实践与反模式**：

- 实践：required check 指向恒定运行的汇总 job，而不是会被 paths/矩阵跳过的具体 job。这是 monorepo 与 required check 共存的唯一稳妥解。
- 实践：把 workflow 文件自身的路径（`.github/workflows/**`）也纳入某个过滤器或单独触发，改 CI 配置时才不会被漏跑。
- 反模式：直接把 `test` 设为 required check。某服务没改时 test 被跳过、check 永远 Pending，PR 卡住合不了（见 3.7 的 fail-closed）。

**常见坑**：

- `fromJSON` 接到空数组仍展开出 0 个 job，下游 `needs: test` 在"全跳过"时 result 为 `skipped`——汇总闸必须把 `skipped` 当通过，只在 `failure`/`cancelled` 时退非零。
- paths-filter 在 PR 上按三点比较算变更集（与 base 的 merge-base 比），与 `on.pull_request.paths` 的语义一致（见 3.7）。

**对应原理**：3.5 与 3.7（paths 过滤、required check 占位）、6.2（needs 数据通道）、6.3（动态矩阵）、篇 9（job outputs 导出）。

### C2-3　PR 新 push 取消旧 CI

**适用判断**：连续往 PR 推提交时，旧的 CI 还在跑，既浪费算力、结果又已过时。**不适用**：部署类 job——取消进行中的部署会留下不一致状态（见下方反模式与 C4）。

**完整配置**：

```yaml
name: CI
on:
  pull_request:
    branches: [main]
concurrency:
  group: ci-${{ github.workflow }}-${{ github.head_ref }}   # 按 PR 来源分支分组
  cancel-in-progress: true                                   # 新的来了取消旧的
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
```

**逐块拆解**：

- `concurrency.group` 是并发组的"键"：用 `github.head_ref`（PR 来源分支名）当键，把同一个 PR 的多次 push 归进一组（原理见 6.5）；前面拼 `github.workflow` 是为把不同 workflow 隔开，否则两个 workflow 算出同名组会互相取消。组名大小写不敏感。
- `cancel-in-progress: true`：同组有新成员进来时，取消正在进行的旧 run、新的接替。对 PR CI 正合适——连推三次，前两次结果已过时、没必要跑完。设 `false`（默认）则相反：新的排队等旧的跑完。CI 用取消、部署用排队，靠这一个开关区分（部署见 C4）。
- `concurrency` 放顶层表示"整个 run 进同一组"；只想锁某个 job（如部署）就把它写在 job 级。

**优秀实践与反模式**：

- 实践：CI 用取消（`true`），部署用排队（`false`）。两类需求方向相反，靠这一个开关区分。
- 反模式：部署 job 也用 `cancel-in-progress: true`——可能取消进行到一半的部署，留下半完成状态（见 C4-1）。

**常见坑**：

- `group` 表达式里用 `secrets`：并发组名是编排期字段，求值时 secrets 尚未注入，会失败（见 5.3）。
- 只用 `github.head_ref` 不加 `github.workflow`：同仓多个 workflow 若恰好组名相同，会相互取消彼此的跑。

**对应原理**：6.5（concurrency 排队与取消）、5.3（编排期字段不能用 secrets）。

### C2-4　显式缓存与命中率排查

**适用判断**：需要缓存 setup-* 内置缓存覆盖不到的目录（如 `node_modules` 本身、构建产物、编译缓存），或要精细控制 key 与回退链。**不适用**：内置缓存已够用的简单依赖场景（见 C2-1，更不易出错）。

**完整配置**：

```yaml
name: CI explicit cache
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: 缓存 node_modules
        id: cache
        uses: actions/cache@v4
        with:
          path: node_modules
          key: node-modules-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
          restore-keys: |
            node-modules-${{ runner.os }}-
      - if: steps.cache.outputs.cache-hit != 'true'
        run: npm ci                   # 仅在精确未命中时才重装
      - run: npm test
```

**逐块拆解**：

- `actions/cache@v4` 显式声明缓存三要素：`path`（缓存哪个目录，这里直接缓存 `node_modules`）、`key`（精确匹配键）、`restore-keys`（回退键）。`key` 由 `runner.os` 加 `package-lock.json` 哈希组成，同系统、依赖未变时精确命中、直接还原。`runner.os` 必须进 key——`node_modules` 含平台相关的原生模块，Linux 的拿到 Windows 上会崩，不同 OS 必须分开缓存。
- `restore-keys` 是前缀回退链：精确 `key` 未命中时（多半是依赖刚升级、哈希变了），平台按前缀找"最近一次同系统的缓存"做近似恢复，捞回大部分没变的依赖，再由 `npm ci` 补齐差异，比从零下载快得多（原理见篇 12 的 restore-keys 链）。
- `id: cache` 配 `steps.cache.outputs.cache-hit` 拿命中结果，它仅在**精确 key** 命中时为 `'true'`、前缀回退不算；据此用 `if: steps.cache.outputs.cache-hit != 'true'` 决定跳过还是执行 `npm ci`——精确命中就完全跳过安装。

**优秀实践与反模式**：

- 实践：key 只放"稳定且能代表缓存内容"的因子（OS + 依赖清单哈希）。命中率高的 key 是稳定的 key。
- 反模式：key 里掺入每次都变的值（`github.sha`、时间戳）——永远 miss，缓存形同虚设。
- 反模式：跨 OS 复用 `node_modules` 缓存——原生模块在另一平台不可用，构建会以诡异方式失败。

**常见坑（命中率排查）**：

- 总是 miss：检查 key 是否含每次变动的因子；改为只含依赖清单哈希。
- 跨分支不命中：缓存有分支作用域——功能分支只能读自己以及 base/默认分支的缓存。让 base 分支先 warm 一次缓存，PR 分支才能回退命中（原理见篇 12 的分支隔离）。
- 偶发不命中：仓库缓存有总容量上限，超出按最近最少使用逐出；缓存条目过大或 key 过多会相互挤占（见篇 12）。

**对应原理**：篇 12（cache 的 key、restore-keys、分支作用域与逐出）。

---

下一部分是 C3（制品与发布）到 C4（多环境部署）。
