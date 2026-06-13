# 准确性核对台账（ACCURACY LEDGER）

> 用途：登记全书关键行为结论的出处，供作者复核与后续版本维护。
> 出处类型：**官方** = docs.github.com 文档页；**可观测** = 官方未逐字声明、但沙箱可稳定复现的外部行为；**开源** = actions/runner 等官方开源仓库代码。
> 状态：✓ 已核 ｜ ✎ 本轮已修正 ｜ ◷ 待作者沙箱终核
> 基准 URL 前缀：`https://docs.github.com/en/actions/`（下表省略前缀）

---

## 一、高风险区 1：SHA / ref 取值（3.12 配套表、3.13 总表、14.4 总表）

| 结论 | 出处类型 | 出处 | 状态 |
|---|---|---|---|
| push：GITHUB_REF=refs/heads/分支，GITHUB_SHA=push 后分支最新 commit（payload `after`） | 官方 | reference/workflows-and-actions/events-that-trigger-workflows#push | ✓ |
| push tag：GITHUB_REF=refs/tags/标签，GITHUB_SHA=tag 指向 commit | 官方 | 同上 #push；reference/workflows-and-actions/variables | ✓ |
| pull_request：GITHUB_REF=refs/pull/N/merge，GITHUB_SHA=预合并提交 | 官方 | events-that-trigger-workflows#pull_request（"Note that GITHUB_SHA for this event is the last merge commit of the pull request merge branch"） | ✓ |
| pull_request 冲突时预合并 ref 无法生成、事件不触发 workflow | 官方＋可观测 | 同上（merge commit 不存在时不运行）；沙箱可复现 | ✓ |
| `github.event.pull_request.head.sha` / `base.sha` 为 head/base 分支当前 SHA | 官方 | webhooks/webhook-events-and-payloads#pull_request | ✓ |
| pull_request_target：GITHUB_REF/GITHUB_SHA 指向**默认分支**（2025-12-08 起，不随 base） | 官方 | events-that-trigger-workflows#pull_request_target ＋ GitHub changelog（pull_request_target 收紧） | ✓（日期 ◷ 见三-4） |
| schedule / repository_dispatch / workflow_run / issue_comment：REF/SHA=默认分支最新 | 官方 | events-that-trigger-workflows 对应小节（"Runs on the default branch"） | ✓ |
| workflow_dispatch：REF/SHA=触发时所选 ref | 官方 | events-that-trigger-workflows#workflow_dispatch | ✓ |
| `github.ref_name` 在 PR 事件下为 `<pr_number>/merge` | 官方 | reference/workflows-and-actions/contexts#github-context（ref_name 示例） | ✓ |
| `github.head_ref`/`base_ref` 仅 pull_request 族有值 | 官方 | contexts#github-context；variables#default-environment-variables | ✓ |
| `github.workflow_sha`/`workflow_ref` 指向正在执行的 workflow 文件自身；callee 内 github 上下文恒为 caller、需用 workflow_ref/workflow_sha 取 callee 自身来源 | 官方 | contexts#github-context；how-tos/reuse-automations/reuse-workflows（reusable workflow 上下文说明） | ✓ |
| merge-base 作为 PR paths 过滤 diff 基准（三点比较） | 官方＋可观测 | workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore（diff 按 three-dot 比较）） | ✓ |

## 二、高风险区 2：事件行为速查（3.13 行 × 关键列）

| 结论 | 出处类型 | 出处 | 状态 |
|---|---|---|---|
| 各事件 yaml 定义来源 ref（3.12 全表）：push=after 树；PR=预合并树；PRT/schedule/评论类/workflow_run/repository_dispatch=默认分支；dispatch=所选 ref（文件须已在默认分支）；release/tag push=tag 树 | 官方 | events-that-trigger-workflows 各事件小节 | ✓ |
| workflow_dispatch 可触发性前提：workflow 文件存在于默认分支 | 官方 | events-that-trigger-workflows#workflow_dispatch（"must be in the default branch"） | ✓ |
| pull_request 默认 activity types=opened/synchronize/reopened | 官方 | events-that-trigger-workflows#pull_request | ✓ |
| pull_request_target 默认 types 同 pull_request | 官方 | #pull_request_target | ✓ |
| push 的 branches/tags"只写一族即关闭另一族" | 官方 | workflow-syntax#onpushbranchestagsbranches-ignoretags-ignore | ✓ |
| PR 的 branches 过滤匹配 base 分支名 | 官方 | workflow-syntax#onpull_requestpull_request_targetbranchesbranches-ignore | ✓ |
| paths 过滤：>1000 commits 或 diff 生成失败 → 一律运行（fail-open） | 官方 | workflow-syntax paths 小节（"more than 1,000 commits, or if GitHub doesn't generate the diff... will always run"） | ✓ |
| paths 过滤：diff 截断 300 文件、命中文件在 300 之外则不运行（fail-closed） | 官方 | 同上（"Diffs are limited to 300 files"） | ✓ |
| skip 标记五种写法；仅作用于 push 与 pull_request | 官方 | how-tos/manage-workflow-runs/skip-workflow-runs | ✓ |
| **skip 标记跳过与过滤跳过一样：check 留 Pending、required 时阻塞合并（无豁免）** | 官方 | skip-workflow-runs 页 Note（"path filtering, branch filtering **or a commit message**... remain in Pending... blocked from merging"） | ✎ 原文"专门豁免"为误，已改四处 |
| schedule 最短间隔 5 分钟；非默认分支 cron 无效 | 官方 | events-that-trigger-workflows#schedule | ✓ |
| schedule 公开仓库 60 天无活动自动停用；停用前发送通知邮件（无固定提前天数承诺） | 官方 | how-tos/manage-workflow-runs/disable-and-enable-workflows | ✎ 删除"约 23 天" |
| workflow_run 的 branches 过滤对象=上游 workflow 所在分支 | 官方 | workflow-syntax#onworkflow_runbranchesbranches-ignore | ✓ |
| workflow_dispatch inputs：顶层属性 ≤25、payload ≤65,535 字符 | 官方 | events-that-trigger-workflows#workflow_dispatch | ✓ |
| matrix 单次最多生成 256 个 job | 官方 | workflow-syntax#jobsjob_idstrategymatrix | ✓ |
| concurrency：组内"进行中 1 + 排队 1"，新排队者取代旧排队者；组名大小写不敏感 | 官方 | concepts/workflows-and-actions/control-the-concurrency-of-workflows-and-jobs | ✓ |
| ~~`queue: max` 语法~~ | — | 无任何官方出处 | ✎ 已删除 |
| 重跑冻结原始 GITHUB_SHA/GITHUB_REF、使用最初触发者权限、30 天窗口 | 官方 | how-tos/manage-workflow-runs/re-run-workflows-and-jobs | ✓ |
| ~~重跑上限 50 次~~ → 改为"有平台上限，以官方当期值为准" | — | 50 无法溯源 | ✎ 已软化 |
| job 默认超时 360 分钟 | 官方 | workflow-syntax#jobsjob_idtimeout-minutes | ✓ |
| 默认 shell：未指定时 `bash -e {0}`；显式 `shell: bash` 为 `bash --noprofile --norc -eo pipefail {0}` | 官方 | workflow-syntax#defaultsrunshell（shell 对照表） | ✎ 原文混并两种情况，已拆分 |

## 三、高风险区 3：安全与信任模型（篇 10）

| 结论 | 出处类型 | 出处 | 状态 |
|---|---|---|---|
| **secrets 不注入、token 强制只读：仅针对 fork 来源的 pull_request；同仓分支 PR secrets 正常可读** | 官方 | security/secure-use 与 how-tos/write-workflows/choose-what-workflows-do/use-secrets（"secrets are not passed to the runner when a workflow is triggered from a forked repository"） | ✎ 原文"同仓 PR 也读不到"为误，已改三处 |
| fork PR 的 GITHUB_TOKEN 最高只读，permissions 无法提权 | 官方 | security/security-hardening（GITHUB_TOKEN in forked repos） | ✓ |
| permissions 为整组替换：声明后未列出的权限为 none | 官方 | workflow-syntax#permissions | ✓ |
| GITHUB_TOKEN 一 job 一铸、job 结束失效 | 官方 | concepts/security/github_token | ✓ |
| pull_request_target 给 fork PR 读写 token 与 secrets；默认 checkout 不含 PR 代码 | 官方 | events-that-trigger-workflows#pull_request_target | ✓ |
| pwn request 攻击链=PRT＋显式 checkout PR head | 官方＋业界 | security-hardening（untrusted input / pwn requests 警示） | ✓ |
| 2025-12-08 起 PRT 定义与 checkout 锁仓库默认分支、不随 base | 官方 changelog | GitHub changelog：pull_request_target 行为收紧公告 | ◷ 公告/生效精确日期请对照 changelog 终核（书内已统一为 2025-12-08） |
| secret masking 只防明文原样出现，不防编码/外发 | 官方 | security-hardening（masking 边界） | ✓ |
| environment 专属 secrets 仅声明该 environment 的 job 可读 | 官方 | how-tos/manage-environments | ✓ |
| Dependabot 触发的事件走 Dependabot secrets、默认受限 | 官方 | security/dependabot/working-with-dependabot/automating-dependabot-with-github-actions | ✓ |
| 首次贡献者 fork PR 默认需维护者批准才运行 | 官方 | how-tos/manage-workflow-runs/approve-runs-from-forks | ✓ |
| fork PR 中新增的 workflow 不会被触发 | 官方＋可观测 | approve-runs-from-forks＋events#pull_request fork 行为说明 | ✓ |

## 四、高风险区 4：3.14 双路径实现链路

| 结论 | 出处类型 | 出处 | 状态 |
|---|---|---|---|
| 同一 PR 事件下 pull_request 与 pull_request_target 两条路径独立判定、可并行各自触发 | 官方＋可观测 | 两事件各自文档小节；沙箱 V7 用例可复现 | ✓ |
| 路径 B 只读默认分支 yaml；merge commit / PR head 中的 PRT 声明不可见 | 官方 | #pull_request_target | ✓ |
| PRT 的 branches 过滤评估 PR base 分支名（与定义来源是默认分支为两个独立概念） | 官方 | workflow-syntax branches 过滤 ＋ events#pull_request_target | ✓ |
| PRT 的 paths 过滤仍按 PR 三点 diff 计算、限额同 3.7 | 官方 | workflow-syntax paths | ✓ |
| 环境分支保护规则按执行 ref 评估（PRT=默认分支，PR=merge ref） | 官方 | manage-environments（deployment branches）＋ changelog | ◷ 与三-4 同批终核 |
| base 改为裸 commit 的历史提权手法与防御 | 业界安全研究＋平台已修复 | 公开安全研究（pwn request 系列）；现行平台行为已不可复现 | ✓（作为"实现红线"陈述，非现行漏洞） |
| 三道安全闸 / 六步主流程 / 缓存短路 | 设计指引 | 本书自有的复刻设计建议，锚定上述已核行为，不声称 GitHub 内部实现 | ✓（表述已用"复刻时你需要"口吻） |

## 五、其余抽核（中低风险）

| 结论 | 出处 | 状态 |
|---|---|---|
| run_number 重试不递增、run_attempt 递增（1.4/9.7） | variables＋contexts | ✓ |
| job 数字 id 不在环境变量中、需 REST 列表按 name 匹配（1.4） | rest/actions/workflow-jobs | ✓ |
| status/conclusion 取值集（1.3） | rest/actions/workflow-runs＋checks 指南 | ✓ |
| GITHUB_ENV/OUTPUT/PATH/STEP_SUMMARY 文件协议与"下一 step 生效"（9.2–9.5） | reference/workflows-and-actions/workflow-commands | ✓ |
| ::set-env / ::add-path 因 CVE-2020-15228 弃用、需 ACTIONS_ALLOW_UNSECURE_COMMANDS 才放行（9.6） | GHSA-mfwh-5m23-j46w＋changelog 2020-10 | ✓ |
| env 上下文在 job 级 if 不可用；secrets 不可用于编排期字段（5.3/5.8） | contexts#context-availability | ✓ |
| 可重用工作流：顶层 env 不透传、secrets inherit 仅一层、vars 取 caller 仓库（11.3） | reuse-workflows | ✓ |
| cache 分支作用域（当前分支＋base/默认分支）；可被逐出 | reference/dependency-caching-reference（cache isolation） | ✓ |
| artifact 默认保留 90 天、保留期内保证可下载 | how-tos/.../store-and-share-data | ✓ |
| 服务容器依赖 Docker、托管 runner 中为 Linux 能力；容器型 job 用服务名、宿主型必须 ports 映射（13.3） | how-tos/use-containerized-services/about-service-containers | ✓ |
| ARC 为官方 K8s 弹性方案（7.5/13） | actions/actions-runner-controller 官方仓库与文档 | ✓ |
| matrix include/exclude：先 exclude 后 include；include 可补回 | workflow-syntax strategy 小节 | ✓ |
| 托管 runner 每 job 全新虚拟机；self-hosted 常驻有残留 | concepts/runners | ✓ |

## 六、维护约定

1. 新增任何"行为/数值/时序"结论时，先在本台账登记出处再入正文；登不上的不入正文。
2. ◷ 项清零前不进入下一次印刷批次。
3. 附录 A（行为漂移编年）与本台账联动：台账中状态由 ✓ 变化（官方行为变更）时，附录 A 加行。
