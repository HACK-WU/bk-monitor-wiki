---
name: linkd-domain-cleaner
type: expert
module_root: pkg/linkd/internal/{domain,cleaner,config,eventsource,dynamicconfig,runtimeconfig,consume}
updatedAt: 2026-12-02
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 领域模型与接入清洗专家

## 一句话职责

定义 linkd 的统一告警领域对象（Event / Alert / AlertLog）及其身份、校验与不变量，并把异构来源消息确定性地清洗为标准 Event 后写入存储与 fingerprint Mailbox。

## 负责的模块

| 模块根 | 一句话职责 |
|---|---|
| `pkg/linkd/internal/domain` | Event / Alert / AlertLog / Enrichment 事实对象，身份生成与不可变校验 |
| `pkg/linkd/internal/cleaner` | 来源消息清洗运行时：StandardCleaner 投影、severity/fingerprint 解析、lane 连续批量入队与确认 |
| `pkg/linkd/internal/config` | 顶层配置、EventSource 定义与发布校验、Cleaner 预算默认值 |
| `pkg/linkd/internal/eventsource` | EventSource 的 CAS 发布 / 恢复服务与增量 Provider 循环 |
| `pkg/linkd/internal/dynamicconfig` | 告警等级等动态配置的快照同步 |
| `pkg/linkd/internal/runtimeconfig` | 进程级共享运行时配置状态（Severity 快照） |
| `pkg/linkd/internal/consume` | 消费会话抽象：Session / Delivery / Receipt / Outcome 语义 |

## 何时找这个专家

- 需要确认 Event 有哪些字段、哪些字段创建后不可变、`source_raw_data` 与 `extra_data` 的区别
- 新增或调整告警来源（EventSource）的清洗规则（`cleaner.rules` 的 assignments / filter）
- fingerprint 算不对、告警合并/拆分不符合预期，需要确认 `field` 与 `fields` 两种模式
- Event ID 格式、时间路由、旧点号格式兼容问题
- Cleaner 不入库 / 不入 Mailbox / 消息被丢弃，需要判断是过滤、拒绝还是重试
- Cleaner 的批大小、并发、超时、退避等预算参数怎么配
- EventSource 发布冲突（revision conflict）、发布版本不可变相关行为
- 动态告警等级配置改了但 Event 或 Lifecycle 未生效

## 契约层就绪

`C0 + C1 + C2 + C4 + C5 + C6` 就绪（未产出 C3：C1/C2 内联示例已覆盖真实调用场景）

- [C0-使用总览.md](./C0-使用总览.md)
- [C1-能力契约.md](./C1-能力契约.md)
- [C2-使用流程.md](./C2-使用流程.md)
- [C4-数据流向与消费.md](./C4-数据流向与消费.md)
- [C5-关键决策.md](./C5-关键决策.md)
- [C6-数据格式契约.md](./C6-数据格式契约.md)

## 所属专题

告警接入与生命周期专题 —— [topic.md](../topic.md) / [T0-专题总览.md](../T0-专题总览.md)

## 子专家

无。本专家覆盖的包集合在清洗链路上强耦合（config → consume → cleaner → domain → store/mailbox），拆分会产生大量跨专家重复契约。

## 包含的资产

契约层：C0、C1、C2、C4、C5、C6

实现层：

- [implementation/01-架构.md](./implementation/01-架构.md)
- [implementation/02-实现.md](./implementation/02-实现.md)

## 测试状态

- 测试位置：`pkg/linkd/internal/{domain,cleaner,config,eventsource,consume}/**_test.go`（cleaner 有 15 个 `_test.go`，domain 多个 `_test.go`）
- 测试可执行性：❌ 无法运行（本机无 Go 工具链，`go: command not found`）
- known-failures：未产出。依据 PROJECT.md 服务清单标注的「❌ 无法运行」，按「测试不可运行跳过」规则跳过 `06-测试.md` 深挖与 `test/known-failures.md`

## 出处

生成日期 2026-12-02，资产基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。