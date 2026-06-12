# C1–C4　CI 基础 / 缓存提速 / 制品发布 / 多环境部署

每个案例的 YAML 都可直接复制。占位符用尖括号 `<...>` 标出，集中在拆解里说明。

---

## C1　CI 基础

### C1-1　给 PR 跑构建和测试

**适用场景**：向主干提 PR 时自动构建、测试。最基础的 CI，几乎所有项目都需要。不适用于需要 secrets 的场景（fork PR 拿不到，见 C5-4）。

**完整配置**（Node 项目）：

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read          # 最小权限：只读代码足够
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

**逐块拆解**：

- `on` 同时订阅 push 到 main 和 PR 到 main。push 限定 `branches: [main]` 避免功能分支推送也触发（呼应 3.3 的双跑问题）。
- `permissions: contents: read` 把 token 收敛到只读——跑测试不需要写权限（原理见 5.7、10.2）。
- checkout 拉代码，setup-node 装 Node，`npm ci` 按 lockfile 精确安装，`npm test` 跑测试。任一 step 非 0 退出则 job 失败（原理见 8.2）。

**安全要点**：显式写 `permissions` 是好习惯——不写则用仓库默认，可能过宽。只读是 CI 的安全基线。

**常见错误**：

```yaml
# 错误：不限定 branches，功能分支每次 push 都跑，PR 时又跑一遍，双倍消耗
on: [push, pull_request]
# 正确：push 限定到主干
on:
  push:
    branches: [main]
  pull_request:
```

**变体**：Python 换 `setup-python` + `pip install`；Go 换 `setup-go` + `go test ./...`。

### C1-2　多操作系统、多版本矩阵测试

**适用场景**：库或工具需要保证多个 OS、多个语言版本下都能跑。

**完整配置**：

```yaml
name: Matrix CI
on: [pull_request]
permissions:
  contents: read
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false        # 看全所有组合的失败，不要一个挂了全取消
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm test
```

**逐块拆解**：

- `matrix` 展开 3 OS × 3 版本 = 9 个独立 job 并行（原理见 6.3）。每个组合是独立机器。
- `runs-on: ${{ matrix.os }}` 让每个组合跑在对应系统上。
- `fail-fast: false` 关掉"一个失败取消全组"——调试时要看清所有组合的失败（原理见 6.4）。生产可去掉这行（默认 true）省钱。

**安全要点**：同 C1-1，最小权限只读。

**常见错误**：组合数失控。`4 OS × 5 版本 × 3 数据库 = 60` 个 job，账单和排队都爆炸。控制在 20 个组合内，必要时用 exclude 删掉不需要的（见 6.3）。

**变体**：用 `include` 给某个组合加实验性版本；用 `exclude` 删掉已知不兼容的组合。

---

## C2　缓存与提速

### C2-1　缓存依赖加速安装

**适用场景**：每次 CI 都重装依赖很慢。缓存依赖目录，命中时秒级恢复。

**完整配置**：

```yaml
name: CI with cache
on: [pull_request]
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
          cache: 'npm'        # setup-node 内置缓存，按 package-lock.json 自动管理
      - run: npm ci
      - run: npm test
```

**逐块拆解**：

- `cache: 'npm'` 让 setup-node 自动缓存 npm 全局缓存目录，缓存 key 基于 lockfile 哈希——lockfile 不变就命中，变了就重建（原理见 12 章 cache 的 key/restore-keys）。
- 这是最省事的写法。需要更精细控制时用独立的 `actions/cache`。

**安全要点**：缓存有分支作用域——功能分支的缓存别的功能分支读不到，防缓存投毒（原理见 12 章）。不要缓存含密内容。

**常见错误**：手动 `actions/cache` 时 key 不含 lockfile 哈希，导致依赖更新了还用旧缓存。key 一定要带依赖清单的哈希。

**变体**：用独立 cache action 缓存构建产物（如 `~/.gradle`、`target/`），key 用 `hashFiles('**/*.gradle')` 之类。

### C2-2　monorepo 只跑改动的部分

**适用场景**：大仓库含多个项目，只想在某项目改动时跑它的 CI。

**完整配置**：

```yaml
name: Service A CI
on:
  pull_request:
    paths:
      - 'services/a/**'
      - '.github/workflows/service-a.yml'
permissions:
  contents: read
jobs:
  test-a:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: cd services/a && npm ci && npm test
  # 占位 job：被 paths 跳过时，让 required check 仍能满足
  required-check:
    if: always()
    needs: test-a
    runs-on: ubuntu-latest
    steps:
      - run: |
          if [ "${{ needs.test-a.result }}" = "failure" ]; then exit 1; fi
```

**逐块拆解**：

- `paths` 让只有 `services/a/` 下的改动才触发（原理见 3.7，注意 PR 用三点比较算变更集）。
- 把 workflow 文件本身加进 paths——改 CI 配置也要触发。
- `required-check` job 用 `if: always()` 兜底：被 paths 跳过时，分支保护的 required check 不会卡在 Pending（呼应 3.5、3.7 的占位 workflow 解法）。

**安全要点**：无特殊。

**常见错误**：只配 paths 不配占位 job，结果文档改动的 PR 被 required check 永久卡住合不了（原理见 3.7 的 fail-closed）。

**变体**：用 `dorny/paths-filter` 做更复杂的"按变更动态决定跑哪些 job"。

### C2-3　PR 新 push 取消旧 CI

**适用场景**：连续往 PR 推提交时，旧的 CI 还在跑，浪费算力且结果已过时。

**完整配置**：

```yaml
name: CI
on: [pull_request]
concurrency:
  group: ci-${{ github.head_ref }}    # 按 PR 来源分支分组
  cancel-in-progress: true            # 新的来了取消旧的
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

- `concurrency.group` 用 `github.head_ref`（PR 来源分支名）分组——同一个 PR 的多次提交归一组（原理见 6.5）。
- `cancel-in-progress: true`：新提交进来，取消正在跑的旧 CI，只跑最新的。CI 场景的标准配法。

**安全要点**：group 表达式不能用 secrets（编排期字段，见 5.3）。

**常见错误**：部署 job 也用 `cancel-in-progress: true`——可能取消进行到一半的部署，留下不一致状态。部署用排队（`false`），见 6.5 与 C4。

**变体**：workflow 级 concurrency 锁整个 run；用 `github.workflow` 加进 group 避免不同 workflow 互相取消。

---

## C3　制品与发布

### C3-1　把构建产物传给下一个 job

**适用场景**：build job 产出二进制，deploy job 要用——但它们在不同机器上。

**完整配置**：

```yaml
name: Build and Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - run: ./deploy.sh dist/
```

**逐块拆解**：

- build 用 upload-artifact 把 `dist/` 存起来，deploy 用 download-artifact 取回（原理见 12 章 artifact）。
- `needs: build` 既保证 deploy 在 build 之后，又是数据依赖的前提（原理见 6.2）。
- 跨 job 传文件必须用 artifact，不能用 GITHUB_ENV/OUTPUT（那些只在 job 内、且只适合小值，见 9.4、12 章）。

**安全要点**：artifact 在仓库协作者间可见——不要往里放 secret。

**常见错误**：试图用 job output 传文件内容——output 是小值通道，大文件用 artifact。

**变体**：artifact 设 `retention-days` 控制保留期省存储。

### C3-2　打 tag 自动发 release

**适用场景**：推送版本 tag 时自动创建 GitHub Release 并附产物。

**完整配置**：

```yaml
name: Release
on:
  push:
    tags: ['v*']            # 只在推 v 开头的 tag 时触发
permissions:
  contents: write          # 创建 release 需要写权限
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build && tar -czf dist.tar.gz dist/
      - uses: softprops/action-gh-release@v2
        with:
          files: dist.tar.gz
```

**逐块拆解**：

- `on.push.tags: ['v*']` 只在 tag 推送时触发——注意这会关闭分支 push 触发（原理见 3.6 的"只写一族即关闭另一族"）。
- `permissions: contents: write`——创建 release 要写权限，这里显式提权（原理见 10.2 整组替换：只给需要的）。
- gh-release action 用 GITHUB_TOKEN 自动创建 release，附上产物。

**安全要点**：`contents: write` 是写权限，确认 workflow 内容可信再用。第三方 action 建议钉 SHA（见 C5-3）。

**常见错误**：以为 `tags` 是"额外增加 tag 触发"，结果日常 push 全不跑了（见 3.6）。发布与 CI 分成两个 workflow 文件。

**变体**：用 `generate_release_notes: true` 自动生成发布说明。

### C3-3　构建并推送 Docker 镜像

**适用场景**：把应用打成 Docker 镜像推到镜像仓库。

**完整配置**（推到 GitHub Container Registry）：

```yaml
name: Docker
on:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write          # 推 GHCR 需要 packages 写权限
jobs:
  build-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

**逐块拆解**：

- `permissions: packages: write` 提权到能推镜像，其余仍 none（整组替换，见 10.2）。
- login-action 用自动的 GITHUB_TOKEN 登录 GHCR——不需要额外配密钥。
- build-push-action 构建并推送。

**安全要点**：用 GITHUB_TOKEN 而非长期密钥登录 GHCR——一 job 一铸、用完失效（见 10.2）。推第三方仓库（Docker Hub）才需要配 secret。

**常见错误**：忘了 `packages: write`，登录或推送失败。

**变体**：用 `docker/metadata-action` 自动按 tag、分支、SHA 生成镜像标签。

---

## C4　多环境部署

### C4-1　staging/production 分环境部署带审批

**适用场景**：部署要分阶段——先 staging 自动部署，production 需人工批准。

**完整配置**：

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging          # 关联 staging 环境
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh staging
  deploy-production:
    needs: deploy-staging          # staging 成功后才轮到 production
    runs-on: ubuntu-latest
    environment: production        # production 环境配了必需审批
    concurrency:
      group: deploy-production
      cancel-in-progress: false    # 部署排队，绝不取消进行中的
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh production
```

**逐块拆解**：

- 两个 job 串行：`needs: deploy-staging` 让 production 等 staging 成功（原理见 6.2）。
- `environment: production` 关联到配了必需审批人的环境——production job 会停在 waiting 状态等批准（原理见 6.6、篇 1 状态机的 waiting）。审批规则在仓库 Settings 配，不在 YAML。
- production 的 concurrency 用 `cancel-in-progress: false`——部署绝不能中途取消，新的排队等待（原理见 6.5）。

**安全要点**：把生产密钥挂在 production environment 上，只有声明该环境的 job 能读到——secret 分级的核心（见 10 章、6.6）。environment 还可限定"只有 main 分支能部署生产"。

**常见错误**：部署 job 用 `cancel-in-progress: true`，导致新提交取消进行中的生产部署，留下半完成状态。部署一律用排队。

**变体**：production environment 配 wait timer 留叫停窗口；配 deployment branches 限制只有 main 能部署。

---

下一部分是 C5（安全可信配置）到 C8（监控排错），以及附录。
