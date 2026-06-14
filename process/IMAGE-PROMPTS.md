# 生图说明与全局风格基准（IMAGE-PROMPTS）

> 用途：批量重做全书图的唯一依据。每条说明精确到"框内文字、连线、标注、强调点"，看说明即可画出确定的图。
> 编号与正文 `![图 X-N](pic/chXX-名/fig-NN.png)` 占位一一对应；文件路径沿用现约定。
> 进度：本文件随章推进，已完成 序章、篇 1 的逐图说明（样板）；其余章节续补。

---

## 〇、全局风格基准（所有图统一遵守）

本书是《GitHub Actions 运行机制蓝皮书》，副标题"编排、执行与信任"。配色以**蓝**为主轴（编排）、**绿**为执行、**红/琥珀**为信任与强调，整体克制、适合印刷。

### 配色

| 角色 | 用于 | 填充 | 边框 | 文字 |
|---|---|---|---|---|
| 服务端 / 编排 | GitHub 服务端侧的框与编排动作 | `#E8EFF7` | `#2C5C8A` | `#14283B` |
| Runner / 执行 | Runner 侧的框与执行动作 | `#E9F1EC` | `#3A7A57` | `#173524` |
| 信任 / 危险 | 信任边界、危险路径、攻击链 | `#FBEAE6` | `#C0492F` | `#4A1410` |
| 安全 / 通过 | 安全路径、通过态 | `#E7F3EA` | `#3A7A57` | `#173524` |
| 强调（唯一） | 全图唯一强调点（关键节点或关键边） | `#FCEFD6` | `#C77D1A` | `#5A3A0A` |
| 中性 / 次要 | 一般动作、容器、说明性框 | `#F3F3F1` | `#8C8C8C` | `#3A3A3A` |
| 起止 / 终态 | 流程起止、状态终态 | `#ECECEC` | `#6B6B6B` | `#2A2A2A` |
| 判定 | 流程图菱形 | `#FFFFFF` | `#8C8C8C` | `#2A2A2A` |

背景一律纯白 `#FFFFFF`。每张图**至多一个强调点**用琥珀色，多了就失去强调意义。

### 线条与箭头

- 主干流程：实线 1.6px、`#5A5A5A`、实心三角箭头。
- 约束 / 不透传 / 旁路 / "不触发"：虚线、`#9A9A9A`、可加开放箭头。
- 时序图：同步调用/请求用实线实心箭头，返回用虚线开放箭头；自调用画成回到自身的小弧。
- 连线标注（edge label）置于线中段，浅底无框或直接文字，`#333`、约 12px。

### 字体与中英混排

- 中文：无衬线（思源黑体 / Noto Sans CJK SC 一类）。
- 英文与代码 token（`workflow`、`runs-on`、`GITHUB_TOKEN` 等）：等宽（JetBrains Mono / Source Code Pro 一类），保持官方大小写。
- 字号：框内主文约 15px，连线标注与括注约 12px；同级元素字号一致。

### 图内文字规则（硬性）

- **只保留机制词，不含任何导航词**：篇号、节号、"详见""见 X.Y""本章""下一节"一律不进图。这些只属于正文。原 mermaid 源里诸如"workflow 发现 篇 2"的节点，重做时去掉" 篇 2"，只留"workflow 发现"。
- 中文叙述，专有名词保留英文原形：workflow、run、job、step、runner、ref、SHA、secrets、token、matrix、concurrency、environment、cron、artifact、cache、OIDC 等，大小写同官方。
- 不用 emoji；不用 ✓ / ✗ / ⚠ 等符号替代文字——用"成功 / 失败 / 是 / 否 / 不触发"等中文词，判定分支在边上标"是 / 否"。

### UML 类型规范

- **时序图**：顶部列参与者（中文角色名 + 英文括注），垂直 lifeline。同步消息实线实心箭头、返回虚线开放箭头；`alt` / `loop` / `opt` 用浅边框分组、左上角小标签标条件；步骤可加序号。
- **流程 / 活动图**：动作用圆角矩形，判定用菱形（每条出边标"是 / 否"），起止用体育场形（两端半圆）；主干方向自上而下或自左而右，全图一致。
- **状态图**：状态用圆角矩形，初态用实心圆点引出，转移箭头标触发条件；复合状态（如 `completed` 内含多个终态）用嵌套框表达。
- **对照图**：左右或上下分组并排，每组一条标题条；同维度横向对齐便于逐行对比；不同信任级 / 安全性用配色区分（危险红、安全绿）。
- **结构 / 包含图**：用嵌套容器表达包含关系，隔离边界用虚线框，并在边上或图例里一句话点明"虚线 = 隔离边界"。

### 版式与输出

- 四周留白充足、框间距一致、不拥挤；横版优先（适合书页宽度），复杂时序图可竖向加长。
- 输出 PNG，2x 分辨率（适合印刷）；纯白背景；文件命名 `pic/chXX-名/fig-NN.png`，沿用现路径。

---

## 一、序章 ch00-prologue

### 图 0-1　整体架构：四层一线（`pic/ch00-prologue/fig-01.png`）

- **类型**：横向分层结构图。
- **画面**：自左而右四个分层容器，事件穿过前三层完成一次 run，第四层贯穿其下。
  1. **事件层**：四个并列小框——「push / PR / tag」「schedule / dispatch」「评论（issue_comment） / 外部 API（repository_dispatch）」「评审（pull_request_review，PR 族，读预合并）」。中性色。**前两个是触发代码档 / 中间两个锁默认分支档 / 最右是 PR 族读预合并**，用四种不同的小标题色块（极淡）区分信任档即可，不喧宾夺主。
  2. **编排层（GitHub 服务端）**：服务端蓝色系容器，内部自左而右四步用实线箭头串联——「workflow 发现」→「触发判定」→「run 初始化 · 上下文构建」→「Job DAG 调度」。
  3. **执行层（Runner）**：Runner 绿色系容器，内部三步——「取 job」→「Step 执行」→「数据协议」。
  4. **信任与数据层（贯穿）**：横置于下方的**长条贯通容器**（从最左到最右，跨越前三层下方），含三个小框——「Token / Secrets」「缓存 / 制品」「可重用与组合（workflow_call / composite action）」。
- **连线**：事件层 →（实线）→ 编排层 →（实线）→ 执行层（三层主干，左→右）。信任与数据层用**虚线箭头**、标注「约束」，分别指向 编排层 与 执行层。
- **强调（唯一）**：第四层"信任与数据层（贯穿）"是副标题里的那条"线"——用琥珀强调色勾边，并把它画成横向贯通的长条容器，跨越前三层下方，点出"四层一线"。
- **注意**：原 mermaid 各框带的"篇 2 / 篇 3 / 4 / 篇 5…"全部去掉，只留机制词。

### 图 0-2　一次 run 的全生命周期（`pic/ch00-prologue/fig-02.png`）

- **类型**：时序图，三参与者，带步骤序号。
- **参与者**（从左到右）：「事件」「GitHub 服务端」「Runner」。
- **消息序列**（去掉原 mermaid 每步尾部的篇号）：
  1. 事件 →（实线）→ 服务端：事件到达
  2. 服务端 自调用：确定定义来源 ref → 读树 → 发现 workflow
  3. 服务端 自调用：on 匹配 + branches / paths 过滤
  4. 服务端 自调用：创建 run；编排期表达式求值
  5. 服务端 自调用：构建 Job DAG；matrix 展开；concurrency 判定
  6. 服务端 →（实线，标注「派发」）→ Runner：job 排队，runner 长轮询取得
  7. Runner 自调用：逐 step 执行；运行期表达式求值
  8. Runner 自调用：环境文件协议传递数据
  9. Runner →（虚线返回）→ 服务端：日志、状态、输出回传
  10. 服务端 自调用：失败传播；后续 job 调度；终态归档
- **强调（两条分界线，本图是全书锚点）**：
  - **编排期 / 运行期分界**：在第 6 步（服务端 → Runner 派发消息）与第 7 步（Runner 自调用：逐 step 执行；运行期求值）之间画一条横向琥珀虚线，标注「编排期 / 运行期分界」——编排期到这一步结束、运行期从这一步开始。
  - **服务端 / Runner 信任分界**：就画在第 6 步派发消息本身——这条实线箭头上叠一条横向琥珀虚线分隔（派发消息是分界载体），标注「服务端 / Runner 信任分界」——凭据包在这条消息里一次性下发、此后不可追加。
  - 两条分界线是本图要让读者记住的核心，需醒目但不喧宾夺主。

---

## 二、篇 1　ch01-architecture

### 图 1-1　四级对象的包含与隔离（`pic/ch01-architecture/fig-01.png`）

- **类型**：包含 / 层级结构图。
- **画面**（自上而下）：
  - 顶部「workflow（一个 yaml 文件）」。
  - 由它引出两条标注箭头——「事件触发」「事件再触发」——分别指向两个「workflow run」（标"第一次""第二次"）。
  - "第一次"那个 run 下含两个 job：「job: build」「job: test」，二者各用**虚线框**包裹（表示隔离）。
  - build 下含「step 1: checkout」「step 2: build」；test 下含「step 1: checkout」「step 2: test」。
- **连线**：workflow → run（实线，带事件触发标注）；run → 各 job（实线）；job → 各 step（实线）。
- **强调（唯一）**：两个 job 的**虚线隔离框**——配一句图例「虚线框 = 隔离边界：两个 job 默认在两台机器上，互不可见」。这是本章地基。
- **注意**：图内无篇号。

### 图 1-2　服务端与 Runner 的职责分界（`pic/ch01-architecture/fig-02.png`）

- **类型**：两栏（泳道）流程图。
- **画面**：左右两栏。
  - 左栏「GitHub 服务端（编排侧）」（蓝色系），自上而下：「事件接收与 workflow 发现」→「触发判定」→「run 创建与编排期表达式求值」→「Job DAG 调度与排队」→「权限决断 · 铸造 GITHUB_TOKEN · 选定 secrets」。
  - 右栏「Runner（执行侧）」（绿色系），自上而下：「长轮询领取 job」→「准备环境、checkout」→「逐 step 执行」→「日志、状态、输出回传」。
- **连线（跨栏）**：左栏末「权限决断…」→（实线，标注「派发 job：定义 + 上下文 + 凭据包」）→ 右栏首「长轮询领取 job」；右栏末「回传」→（实线，标注「状态」）→ 左栏「Job DAG 调度与排队」。
- **强调（唯一）**：跨栏那条「派发 job：定义 + 上下文 + 凭据包」箭头——它就是服务端 / Runner 信任分界，用琥珀强调色。点明权限、token、secrets 在派发前已由服务端定死，Runner 无法回拨。
- **注意**：图内无篇号。

### 图 1-3　run / job 状态机（`pic/ch01-architecture/fig-03.png`）

- **类型**：状态图，含复合终态。
- **画面**：
  - 初态实心圆点 →「queued」。
  - queued →（标「命中 environment 审批门禁 / deployment 保护规则」）→「waiting」；waiting →（标「审批通过」）→ queued；waiting →（标「拒绝审批」）→ completed。
  - queued →（标「runner 领取」）→「in_progress」；queued →（标「取消 / 跳过」）→ completed。
  - in_progress →（标「完成 / 取消 / 超时」）→「completed」。
  - 复合状态「completed」内部并列七个终态（各由小圆点引出）：success「全部通过」、failure「至少一步失败」、cancelled「被取消」、timed_out「超时」、skipped「if 不满足或上游失败导致跳过」、action_required「需要外部动作」、neutral「中性结果」。
- **强调（唯一）**：外层 `status`（queued / waiting / in_progress / completed）与 `completed` 框内层 `conclusion`（success / failure…）是**两层**——用配色区分：外层 status 用服务端蓝、completed 内的 conclusion 终态用中性灰。点出"还没跑完的 run 没有 conclusion"。
- **注意**：图内无篇号；`status` 与 `conclusion` 取值保留英文原形。

---

## 三、篇 2　ch02-event-discovery

### 图 2-1　发现流程概念关系（`pic/ch02-event-discovery/fig-01.png`）

- **类型**：横向流程图。
- **画面**：「事件 发生」→（判定动作）「按事件类型选定义来源 ref」→「读该 ref 对应 commit 树下 `.github/workflows/` 的全部 yaml」→「逐文件解析 on：命中则创建 run」。
- **强调（唯一）**：中间两步「选定义来源 ref」与「读对应代码树」用琥珀高亮——发现的关键就是"先选哪棵树、再读那棵树"。
- **注意**：原 mermaid 末框的"详见篇 3"去掉，只留"命中则创建 run"。

### 图 2-2　发现阶段时序（`pic/ch02-event-discovery/fig-02.png`）

- **类型**：时序图，三参与者。
- **参与者**：「事件源（push / PR / 定时 / API）」「GitHub Actions 服务」「Git 存储」。
- **消息序列**（去掉原 mermaid 的"详见 2.3 矩阵""进入篇 3"等导航词）：
  1. 事件源 →（实线）→ 服务：事件发生（携带 repo、ref、SHA）
  2. 服务 自调用：按事件类型确定定义来源 ref
  3. 服务 →（实线）→ Git 存储：解析来源 ref → commit SHA
  4. 服务 →（实线）→ Git 存储：读该 SHA 树中 `.github/workflows/` 下所有 `.yml` / `.yaml`
  5. Git 存储 →（虚线返回）→ 服务：文件清单与内容
  6. 服务 自调用：逐文件解析 on 配置
  7. 服务 自调用：对命中的每个 workflow 创建 workflow run
- **强调（唯一）**：第 3–4 步"向 Git 存储读树"——发现只读 object、不上执行机，用琥珀点出。

### 图 2-3　三档信任分类（`pic/ch02-event-discovery/fig-03.png`）

- **类型**：判定 / 分类流程图（自上而下）。
- **画面**：「事件」→ 判定「触发者是谁？」，三条出边：
  - 「对仓库已有 push / PR 权限」→「跟随触发代码档（push、pull_request 合并树）」→「直接信任：触发者本就有权改这份 workflow」。
  - 「可能是任何人（评论者、定时器、外部 API）」→「锁定默认分支档（schedule、issue_comment、workflow_run、repository_dispatch）」→「最高保守：不信任触发者，用主仓权威版本」。
  - 「已通过仓库写权限校验」→「显式指定档（workflow_dispatch、workflow_call）」→「用户负责：触发者自选 ref，自担责任」。
- **强调（唯一）**：中间那条"任何人可触发 → 锁定默认分支 → 最高保守"用琥珀（或危险红边）——这是安全模型的支点。

### 图 2-4　workflow_dispatch 两步分离（`pic/ch02-event-discovery/fig-04.png`）

- **类型**：时序图，两参与者，含 `alt` 分支。
- **参与者**：「用户（UI 或 API）」「GitHub」。
- **画面**：
  - 小标题「第一步 可触发性判定（发现层视角）」：GitHub 自调用「按事件类型查'定义来源 ref 决策表'，对 dispatch 而言来源 ref 是默认分支——检查默认分支上是否有该 workflow 文件、且文件含 `on.workflow_dispatch`」。
  - `alt` 分支：「默认分支上不存在」→ GitHub 返回用户「UI 看不到、API 报 not found」；「存在」→ 用户「触发，指定 ref（默认是默认分支）」。
  - 小标题「第二步 执行版本选择（发现层视角）」：GitHub 自调用「按用户指定的 ref 重新读树——也就是发现层'显式指定档'的落实：取的是所选 ref 树上的 workflow 文件并运行」。
- **强调（唯一）**：两个小标题"可触发性看默认分支（决策表决定来源 ref） / 执行版本看所选 ref（用户另行指定）"的分离——这是 2.3 三档信任分类中"显式指定档"的具体行为，用琥珀标出。

### 图 2-5　发现层实现活动图（`pic/ch02-event-discovery/fig-05.png`）（新增，配 2.8）

- **类型**：活动 / 流程图（纵向主干）。
- **画面**：起点「事件到达」→ 六步顺序动作：
  1. 「事件归一化：统一内部事件结构（event_type / repo / ref / SHA / actor / payload）」
  2. 「查来源 ref 决策表（跟随触发 / 锁定默认分支 / 所选 ref 三档）」
  3. 「ref 解析为 SHA（PR 先后台试合并、生成预合并提交）」
  4. 「按 SHA 从 Git 存储直读 `.github/workflows/` blob（不 checkout、不占执行机）」
  5. 「容错解析：单文件出错只跳过该文件、其余照常」
  6. 「安全收口：fork PR 新增 workflow 不识别、首次贡献者需审批」
  - 终点「命中的 workflow 进入 on 过滤判定」。
  - 旁注框（虚线连到第 4–5 步）：「按 (repo_id, source_sha) 缓存解析结果，SHA 不变永久有效」。
- **强调（唯一）**：第 4 步「不 checkout、不占执行机」——发现全程在 Git 存储侧、毫秒级，是关键实现取舍，用琥珀。
- **注意**：图内只画流程、不标"可观测/实现取舍"字样，也无篇号。

---

## 四、篇 3　ch03a / ch03b / ch03c

### 图 3-1　预合并重算时机（`pic/ch03a-trigger-decision/fig-01.png`）

- **类型**：时序图，三参与者。
- **参与者**：「PR 作者」「base 分支维护方」「GitHub」。
- **画面**（四种情形：PR 打开基线 + 三种后续变体，用分隔小标题）：
  - **基线 · PR 打开时**：作者「创建 PR（head→base）」→ GitHub「试合并 head+base，生成 `refs/pull/N/merge`」→「触发 pull_request.opened，基于 merge ref 跑」。
  - **变体一 · head 推进**：作者「向 head push」→ GitHub「重算预合并、更新 merge ref」→「触发 synchronize，重跑」。
  - **变体二 · base 推进（**反直觉**）**：维护方「向 base push（与本 PR 无关）」→ GitHub「**不重算**预合并、merge ref 不变」「**不触发**任何 pull_request 活动」（右侧注「PR 上 CI 不自动重跑，UI 可能提示 base 已更新」）。
  - **变体三 · 手动更新**：作者「点 Update branch」→ GitHub「把 base 合入 head」→「触发 synchronize，重算重跑」。
- **强调（唯一）**：情形二「base 推进不重算、不触发」——最反直觉，用琥珀标。

### 图 3-2　on 在触发链中的位置（`pic/ch03a-trigger-decision/fig-02.png`）

- **类型**：横向流程图。
- **画面**：「事件（push / PR / tag / 评论 / 定时…）」→（标「平台分发」）→「event payload（含 ref、SHA、触发者、activity type）」→「workflow 的 on 配置（本章主角）」→（标「判定通过」）→「创建 workflow run」→「在 PR 或 commit 上生成 check」。另一条支线：「Pull Request」→（标「平台试合并」）→「`refs/pull/N/merge` 预合并提交」-.（标「pull_request 事件基于此运行」虚线）.→「创建 workflow run」。
- **强调（唯一）**：「on 配置（本章主角）」框，用琥珀。

### 图 3-3　五级触发判定树（`pic/ch03a-trigger-decision/fig-03.png`）

- **类型**：判定树（自上而下，菱形判定）。
- **画面**：「事件发生」→「平台按事件类型确定定义来源 ref，读该树下 `.github/workflows/` 的所有 yaml」→ 五级菱形依次：
  1. 「步骤一：on 是否含此事件类型？」否→「不触发；无任何痕迹」；是↓
  2. 「步骤二：types 是否命中？（未写 types 用默认集合）」否→不触发；是↓
  3. 「步骤三：提交信息是否含 skip 标记？（仅 push / pull_request 评估）」是→「跳过；与过滤器跳过的 check 行为不同」；否↓
  4. 「步骤四：branches / tags 过滤是否通过？（PR 的 branches 比对 base 分支名）」否→「跳过；check 留 Pending，required 时阻塞合并」；是↓
  5. 「步骤五：paths 过滤是否通过？（对 diff 出的变更文件集判定）」否→同上 Pending；是→「创建 workflow run」。
- **强调（唯一）**：两类不同的"跳过"终点——skip 标记跳过 vs 过滤跳过（Pending 阻塞）行为不同，用琥珀区分这两个终点框。
- **注意**：原 mermaid 菱形里的（3.3）（3.4）（3.9）（3.5/3.6）（3.7）节号全部去掉，只留"步骤一…五"与判定问题。

### 图 3-4　三点比较的提交图（`pic/ch03b-branch-path-filter/fig-01.png`）

- **类型**：Git 提交图（gitGraph 风格）。
- **画面**：main 线上提交 `base-1`→`base-2`→（feature 从此分叉）→`base-3（别人合入）`；feature 线上 `f-1`→`f-2`→`f-3（你的最新）`。标出 `base-2` 为 **merge-base**（head 与 base 的分叉点）。
- **强调（唯一）**：merge-base 节点（`base-2`）——三点比较 `head vs merge-base` 的基准就是它，用琥珀标注；点明"`base-3` 是别人后来合入的，不计入本 PR 的 diff"。

### 图 3-5　pull_request 与 pull_request_target 对照（`pic/ch03c-skip-reference/fig-01.png`）

- **类型**：左右对照图。
- **画面**：左组「pull_request」四条：「读哪份 yaml：预合并树」「默认 checkout：预合并提交」「fork 来源时 GITHUB_TOKEN：只读」「fork 来源时 secrets：不注入」；右组「pull_request_target」四条：「读哪份 yaml：base 默认分支」「默认 checkout：base 默认分支代码」「fork 来源时 GITHUB_TOKEN：读写」「fork 来源时 secrets：注入」。左组虚线标「安全风险低」→「跑 CI 测试构建」；右组虚线标「安全风险高」→「label PR、评论 PR；需谨慎防 pwn request」。
- **强调（唯一）**：右组（pull_request_target，特权 + 高危）用危险红，与左组安全绿对比——同维度横向对齐（读 yaml / checkout / token / secrets 四行各自对齐）。

### 图 3-6　PR 事件的双路径并行（`pic/ch03c-skip-reference/fig-02.png`）（由 3.14 的 mermaid 转位图）

- **类型**：流程图（分叉并行）。
- **画面**：「PR 事件到达」→「并行分发」，分出两条互不阻塞的路径：
  - 「路径 A：pull_request｜读 merge commit 上的 yaml｜受限上下文」（安全绿）
  - 「路径 B：pull_request_target｜读默认分支上的 yaml｜特权上下文」（危险红）
  - 两条之间用虚线连、标「各自独立判定、互不阻塞」。
- **强调（唯一）**：两条路径的**物理隔离**——来源 commit 不同、信任边界不同；用配色（A 绿 / B 红）+ 中间虚线点出隔离。

### 图 3-7　pull_request_target 路径的六步主流程（外加派发）`pic/ch03c-skip-reference/fig-03.png`（由 3.14 的 mermaid 转位图）

- **类型**：时序图，四参与者，带步骤序号。
- **参与者**：「PR 事件」「平台服务端」「Git 存储」「Runner」。
- **消息序列**（六步主流程 STEP 0~5，编号 0~6；外加派发一个动作，编号 7。共 8 个动作）:
  0. PR 事件 → 服务端：STEP 0 安全闸（base 是真实分支引用、action 在白名单）
  1. 服务端 自调用：STEP 1 解析默认分支 → source_sha
  2. 服务端 → Git 存储：STEP 2 从 source_sha 读 `.github/workflows/`
  3. Git 存储 →（虚线返回）→ 服务端：仅读默认分支这一处，不碰 merge commit / fork
  4. 服务端 自调用：STEP 3 解析 + 触发器匹配（types / branches / paths）
  5. 服务端 自调用：STEP 4 组装特权上下文（全 secrets、读写 token），此前先做闸三防御性断言（workflow_source_sha == default_branch_head）
  6. 服务端 自调用：STEP 5 环境保护规则按默认分支 ref 评估
  7. 服务端 →（实线，标「派发 job」）→ Runner：开始执行
- **强调（唯一）**：STEP 2「只读默认分支这一处」与 STEP 4 之前的来源校验——两者是核心不变量的落实，用琥珀标 STEP 2。

---

## 五、篇 4　ch04-special-triggers

### 图 4-1　特殊触发的来源分类（`pic/ch04-special-triggers/fig-01.png`）

- **类型**：分类结构图。
- **画面**：四组事件按驱动类型分组——「时间驱动：schedule」「人工 / 外部 API 驱动：workflow_dispatch、repository_dispatch」「上游驱动：workflow_run」「仓库元数据驱动：issue_comment」。全部用虚线指向中心框「默认分支 yaml」；workflow_dispatch 那条虚线额外标「可触发性看默认分支、执行版本看所选 ref」。（pull_request_review / pull_request_review_comment 属 PR 事件族、读预合并 ref，不进本图。）
- **强调（唯一）**：中心「默认分支 yaml」——这些事件统一锁默认分支，用琥珀。

### 图 4-2　特殊触发的通用判定（`pic/ch04-special-triggers/fig-02.png`）

- **类型**：流程图。
- **画面**：「特定条件出现（时刻到 / 用户操作 / API 调用 / 上游完成 / 评论）」→「读默认分支或所选 ref 的 yaml」→ 菱形「on 是否含此事件类型？」否→「不触发」；是→ 菱形「是否有 types 过滤？」命中→「创建 run（运行在默认分支或所选 ref 的上下文）」；否→「不触发」。
- **强调（唯一）**：终点框「运行在默认分支（或所选 ref）的上下文」——与篇 3 五级链相比，这些事件省去了 branches / paths，用琥珀点出。

### 图 4-3　schedule 生命周期（`pic/ch04-special-triggers/fig-03.png`）

- **类型**：流程 / 状态图（横向）。
- **画面**：「默认分支上的 cron 声明」→（标「注册」）→「平台调度器」→（标「到点」）→ 菱形「仓库活跃？」否（标「连续 60 天无活动」）→「自动停用（UI 提示可重新启用）」；是→「以默认分支最新 SHA 创建 run」→「高负载时段（尤其整点）可能延迟、甚至偶发丢失——非准时保证」。
- **强调（唯一）**：「连续 60 天无活动 → 自动停用」分支，用琥珀——长期沉睡仓库的隐性运维坑。

### 图 4-4　workflow_dispatch 两步分离（`pic/ch04-special-triggers/fig-04.png`）

- **类型**：时序图，两参与者，含 `alt`。与图 2-4 同构（同一机制在两章的两个视角），但**本图侧重"两步分离给用户的约束"**——不是发现层怎么选树，而是用户必须先把骨架合入默认分支才能在 PR 阶段手动验证。
- **参与者**：「用户（UI 或 API）」「GitHub」。
- **画面**：小标题「第一步 可触发性判定（用户视角）」：GitHub 自调用「默认分支上是否有该 workflow 文件、且含 `on.workflow_dispatch`？」——这意味着在 feature 分支上新写的 dispatch workflow、PR 未合入默认分支前，UI 上根本看不到；用户必须先把骨架合入默认分支才可手动触发。`alt`「默认分支上不存在」→「UI 看不到、API 返回 not found」、「存在」→ 用户「触发，选择 ref（默认是默认分支）」；小标题「第二步 执行版本选择（用户视角）」：「读所选 ref 树上的 workflow 文件并运行」——允许 PR 阶段把具体逻辑放在分支上、靠 dispatch 选 ref 来验证未合入的版本。
- **强调（唯一）**：两个小标题"可触发性 / 执行版本"分离带来的**调试约束**——dispatch 是 schedule 等事件唯一可在 PR 阶段验证的合并前调试通道，代价是先合一份骨架，用琥珀标出。

---

## 六、篇 5　ch05-contexts

### 图 5-1　表达式、上下文与时机（`pic/ch05-contexts/fig-01.png`）

- **类型**：结构图。
- **画面**：「表达式 `${{ }}`」分两路——「引用」→「12 个上下文」、「调用」→「内置函数（contains / hashFiles / fromJSON …）」。「12 个上下文」按"就绪时刻"分两拨：「编排期就绪：github、vars、secrets、inputs、strategy、matrix」「运行期才填充：env、job、steps、runner、needs」。表达式按"求值时刻取决于字段"也分两拨：「编排期字段：runs-on、if、strategy、concurrency、environment、container」「运行期字段：run、with、env、name」。
- **强调（唯一）**：「就绪时刻」与「求值时刻」要对得上——编排期字段引用运行期才就绪的上下文（如 `runs-on` 引用 `secrets`）必落空，这是全章总纲，用琥珀点出这条对齐关系。

### 图 5-2　编排期 / 运行期求值时序（`pic/ch05-contexts/fig-02.png`）

- **类型**：时序图，两参与者。
- **参与者**：「GitHub 服务端（编排期）」「Runner（运行期）」。
- **画面**：服务端「创建 run」→自调用「求值 job 级字段：runs-on、if、strategy、concurrency、environment、container」（旁注「此刻无 runner、无 step 输出、secrets 未注入」）→「展开 matrix → 一组 job 实例」→「决断 permissions，选定要注入的 secrets」→（实线，标「派发 job：定义 + 上下文快照 + 凭据包」）→ Runner（旁注「此刻机器、环境、secrets 已就位」）→自调用「逐 step 求值：run、with、env、step 级 if、name」→「steps / job / runner / needs 随执行填充」。
- **强调（唯一）**：那条「派发 job」线——编排期 / 运行期分界，secrets 在此之后才注入，用琥珀。

### 图 5-3　env 与 permissions 的层级（`pic/ch05-contexts/fig-03.png`）

- **类型**：层级覆盖图。
- **画面**：三层「workflow 级（env：全局默认；permissions：全局基线）」→「job 级（env：同名覆盖 workflow 级；permissions：整组替换 workflow 级）」→「step 级（env：同名再覆盖）」。env 三级串联（workflow→job→step），permissions 两级（workflow→job）。
- **强调（唯一）**：permissions 的「整组替换」与 env 的「同名覆盖」是两种不同的继承语义，用琥珀对比标注。

### 图 5-4　两阶段求值的实现（`pic/ch05-contexts/fig-04.png`）（新增，配 5.11）

- **类型**：结构图。
- **画面**：左「服务端编排期求值器（处理 runs-on、if、strategy、concurrency、environment、container）」，右「Runner 运行期求值器（处理 run、with、env、name、step 级 if）」；两者之间一道门「上下文可用性白名单（fail-closed：没列入即不可用）」；服务端求值器旁标「secrets 绝不可见」；一条「每 job 一份上下文快照 + 凭据包」箭头从服务端 →Runner；Runner 求值器旁标「secrets 在此注入」。
- **强调（唯一）**：「secrets 在派发后才于 Runner 侧注入」——编排期求值器绝不碰 secrets，这条安全红线用琥珀贯通两侧。
- **注意**：图内不标"可观测 / 实现取舍"字样，无篇号。

---

## 七、篇 6　ch06-job-orchestration

### 图 6-1　编排概念关系（`pic/ch06-job-orchestration/fig-01.png`）

- **类型**：概念关系图。
- **画面**：「workflow run」→「job DAG（needs 构成）」→ 分出「job A」「job B」；job A「matrix 展开」→「A 的多个实例（A(linux,18)、A(linux,20)、A(win,18)、A(win,20)）」；job B「environment」→「受保护环境，可能进入 waiting 等审批」；实例「runs-on 匹配」→「runner」；环境「审批通过后 runs-on 匹配」→「runner」；外挂「concurrency 组」一框，**两条虚线**分别标「约束」向外指：**虚线 1** 指向"workflow run"框，标「workflow 级：约束整个 run」；**虚线 2** 指向"job A"框，标「job 级：约束单 job」。
- **强调（唯一）**：「concurrency 组」那道悬在外面、约束整个 run 或单 job 的闸，用琥珀。

### 图 6-2　needs 拓扑推进（`pic/ch06-job-orchestration/fig-02.png`）

- **类型**：DAG 流程图（横向）。
- **画面**：「build」→「test」与「lint」（并行）→「deploy」（test、lint 都成功后）。build 用安全绿、deploy 用强调色。
- **强调（唯一）**：deploy——它要等 test 与 lint 都成功才放行，体现"所有上游成功才推进"，用琥珀。

### 图 6-3　matrix 展开（`pic/ch06-job-orchestration/fig-03.png`）

- **类型**：展开流程图。
- **画面**：「matrix：os [ubuntu, windows]、node [18, 20]」→「笛卡尔积展开」→ 四组合「ubuntu,18」「ubuntu,20」「windows,18」「windows,20」；「windows,18」用**虚线划去、标「exclude 删除：被剔除」**；另有「include 追加：ubuntu, 22, experimental」；保留的组合 + include →「各成一个独立 job 实例并行」。
- **强调（唯一）**：「先排除后包含」——exclude 与 include 的次序，用琥珀标这两个操作。

### 图 6-4　fail-fast 对照（`pic/ch06-job-orchestration/fig-04.png`）

- **类型**：左右对照图。
- **画面**：左「fail-fast: true（默认）」：组合 1 失败 →（标「立即取消」）→ 组合 2（进行中→取消）、组合 3（排队→取消）；右「fail-fast: false」：组合 1 失败 -.（标「不影响」）.→ 组合 2（跑完）、组合 3（跑完）。
- **强调（唯一）**：左侧「立即取消全组」（默认行为）用危险红，与右侧各自跑完的安全绿对比。

### 图 6-5　concurrency 取消 / 排队判定（`pic/ch06-job-orchestration/fig-05.png`）

- **类型**：判定流程图。
- **画面**：「新 run 进入并发组」→ 菱形「组内有进行中的？」否→「直接开跑」；是→ 菱形「cancel-in-progress？」true→「取消进行中的，新的接替」；false（默认）→「新的排队 pending」→ 菱形「又来一个新的？」是→「取消正在排队的那个，最新的占据排队位」。
- **强调（唯一）**：「cancel-in-progress」这个开关分出"取消"与"排队"两种语义，用琥珀标该菱形。

### 图 6-6　environment 审批时序（`pic/ch06-job-orchestration/fig-06.png`）

- **类型**：时序图，三参与者，含 `alt`。
- **参与者**：「GitHub 服务端」「审批人」「Runner」。
- **画面**：服务端「deploy job 就绪，声明 environment: production」→「检查保护规则：需要审批」→（旁注「job 进入 waiting 状态」）→ 通知审批人；`alt`「批准」→审批人「点击 Approve」→服务端「派发 job 执行」给 Runner；「拒绝 / 超时」→「job 结束，conclusion = cancelled」。
- **强调（唯一）**：「job 进入 waiting 状态」——等人而非等机器，用琥珀。

### 图 6-7　runs-on 标签匹配与长轮询（`pic/ch06-job-orchestration/fig-07.png`）

- **类型**：时序图，三参与者，含 `loop`。
- **参与者**：「服务端」「runner 池」「匹配上的 runner」。
- **画面**：服务端「编排期求值 runs-on → 得到标签集」→「job 入队，标注所需标签」；`loop` runner 长轮询：runner「我是 [self-hosted, linux, x64]，有活吗」→ runner 池「有匹配标签的 job，拿去」；runner「领取 job，开始执行」。
- **强调（唯一）**：「runner 长轮询来拉、不是服务端去推」——用琥珀标 loop。

### 图 6-8　服务端调度循环（`pic/ch06-job-orchestration/fig-08.png`）（新增，配 6.8）

- **类型**：流程图（带回环）。
- **画面**：「run 创建：jobs 解析成 DAG，matrix 静态展开成实例」→「就绪集：未满足上游计数归零的实例」→ 依次三道闸「concurrency 槽位」「environment 门禁（需审批→waiting）」「账户并发上限」→「派发：runs-on 求值成标签集，连同上下文快照、凭据包交派发层」→「实例回传终态」→（回环箭头标「成功递减下游计数 / 失败按 if 传播 / matrix 按 fail-fast」，指回「就绪集」）。
- **强调（唯一）**：「终态回灌驱动下一轮」那条回环——调度循环的闭环，用琥珀。
- **注意**：与图 6-7 衔接（派发层即 runner 长轮询）；图内无篇号。

---

## 八、篇 7　ch07-runner-protocol

### 图 7-1　三类 runner 概念关系（`pic/ch07-runner-protocol/fig-01.png`）

- **类型**：概念关系图（横向）。
- **画面**：「GitHub 服务端」→「job 队列（按标签标注）」；三类 runner「托管 runner（每 job 新机器）」「self-hosted runner（常驻自有机器）」「ARC 动态 runner（K8s Pod 按需起）」各用「长轮询拉取」指向队列；三者再用「执行 + 回传日志状态」指回服务端。
- **强调（唯一）**：三类 runner 做的是同一件事——「主动来拉、不是服务端去推」，用琥珀。

### 图 7-2　领取 job 的完整时序（`pic/ch07-runner-protocol/fig-02.png`）

- **类型**：时序图，三参与者，含 `loop`、`alt`。
- **参与者**：「GitHub 服务端」「job 队列」「runner（常驻轮询）」。
- **画面**：旁注「编排期把 job 放入队列，标注所需标签」；服务端「job 入队 [self-hosted, linux]」；`loop` 长轮询：runner「我在线，标签 [self-hosted, linux, x64]，有活吗」→ `alt`「有匹配的 job」→服务端「派发该 job（定义 + 上下文快照 + 凭据包）」、「暂时没有」→「挂住连接，有活再返回」；runner「准备环境、checkout、逐 step 执行」；`loop` 执行期间「心跳 + 实时日志分块上传」；runner「回传最终状态、step 结论、job outputs」。
- **强调（唯一）**：「凭据包随 job 一次性下发，执行中不可追加」——派发那条消息，用琥珀。

### 图 7-3　托管 vs self-hosted 残留（`pic/ch07-runner-protocol/fig-03.png`）

- **类型**：左右对照图。
- **画面**：
  - 左栏标题条「**托管 runner：每 job 一台新虚拟机，结束销毁**」；内容：job1（新机器）→（标「销毁」）→「彻底清除」；job2（又一台新机器）。左栏整体用安全绿框。
  - 右栏标题条「**self-hosted runner：常驻自有机器，job 间可能残留**」；内容：job1 →（标「残留文件 / 进程」）→「同一台机器」→（标「可能被读到」）→ job2。右栏整体用危险红框。
- **强调（唯一）**：右侧 self-hosted 的「残留 → 可能被下个 job 读到」，用危险红。

### 图 7-4　日志与状态回传（`pic/ch07-runner-protocol/fig-04.png`）

- **类型**：时序图，三参与者，含 `loop`。
- **参与者**：「runner」「服务端」「你的浏览器」。
- **画面**：`loop` 每个 step 执行中：runner「上传日志块 + 心跳」→服务端「推送增量日志（实时滚动）」给浏览器；runner「step 结束 → 上报该 step 的 outcome / conclusion」「job 结束 → 上报 job 结论 + outputs」；服务端「日志落盘归档，进入保留期」。
- **强调（唯一）**：「日志流式实时回传」（loop 那段），用琥珀。

### 图 7-5　ARC 弹性 runner（`pic/ch07-runner-protocol/fig-05.png`）

- **类型**：流程图（横向）。
- **画面**：「GitHub job 队列」→（标「有 job 待处理」）→「ARC 控制器」→（标「拉起」）→「runner Pod 1」「runner Pod 2」→「领 job 执行」回到队列；每个 Pod「job 完成」→「销毁 Pod」。
- **强调（唯一）**：「用完即弃（Pod 按需起、用完销）」，用琥珀。

### 图 7-6　派发协议的服务端状态（`pic/ch07-runner-protocol/fig-06.png`）（新增，配 7.6）

- **类型**：结构 + 流程图。
- **画面**：上半部"服务端要维护的四样状态"并列：「标签 → 空闲 runner 倒排索引」「每个在线 runner 一个长轮询等待通道」「每个已派发 job 的租约（runner 标识 + 到期时间 + 心跳续约）」「派发前才铸造的一次性凭据包」。下半部一个 job 的流转：「入队」→（标「子集匹配」）→「领取（原子操作，建立租约）」→「派发（带凭据包）」→「心跳续约 / 超时回收」→「终态回传，释放租约」→（虚线标「驱动调度回灌」指向篇 6 的调度循环）。
- **强调（唯一）**：「原子领取 + 租约」——保证每个 job 恰好被执行一次，用琥珀。
- **注意**：图内无篇号；服务端状态属机制设计、不断言内部实现，但图内只画状态与流转、不加这类旁白字样。

---

## 九、篇 8　ch08-step-execution

### 图 8-1　step 失败传播（`pic/ch08-step-execution/fig-01.png`）

- **类型**：流程图。
- **画面**：「job」→「step 1: uses action」「step 2: run 脚本」「step 3: uses action」；step 2「退出码」→ 菱形「0？」是→「step 成功」；非 0 → 菱形「continue-on-error？」false（默认）→「job 失败，后续 step 默认跳过」；true→「conclusion 改写为 success，继续」。
- **强调（唯一）**：「continue-on-error: true 把 failure 改写为 success」，用琥珀。

### 图 8-2　四类 step 执行路径（`pic/ch08-step-execution/fig-02.png`）

- **类型**：流程图（汇聚）。
- **画面**：菱形「step 类型判定」分四路：「run」→「shell 进程执行脚本 → 进程退出码」；「uses: JS action」→「runner 上 Node 直接执行 → 进程退出码」；「uses: Docker action」→「拉镜像 → 容器内执行 → 容器退出码」；「uses: composite」→「展开为多个子 step → 串联各子 step 结果」；四路都汇入「应用 continue-on-error / if，得到 step conclusion」。
- **强调（唯一）**：四类路径最终「都归结为一个退出码、汇入同一套失败语义」，用琥珀标汇聚框。

### 图 8-3　退出码 × continue-on-error × if 决策树（`pic/ch08-step-execution/fig-03.png`）

- **类型**：判定树。
- **画面**：菱形「step 退出码」→「0 成功」→「conclusion = success」；「非 0 失败」→ 菱形「continue-on-error？」true→「conclusion 改写为 success」；false（默认）→「conclusion = failure」。「success」与「改写 success」→「后续默认 step（if: success）继续跑」；「failure」→「后续默认 step 跳过」，且→「if: always() / failure() 的 step 仍跑」。
- **强调（唯一）**：「failure 后，if: always() / failure() 的 step 仍跑」那条独立分支，用琥珀。

### 图 8-4　re-run 的 SHA 冻结（`pic/ch08-step-execution/fig-04.png`）

- **类型**：时序图，三参与者。
- **参与者**：「原始事件（commit A）」「首次运行」「重跑」。
- **画面**：原始事件「触发，GITHUB_SHA = A」→ 首次运行（旁注「失败」）；几天后（旁注「点 Re-run」）→ 重跑「仍用 GITHUB_SHA = A、GITHUB_REF = 原始 ref」（旁注「即使分支已前进到 commit C，重跑的也是 A，不是 C」）。
- **强调（唯一）**：「重跑冻结原始 SHA，不取最新」，用琥珀。

### 图 8-5　pre / main / post 钩子顺序（`pic/ch08-step-execution/fig-05.png`）

- **类型**：横向流程图。
- **画面**：「所有 action 的 pre（按声明顺序）」→「step1 main」→「step2 main」→「step3 main」→「所有 action 的 post（逆序）」。
- **强调（唯一）**：「post 按逆序执行」，用琥珀。

---

## 十、篇 9　ch09-data-protocol

### 图 9-1　文件协议与命令协议（`pic/ch09-data-protocol/fig-01.png`）

- **类型**：流程图。
- **画面**：容器「step 1 执行中」内两件事——「写 `$GITHUB_ENV` / `$GITHUB_OUTPUT` / `$GITHUB_PATH`」与「打印 `::error::` 等命令到 stdout」。写文件 →（标「step 结束后」）→「runner 读取这些文件」→（标「下一 step 启动时注入」）→「step 2 读到新 env / PATH」；打印命令 →（标「实时解析」）→「日志标注 / 分组 / 打码」。
- **强调（唯一）**：「下一 step 启动时注入」——文件协议是跨 step 传递的主路，用琥珀。

### 图 9-2　GITHUB_ENV 写入时序（`pic/ch09-data-protocol/fig-02.png`）

- **类型**：时序图，三参与者。
- **参与者**：「step 1 进程」「runner」「step 2 进程」。
- **画面**：step 1「`echo "X=1" >> $GITHUB_ENV`（写文件）」（旁注「此刻 step 1 自己的环境里没有 X——它的进程环境是启动时复制的快照」）→「step 1 结束」→ runner「读取 `$GITHUB_ENV` 文件，解析出 X=1」→「启动 step 2 进程，把 X=1 注入它的环境」→ step 2「读到 `$X` = 1」。
- **强调（唯一）**：旁注「写文件的当前 step 自己看不到 X，下一 step 才看到」——进程环境快照的本质，用琥珀。

### 图 9-3　GITHUB_OUTPUT 跨 step / 跨 job（`pic/ch09-data-protocol/fig-03.png`）

- **类型**：流程图（横向）。
- **画面**：「step 写 `$GITHUB_OUTPUT`：version=1.2.3」分两路——（标「同 job」）→「后续 step 读 `steps.id.outputs.version`」；（标「job 级 outputs: 导出」）→「job 的 outputs」→（标「经 needs」）→「下游 job 读 `needs.build.outputs.version`」。
- **强调（唯一）**：「跨 job 必须经 job 级 outputs 显式导出 + needs」那条路，用琥珀。

### 图 9-4　命令协议的安全演进（`pic/ch09-data-protocol/fig-04.png`）

- **类型**：左右对照图。
- **画面**：左「旧设计（已废弃，有 CVE-2020-15228）」：「step 打印 `::set-env::X::1` 到 stdout」→（标「runner 解析每行 stdout」）→「设置环境变量」；另有「回显不可信内容（PR 标题里藏 `::set-env::`）」→（标「也被解析」）→「设置环境变量」。右「新设计（文件协议）」：「step 写 `$GITHUB_ENV` 文件」→（标「runner 读文件」）→「设置环境变量」；「回显不可信内容」-.（标「无法触发」）.→「设置环境变量」。
- **强调（唯一）**：左侧「回显不可信内容也被解析」（漏洞根因）用危险红，与右侧「无法触发」的安全绿对比。

---

## 十一、篇 10　ch10-security

### 图 10-1　信任锚与来源判定（`pic/ch10-security/fig-01.png`）

- **类型**：判定 + 关系图。
- **画面**：「Pull Request」→ 菱形「代码来源可信？」→「同仓分支（提议者有写权限）」→「可信：给 secrets + 写 token」；「外部 fork」→「不可信：只读 token + 无 secrets」。另：「默认分支 workflow 定义」-.（标「信任锚点」）.→「决定权限与 secret」；「pull_request_target」-.（标「读默认分支定义，但若 checkout PR 代码则危险」）.→「pwn request 风险」。
- **强调（唯一）**：「pull_request_target → pwn request 风险」那条，用危险红。

### 图 10-2　GITHUB_TOKEN 铸造决策（`pic/ch10-security/fig-02.png`）

- **类型**：判定流程图。
- **画面**：「job 启动」→「平台铸造 GITHUB_TOKEN」→ 菱形「PR 来自 fork？」是→「强制只读（permissions 写 write 也无效）」；否→ 菱形「有 permissions 声明？」有→「整组替换：列出的按声明，未列出的 none」；无→「用仓库 / 组织默认权限」。
- **强调（唯一）**：「fork → 强制只读，permissions 写也无效」，用危险红 / 琥珀。

### 图 10-3　来源 × 权限矩阵（`pic/ch10-security/fig-03.png`）

- **类型**：判定 / 分类图。
- **画面**：「PR 触发」→ 菱形「来源」四分支：「同仓分支」→「token 可写 + 有 secrets（提议者本有写权限）」；「fork + pull_request」→「token 只读 + 无 secrets（最强保护）」；「fork + pull_request_target」→「token 可写 + 有 secrets（高危）」；「Dependabot」→「受限 + Dependabot 专用 secrets」。
- **强调（唯一）**：「fork + pull_request_target → 可写 + 有 secrets（高危）」用危险红；「fork + pull_request → 最强保护」用安全绿，形成对比。

### 图 10-4　pwn request 攻击链（`pic/ch10-security/fig-04.png`）

- **类型**：时序图，三参与者。
- **参与者**：「攻击者（fork PR）」「GitHub」「pull_request_target workflow」。
- **画面**：攻击者「开 fork PR，build 脚本里藏恶意代码」→ GitHub「触发 pull_request_target（带 secrets + 写 token）」→ workflow「checkout PR head（拉了恶意代码）」→「npm build 执行了恶意代码」→「secret 被外发 / 仓库被改写」回到攻击者。
- **强调（唯一）**：「checkout PR head 拉了恶意代码」那一步——攻击链的关键失误，用危险红。

### 图 10-5　OIDC 换据时序（`pic/ch10-security/fig-05.png`）

- **类型**：时序图，三参与者。
- **参与者**：「workflow」「GitHub OIDC Provider」「云厂商（AWS 等）」。
- **画面**：workflow「请求 OIDC 身份令牌（带 job 身份声明）」→ Provider「签发短期 JWT」→ workflow「用 JWT 换临时凭据」→ 云厂商「校验 JWT 来源（仓库 / 分支 / 环境）」→「颁发短期访问凭据」→ workflow「用临时凭据操作资源」。
- **强调（唯一）**：云厂商「校验 JWT 来源」那步——OIDC 安全性的落点（信任策略 sub 收窄），用琥珀。

---

## 十二、篇 11　ch11-reuse-composition

### 图 11-1　workflow_call 跨边界（`pic/ch11-reuse-composition/fig-01.png`）

- **类型**：流程 / 关系图。
- **画面**：「caller workflow」→（标「uses: org/repo/.github/workflows/x.yml@ref」）→「callee（可重用工作流）」；caller「with: 显式传」→「inputs → callee 可读」；caller「secrets: inherit 或逐个」→「secrets → callee 可读」；caller -.（标「workflow 级 env 不透传」）.→「callee 读不到 caller 的 env」；callee「on.workflow_call.outputs」→「outputs → caller 可读」。
- **强调（唯一）**：那条虚线「workflow 级 env 不透传」——与能过边界的 inputs/secrets/outputs 对比，用琥珀（虚线）。

### 图 11-2　跨边界上下文取值（`pic/ch11-reuse-composition/fig-02.png`）

- **类型**：左右对照图。
- **画面**：左「caller」：「github：本次事件」「env：FOO=bar」「vars：caller 仓库的」「secrets：caller 的」。右「callee（可重用工作流）」：「github = caller 的（恒等）」「env：读不到 caller 的 FOO」「vars = caller 仓库的」「secrets：仅 inherit 或显式传来的」「inputs：caller 经 with 传来的」。连线：github「恒为 caller」（实线）；env「不透传」（虚线）；vars「用 caller 仓库的」（实线）；secrets「inherit / 显式，一层」（实线）；caller「with」→ inputs（实线）。
- **强调（唯一）**：「github 恒为 caller」与「env 不透传」两条最反直觉，用琥珀标这两条连线。

### 图 11-3　可重用工作流 vs composite action（`pic/ch11-reuse-composition/fig-03.png`）

- **类型**：左右对照图。
- **画面**：左「可重用工作流（job 级）」：「作为独立 job 跑，自己的 runner」。右「composite action（step 级）」：「展开成几个 step，共享调用方 job 的 runner」。
- **强调（唯一）**：「job 级（独立 runner） vs step 级（共享 runner）」这条粒度差异，用琥珀。

---

## 十三、篇 12　ch12-cache-artifact

### 图 12-1　cache vs artifact 性格（`pic/ch12-cache-artifact/fig-01.png`）

- **类型**：左右对照图。
- **画面**：左「cache：加速层」：「key 命中 → 还原依赖」「未命中 → 重新装（照样能跑）」「可被逐出」。右「artifact：交付物」：「上传产出文件」「保留期内保证可下载」「跨 job / 跨 run 取用」。
- **强调（唯一）**：「cache 丢了能扛 vs artifact 丢了要命」的反差——左栏「未命中照样能跑」与右栏「保证可下载」各用一句点出，用琥珀。

### 图 12-2　缓存命中判定（`pic/ch12-cache-artifact/fig-02.png`）

- **类型**：判定流程图。
- **画面**：「job 开始，查缓存」→ 菱形「key 精确命中？」是→「还原该缓存（hit）」；否→ 菱形「restore-keys 前缀匹配？」有→「还原最近的前缀匹配缓存（partial hit）」；无→「未命中，job 照常跑」；三者都→「执行」→ 菱形「key 在本次未命中？」是→「job 成功结束时，用 key 保存新缓存」。
- **强调（唯一）**：「精确命中 / 前缀回退 / 未命中」三分支，用琥珀标"前缀回退（partial hit）"这条最易忽略的。

### 图 12-3　缓存的分支作用域（`pic/ch12-cache-artifact/fig-03.png`）

- **类型**：关系图。
- **画面**：「默认分支 main 的缓存」→「feature-A 能读 main 的缓存」「feature-B 能读 main 的缓存」；「feature-A 自己存的缓存」-.→「feature-B 读不到」；「feature-B 自己存的缓存」-.→「feature-A 读不到」。
- **强调（唯一）**：「功能分支之间互相读不到对方缓存」（防投毒），用琥珀。

### 图 12-4　artifact 的流转（`pic/ch12-cache-artifact/fig-04.png`）

- **类型**：流程图（横向）。
- **画面**：「build job（upload-artifact）」→（标「存到 run 级存储」）→「artifact 存储」；存储分三路——（标「同 run 内」）→「deploy job（download-artifact）」；（标「跨 run，经 API」）→「其他 run / workflow_run 下游」；（标「保留期内」）→「人工从 UI 下载」。
- **强调（唯一）**：「同 run 内直接取 vs 跨 run 需经 API」的区别，用琥珀。

---

## 十四、篇 13　ch13-service-containers

### 图 13-1　服务容器的网络拓扑（`pic/ch13-service-containers/fig-01.png`）

- **类型**：结构 / 包含图。
- **画面**：「runner」外框；内含容器「一个 job 的生命周期内」，其中：「job 专属 Docker 网络」「step 执行体（run 脚本 / action）」「服务容器 postgres」「服务容器 redis」；step 执行体「连接」postgres、redis；postgres、redis、step 都用虚线标「同网络」连到「job 专属 Docker 网络」。runner「job 开始时启动」postgres、redis；runner「job 结束时整体销毁」整个 job 框。
- **强调（唯一）**：「job 专属网络 + job 边界整体启停」——服务容器随 job 生灭，用琥珀。

### 图 13-2　服务容器启动时序（`pic/ch13-service-containers/fig-02.png`）

- **类型**：时序图，四参与者，含 `loop`。
- **参与者**：「GitHub 服务端」「Runner」「服务容器」「step 执行体」。
- **画面**：服务端→Runner「派发 job（含 services 定义）」；Runner→服务容器「按 image 拉镜像、创建专属网络」「启动服务容器，应用 ports / env / options」；`loop` 健康检查（若配了 --health-cmd）：Runner「执行 health-cmd」→服务容器「健康 / 未就绪」；旁注「健康检查通过前，step 不开始」；Runner→step「启动 step」；step→服务容器「连接服务（localhost 或 服务名）」；step「结束」；Runner→服务容器「停止并移除、删除网络」；Runner→服务端「上报 job 结论」。
- **强调（唯一）**：「健康检查通过前 step 不开始」（仅在配了 health-cmd 时），用琥珀。

### 图 13-3　连接地址：容器型 vs 宿主型（`pic/ch13-service-containers/fig-03.png`）

- **类型**：左右对照图。
- **画面**：左「情况一：job 配了 container」：「job 容器（step 在此）」→（标「postgres:5432」服务名）→「postgres 容器」。右「情况二：job 在 runner 宿主机」：「runner 宿主机（step 在此）」→（标「localhost:5432」）→「宿主端口 5432」→（标「ports 映射」）→「postgres 容器」。
- **强调（唯一）**：「有 container 用服务名、没有用 localhost + 必须 ports 映射」——记反就连不上，用琥珀对比两侧连接地址。

---

## 十五、篇 14　ch14-key-distinctions

### 图 14-1　四个 SHA 的关系（`pic/ch14-key-distinctions/fig-01.png`）

- **类型**：关系图（提交分叉）。
- **画面**：「merge-base（head 与 base 的分叉处）」分出两支——「base.sha（base 分支最新提交）」与「head.sha（head 分支最新，PR 提议代码）」；两支再汇入「github.sha（预合并提交，试合并 head+base）」；「github.sha」-.（标「actions/checkout 默认检出」）.→「step 看到的'合并后的样子'」。
- **强调（唯一）**：「github.sha 是预合并提交，不在原有任何一条线上；checkout 默认检出的是它」，用琥珀。

---

全书图说明完成。统计：序章 2 + 篇 1 共 3 + 篇 2 共 5（含新增 2-5）+ 篇 3 共 7（含 3-6 / 3-7 由 mermaid 转位图）+ 篇 4 共 4 + 篇 5 共 4（含新增 5-4）+ 篇 6 共 8（含新增 6-8）+ 篇 7 共 6（含新增 7-6）+ 篇 8 共 5 + 篇 9 共 4 + 篇 10 共 5 + 篇 11 共 3 + 篇 12 共 4 + 篇 13 共 3 + 篇 14 共 1 = 64 张。
