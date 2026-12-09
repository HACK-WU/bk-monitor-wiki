---
name: linkd-enrich
type: expert
module_root: pkg/linkd/internal/{enrich,onemodel,cmdb,jsonpath,textregexp}
updatedAt: 2026-12-03
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 事件丰富专家

## 一句话职责

把一条已清洗的 Event 在**每个等级**上跑完一条可配置的只读处理器链（策略、资源、展示、指标、日志、APM、K8s、云资源、CMDB、自定义规则），产出可冻结的 `enrich` 逐等级载荷，并支撑"这次触发该展示什么文案"的描述渲染。

## 负责的模块

| 模块根 | 一句话职责 |
|---|---|
| `pkg/linkd/internal/enrich` | 丰富链核心：`Chain`/`Processor`/`Scope`/`Sources`/`Input`/`Result`，逐 evaluation 执行、预算管控、状态聚合、活跃复用、补丁协议 |
| `pkg/linkd/internal/enrich/processors` | 14 种内置处理器的字段组装（strategy/resource/monitor-resource/display/metric/log/apm/cloud_resource/k8s/source/test/cmdb/cmdb-access/fields） |
| `pkg/linkd/internal/enrich/rules` | 处理器注册名、依赖名、模型码、字段常量与纯分类函数（`Classify`/`ScalarValue`/`FirstStringField` 等） |
| `pkg/linkd/internal/enrich/custom` | `cmdb` / `fields` 两类可配置规则的编译（`Compile`）与执行（`ExecuteEvaluation`），含 JSONPath/正则/模板/变换 |
| `pkg/linkd/internal/enrich/assembly` | 路由装配：按 `EventSourceID` 选链、算配置摘要、决定 `bkmonitor_description` 文案构建器、绑定物理资源 |
| `pkg/linkd/internal/enrich/kingeye` | 值到补丁路径的纯投影规则，以及 KAC `AlarmMessage` 扁平字段表与字段映射校验 |
| `pkg/linkd/internal/enrich/view` | 由已落盘补丁合成"有效视图"（不改原 Alert、不查外部） |
| `pkg/linkd/internal/enrich/preview` | 不落库的预览：跑链 + 计算 `before/after` 差异 |
| `pkg/linkd/internal/enrich/description` | `bkmonitor_description` 模式下的触发事实解析与纯渲染 |
| `pkg/linkd/internal/enrich/uptime` | 拨测场景的资源/对象/维度/展示解析 |
| `pkg/linkd/internal/enrich/models` | 各处理器消费的数据源模型（`BaseTarget`、`StrategyQueryConfig`、`CloudResource`、`DisplayValues` 等） |
| `pkg/linkd/internal/onemodel` | OneModel 只读端口实现：`Client.Search`、`Pager`、`TargetResolver`、元数据 `Directory`；`queryservice.Service` 仅供控制面调试用例 |
| `pkg/linkd/internal/cmdb` | CMDB 只读端口（`API`/`Client`/`ServiceInstances`/`TopologyInstances`） |
| `pkg/linkd/internal/jsonpath` | 有界 JSONPath 读取 + 确定型路径写入（`Compile`/`Select`/`Target.SetWithUndo`/`Measurement.Check`） |
| `pkg/linkd/internal/textregexp` | 基于 `regexp2` 的正则封装（100ms 超时、按文本序非重叠 `FindAll`） |

## 何时找这个专家

- 告警详情里"策略名 / 业务 / 对象 / 指标 / 日志 / APM / K8s 字段没填充或填错"
- 想新增一种 Processor，或改某个 Processor 抓哪些字段
- `enrich` 载荷结构错误：`processors` 不是单 key entry、`value` 与 `patches` 冲突、诊断码非法
- 丰富结果状态是 `partial` / `failed` / `skipped` 而不是 `succeeded`，需要判断是哪个处理器降级
- 需要写 `cmdb` / `fields` 自定义规则（JSONPath、正则 `extract`、模板、`lookup`、`identity`、`relations`）
- 告警在持续触发时是否复用上次成功的丰富快照（`reuse_on_active`）
- `bkmonitor_description` 文案模式的触发事实与渲染边界
- 预览接口给出的 `changes` 差异不符合预期
- OneModel 查询命中多行、返回不完整、超预算（`ErrResultLimit`、`maxOneModelResponseBytes`）
- JSONPath 写入被拒（通配、过滤、递归、负下标、父子重叠）
- 正则超时（`ErrTimeout`）或捕获组未参与匹配
- 需要判断 `cmdb` 包到底是不是丰富链依赖（结论：不是）

## 契约层就绪

`C0 + C1 + C2 + C6` 就绪（未产出 C3：C1/C2 内联示例均为真实可运行的使用方代码，另开文件会重复；未产出 C4/C5：丰富链的数据去向已由 C6 载体矩阵与专题 T0 覆盖，关键取舍带强烈"为什么不这样做"争议，只保留在 C0 的坑表与 C1 的行为语义里）

- [C0-使用总览.md](./C0-使用总览.md)
- [C1-能力契约.md](./C1-能力契约.md)
- [C2-使用流程.md](./C2-使用流程.md)
- [C6-数据格式契约.md](./C6-数据格式契约.md)

## 所属专题

告警接入与生命周期专题 —— [topic.md](../topic.md) / [T0-专题总览.md](../T0-专题总览.md)

## 子专家

无。`enrich` 与 `processors` 之间是"框架 ↔ 处理器"的同包强耦合（`ProcessorResult`、`Scope`、`Assignment` 直接共享类型），`custom` 与 `jsonpath`/`textregexp` 是编译期即绑定的执行依赖，`assembly`/`preview`/`view` 都只是同一条链的三种入口。拆成子专家会把同一份补丁协议切到多个包，反而增加跨包误读。

## 包含的资产

契约层：C0、C1、C2、C6

实现层：

- [implementation/01-架构.md](./implementation/01-架构.md)
- [implementation/02-实现.md](./implementation/02-实现.md)

未产出 `06-测试.md`：依据 `.module-experts/PROJECT.md` 服务清单，linkd 测试标注为「❌ 无法运行（本机无 Go 工具链，`go: command not found`）」，按"测试不可运行即跳过"规则不深挖测试语义。静态结论：

- 测试位置：`pkg/linkd/internal/enrich/**/*_test.go`（`enricher_test.go`、`scope_cache_test.go`、`scope_snapshot_test.go`、`scope_space_test.go`、`reuse_test.go`、`boundary_test.go`、`evaluation_runtime_test.go`、`evaluation_bench_test.go`、`input_strategy_test.go`、`strategy_read_test.go`、`resource_values_test.go`、`logging_test.go`、`content_test.go`；`processors/` 下有 40+ 个按处理器分文件的用例；`custom/`、`preview/`、`assembly/`、`description/`、`kingeye/convert/` 各自带套件；夹具在 `processors/testdata/{kac_basetarget,promql,resource_subject}` 与 `assembly/testdata`、`description/testdata`）
- 已知失败：未产出 `test/known-failures.md`，因为无法执行无法区分"真失败"与"未跑"。

## 出处

生成日期 2026-12-03，资产基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。