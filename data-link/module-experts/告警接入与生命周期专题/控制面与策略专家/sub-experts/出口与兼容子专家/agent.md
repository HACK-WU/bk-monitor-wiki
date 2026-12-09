---
name: linkd-egress-compat
type: sub-expert
parent: linkd-controlplane
module_root: pkg/linkd/internal/{taskdispatch,taskgroup,kaccompat,shieldcheck,suppressioncheck,suppressioncleanup,ingestpreview,eventgen}
updatedAt: 2026-12-08
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 出口与兼容子专家（linkd 调度授权、KAC 投射、复查执行与接入调试）

## 一句话职责

把已经裁决出来的结果送出去、并让外部兼容系统看得懂：负责跨角色的单中心调度与执行授权（`taskdispatch`）、有界长任务的并发监督与扫描预算（`taskgroup`）、KAC 兼容索引的时间桶与别名维护、告警文档的批量投影与局部 patch、两条动作出口（`kaccompat`）、三类控制面复查（屏蔽 / 抑制 / 终态清理）的意图-执行-回填持久记录（`shieldcheck` / `suppressioncheck` / `suppressioncleanup`）、接入调试预览（`ingestpreview`）与配置驱动的事件生成器（`eventgen`）。

## 负责的模块

| 模块根 | 职责 | 明确不负责 |
|---|---|---|
| `internal/taskdispatch` | 单中心协调状态（`State` 三层结构、`linkd:dispatch:{ns}:state` 与 leader 键）、`Reconcile` 目标副本数与唯一订阅所有者、`Beat` 心跳握手与执行授权（CAS 事务）、`Agent` 本地任务生命周期与五条 watchdog 自停判定、双边预算准入、`ResumeTask` 人工恢复 | 管理 HTTP 路由与鉴权分流、策略语义、Event 清洗 |
| `internal/taskgroup` | 有界长生命周期任务监督（任一失败/panic 收敛兄弟任务并返回聚合错误）、`WorkConfig` 并发与单页扫描默认值 | 待办本身的业务含义（由各执行器解释） |
| `internal/kaccompat` | `Open` 客户端装配与 mapping 就绪门、`Maintain` 别名/时间桶模板/mapping 对账、`bucketIndex` UTC 周一分桶、`locate` 文档定位缓存、`WriteBatch` painless 局部 patch、`WriteCloseBatch` 终态五字段 patch、投影运行时（消费/刷新/动作/结算）、V3 HTTP 与 Celery V2 双出口、投影并发锁 | 判定某条告警是否该抑制/屏蔽/合并（策略运行时侧）、Alert 状态机推进 |
| `internal/shieldcheck` | 屏蔽复查的请求持久记录、准入锁与执行锁分离、`SaveLatest` 最近诊断防回退 | 判定屏蔽是否生效的规则本体 |
| `internal/suppressioncheck` | 抑制窗口复查的命令/结论载体、owner 租约内复核、`CanDefer` 延迟判定 | 抑制窗口计数与键族维护（`policy/redisstate` 侧） |
| `internal/suppressioncleanup` | 终态清理的 pending/completed 两阶段意图记录、结论三态与逐窗口明细、`Window` 过滤与匹配、批量文档 | 何时该触发清理的决策 |
| `internal/ingestpreview` | 只标准化、不丰富、不落库的接入预览，返回 KAC 调试字段 | 正式接入管线与入库 |
| `internal/eventgen` | 模板/分支/阶段/速率/到达曲线的样本生成引擎、托管轮询、输出持久化 | 线上真实流量、生产告警语义 |

## 何时找这个子专家

- Worker 起来后不被调度：`Reconcile` 算出的目标副本数为 0，想确认是订阅身份被别的来源抢占（`subscription is owned by another source`）还是 Kafka 元数据不可用。
- 心跳一直报 `stale heartbeat sequence` 或 `invalid worker registration` / `invalid worker roles` / `unknown worker role`，或运行中改额度撞上 `worker runtime and limits cannot change within a session`。
- 任务卡在 `preparing` / `stopping`，或 `Blocked` 的任务重启中心、扩容、重新发布策略都不动，需要确认 `ResumeTask` 只解除已 stopped 的确切失败代次。
- 协调状态疑似丢失/被手工删除，需要分清「按授权历史处理」与「用 `InitializeMissingState` 显式重建」的区别。
- KAC 侧查不到刚写的告警（`refresh=false`）、文档写进了错误的月份索引（分桶口径）、mapping 冲突（`latest_event_time` 类型漂移、退役字段残留）。
- KAC 动作没送到：两条出口同时配置导致 `action_endpoint` 静默不生效，或队列满被 `KAC action buffer full` 有界丢弃。
- 三类复查结论读不懂：`superseded` 在三族里语义不同，`retained` 的合法原因白名单，终态清理的 `confirmed` / `unavailable` / `not_applicable` 边界。
- 接入预览与线上行为不一致（draft 租户校验、预览槽位容量错误 `policy.ErrPreviewCapacity`），或 eventgen 预览与线上首批 `occurred_at` 口径不同。
- 想知道这些包之间的依赖方向、装配顺序与谁调谁（看 `implementation/01-架构.md`）。

## 契约层就绪

- C0 使用总览：`C0-使用总览.md`（能力清单 / 能力边界 / 已知问题与常见坑 / 子域坑表 / 契约导航）
- C1 能力契约：`C1-能力契约.md`（按能力族 G48–G82 逐方法六要素，共 35 族；分七组：单中心调度与执行授权、后台长任务监督、KAC 兼容索引维护、KAC 文档投影、KAC 动作出口、控制面复查的持久记录、接入预览与事件生成）
- C2 使用流程：`C2-使用流程.md`（流程 1–13 + 流程选择速查）
- C6 数据格式契约：`C6-数据格式契约.md`（格式 35–43：调度协调快照、心跳与任务分配报文、KAC 投影通知信封、KAC 文档 patch 字段集、KAC 动作报文两型、KAC 索引模板与 settings 字节、抑制复查请求与结论载体、终态清理意图与结论载体、屏蔽复查请求记录与最近诊断；含 13 行不透明句柄表与 `样本覆盖：9/9`）

未产出 C3（错误码枚举表）/ C4（配置项全集）/ C5（权限矩阵），理由与父专家、兄弟子专家一致：本子域没有这三类稳定契约。错误语义分散在 C1 每个方法的异常列（稳定原因码、错误文案、HTTP 状态归一），格式与字段细节落在 C6（含跨载体差异与真实样本），装配条件、超时与体积预算档位落在 `implementation/02-实现.md`。单独成篇只会与这三处重复，并更容易随代码漂移。

## 实现层就绪

- `implementation/01-架构.md`：八包地图与依赖方向、分层视图、五个设计维度（调度权威的持有与失效 / 出口字节契约的分层冻结 / 复查类写入的两阶段持久化 / 并发预算与背压的三道闸 / 外部依赖故障的归一与降级）、装配顺序、切面索引、关键发现与主要风险。
- `implementation/02-实现.md`：调度状态结构与键布局、`Controller.update` 的 CAS 事务、planner 目标副本数与唯一订阅所有者、`Beat` 一次心跳的全部校验、`Agent` 本地生命周期与五条 watchdog 判定、双边预算准入、Kafka 元数据探测三态、严重度快照安装、KAC 客户端与 mapping 就绪门、索引模板与时间桶、文档定位缓存、painless 脚本与 NDJSON flush、终态批次与投影并发锁、投影运行时四个循环、双动作出口、三类复查持久化实现对比、接入预览路径、事件生成器五层、错误收口与日志口径、关键判断点清单、测试状态。

## 与其他子专家的边界

- 管理 HTTP 路由、请求信封、`/internal/*` 鉴权分流、任务装配与九态快照属「管理与发布子专家」。本子专家只提供 handler 依赖的进程内端口（`taskdispatch.Controller` / `Agent`、`shieldcheck.Journal`、`suppressioncheck.Controller`、`suppressioncleanup.Journal`、`ingestpreview.Service`、`eventgen` 引擎与存储）。
- 「这条告警该不该抑制/屏蔽/合并」的判定、策略编译与发布目录缓存、Redis 计数与窗口键族、持久化后端的 create-only/CAS 语义属「策略运行时子专家」。本子专家消费其裁决结果与状态原语（如 `Shielder.Recheck`、`Suppressor.ClearBatch`、`storage` 工作队列扫描端口），只负责落地与对外投射。
- Event 清洗、fingerprint 计算、等级表加载、来源配置发布属「领域模型与接入清洗专家」。接入预览只是调用它们的标准化端口，不改变清洗语义。
- Alert 状态机推进、合并落窗、活跃索引维护属「生命周期与合并专家」。KAC 投影读取当前快照并写入外部索引，不回写生命周期状态。
- ES/MySQL/RabbitMQ 客户端装配、遥测与日志、CLI 与进程入口属「存储与可观测专家」。连接池、超时与重试骨架由进程装配层给出，本子专家只校验参数并消费句柄。

## 测试状态

本机无 Go 工具链，未执行 `go test` / `go build` / `go vet`。C0/C1/C2/C6 与实现层结论全部来自源码静态取证（含源码注释里的显式约束与稳定文案），量化值（租约 60s、安全边际 10s、心跳 3s、状态体 8 MiB、动作缓冲 10000、批次 4 MiB、记录上限 2 MiB 与 256 KiB、本子专家四处固定槽位 4/2/2/4）均为源码常量而非实测值。

未产出 `implementation/06-测试.md` 与 `test/known-failures.md`：`.module-experts/PROJECT.md` 将 linkd 测试标注为「❌ 无法运行（本机无 Go 工具链）」，按「测试不可运行跳过」规则处理。测试文件清单与静态覆盖判断（`kaccompat` 17 个、`taskdispatch` 18 个、`controlplane/api` 中与本子专家直接相关的十余个，以及 `eventgen` / `ingestpreview` / `taskgroup` / 三个复查包各自的测试）记在 `implementation/02-实现.md` 的「测试状态」节，并给出建议验证顺序：先跑四个无外部依赖包，再跑 `kaccompat`，最后跑需要 Redis 的 `taskdispatch` 与需要完整装配的 `controlplane/api`。

仓库无 `.fe-index/`，按规则跳过索引接入检查（Step 7.5）。

## 出处

- 源码根：`pkg/linkd/internal/taskdispatch`、`taskgroup`、`kaccompat`、`shieldcheck`、`suppressioncheck`、`suppressioncleanup`、`ingestpreview`、`eventgen`（含 `eventgen/storage`），基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`（契约快照 2026-12-08）。
- 兄弟子专家：`sub-experts/管理与发布子专家`（HTTP 契约与策略发布）、`sub-experts/策略运行时子专家`（裁决与协调状态）。
- 父专家：`控制面与策略专家`（`PROJECT.md`、`topic.md`）。