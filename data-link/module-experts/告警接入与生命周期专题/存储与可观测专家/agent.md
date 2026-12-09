---
name: linkd-store-observability
type: expert
module_root: pkg/linkd/internal/{store,store/memory,store/mysql,store/elasticsearch,store/assembly,store/storetest,telemetry,logging,processingerror,blueking,cli} + pkg/linkd/cmd
updatedAt: 2026-12-08
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 存储与可观测专家（linkd 仓储端口、三套后端、指针与进程入口）

## 一句话职责

回答「裁决出来的结果写到哪个索引/哪张表、用什么令牌做并发控制、读回来时字段被裁剪成什么样、落地过程出问题时能不能看见」：负责仓储端口族与领域对象契约（`store`）、三套可互换后端（`memory` / `mysql` / `elasticsearch`）、启动装配与连接预算（`store/assembly`）、契约测试套件（`store/storetest`）、指标与 pprof 观测面（`telemetry`）、日志边界脱敏（`logging`）、消息级错误分类（`processingerror`）、蓝鲸 APIGW 客户端（`blueking`）、CLI 命令树与三个 `cmd/` 进程入口。

## 负责的模块

| 模块根 | 职责 | 明确不负责 |
|---|---|---|
| `internal/store` | 存储端口族与领域对象契约：`Repository` 及各窄接口、`VersionToken`、分页与游标、八个哨兵错误、`EventPlan`/`MergeDecision`/`PolicyContext` 校验上限 | 任何后端实现细节、业务裁决 |
| `internal/store/memory` | 线程安全内存 `Repository`，契约参考实现与测试基座 | 生产持久化 |
| `internal/store/mysql` | 三表持久化、`mysql:<n>` 版本令牌、四个 work 标记位、`-- linkd:statement` 迁移与增量对账 | ES 时间桶语义 |
| `internal/store/elasticsearch` | composable 模板、六别名体系、UTC 时间桶、`if_seq_no`/`if_primary_term` CAS、`_bulk` 合批、PIT 分页 | MySQL 事务语义 |
| `internal/store/assembly` | `Open` / `OpenReadOnly` / `OpenExisting` 按配置分派与连接池预算 | 端口语义 |
| `internal/store/storetest` | 契约测试套件：`Factory` + `RunRepositoryContract` 串起全部端口 | 生产代码 |
| `internal/telemetry` | Meter 注册、指标目录 `MetricCatalog`、各域 observer、`observedRepository` 装饰器、Runtime 生命周期、pprof | 指标后端（Prometheus）本身 |
| `internal/logging` | slog 构造与 `redactError` 日志边界脱敏 | 日志采集与投递 |
| `internal/processingerror` | 消息级错误分类：`Retryable`、`Guard`、`ErrPanic`、`ErrControlPlaneUnavailable`、`HTTPStatus` | 重试调度策略 |
| `internal/blueking` | APIGW 应用鉴权、租户目录、虚拟用户解析 | 业务鉴权决策 |
| `internal/cli` | 根命令、七个命令组（run / enrich / storage / config / version / event-source / scheduling）、无副作用前置校验顺序 | 业务装配（在 `cmd/` 与 process 包） |
| `cmd/` | `linkd` 服务入口、`linkd-cli` 只读诊断入口、`linkd-eventgen` 事件生成器 | 库代码 |

## 何时找这个专家

- 刚写完的告警在 ES 里搜不到，或写入后立刻按条件查询总差一条：ES 写入链路固定 `refresh=false`，写成功不等于可搜，`_search` 存在刷新延迟；`store` 端口族本身没有 Refresh 方法，ES 侧只有 `RefreshActiveAlerts`（走 `/_refresh`，仅用于新依赖索引的就绪回填，不得当作逐次写入的同步手段）。需要立刻读到刚写的单个对象时走实时 GET 端口，不要指望刷新。
- CAS 一直失败，或读回来的令牌与预期「永远不相等」：`VersionToken` 是三后端各自签发的不透明串，前缀分别为 `memory:` / `mysql:` / `elasticsearch:`，禁止解析内部布局，也禁止跨后端复用。
- 用 identity 投影（5 字段）或 close-projection 投影（7 字段）的快照去跑 CAS，落库后正文被清空：这类裁剪投影明确不能用于 CAS，只能用于展示与对账。
- 后台扫描一开就把控制面拖慢，或直接收到 `ErrPageTooLarge`：需要用 `store.ReadWorkPage` 包装，它会把 `limit` 折半重试到 1，仍失败才上抛，不要自己写退避循环。
- 告警文档写进了错误月份桶：桶按 `Alert.CreateAt`（历史桶）/ `EventID` 内 `received_at`（事件桶）的 UTC 时间算，原点固定为 1970-01-05（UTC 周一），不能用本地时间或 `time.Now()`。
- MySQL 启动报 `incompatible <column> column` 或扫描时报未知列：`EnsureSchema` 的增量对账只覆盖 `policy_work` / `merge_work` 两列，`projection_work` / `action_work` 不在对账范围内，老库升级需显式验证。
- 指标明明上报了，`MetricCatalog()` 里却查不到，或反过来：`instrumentRegistry` 是先建 instrument 再登记目录，未上报的指标也会出现在目录里。
- 日志里出现明文口令或带凭据的 URL：脱敏只对 `error` 键生效，且只识别常见形态；适配器本身不得把请求/响应正文塞进错误。
- 进程起来了但只有一半外部连接建立完成，或退出码不符合预期：CLI 七个命令组的执行顺序是强约束，先做无副作用校验（先判参数，再读配置，再查策略目录/调度器/生命周期），最后才连外部依赖。
- 想把同一套上层逻辑换后端跑：三后端在 CAS 成功/失败语义上等价但失败表现不同（ES 409 与 404 分流、MySQL 以受影响行数为 0 判冲突），需要对照 `implementation/02-实现.md`。
- 想知道这些包之间谁依赖谁、启动顺序如何（看 `implementation/01-架构.md`）。

## 契约层就绪

- C0 使用总览：`C0-使用总览.md`（覆盖范围 / 能力清单 / 能力边界 / 已知问题与常见坑 / 子域坑表 / 契约导航）
- C1 能力契约：`C1-能力契约.md`（G83–G125 共 43 条，分九组：Event/Alert/AlertLog 端口族、生命周期与批量窄端口、后台扫描与候选端口、分页游标与错误语义、Elasticsearch 后端装配、MySQL 后端装配、telemetry 观测面、logging / processingerror / blueking、CLI 与进程入口）
- C2 使用流程：`C2-使用流程.md`（流程 1–12 + 流程选择速查）
- C6 数据格式契约：`C6-数据格式契约.md`（格式 44–48：版本令牌、存储文档、批量结果投影、工作标记与索引对账、扫描游标；含不透明句柄表与 `样本覆盖：5/5`）

未产出 C3（C1 已内联足够可运行示例）、C4（数据去向由专题 `T0-专题总览.md` 与各专家 C6 承载）、C5（关键取舍并入专题 T0 与本文件「设计取舍」）：本专家没有独立的错误码枚举全集、配置项全集、权限矩阵三类稳定契约面；错误语义分散在 C1 每个方法的异常列，装配条件与预算档位落在 `implementation/02-实现.md`，单独成篇只会与这三处重复并加速漂移。

## 所属专题

告警接入与生命周期专题 —— [topic.md](../topic.md) / [T0-专题总览.md](../T0-专题总览.md)（本专家为该专题第 5 个专家，批次 4）

## 子专家

无。原有的 `store` → `memory` / `mysql` / `elasticsearch` / `assembly` / `storetest` 之间是「同一端口族的多后端实现」，共享 `store.Repository`、`VersionToken`、游标与哨兵错误等同一批类型，属于编译期强耦合；`telemetry` 通过 `ObserveRepository` 装饰器包住任意后端，`logging` / `processingerror` / `blueking` / `cli` / `cmd` 只是外围装配与边界。若按包拆子专家，会把同一份端口契约与令牌语义切到多个包，反而增加跨包误读，因此保持单专家。

## 实现层就绪

- `implementation/01-架构.md`：十二处模块根（`store` 及 `memory` / `mysql` / `elasticsearch` / `assembly` / `storetest` 五个子包、`telemetry`、`logging`、`processingerror`、`blueking`、`cli`、`cmd`）的地图与依赖方向、分层视图、五个设计维度（同一逻辑端口三种物理后端 / 版本令牌作为可替换并发凭证 / 页预算折半与游标自证归属 / 写路径批量聚合与观测切面 / ES 时间桶、别名与启动对账）、装配顺序与启动条件、契约层与切面索引、关键发现与主要风险。
- `implementation/02-实现.md`：连接与事务关口、MySQL 结构演进、ES 数据面、ES 写入协议（bulk / painless / CAS 分流）、ES 读取协议（mget 投影与 PIT 分页）、分页与游标、观测装饰器与指标目录、日志与错误分类、配置与合批参数推导、进程与 CLI 命令树、测试状态、建议验证顺序。

## 设计取舍

- **端口不透明化后端差异**：上层只认 `store.Repository` 家族，三后端各自实现；换取「换后端不改调用方」，代价是把失败表现差异（409/404 vs 受影响行数为 0）压给上层恢复逻辑，必须在文档层显式声明。
- **令牌由存储签发、调用方只回传**：不做「客户端算版本号」，避免并发语义被调用方误解；代价是跨后端、跨重启一律不可复用，重启后必须重读。
- **写入默认不刷新**：`refresh=false` 保护写入吞吐，把搜索可见性交给索引 `refresh_interval`；代价是「写完即可搜」不成立，需要用实时 GET 端口兜读。
- **页预算可缩小而非卡死**：`ReadWorkPage` 折半重试到 1，宁可少读一页也不让控制面被大页拖住；代价是调用方必须接受「本次页大小可能小于请求值」。
- **时间桶原点固定 1970-01-05**：让桶号可由时间纯计算得出，跨进程、跨部署一致；代价是所有分桶计算必须用 UTC 并显式处理负值。

## 与其他专家的边界

- Event 领域对象不变量、fingerprint 计算、等级表加载、来源配置发布与 Cleaner 入队属「领域模型与接入清洗专家」。本专家只提供端口实现与批量写窄接口，不改变清洗语义。
- Alert 生命周期裁决、合并窗口推进、活跃索引判定、Mailbox 领取属「生命周期与合并专家」。本专家提供单对象 CAS 与快照 CAS 原语、后台扫描窄端口，不做裁决。
- Enrich 链与 Processor 执行、CMDB / OneModel 数据源属「事件丰富专家」。本专家只负责把 enrichment 结果按快照 CAS 落盘。
- 管理 HTTP 路由、请求信封、`/internal/*` 鉴权分流、任务装配与九态快照属「控制面与策略专家」（及其「管理与发布子专家」）。本专家提供其依赖的存储分派与连接装配。
- 抑制 / 屏蔽裁决与 Redis 计数键族属「控制面与策略专家」下的「策略运行时子专家」。本专家提供工作队列扫描端口与持久化后端。
- KAC 兼容索引维护、双动作出口、投影锁属「控制面与策略专家」下的「出口与兼容子专家」。本专家只提供 ES 客户端、模板对账与 `VerifyReady` 就绪门。

## 测试状态

❌ 无法运行（本机无 Go 工具链，`command -v go` 无输出）。未产出 `implementation/06-测试.md` 与 `test/known-failures.md`：`.module-experts/PROJECT.md` 已将 linkd 标注为「❌ 无法运行」，按「测试不可运行跳过」规则处理。仓库内静态可见的相关测试（`store/assembly/repository_test.go`、`store/elasticsearch/write_batch_test.go`、`store/mysql/cursor_test.go`、`store/memory/cursor_test.go`、`telemetry/store_snapshot_test.go` 等）清单与建议验证顺序记在 `implementation/02-实现.md` 的「测试状态」「建议验证顺序」两节。本文件与契约层中的量化值（`DefaultPageSize=100`、`MaxPageSize=500`、`MaxBatchSize=500`、`MaxCloseBatchSize=5000`、`MergeWorkBatchSize=128`、活跃候选 1..32、屏蔽工作扫描 1..32、屏蔽查询/依赖 1..16、`metric_schema=2`）均为源码常量，非实测值。

仓库无 `.fe-index/`，按规则跳过索引接入检查（Step 7.5）。

## 出处

- 源码根：`pkg/linkd/internal/store`（含 `memory`、`mysql`、`mysql/migrations`、`elasticsearch`、`assembly`、`storetest`）、`pkg/linkd/internal/telemetry`、`pkg/linkd/internal/logging`、`pkg/linkd/internal/processingerror`、`pkg/linkd/internal/blueking`、`pkg/linkd/internal/cli`、`pkg/linkd/cmd`，基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`（契约快照 2026-12-08）。

> 层级说明：本专家按专题第 5 个专家登记（见 `告警接入与生命周期专题/topic.md` 第 46 行与 `.module-experts/INDEX.md` 的专家导航），职责与「控制面与策略专家」无重叠，物理目录位于专题根 `告警接入与生命周期专题/存储与可观测专家/`，与登记路径一致。