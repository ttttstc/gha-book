# C5–C8　安全配置 / 可重用治理 / 定时运维 / 监控排错

---

## C5　安全可信配置

这一组是 CIE 的重点。四个案例对应四级安全成熟度：最小权限（二级）、OIDC 免密（三级）、钉 SHA 与 fork PR 隔离（四级）。

### C5-1　OIDC 免密部署到 AWS

**适用场景**：要部署到云，但不想把云的长期密钥（AccessKey/SecretKey）存进 GitHub secrets——长期密钥一旦泄露后果严重。OIDC 让 workflow 用临时令牌换取云端短期凭据，无需存任何长期密钥。

**完整配置**：

```yaml
name: Deploy to AWS
on:
  push:
    branches: [main]
permissions:
  id-token: write          # 必须：请求 OIDC JWT
  contents: read           # checkout 需要
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<账号ID>:role/<角色名>
          aws-region: <区域>
      - run: aws s3 sync ./dist s3://<桶名>/
```

**逐块拆解**：

- `permissions: id-token: write` 是 OIDC 的硬要求——没有它 GitHub 不会给 runner 签发 OIDC 令牌。注意 permissions 整组替换，所以 `contents: read` 也要一起列出来（原理见 5.7、10.2）。
- configure-aws-credentials 拿 GitHub 签发的 OIDC JWT 去 AWS STS 换取临时凭据，写进环境变量供后续 step 用。临时凭据默认 1 小时有效。
- AWS 侧需预先配置：信任 GitHub 的 OIDC provider，建一个 IAM role，并在信任策略里用 `sub` claim 限定只有指定仓库/分支能假定该角色。

**安全要点**：这是三级安全。比存长期密钥强在——没有任何长期凭据可泄露；每次部署是短期令牌，用完即失效；AWS CloudTrail 能按角色审计每次操作。IAM 信任策略的 `sub` 一定要收窄到 `repo:<org>/<repo>:ref:refs/heads/main` 之类，否则任何仓库都能假定你的角色。

**常见错误**：漏写 `id-token: write`（最常见，报"无法获取 OIDC 令牌"）；IAM 信任策略 sub 写得太宽（如 `repo:org/*`）等于敞开。

**变体**：Azure 用 `azure/login` 的 OIDC 模式；GCP 用 Workload Identity Federation。机制相同——都靠 `id-token: write`。

### C5-2　最小权限模板

**适用场景**：任何 workflow 都应显式声明权限，只给需要的。这是二级安全基线。

**完整配置**：

```yaml
name: CI
on: [pull_request]
permissions: {}            # 顶层全部收为 none，各 job 按需提权
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read       # 这个 job 只要读代码
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
  label:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write # 这个 job 要给 PR 打标签
    steps:
      - uses: actions/labeler@v5
```

**逐块拆解**：

- 顶层 `permissions: {}` 把所有权限收为 none，作为最严基线。
- 每个 job 单独声明它需要的权限——test 只读，label 额外要 pull-requests 写。job 级 permissions 整组替换（原理见 5.7、10.2），所以每个 job 把要的全列出来。
- 这样即使某个 job 被攻破，它的 token 也只有那一点权限，损失被框死。

**安全要点**：二级安全的核心做法。配合 4 级的钉 SHA（C5-3）效果更好。

**常见错误**：在顶层给宽权限（如 `contents: write`），所有 job 继承——一个 job 出事波及全部。应顶层收紧、job 级按需放开。

**变体**：仓库 Settings 可把默认 token 权限设为只读，从平台层面兜底。

### C5-3　第三方 action 钉 SHA

**适用场景**：用第三方 action 时，`@v4` 这种 tag 可以被作者移动指向恶意提交（供应链攻击）。钉到完整 commit SHA 则不可篡改。这是四级安全。

**完整配置**：

```yaml
steps:
  # 不安全：tag 可被移动
  # - uses: some-org/some-action@v4
  # 安全：钉到完整 40 位 SHA，并注释对应版本
  - uses: some-org/some-action@a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0  # v4.2.1
```

**逐块拆解**：

- `@` 后跟完整 commit SHA，而非 tag 或分支名。SHA 是内容寻址的，作者无法在不改变 SHA 的前提下改变那次提交的内容（原理见 2.1.3、8.6）。
- 行尾注释写上它对应的版本号，方便人读和后续升级。

**安全要点**：四级安全的关键一环。tag 是可变引用——作者（或攻破作者账号的人）能把 `v4` 移到含后门的提交。SHA 不可变，把信任锁死在审过的那次提交上。

**常见错误**：只钉 tag 就以为安全。也别钉分支名（`@main`）——那等于每次拉最新，风险最高。

**变体**：用 Dependabot 自动给钉了 SHA 的 action 提版本升级 PR，兼顾安全和更新。

### C5-4　安全地在 fork PR 上跑带密测试

**适用场景**：公开仓库的 fork PR 拿不到 secrets（原理见 10.3），但有些集成测试确实需要凭据。直接用 `pull_request_target` 是高危的（pwn request，见 10.4）。安全做法是两段式拆分。

**完整配置**（两个 workflow 文件）：

```yaml
# 文件一：fork PR 触发，无密构建，产出 artifact
name: PR Build
on: [pull_request]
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
          name: pr-build
          path: dist/
```

```yaml
# 文件二：上游完成后在可信上下文带密处理
name: PR Integration
on:
  workflow_run:
    workflows: ["PR Build"]
    types: [completed]
permissions:
  contents: read
jobs:
  integration:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: pr-build
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ secrets.GITHUB_TOKEN }}
      - run: ./integration-test.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}   # 这里能拿到 secret
```

**逐块拆解**：

- 文件一用 `pull_request` 触发——fork 来源是只读无密的，跑不可信代码也安全（原理见 10.3）。它只构建、产出 artifact，不碰任何 secret。
- 文件二用 `workflow_run` 接力——它运行在默认分支上下文，是可信的，所以能拿到 secrets（原理见 4.6、10.4）。它下载上游 artifact 来处理，但**不执行 PR 的不可信代码**，只用产物。
- 关键安全点：带密的那一段（文件二）从不运行 fork 提交的代码，只消费它的产物。不可信代码和敏感凭据被两个 run 的信任边界隔开。

**安全要点**：四级安全。这是公开仓库需要 fork PR 带密测试时的标准安全模式。绝不要图省事改用 `pull_request_target` + checkout PR 代码——那正是 pwn request 攻击路径（见 10.4）。

**常见错误**：用 `pull_request_target` 并 checkout `github.event.pull_request.head.sha`（不可信代码）——等于把写权限和 secrets 交给攻击者。

**变体**：用"维护者评论 /ok-to-test 才跑带密测试"的 ChatOps 模式（结合 C7-2），多一层人工把关。

---

## C6　可重用与组织级治理

### C6-1　多仓库共用一套 CI（可重用工作流）

**适用场景**：组织里几十个仓库的 CI 长得差不多，不想每个仓库维护一份——抽成一个可重用工作流，各仓库调用。

**完整配置**：

```yaml
# 中心仓库 org/ci-workflows 里：.github/workflows/node-ci.yml
name: Reusable Node CI
on:
  workflow_call:
    inputs:
      node-version:
        type: string
        default: '20'
    secrets:
      NPM_TOKEN:
        required: false
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
      - run: npm ci && npm test
```

```yaml
# 各业务仓库里：.github/workflows/ci.yml
name: CI
on: [pull_request]
jobs:
  call-ci:
    uses: org/ci-workflows/.github/workflows/node-ci.yml@v1   # 钉版本
    with:
      node-version: '20'
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**逐块拆解**：

- 中心仓库用 `on: workflow_call` 声明这是可被调用的工作流，定义 inputs 和需要的 secrets（原理见篇 11）。
- 业务仓库用 `uses: org/repo/.github/workflows/x.yml@ref` 调用，钉版本 `@v1`（也可钉 SHA 更安全）。
- secrets 必须显式传——可重用工作流默认拿不到调用方的 secrets，要么逐个传、要么 `secrets: inherit`（原理见篇 11 的跨边界传递，注意 inherit 只传一层）。
- 注意 `github` 上下文在被调用方里仍是调用方的（原理见 11 章、5.6）。

**安全要点**：中心仓库的写权限要严控——它一改，所有调用方的 CI 行为都变。钉版本而非 `@main`，避免中心仓库的改动意外影响所有仓库。

**常见错误**：忘传 secrets 导致被调用方拿到空值；用 `@main` 调用导致中心仓库一改全员受影响。

**变体**：组织可设 required workflows，强制所有仓库跑某个可重用工作流；用 starter workflows 给新仓库提供模板。

---

## C7　定时与运维

### C7-1　定时巡检 + 手动调试通道

**适用场景**：每天定时跑健康检查，同时希望能手动触发调试——而 schedule 改动无法在 PR 上测试（见 4.3）。

**完整配置**：

```yaml
name: Health Check
on:
  schedule:
    - cron: '0 9 * * *'      # 每天 UTC 9:00
  workflow_dispatch:          # 并挂手动触发，用于调试
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./health-check.sh
      - if: failure()
        run: ./alert.sh "健康检查失败"   # 失败才告警
```

**逐块拆解**：

- `schedule` 定时跑，但只在默认分支生效（原理见 4.3）。
- 并挂 `workflow_dispatch` 解决调试问题——schedule 不能在 PR 上测，手动触发可以（原理见 4.3、4.4）。注意新 workflow 要先合入默认分支 UI 才看得到（见 4.4）。
- `if: failure()` 让告警只在检查失败时跑（原理见 8.3 状态函数）。

**安全要点**：注意 schedule 的 60 天不活跃自动停用（见 4.3）——长期沉睡的仓库巡检会悄悄停。

**常见错误**：cron 写在功能分支上从不生效（见 4.3）；以为 cron 准时（高负载会延迟，见 4.3），关键巡检要设计成可补跑。

**变体**：cron 加 `timezone` 字段用业务时区（见 3.8）；多条 cron 用 `github.event.schedule` 区分。

### C7-2　评论触发部署（ChatOps）

**适用场景**：在 PR 上评论 `/deploy` 触发部署，且只允许有权限的人。

**完整配置**：

```yaml
name: ChatOps Deploy
on:
  issue_comment:
    types: [created]
permissions:
  contents: read
jobs:
  deploy:
    if: |
      github.event.issue.pull_request != null &&
      github.event.comment.body == '/deploy' &&
      contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'), github.event.comment.author_association)
    runs-on: ubuntu-latest
    environment: production    # 再加一层 environment 审批兜底
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.issue.pull_request.head.sha || github.sha }}
      - run: ./deploy.sh
```

**逐块拆解**：

- `issue_comment` 覆盖 PR 评论（PR 在 API 上是一种 issue，见 4.7）。`github.event.issue.pull_request != null` 判断这条评论是不是发在 PR 上。
- 权限校验是关键：`author_association` 必须是 OWNER/MEMBER/COLLABORATOR，否则任何人评论 `/deploy` 都能触发（原理见 4.7——评论者可能是任何人）。
- 这个 workflow 运行在默认分支上下文（评论类事件锁默认分支，见 4.7），要操作 PR 代码需显式 checkout PR 的 head SHA。
- `environment: production` 再加一道审批兜底——双重保险。

**安全要点**：评论触发的权限校验绝不能省。再叠加 environment 审批，是高风险操作（部署）的标准做法（见 4.7、6.6）。

**常见错误**：不校验 author_association——等于把部署权交给任何能评论的人。

**变体**：解析评论参数（如 `/deploy staging`）选择环境；用专门的 ChatOps action 简化命令解析。

---

## C8　监控与排错

### C8-1　失败时发通知

**适用场景**：CI/部署失败时自动通知（Slack、邮件等），不用盯着看。

**完整配置**：

```yaml
name: CI with notify
on: [push]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
      - name: 失败通知
        if: failure()           # 仅失败时
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d "{\"text\":\"构建失败：${{ github.repository }} run ${{ github.run_id }}\"}"
      - name: 清理
        if: always()            # 无论成败都清理
        run: ./cleanup.sh
```

**逐块拆解**：

- `if: failure()` 让通知 step 只在前面失败时跑（原理见 8.3 状态函数）。
- `if: always()` 让清理无论成败都执行——这是放清理逻辑的正确位置（原理见 8.3）。
- 通知里带 `github.run_id` 方便点回去看哪次失败（原理见 1.4、9.7 标识体系）。

**安全要点**：webhook URL 放 secret，别硬编码。

**常见错误**：清理 step 用默认 if（隐含 success），前面一失败清理就被跳过，资源泄露。清理必须 `if: always()`。

**变体**：用专门的 Slack/Teams 通知 action；用 job 级 `if: failure()` 单设一个通知 job 汇总。

### C8-2　在 run 页面展示测试报告

**适用场景**：把测试结果、覆盖率做成报告显示在 run 摘要页，不用翻日志。

**完整配置**：

```yaml
name: Test with summary
on: [pull_request]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: 跑测试并写摘要
        run: |
          npm test -- --json > result.json || true
          {
            echo "## 测试结果"
            echo "- 通过：$(jq '.numPassedTests' result.json)"
            echo "- 失败：$(jq '.numFailedTests' result.json)"
          } >> "$GITHUB_STEP_SUMMARY"
```

**逐块拆解**：

- 往 `$GITHUB_STEP_SUMMARY` 写 Markdown，呈现在 run 摘要页而非日志区（原理见 9.5）。
- 用 `jq` 从测试 JSON 提取数字拼成报告。
- `|| true` 让测试失败也继续写摘要（否则失败就不写了）——注意这会掩盖测试失败，生产中应配合单独的失败判定。

**安全要点**：summary 有大小上限，别塞大量日志（见 9.5）。

**常见错误**：往 summary 塞整个测试日志被截断。摘要放结论，细节留日志。

**变体**：用 `dorny/test-reporter` 等 action 自动把测试框架输出转成可视化报告。

---

## 案例库到此完成

C1–C8 覆盖了从基础 CI 到供应链加固的主流工程场景。每个案例都能复制即用，并指回第一部分对应原理。遇到需要改造的地方，回到第一部分对应节号查机制，再动手改。
