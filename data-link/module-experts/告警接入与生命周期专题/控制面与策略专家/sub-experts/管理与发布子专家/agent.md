---
name: linkd-controlplane-management
type: sub-expert
parent: linkd-controlplane
module_root: pkg/linkd/internal/{controlplane/api,controlplane/process,controlplane/taskstate,controlplane/redisstream}
updatedAt: 2026-12-07
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 管理与发布子专家（linkd 控制面 HTTP 契约与任务编排）

## 一句话职责

把「配置」变成「可被 Console/KAC 调用、可被 Worker 巡检、可被运维观测」的服务端：负责管理 HTTP 路由与鉴权分流、请求信封解析、策略/来源配置的发布与幂等语义、常驻管理任务的注册与装配、任务执行状态的对外快照，以及 Redis Stream 协调与安全裁剪。

## 负责的模块

| 模块根 | 职责 | 明确不负责 |
|---|---|---|
| `internal/controlplane/api` | 全部管理路由（`/api/v1/**`）与调度协议路由（`/internal/**`）的注册、鉴权三分流、超时预算、请求解码与错误收口 | 任何裁决计算 |
| `internal/controlplane/process` | 常驻管理任务装配（26 项）、启动门控、任务监督与重建、各观察器把执行结果写回注册表 | 数据面报文处理 |
| `internal/controlplane/taskstate` | 固定任务目录、单轮/子流程执行快照、活动引用计数、九态判定 | 历史趋势（属遥测） |
| `internal/controlplane/redisstream` | 生命周期信号流的周期采集、Consumer Group 校验、基于最小未确认 ID 的安全裁剪 | 信号的生产与消费 |

## 何时找这个子专家

- 管理接口返回的状态码或文案不对：400/404/409/422/429/501/503/504 的分档依据，`http.Error` 纯文本与 `error.message` JSON 两种错误形态的区别。
- 想知道某个路由到底接受哪些 query 参数、请求体上限是多少、为什么"多传一个参数就 400"。
- 策略或来源配置的发布幂等：`expected_version` / `operation_id` 的语义，为什么重试会拿到旧版本。
- `/internal/heartbeat` 心搏被拒（`stale heartbeat sequence`、`worker runtime and limits cannot change within a session`），或任务长期停在 `Stopping`。
- `/api/v1/control-plane/tasks` 或 `/api/v1/runtime` 的字段含义、九态判定顺序、某任务为什么显示 `disabled` / `stopped` / `overdue`。
- 控制面启动顺序、门控条件（schema、bucket、controller 资格、投影维护）与失败重建语义。
- Redis Stream 的裁剪边界为什么"看起来没删干净"。

## 契约层就绪

- C0 使用总览：`C0-使用总览.md`
- C1 能力契约：`C1-能力契约.md`（按 URL 族逐端点六要素）
- C2 使用流程：`C2-使用流程.md`
- C6 数据格式契约：`C6-数据格式契约.md`（信封预算档、游标族、快照视图、心跳报文）

未产出 C3/C4/C5，理由与父专家一致：本子域没有独立的错误码枚举表、配置项全集、权限矩阵三类稳定契约，相关事实分别落在 C1（异常列）、C6（格式）、实现层（装配条件）中，单独成篇会与父专家重复。

## 实现层就绪

- `implementation/01-架构.md`：分层与依赖方向、78 条路由的分组地图、装配顺序与门控、监督重建语义、26 项任务目录。
- `implementation/02-实现.md`：关键数据结构、调用链、并发与超时预算总表、错误收口对照、关键判断点。

## 与其他子专家的边界

- 抑制/屏蔽/合并的**判定算法**不在这里，属「策略运行时子专家」；本子专家只提供它们的读取端口与请求受理端口。
- KAC 兼容索引的**文档结构**、复查与清理的**执行器**属「出口与兼容子专家」；本子专家只登记它们为常驻任务并暴露观测路由。
- 策略 Spec 的**字段语义与校验规则**属父专家 C6 与「策略运行时子专家」；本子专家只保证"信封如何被正确解码、幂等键如何生效"。

## 测试状态

本机无 Go 工具链，未执行 `go test`。C1/C6 中的行为全部由源码静态取证（含注释中的显式约束）与既有 `docs/reference/contracts` 交叉核对得出；涉及"实际耗时/实际并发"的量化结论均标注为设计意图而非实测值。未产出 `implementation/06-测试.md` 与 `test/known-failures.md`，测试状态在本节声明。

## 出处

`pkg/linkd/internal/controlplane/api`、`pkg/linkd/internal/controlplane/process`、`pkg/linkd/internal/controlplane/taskstate`、`pkg/linkd/internal/controlplane/redisstream`，基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。