# C3–C4　制品发布与版本管理 / 多环境渐进部署

每个案例的 YAML 都可直接复制，不省略任何必需行。占位符用尖括号 `<...>` 标出，在拆解里集中说明。每个案例固定六段：适用判断 → 完整配置 → 逐块拆解 → 优秀实践与反模式 → 常见坑 → 对应原理。本章案例的官方出处统一沉淀在第一部分对应节，由每案末尾的对应原理一行给入口，正文不逐句堆链接。

---

## C3　制品与发布

### C3-1　把构建产物传给下一个 job

**适用判断**：build job 产出二进制，deploy job 要用——但它们在不同机器上。**不适用**：同一 job 内传值（用 step 的 `$GITHUB_OUTPUT`/`$GITHUB_ENV`，见篇 9）；只传少量小文本（用 job outputs，见 6.2）。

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
          retention-days: 7        # 显式控制保留期，省存储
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

- `build` job 用 `actions/upload-artifact@v4` 把 `dist/` 打包存到 run 级存储：`name: dist` 是取件号、`path: dist/` 指定存哪个目录；`deploy` job 用 `download-artifact@v4` 按同一个 `name` 取回到 `path`（原理见篇 12 的 artifact）。
- `needs: build` 一身二职：既保证 deploy 排在 build 成功之后，又是跨 job 取 artifact 的前提——两个 job 在不同机器上，没有依赖边就谈不上先后与传值（原理见 6.2）。
- 跨 job 传**文件**必须走 artifact，不能用 `GITHUB_ENV`/`GITHUB_OUTPUT`——后两者只在 job 内有效、且是小值通道（适合版本号这类短字符串，不适合产物，见 9.4、篇 12）。
- `retention-days: 7` 显式压短保留期：artifact 默认留 90 天，构建中间产物没必要占这么久存储。

**优秀实践与反模式**：

- 实践：临时构建产物设短 `retention-days`；只把下游真正要用的文件打进 artifact，别整目录上传。
- 反模式：用 job output 传文件内容——output 是小值通道，大文件必须走 artifact。
- 反模式：artifact 里夹带 secret 或带凭据的配置——artifact 在仓库协作者间可下载，等于泄露。

**常见坑**：

- upload 与 download 的大版本要配套（都用 `@v4`），v3 与 v4 的存储后端不互通，混用会找不到 artifact。
- 跨 workflow 取 artifact 要带 `run-id` 与 `github-token`（见 C5-4），同 run 内才可直接按 name 取。

**对应原理**：篇 12（artifact 上传下载与保留期）、6.2（needs 的执行与数据依赖）。

### C3-2　打 tag 自动发 release

**适用判断**：推送版本 tag 时自动创建 GitHub Release 并附产物。**不适用**：需要语义化版本推导、自动发布说明的正式发版（用 C3-4）；私有制品分发（推 registry，见 C3-3）。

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

- `on.push.tags: ['v*']` 让 workflow 只在推 `v` 开头的 tag 时触发。要注意：`push` 下写了 `tags` 就**关闭了分支 push 触发**——这是"只写一族即关闭另一族"的语义，日常往分支推不会再跑这个 workflow（原理见 3.6），所以发布与日常 CI 通常分两个文件。
- `permissions: contents: write` 显式提权到可写——创建 release 要写 `contents`。整组替换下只列这一项、其余仍 none，把写权限的暴露面收到最小（原理见 10.2）。
- `softprops/action-gh-release@v2` 用自动注入的 GITHUB_TOKEN 创建 release，`files:` 指定附带上传的产物。第三方 action 握有写权限，建议钉 SHA（见 C5-3）。

**优秀实践与反模式**：

- 实践：发布与日常 CI 拆成两个 workflow 文件——发布文件用 `tags` 触发、CI 文件用 `branches` 触发，各管各的。把两者塞进一个文件、靠 `tags` 触发会让日常 push 全不跑，是配置纠缠的典型来源。
- 实践：第三方 release action 钉到 SHA（见 C5-3），它握有 `contents: write`。
- 反模式：以为 `tags` 是"额外增加 tag 触发"，结果日常 push 全不跑了（见 3.6）。

**常见坑**：

- 漏写 `contents: write`，release 创建失败报权限错。
- tag 族与 branch 族互斥：写了 `tags` 就关闭了 branch push 触发。

**对应原理**：3.6（tags/branches 互斥）、10.2（permissions 整组替换）。

### C3-3　构建并推送 Docker 镜像

**适用判断**：把应用打成 Docker 镜像推到镜像仓库。**不适用**：非容器化交付（用 C3-1/C3-2 的 artifact/release）。

**完整配置**（推到 GitHub Container Registry，标签由 metadata-action 统一生成）：

```yaml
name: Docker
on:
  push:
    branches: [main]
    tags: ['v*.*.*']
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
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}      # 按分支/tag/SHA 自动生成
          labels: ${{ steps.meta.outputs.labels }}
```

**逐块拆解**：

- `on` 同时订阅 push 到 main 与 `v*.*.*` tag，主干推进和正式版发布都触发构建。`permissions: packages: write` 提权到能推镜像到 GHCR，其余仍 none（整组替换，见 10.2）。
- `docker/login-action@v3` 登录镜像仓库：`registry: ghcr.io`、`username: github.actor`、`password: secrets.GITHUB_TOKEN`——用自动注入的 GITHUB_TOKEN 即可，一 job 一铸、用完失效，不必配长期密钥（见 10.2）；推 Docker Hub 等第三方仓库才需另配用户名/令牌 secret。
- `docker/metadata-action@v5` 按分支名、tag、SHA 自动派生镜像标签与 OCI labels，把"标签命名规则"集中到一处，省得每个 workflow 手写一套、还容易写出多分支互相覆盖的 `:latest`。
- `docker/build-push-action@v6` 吃上一步 `steps.meta.outputs` 的 tags/labels，`push: true` 构建后直接推送。

**优秀实践与反模式**：

- 实践：用 metadata-action 统一标签策略，全组织镜像标签一致、可追溯到来源 ref。
- 实践（可重用性）：多个服务的镜像构建流程相同时，抽成可重用工作流（见 C6-2），registry/镜像名等差异走 `inputs` 或 `vars`。
- 反模式：手写固定 `:latest` 标签且多分支共用——分支间互相覆盖，拉到的镜像来源不明。
- 反模式：忘 `packages: write`，登录或推送失败。

**常见坑**：

- 推第三方仓库（Docker Hub 等）不能用 GITHUB_TOKEN，需要配该仓库的用户名与访问令牌 secret；GHCR 才能直接用 GITHUB_TOKEN。

**对应原理**：10.2（permissions 整组替换、GITHUB_TOKEN 一 job 一铸）。

### C3-4　语义化版本与自动发布说明

**适用判断**：正式产品按语义化版本（SemVer）发版，要从 tag 推导版本号、自动生成发布说明、区分正式版与预发布。**不适用**：内部快照/持续交付（直接用分支 + 镜像 SHA 标签，见 C3-3）。

**完整配置**：

```yaml
name: SemVer Release
on:
  push:
    tags: ['v*.*.*']                 # 仅语义化版本 tag，如 v1.4.0、v2.0.0-rc.1
permissions:
  contents: write
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ vars.NODE_VERSION || '20' }}
      - run: npm ci && npm run build
      - name: 打包（版本号取自 tag）
        run: tar -czf "app-${{ github.ref_name }}.tar.gz" dist/
      - uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true                       # 按上一个 tag 以来的 PR 自动生成说明
          prerelease: ${{ contains(github.ref_name, '-') }}  # 含 - 的预发布（如 -rc.1）标为 prerelease
          files: app-${{ github.ref_name }}.tar.gz
```

**逐块拆解**：

- `on.push.tags: ['v*.*.*']` 用三段式过滤只认 SemVer tag（如 `v1.4.0`），把 `v1`、`nightly` 这类非语义化 tag 挡在正式发版流程外。
- `github.ref_name` 在 tag 推送时就是 tag 名——版本号的唯一来源就是这个 tag，打包名 `app-${{ github.ref_name }}.tar.gz` 直接取它，不在代码里另存一份 version 常量（两处各存迟早不一致）。`node-version: ${{ vars.NODE_VERSION || '20' }}` 把构建用的 Node 版本外置到平台 vars，多仓共用时各自配。
- `generate_release_notes: true` 让平台按"上一个 release tag 到本 tag 之间合并的 PR"自动汇总发布说明，省去手写 changelog（依赖 PR 合并历史，直推主干的提交不会进说明）。
- `prerelease: ${{ contains(github.ref_name, '-') }}` 自动判定预发布——SemVer 预发布版带连字符（`v2.0.0-rc.1`），据此标为 prerelease、不污染"最新正式版"；`files:` 指定附带上传的产物。

**优秀实践与反模式**：

- 实践（单一版本来源）：版本号只认 git tag，不在代码里再维护一份 `version` 常量。两处各存一份版本、迟早不一致，是配置地狱的一种——让 CI 从 tag 推导，构建时注入。
- 实践：用 `tags: ['v*.*.*']` 的三段式过滤，避免 `v1`、`nightly` 这类非 SemVer tag 误触发正式发版流程。
- 反模式：手工维护 release notes——容易漏、容易过时，交给 `generate_release_notes`。

**常见坑**：

- 自动发布说明依赖 PR 合并历史：直接 push 到主干、不走 PR 的提交不会出现在说明里。
- `generate_release_notes` 以"上一个 release tag"为起点，第一个 release 因无前序 tag 而只列全部历史。

**对应原理**：3.6（tags 触发与互斥）、10.2（contents: write）。

---

## C4　多环境渐进部署

### C4-1　staging/production 分环境部署带审批

**适用判断**：部署要分阶段——先 staging 自动部署、production 需人工批准。**不适用**：单一环境的简单部署；需要按流量比例灰度、失败自动回滚（用 C4-2）。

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

- 两个 job 靠 `needs: deploy-staging` 串行：production 等 staging 成功才轮到，把"先验证环境、再上生产"固化进依赖边（原理见 6.2）。
- `environment: staging`/`production` 各关联一个平台环境。production 那个配了必需审批人，于是 job 跑到这里先停在 **waiting** 状态等人点批准（原理见 6.6、篇 1 状态机的 waiting）。审批人、可部署分支、wait timer 这些保护规则都在仓库 Settings 的 Environments 里配、不写 YAML——开发者改不动审批规则，治理权在管理员手里。
- production 的 `concurrency` 用 `cancel-in-progress: false`：部署链绝不能中途被取消，新的排队等当前这次跑完（原理见 6.5）。这与 CI 用 `true` 取消旧跑恰好相反——取消进行中的部署会留下半完成状态。

**优秀实践与反模式**：

- 实践（配置外置）：把生产密钥挂在 production environment 上，只有声明该环境的 job 能读到——这是 secret 分级的核心（见篇 10、6.6）。环境差异（区域、域名）用 environment 级 `vars` 承载，YAML 不写死。
- 实践（可重用性）：多服务部署流程相同时，把这套 staging→production 抽成可重用工作流（见 C6-2），各服务只传环境名，环境差异由各自的 environment vars/secrets 提供。
- 反模式：部署 job 用 `cancel-in-progress: true`——新提交取消进行中的生产部署，留下半完成状态。

**常见坑**：

- 大量 job 卡在 waiting 等审批会占用账户并发名额（见 6.6）。
- environment 的"可部署分支"限制（如只允许 main）在 Settings 配，不在 YAML——漏配则任何分支都能触发生产部署。

**对应原理**：6.2（needs 串行）、6.5（concurrency 排队）、6.6（environment 审批与 waiting）、篇 10（secret 分级）。

### C4-2　金丝雀渐进部署与失败自动回滚

**适用判断**：生产部署风险高，要先放小流量验证（金丝雀），健康再全量，任一步出错自动回滚。**不适用**：无流量切分能力的部署目标；可接受全量直发的低风险场景（用 C4-1）。

**完整配置**：

```yaml
name: Progressive Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: deploy-production       # 整条部署链串行，绝不并发
  cancel-in-progress: false
jobs:
  canary:
    runs-on: ubuntu-latest
    environment: production       # 审批与生产 secret 在此生效
    steps:
      - uses: actions/checkout@v4
      - name: 部署金丝雀（10% 流量）
        env:
          REGION: ${{ vars.DEPLOY_REGION }}
        run: ./deploy.sh canary 10 "$REGION"
      - name: 健康检查
        run: ./healthcheck.sh canary    # 不健康则非零退出，job 失败
  promote:
    needs: canary                  # 金丝雀健康才全量
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: 全量发布
        env:
          REGION: ${{ vars.DEPLOY_REGION }}
        run: ./deploy.sh full 100 "$REGION"
  rollback:
    needs: [canary, promote]
    if: failure()                  # canary 或 promote 任一失败就回滚
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./rollback.sh
```

**逐块拆解**：

- 三段链路靠 `needs` 串起来：canary（小流量 + 健康检查）→ promote（全量）→ rollback（兜底）（原理见 6.2）。
- `rollback` 用 `needs: [canary, promote]` + `if: failure()` 实现自动回滚：canary 失败时 promote 被跳过，但 `failure()` 因有上游失败而为真、rollback 照跑；promote 失败时同理（原理见 6.2 的状态函数、8.3）。这里必须用 `failure()` 而非 `always()`——后者会把成功的部署也回滚。
- canary 的健康检查 step 不健康就非零退出、令 canary 失败，从而触发回滚——把"要不要全量"交给可观测的健康信号、而非人工拍板，是"渐进"的实质。
- 顶层 `concurrency` 锁 `deploy-production` 且 `cancel-in-progress: false`：整条部署链串行、新提交排队、绝不中途打断（原理见 6.5）；区域等环境差异走 environment 级 `vars.DEPLOY_REGION`，同一套链路适配多区域。

**优秀实践与反模式**：

- 实践：金丝雀阶段必须有自动健康判定，否则"渐进"形同虚设；回滚脚本要幂等，重复执行不出错。
- 实践（配置外置）：流量比例、区域、阈值等用 `vars` 或 `inputs` 外置，调参不改 YAML。
- 反模式：部署链用 `cancel-in-progress: true`——回滚到一半被新部署打断，环境状态彻底错乱。
- 反模式：金丝雀不验证就 promote，等于把全量发布的风险原样保留。

**常见坑**：

- `if: failure()` 只在有上游失败时为真；若想"无论成败都跑收尾"用 `always()`，但回滚必须是 `failure()`，不能误用 `always()` 把成功部署也回滚了。
- 金丝雀与全量若用不同凭据，两个 job 都要声明同一 environment 才能读到生产 secret。

**对应原理**：6.2（needs 与状态函数）、6.5（concurrency 串行）、6.6（environment）、8.3（`failure()`/`always()` 语义）。

---

下一部分是 C5（安全可信配置）到 C10（组织级治理），见后续案例文件。
