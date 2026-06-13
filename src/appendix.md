# 附录

## 附录 A　行为漂移编年

GitHub Actions 持续演进，行为会随时间变化。本附录按时间倒序记录已知的重要行为变更，帮助判断某条结论是否仍然适用。本书正文行为锚定 2026 年 6 月。

| 时间 | 变更 | 影响篇节 | 说明 |
|---|---|---|---|
| 2025-12 | pull_request_target 的 workflow 定义来源与默认 checkout 锁定为仓库默认分支（2025-12-08 生效），环境分支保护规则随执行 ref 评估 | 篇 2、篇 3、篇 10 | 此前定义来源取 PR 的 base 分支；收紧后不论 base 指向哪个分支，一律以默认分支为信任锚 |
| 2022 年 | set-output / save-state 命令弃用，迁移到 GITHUB_OUTPUT 文件 | 篇 9 | 与 2020 年 set-env 迁移同源的安全治理后续 |
| 2021-04 | 引入 permissions key，可按最小权限控制 GITHUB_TOKEN | 篇 5、篇 10 | 未列出的权限设为 none（整组替换） |
| 2020-10 | set-env / add-path 命令弃用（CVE-2020-15228），迁移到 GITHUB_ENV / GITHUB_PATH 文件 | 篇 9 | 修复 stdout 注入漏洞；老命令需 ACTIONS_ALLOW_UNSECURE_COMMANDS 才启用 |

维护建议：每个 runner minor 版本发布、每条官方 changelog 涉及行为变化时，在此追加一行，并标注受影响的篇节。

## 附录 B（已废止，编号保留不复用）

早期版本的附录 B 收录行为实测记录——最小 workflow、运行链接、runner 版本，供正文逐条行为结论追溯佐证。后续重构改变了佐证方式：正文每条行为结论直接以官方文档链接锚定，实测记录不再单列。附录 B 编号保留、不再复用，目录因此从附录 A 直接跳至附录 C。

## 附录 C　开源兼容实现行为对照

GitHub Actions 服务端闭源，但有多个开源项目实现了兼容行为。研究这些实现有助于理解平台行为，但要注意它们与官方行为存在差异，不能直接外推。

| 实现 | 是什么 | 与官方的主要差异 |
|---|---|---|
| actions/runner | 官方开源的 runner 程序（执行侧） | 这是官方实现本身，执行侧行为以它为准；服务端编排不在其中 |
| nektos/act | 本地运行 GitHub Actions 的工具（Go） | 在本地容器模拟执行；不实现服务端编排、审批、并发等；曾因无条件处理已弃用命令而存在安全差异 |
| Gitea Actions / act_runner | Gitea 内置的 Actions 兼容实现，基于 act | 事件来源、权限模型与 GitHub 不同；适合自托管但行为非完全一致 |
| ChristopherHX/runner.server | 逆向实现的兼容 server + runner | 补上了 act 不做的服务端编排部分；是理解服务端协议的参考，非官方 |

用途说明：这些实现可作为交叉验证参考——某个行为在官方文档没写清时，对照开源实现能获得线索。但最终以官方行为为准，开源实现的行为差异不应写进对官方的结论。

## 附录 D　术语表

| 中文 | 英文 | 一句话定义 | 首次详述 |
|---|---|---|---|
| 工作流 | workflow | 一个 YAML 文件定义的自动化流程 | 1.1 |
| 运行实例 | workflow run | workflow 的一次执行 | 1.1 |
| 作业 | job | run 内一个执行单元，独占一台机器 | 1.1 |
| 步骤 | step | job 内一个动作（run 脚本或 uses action） | 1.1 |
| 引用 | ref | Git 引用（分支/标签/特殊指针） | 2.1.2 |
| 提交哈希 | SHA | 唯一标识一份代码快照的 40 位哈希 | 2.1.2 |
| 默认分支 | default branch | 仓库的权威分支，多事件以它为定义来源 | 2.1.1 |
| 预合并提交 | merge ref / merge commit | head 合入 base 的临时合并提交，PR 事件基于此运行 | 3.1.4 |
| 活动类型 | activity type | 同一事件下的动作细分（opened/labeled 等） | 3.1.6 |
| 上下文 | context | 表达式可访问的结构化只读数据对象 | 5.1.2 |
| 编排期 | — | 服务端创建 run、定机器和权限的阶段 | 5.1.3 |
| 运行期 | — | job 在 runner 上执行 step 的阶段 | 5.1.3 |
| 有向无环图 | DAG | job 依赖关系构成的图，按拓扑顺序推进 | 6.1.1 |
| 矩阵 | matrix | 一份 job 定义展开成多个参数组合实例 | 6.1.2 |
| 并发组 | concurrency group | 同名同时刻只允许一个成员运行的互斥令牌 | 6.1.3 |
| 部署环境 | environment | 可挂保护规则（审批/分支限制/专属 secret）的命名环境 | 6.1.4 |
| 执行器 | runner | 真正执行 job 的常驻程序 | 7.1.1 |
| 长轮询 | long polling | runner 主动拉 job 的通信方式 | 7.1.2 |
| 环境文件 | environment files | GITHUB_ENV 等用于 step 间传数据的文件 | 9.1.2 |
| 工作流命令 | workflow command | step 通过 stdout 向 runner 下达的指令（::error:: 等） | 9.1.3 |
| 可重用工作流 | reusable workflow | 用 workflow_call 被其他 workflow 调用的工作流 | 篇 11 |
| 组合动作 | composite action | 把多个 step 打包成一个 action | 8.6 |
| 制品 | artifact | 跨 job/跨 run 传递、有保留期的文件包 | 篇 12 |

## 附录 E　FAQ 总索引

按主题归类，问题映射到篇节。

**触发相关**

| 问题 | 篇节 |
|---|---|
| 改了 workflow 文件什么时候生效 | 2.3 |
| 别的分支的 workflow 会被误触发吗 | 2.2 |
| 新 workflow 在 UI 上看不到 | 2.5、4.4 |
| fork PR 带新 workflow 不跑 | 2.4 |
| feature 分支 PR 的 branches 过滤不触发 | 3.5 |
| 给 PR 加 label 没反应 | 3.4 |
| 加了 tags 过滤后分支 push 全停 | 3.6 |
| paths 过滤 + required check 卡死 | 3.5、3.7 |
| 改了文件 paths 却没触发 | 3.7 |
| base 推进后 PR CI 不自动重跑 | 3.1.4 |
| PR 上绿合入后红 | 3.1.4 |
| 合并 PR 收到 push 而非 pull_request | 3.4 |
| [skip ci] 没生效 | 3.9 |
| cron 在 feature 分支不跑 | 4.3 |
| cron 迟到或没跑 | 4.3 |
| schedule 突然停了 | 4.3 |
| dispatch 的 boolean 判断恒假 | 4.4、5.4 |
| 事件命中 on 但没跑 | 3.14、6.5 |

**执行与调度相关**

| 问题 | 篇节 |
|---|---|
| 哪个是 job 的 ID | 1.4 |
| 上一个 job 的环境没了 | 1.1、6.2 |
| status 只看到没成败 | 1.3 |
| 重试版本号没变 | 1.4 |
| 上游失败下游 skipped | 6.2 |
| matrix 一个挂了全取消 | 6.4 |
| job 一直 queued | 6.7、7.2 |
| 部署卡在 waiting | 6.6 |
| 重跑是最新代码吗 | 8.5 |
| 一步失败后面全不跑 | 8.3 |
| 清理步骤没执行 | 8.3 |

**数据与上下文相关**

| 问题 | 篇节 |
|---|---|
| GITHUB_ENV 当前 step 读不到 | 9.2 |
| 怎么跨 job 传值 | 9.4 |
| steps.x.outputs 读不到 | 9.4 |
| set-env 老代码能用吗 | 9.6 |
| secrets 不能用在 if | 5.3 |
| vars/env/inputs/secrets 用哪个 | 5.5 |
| permissions 写一项丢一片 | 5.7、10.2 |
| cache 跨分支读不到 | 篇 12 |

**安全相关**

| 问题 | 篇节 |
|---|---|
| fork PR 为什么只读无 secrets | 10.3 |
| pull_request_target 危险在哪 | 10.4 |
| PR 改 permissions 不生效 | 10.2 |
| action 钉 tag 还是 SHA | 8.6、C5-3 |
| fork PR 怎么安全跑带密测试 | C5-4 |

## 附录 F　易混淆概念对比速查

每组概念一张对照表或指向正文。

**vars vs env vs inputs vs secrets vs outputs**：见 5.5 完整对照表。一句话——加密用 secrets、平台改用 vars、调用方给用 inputs、进程读用 env、产出用 outputs。

**pull_request vs pull_request_target**：见 3.10.2。前者读预合并树、fork 来源只读无密、安全；后者读默认分支、fork 来源仍读写有密、高危。

**refs/pull/N/head vs refs/pull/N/merge**：见 3.10.1。head 是提议方代码本身，merge 是合并后的样子（PR 事件默认基于 merge）。

**过滤跳过 vs skip 标记跳过**：见 3.10.3。两者的 check 都留在 Pending、required 时都阻塞合并；区别在决策方——前者是 workflow 配置的持续规则，后者是提交者对单次提交的主动弃权。

**status vs conclusion**：见 1.3.2。status 是进行到哪步（queued/in_progress/completed），conclusion 是结束的结局（success/failure/...）。

**run_id vs run_number vs run_attempt**：见 1.4。run_id 全仓唯一定位、run_number 给人看的第几次、run_attempt 区分重试。

**cache vs artifact**：见篇 12。cache 是可被逐出的加速层、有分支作用域；artifact 是有保留期保证的产物交付、跨 job/run 取用。

**reusable workflow vs composite action**：见篇 11、8.6。前者是 job 级封装、独立运行环境；后者是 step 级封装、共享调用方的 job 环境。

**GITHUB_TOKEN vs PAT vs OIDC token**：见篇 10、C5-1。GITHUB_TOKEN 一 job 一铸自动可用；PAT 是长期个人令牌（慎用）；OIDC token 是换取云端短期凭据的临时令牌（推荐免密部署）。

**编排期 vs 运行期**：见 5.1.3、5.2。编排期在服务端定机器和权限（secrets 不可用）；运行期在 runner 跑 step（secrets 可用）。

**托管 runner vs self-hosted runner**：见 1.5、7.3。前者每 job 新机器、用完即弃；后者常驻自有机器、有残留问题、不宜跑公开 fork PR。
