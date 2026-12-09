---
name: linkd-lifecycle-merge
type: expert
module_root: pkg/linkd/internal/{lifecycle,merge,activeindex,alertqueue}
updatedAt: 2026-12-02
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 生命周期与合并专家

## 一句话职责

把已清洗的 Event 按 `(bk_tenant_id, event_source_id, fingerprint)` 串行裁决为告警（Alert）的创建、原地更新、等级轮换、恢复与关闭，并在同一次裁决内完成屏蔽绑定、处置准入、合并入窗/建联与 KAC 状态通知的持久化与补齐。

## 负责的模块

| 模块根 | 一句话职责 |
|---|---|
| `pkg/linkd/internal/lifecycle` | 单 fingerprint 裁决主流程：计划计算、CAS 写入、终态补齐、屏蔽复查、合并入窗与父告警恢复 |
| `pkg/linkd/internal/lifecycle/mailbox` | Cleaner→Lifecycle 的 fingerprint 信箱协议：Redis List 保序 + Signal Stream 唤醒 |
| `pkg/linkd/internal/lifecycle/scheduler` | Signal 消费运行时：lease 抢占/续租/释放、有界排空、失败隔离与事件结果 CAS |
| `pkg/linkd/internal/lifecycle/recentalert` | Recent Alert 缓存：跨越 ES refresh 可见性窗口的当前与终态快照 |
| `pkg/linkd/internal/lifecycle/kachook` | 遗留 KAC Kafka Hook 输出（新部署走全局插件，不装配此实例） |
| `pkg/linkd/internal/lifecycle/process` | lifecycle 进程装配：依赖校验、Suppressor/Merger/Shielder 注入、批量关闭与批量建联 |
| `pkg/linkd/internal/merge` | 合并裁决的持久化执行器：Decision 状态机、成员快照、父子建联、失败释放与重试 |
| `pkg/linkd/internal/activeindex` | 活跃告警候选索引：Redis Set 软限流、周期 Reconcile 修复 |

## 何时找这个专家

- 告警"不恢复 / 不关闭 / 关了又开"：需要判断是终态裁决、`__ALL__` 关闭匹配还是升级策略导致
- 出现重复告警：需要确认 `AlertID` 生成、`already_processed` 短路与 duplicate 抑制（`duplicate_trigger`）的边界
- 等级升级行为不符合预期：`severity_upgrade_policy` 配 `update_current` 还是 `close_and_create`
- 告警状态变了但下游看不到：`PolicyChange` / `MergeChange` 待补齐意图未提交，或 Recent Alert 缓存未刷新
- 合并窗口不生效 / 成员不建联 / 父告警不恢复：`MergeDecision` 阶段推进、`ErrMergeMembersEnded`、窗口过期释放
- 活跃告警计数偏差或限流失效：`active_alert_limits` 规则、`.fe-index` 之外的 Redis Set 成员残留、Reconcile 周期
- KAC 侧告警状态不同步：`alertqueue` 通知发布与 hook 装配
- 需要"人工/工单/自愈"直接关闭告警：`CloseAlert` / `CloseAlerts` 的幂等与事务边界
- Signal 消费卡住 / 队列堆积：Mailbox 上限、lease `ErrLeaseLost`、`ErrRecentAlertUnavailable` 退避

## 契约层就绪

`C0 + C1 + C2 + C4 + C5 + C6` 就绪（未产出 C3：C1/C2 内联示例均为真实可运行的使用方代码，另开文件会重复）

- [C0-使用总览.md](./C0-使用总览.md)
- [C1-能力契约.md](./C1-能力契约.md)
- [C2-使用流程.md](./C2-使用流程.md)
- [C4-数据流向与消费.md](./C4-数据流向与消费.md)
- [C5-关键决策.md](./C5-关键决策.md)
- [C6-数据格式契约.md](./C6-数据格式契约.md)

## 所属专题

告警接入与生命周期专题 —— [topic.md](../topic.md) / [T0-专题总览.md](../T0-专题总览.md)

## 子专家

无。`lifecycle` 与 `merge` 通过 `store.MergeDecision` / `domain.MergeRelation` / Redis 窗口强耦合，`activeindex` 又是裁决准入的直接输入，拆分会把同一份 CAS 语义切散。

## 包含的资产

契约层：C0、C1、C2、C4、C5、C6

实现层：

- [implementation/01-架构.md](./implementation/01-架构.md)
- [implementation/02-实现.md](./implementation/02-实现.md)

## 测试状态

- 测试位置：`pkg/linkd/internal/{lifecycle,merge,activeindex}/**_test.go`（lifecycle 有 `processor_test.go` 等 20+ 个；merge 有 `journal_test.go`、`executor_batch_test.go` 等）
- 测试可执行性：❌ 无法运行（本机无 Go 工具链，`go: command not found`）
- known-failures：未产出。依据 PROJECT.md 服务清单标注的「❌ 无法运行」，按「测试不可运行跳过」规则跳过 `06-测试.md` 深挖与 `test/known-failures.md`

## 出处

生成日期 2026-12-02，资产基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。