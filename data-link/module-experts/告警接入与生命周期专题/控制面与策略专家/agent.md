---
name: linkd-controlplane
type: expert
module_root: pkg/linkd/internal/{controlplane,policy,taskdispatch,taskgroup,kaccompat,ingestpreview,eventgen,shieldcheck,suppressioncheck,suppressioncleanup}
updatedAt: 2026-12-08
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 控制面与策略专家

## 一句话职责

把"配置"变成"运转中的告警服务"：对外提供管理 API 与预览调试入口，对内驱动 Cleaner/Lifecycle Worker 的**中心化任务调度**、按 fingerprint 维度的**抑制 / 屏蔽 / 合并策略裁决**、以及 KAC 兼容索引与处置出口的**可靠投递**。

## 负责的模块

| 模块根 | 一句话职责 |
|---|---|
| `pkg/linkd/internal/controlplane/api` | 管理 HTTP 服务端：来源管理、运行态、动态配置、策略 CRUD、预览、静默绑定、任务恢复、KAC 处置入口；`/internal/*` 走独立 Worker Token，其余走管理 JWT |
| `pkg/linkd/internal/controlplane/process` | 控制面进程装配：按配置拉起 ES schema/桶对账、告警归档、调度分发等常驻任务；负责预览用只读 Repository 与丰富运行时的创建与关闭 |
| `pkg/linkd/internal/controlplane/taskstate` | 任务定义与执行快照注册表，供管理 API 观测 worker 与任务阶段 |
| `pkg/linkd/internal/controlplane/redisstream` | Redis 调度协调状态（租约、分配、快照）的读写与对账 |
| `pkg/linkd/internal/policy` | 策略配置模型与发布：`Service.Apply/Delete/Recover`、`Catalog`（TTL 快照 + 候选索引）、条件编译与求值、活动时间表、视图投射 |
| `pkg/linkd/internal/policy/runtime` | 策略运行时：`Suppressor` / `Shielder` / `Merger` 三类裁决器，`Snapshotter` 产出 `store.PolicyContext`，`WorkerReader` 供 Worker 一次读全量发布目录 |
| `pkg/linkd/internal/policy/redisstate` | 抑制计数、窗口、依赖、屏蔽提示、合并汇总、对账等 Redis 状态端口实现 |
| `pkg/linkd/internal/policy/storage` | 策略持久化后端（ES / MySQL），集合见 `valid()` 白名单 |
| `pkg/linkd/internal/policy/simulation` | 策略仿真：给定事实序列与虚拟时钟，跑出逐窗口裁决结果 |
| `pkg/linkd/internal/taskdispatch` | 中心侧 Worker 生命周期、心跳握手、授权发放、任务规划与 Redis CAS 协调 |
| `pkg/linkd/internal/taskgroup` | 有界任务退出协调：任一任务失败/panic 即收敛兄弟任务并返回聚合错误 |
| `pkg/linkd/internal/kaccompat` | KAC 兼容插件：兼容 ES 索引维护、关闭批量投射、RabbitMQ/HTTP 动作出口、投影锁 |
| `pkg/linkd/internal/shieldcheck` | 屏蔽复查请求的持久化与最新检查结果 |
| `pkg/linkd/internal/suppressioncheck` | 抑制窗口复查：引擎裁决 + 控制器请求/执行/可延迟判定 |
| `pkg/linkd/internal/suppressioncleanup` | 抑制窗口清理：批次意图先行持久化、结果对账、窗口匹配 |
| `pkg/linkd/internal/ingestpreview` | 接入预览：只标准化、不丰富、不落库，返回 KAC 调试字段 |
| `pkg/linkd/internal/eventgen` | 测试样本生成引擎：模板/分支/阶段/速率/到达曲线，供测试部署压测 |

## 何时找这个专家

- 管理 API 报错、状态码不对、`operation_id` 重试不幂等、`expected_version` 冲突
- 新增/调整一类策略（suppression / shield / merge）的配置字段或发布流程
- Worker 心跳不生效、任务卡在 preparing/stopping、分配不回收、预算被拒
- 告警该抑制没抑制、该合并没合并、屏蔽复查不触发、窗口清理残留
- KAC 兼容索引文档缺失/字段不对、处置动作投递失败重试、投影锁异常
- 想用接入预览或策略仿真定位"为什么这条数据没变成告警"
- 想知道这些包之间的依赖方向、装配顺序、谁调谁（看 `implementation/01-架构.md`）

## 契约层就绪

C0 + C1 + C2 + C6 就绪。

- `C0-使用总览.md`：4 个子域的能做什么/不做什么/高频坑
- `C1-能力契约.md`：策略发布、三类裁决器、任务调度、KAC 出口、预览与仿真的公开方法与行为语义
- `C2-使用流程.md`：按业务目标组织的调用路径
- `C6-数据格式契约.md`：策略发布信封、协调快照、心跳与分配、KAC 文档与动作报文、复查/清理记录
- 未产出 C3（内联示例已覆盖）、C4（数据去向已由专题 T0 与「存储与可观测专家」承载）、C5（关键决策已并入专题 T0 与本文件"设计取舍"）
- 子专家「策略运行时」与「出口与兼容」同样不产出 C3 / C4 / C5：本子域无独立错误码枚举表、配置项全集、权限矩阵三类稳定契约，事实分别落在 C1 异常列、C6 格式、实现层装配条件中

## 子专家清单

| 子专家 | 一句话职责 | 覆盖功能子域 | 状态 |
|---|---|---|---|
| 管理与发布子专家 | 管理 HTTP 契约与策略发布语义 | `controlplane/api`、`controlplane/process`、`controlplane/taskstate`、`controlplane/redisstream` | 已建（批次 1） |
| 策略运行时子专家 | 三类策略的匹配、求值与状态机 | `policy`、`policy/runtime`、`policy/redisstate`、`policy/storage`、`policy/simulation` | 已建（批次 2） |
| 出口与兼容子专家 | 调度规划、KAC 索引与处置出口、复查清理、接入预览、样本生成 | `taskdispatch`、`taskgroup`、`kaccompat`、`shieldcheck`、`suppressioncheck`、`suppressioncleanup`、`ingestpreview`、`eventgen` | 已建（批次 3） |

## 包含的资产

契约层：`C0-使用总览.md`、`C1-能力契约.md`、`C2-使用流程.md`、`C6-数据格式契约.md`

实现层：`implementation/01-架构.md`、`implementation/02-实现.md`

未产出 `06-测试.md` 与 `test/known-failures.md`：`.module-experts/PROJECT.md` 将 linkd 测试标注为「❌ 无法运行（本机无 Go 工具链）」，按「测试不可运行跳过」规则处理；测试文件位置与静态结论已在 `02-实现.md` 的"测试状态"节记录。

## 设计取舍

- **调度中心不做 HA**：单活动中心 + Redis 协调快照，Redis 状态缺失时停止调度而非当作"没有任务"，避免历史丢失被误读成空配置。代价是中心重启期间无法新分配。
- **配置版本 ≠ 执行代次**：`revision` 是配置版本，`assignment_epoch` 是执行代次。配置变化不必重启仍合规的 Flow，但换 epoch 必须停旧起新。
- **策略求值走候选索引而非全表扫描**：`Catalog` 冻结时构建正向等值条件 posting，查询拿超集再交由原匹配器裁决，保证语义不变的前提下把万级策略的求值降到可用。
- **不透明游标分三类，不可混用**：策略列表 `next` 是末条 `Record.ID` 裸串（不编码）；抑制/合并/屏蔽/清理/请求历史等运行态游标是 `base64url(紧凑 JSON 数组)`，前 N-1 段绑定作用域（租户、kind、policy_id、phase、alert_id 等），最后一段才是游标，错段即 400、身份失效即 409；只有 OneModel 查询的 `Cursor` 是 `base64url(payload) + "." + base64url(HMAC-SHA256)` 带签名、限 16384 字节。调用方一律原样回传。

## 与其他专家的边界

- Event 清洗、fingerprint、等级表加载 → 「领域模型与接入清洗专家」
- Alert 状态机推进、合并窗口落窗、活跃索引 → 「生命周期与合并专家」
- enrich 载荷生成、Processor 执行 → 「事件丰富专家」
- ES/MySQL Repository 后端、遥测、CLI 与进程入口 → 「存储与可观测专家」

## 出处

生成日期 2026-12-07，更新日期 2026-12-08（批次 2「策略运行时」、批次 3「出口与兼容」建成），资产基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。