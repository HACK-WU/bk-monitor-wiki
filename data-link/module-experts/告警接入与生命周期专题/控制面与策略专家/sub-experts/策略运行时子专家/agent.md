---
name: linkd-policy-runtime
type: sub-expert
parent: linkd-controlplane
module_root: pkg/linkd/internal/{policy,policy/runtime,policy/redisstate,policy/storage,policy/simulation}
updatedAt: 2026-12-08
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 策略运行时子专家（linkd 策略编译、裁决与 Redis 协调状态）

## 一句话职责

把一份已经发布的策略配置变成对单个 Event/Alert 的一次可复算裁决：负责 Spec 编译与规模校验、条件匹配与业务范围交集、活动时间表、抑制（clip/aggregation）、屏蔽（time_shield/rely_shield/cmdb_shield）、合并窗口三类裁决器的求值与副作用、发布目录缓存与 Worker 侧只读副本、Redis 计数与窗口状态、持久化端口，以及供调试用的单条/批量预览与状态仿真。

## 负责的模块

| 模块根 | 职责 | 明确不负责 |
|---|---|---|
| `internal/policy`（纯领域层，17 个源文件） | `Compile` 编译与归一化、`EvaluateConditions`/`EvaluateGrouping` 匹配语义、`CompileExpression` 与 `KACFields` 字段目录、`CompileSchedule` 活动时段、`EventView`/`AlertView` 事实视图、`GroupKey` 分组键、`Service` 发布事务、`Catalog` 目录缓存与候选索引、`Previewer` 预览、`StatisticsQuery` 查询模型 | HTTP 路由与鉴权、KAC 索引投射、Alert 状态机推进 |
| `internal/policy/runtime` | `Suppressor`（clip/aggregation）、`Shielder`（含 `Recheck` 与 `BindManual`）、`Merger`/`MergeJudge`、`Snapshotter` 冻结快照、`Dependencies` 依赖快照、`Observations` 低基数观测、`WorkerReader` 控制面读取端口、终态批量清理 | 连接池与客户端装配（由进程装配层给出） |
| `internal/policy/redisstate` | 全部 Lua 脚本与键命名：clip 五键族、aggregation 三键族、merge 三键族、dependency 七键族、statistics 桶、shield-hint 发布频道、抑制窗口查询与清理 | 业务判定语义（只在 runtime 决定用哪个脚本） |
| `internal/policy/storage` | 12 个集合的 create-only / CAS / 前缀分页；MySQL 行与 ES 文档双后端共用一份写语义；工作队列扫描（合并工作、屏蔽复查、抑制清理） | 待办业务含义（由兄弟子专家的执行器解释） |
| `internal/policy/simulation` | 从空状态重放事实串、逐窗口推演终态的离线仿真；私有内存实现与 `redisstate` 同签名 | 线上真实调度与时延、历史资源复原 |

## 何时找这个子专家

- 发布策略后线上不生效，想知道 `Compile` 到底拒了哪些字段、`Summary.Digest` 是怎么算出来的、为什么重试算出的 digest 和上次不一致。
- 同一个 Event 被重复抑制或重复放行，需要确认 clip 的计数身份、窗口基准时间、TTL 与 `conflict/operation` 守卫。
- 聚合策略命中但一直等不到窗口裁决，需要确认 `pending_until` 租约时钟、`ClaimAggregation` 的候选占位与未命中释放路径。
- 屏蔽策略没生效：`rely_shield` 依赖索引未就绪（`ErrDependencyIndexNotReady`）还是依赖快照过期（`ErrDependencySnapshotStale`），以及 `cmdb_shield` 两端模型数据源校验。
- 合并窗口成员加入、冻结与裁决的 revision 乐观并发、成员 4096 B 与窗口 32 MiB 预算。
- 策略目录缓存"发布了却还是旧策略"，需要理解 TTL 一分钟、后台五秒刷新、`Invalidate` 单租户失效与 `dirty` 防旧读覆盖。
- 预览结论与线上不一致，需要区分 `matching_only`（不计数、不占窗口）与 `state_simulation`（2 槽、≤128 步、请求体 3 MiB）。
- `PolicyDecision` 三段校验报错（`merge severity differs from event`、`suppression evaluation differs from event` 等文案）需要定位来源。

## 契约层就绪

- C0 使用总览：`C0-使用总览.md`
- C1 能力契约：`C1-能力契约.md`（按能力族 G18–G47 逐方法六要素）
- C2 使用流程：`C2-使用流程.md`（流程 1–9 + 流程选择速查）
- C6 数据格式契约：`C6-数据格式契约.md`（格式 18–34：裁决载体、窗口键族、依赖索引、持久化文档、预览与仿真响应）

未产出 C3/C4/C5，理由与父专家、兄弟子专家一致：本子域没有独立的「错误码枚举表」「配置项全集」「权限矩阵」三类稳定契约。错误语义分散在 C1 每个方法的异常列（`ErrInvalid`/`ErrAccess`/`ErrConflict`/`ErrNotFound`/`ErrBudget`/`ErrState`/`ErrDependencySnapshotStale`/`processingerror.ErrControlPlaneUnavailable`），格式细节落在 C6，装配条件与预算档位落在 `implementation/02-实现.md`。单独成篇只会与这三处重复，且更易随代码漂移。

## 实现层就绪

- `implementation/01-架构.md`：五包地图与依赖方向、四层失败语义表、六个设计维度（不可变快照 / 匹配与副作用分离 / 候选索引 / Redis 键空间 / 三重时钟 / 并发预算切面）、装配顺序、切面索引。
- `implementation/02-实现.md`：编译管线、门禁短路顺序表、发布事务五步、目录与索引实现、clip 与 aggregation 双路径、屏蔽三型、合并三层、Lua 守卫清单、双后端持久化、预览仿真隔离、预算总表、错误收口、关键判断点清单、测试状态。

## 与其他子专家的边界

- 管理 HTTP 路由、请求信封、鉴权分流、任务装配与九态快照属「管理与发布子专家」；本子专家只提供进程内端口（`Service`、`Suppressor`、`Shielder`、`Merger`、`Catalog`、`WorkerReader`）。
- KAC 索引文档的投射、动作出口、屏蔽复查与抑制清理的**调度执行**属「出口与兼容子专家」；本子专家负责的是这些文档所依赖的判定与状态原语（如 `Shielder.Recheck`、`Suppressor.ClearBatch`），以及 `storage` 的工作队列扫描端口。
- Event 清洗、fingerprint 计算、等级表加载属「领域模型与接入清洗专家」；本子专家只消费标准化后的 `domain.Event` 与 `policy.LevelMapper`。
- Alert 状态机、合并落窗、活跃索引维护属「生命周期与合并专家」；本子专家产出的 `store.PolicyDecision` 由生命周期侧随 Event CAS 持久化。

## 测试状态

本机无 Go 工具链，未执行 `go test` / `go build` / `go vet`。C1/C2/C6 与实现层结论全部来自源码静态取证（含源码注释里的显式约束），量化值（超时、槽位、体积预算）均为源码常量而非实测。未产出 `implementation/06-测试.md` 与 `test/known-failures.md`，测试状态在 `implementation/02-实现.md` 的「测试状态」节声明，并列出对应的既有测试文件清单，便于后续补测。

## 出处

- 源码根：`pkg/linkd/internal/policy` 及其 `runtime`、`redisstate`、`storage`、`simulation` 四个子包，基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`（契约快照 2026-12-08）。
- 兄弟子专家：`sub-experts/管理与发布子专家`（HTTP 与编排）、`sub-experts/出口与兼容子专家`（出口与调度）。
- 父专家：`控制面与策略专家`（`PROJECT.md`、`topic.md`）。