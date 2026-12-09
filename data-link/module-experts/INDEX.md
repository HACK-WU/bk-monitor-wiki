# 模块专家包索引
> 由 expert-team 自动维护

## 项目全局（共享资产）
- 资产：PROJECT.md（项目信息/技术栈/核心服务清单/配套服务关系/架构图/数据流向图/运行环境）
- 说明：所有专家共享的项目全局上下文，创建/使用专家前建议先读
- 维护：expert-team 首次创建/发现全局信息时更新；expert-lookup 使用中发现变化时受限更新

## 告警接入与生命周期专题（专题）
- 模块根：pkg/linkd
- 生成日期：2026-12-02  git commit：8eb457ea803c4ccb65a353702a8c5df65b951737（资产基线，创建/全量更新时刷新）
- 匹配关键词：linkd, 数据链路, datalink, 告警接入, 告警生命周期, Event, Alert, fingerprint, 事件清洗, cleaner, mailbox, 告警丰富, enrich, KAC 兼容, kaccompat, 屏蔽 suppression
- 专题层：T0-专题总览（T1-跨专家契约 暂无）
- 专家清单：
  - 领域模型与接入清洗专家（Event 领域对象、身份生成、来源配置发布与消息清洗入队）
    - 匹配关键词：domain.Event, EventDraft, EventEnrichment, Normalize, GenerateEventID, GenerateAlertID, ParseEventID, StandardCleaner, EventFactory, EventSource, eventsource.Apply, runtimeconfig.Severity, consume.Outcome, 清洗规则, 指纹 fingerprint
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策, C6-数据格式契约（C3 暂无）
    - 实现层：implementation/01-架构, implementation/02-实现（03-数据流转 / 04-模型 / 05-接口 / 06-测试 / 07-运维 暂无）
    - 测试状态：❌ 无法运行（本机无 Go 工具链；按 PROJECT.md 规则跳过测试深挖）
  - 生命周期与合并专家（fingerprint 维度的 Alert 生命周期裁决、合并窗口与活跃索引）
    - 匹配关键词：lifecycle, Alert, AlertLog, AlertChange, merge, 合并窗口, activeindex, 活跃索引, alertqueue, 恢复, 关闭, CAS
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策, C6-数据格式契约（C3 暂无）
    - 实现层：implementation/01-架构, implementation/02-实现（03-数据流转 / 04-模型 / 05-接口 / 06-测试 / 07-运维 暂无）
    - 测试状态：❌ 无法运行（本机无 Go 工具链；按 PROJECT.md 规则跳过测试深挖）
  - 事件丰富专家（Event Enrich 链路、内置场景处理器与外部只读数据源）
    - 匹配关键词：enrich, Processor, onemodel, cmdb, CMDB, jsonpath, textregexp, 丰富结果, event_writer
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C6-数据格式契约（C3 / C4 / C5 暂无）
    - 实现层：implementation/01-架构, implementation/02-实现（03-数据流转 / 04-模型 / 05-接口 / 06-测试 / 07-运维 暂无）
    - 测试状态：❌ 无法运行（本机无 Go 工具链；按 PROJECT.md 规则跳过 06-测试 与 known-failures）
- 控制面与策略专家（管理 API、任务调度、屏蔽复查、策略运行时与 KAC 兼容输出；已拆 3 个子专家）
    - 匹配关键词：controlplane, policy, 管理 API, taskdispatch, taskgroup, kaccompat, KAC 兼容, shieldcheck, suppressioncheck, suppressioncleanup, ingestpreview, eventgen
    - 契约层：批次 0 父专家 C0-使用总览 / C1-能力契约 / C2-使用流程 / C6-数据格式契约；批次 1 子专家「管理与发布」同名四篇；批次 2 子专家「策略运行时」同名四篇；批次 3 子专家「出口与兼容」同名四篇（四批均明确不产出 C3 / C4 / C5）
    - 实现层：批次 0 父专家 implementation/01-架构 + 02-实现；批次 1 子专家 implementation/01-架构 + 02-实现 + agent.md；批次 2 子专家 implementation/01-架构 + 02-实现 + agent.md；批次 3「出口与兼容」implementation/01-架构 + 02-实现 + agent.md
    - 测试状态：❌ 无法运行（本机无 Go 工具链；按 PROJECT.md 规则跳过 06-测试 与 known-failures，改在 02-实现「测试状态」节声明静态结论）
- 存储与可观测专家（Repository 端口与三套后端、遥测与日志、CLI 与进程入口；批次 4）
    - 匹配关键词：store, Repository, ES, Elasticsearch, MySQL, memory, assembly, storetest, VersionToken, ReadWorkPage, 页预算, telemetry, 遥测, MetricCatalog, logging, redactError, blueking, processingerror, Retryable, cli, cmd, linkd.yaml
    - 契约层：C0-使用总览, C1-能力契约（G83–G125）, C2-使用流程（流程 1–12）, C6-数据格式契约（格式 44–48，样本覆盖 5/5）（C3 / C4 / C5 暂无）
    - 实现层：implementation/01-架构, implementation/02-实现 + agent.md（03-数据流转 / 04-模型 / 05-接口 / 06-测试 / 07-运维 暂无）
    - 测试状态：❌ 无法运行（本机无 Go 工具链；按 PROJECT.md 规则跳过 06-测试 与 known-failures，改在 02-实现「测试状态」节声明静态结论）