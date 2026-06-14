# GitHub Actions 运行机制蓝皮书：编排、执行与信任 · 目录

[封面](title.md)

[前言](preface.md)

[序章　如何阅读本书](ch00-prologue.md)

## 第一部分　概念与实现逻辑

### 卷一　事件触发链路
- [篇 1　架构与执行模型总览](ch01-architecture.md)
- [篇 2　事件接收与 workflow 发现](ch02-event-discovery.md)
- [篇 3（上）　触发判定总流程：事件订阅与活动类型](ch03a-trigger-decision.md)
- [篇 3（中）　过滤层：分支、标签、路径与定时](ch03b-branch-path-filter.md)
- [篇 3（下）　跳过机制、行为速查与触发实现链路](ch03c-skip-reference.md)
- [篇 4　特殊触发通道](ch04-special-triggers.md)

### 卷二　调度与执行链路
- [篇 5　Run 初始化、作用域与上下文体系](ch05-contexts.md)
- [篇 6　Job 编排与调度](ch06-job-orchestration.md)
- [篇 7　Runner 派发协议与执行环境](ch07-runner-protocol.md)
- [篇 8　Step 执行与失败/重试语义](ch08-step-execution.md)

### 卷三　数据、安全与组合
- [篇 9　数据传递、Workflow Commands 与环境协议](ch09-data-protocol.md)
- [篇 10　安全与信任模型](ch10-security.md)
- [篇 11　可重用工作流、组合与上下文跨边界传递](ch11-reuse-composition.md)
- [篇 12　缓存与制品机制](ch12-cache-artifact.md)

### 卷四　执行环境扩展
- [篇 13　服务容器：job 旁的附属服务](ch13-service-containers.md)

### 卷五　概念辨析
- [篇 14　关键易混淆概念辨析：SHA、ref 与上下文](ch14-key-distinctions.md)

## 第二部分　工程案例模板库
- [案例库卷首：多维索引](cases-index.md)
- [C1–C2　CI 基础 / 缓存与提速](cases-c1-c2.md)
- [C3–C4　制品发布与版本管理 / 多环境渐进部署](cases-c3-c4.md)
- [C5–C10　安全 / 可重用与组织级治理 / 定时运维 / 监控排错](cases-c5-c10.md)

## 附录
- [附录 A / C / D / E / F](appendix.md)

[后记](afterword.md)

---
全书完成（序章 + 13 篇〔篇 3 分上/中/下三章〕+ 案例库 + 附录）。
