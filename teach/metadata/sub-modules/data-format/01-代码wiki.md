# 代码 Wiki：metadata · 数据格式（V3 说明书 vs V4 声明）

> ⚠️ **本子模块已改为「横切索引页」。** 最新口径的格式契约已就地写入 `../datalink-v3/05-数据流.md` 与 `../datalink-v4/05-数据流.md`；本文为历史留存，字段实现细节若与之不一致，以两份链路教程为准。

**本文引用的文件**
- [metadata/models/data_source.py](file://bkmonitor/metadata/models/data_source.py)
- [metadata/models/result_table.py](file://bkmonitor/metadata/models/result_table.py)
- [metadata/models/storage.py](file://bkmonitor/metadata/models/storage.py)
- [metadata/models/constants.py](file://bkmonitor/metadata/models/constants.py)
- [metadata/models/data_link/constants.py](file://bkmonitor/metadata/models/data_link/constants.py)
- [metadata/models/data_link/data_link_configs.py](file://bkmonitor/metadata/models/data_link/data_link_configs.py)
- [metadata/models/data_link/data_link.py](file://bkmonitor/metadata/models/data_link/data_link.py)
- [metadata/models/data_link/utils.py](file://bkmonitor/metadata/models/data_link/utils.py)
- [metadata/utils/consul_tools.py](file://bkmonitor/metadata/utils/consul_tools.py)
- [metadata/config.py](file://bkmonitor/metadata/config.py)
- [metadata/models/space/constants.py](file://bkmonitor/metadata/models/space/constants.py)

## 目录
1. [项目结构](#项目结构)
2. [关键类与函数](#关键类与函数)
3. [依赖关系](#依赖关系)
4. [设计模式与不变量](#设计模式与不变量)
5. [V3 格式逐字段清单](#v3-格式逐字段清单)
6. [V4 格式逐字段清单](#v4-格式逐字段清单)
7. [两侧字段对照表](#两侧字段对照表)
8. [影响格式形态的开关](#影响格式形态的开关)

## 项目结构

本子模块不新增代码，是横跨 `metadata/models` 与 `metadata/utils` 的阅读视角。相关代码分三层：

```text
数据格式装配
├─ 叶子层：单个存储 / 单张表怎么序列化
│   ├─ models/storage.py            ESStorage / InfluxDBStorage / KafkaStorage / DorisStorage 的 consul_config
│   └─ models/result_table.py       ResultTable.to_json、ResultTableField.batch_get_fields（别名对调 + 裁剪）
├─ 组件层：V4 每种"卡片"如何渲染 spec
│   └─ models/data_link/data_link_configs.py   DataIdConfig / ResultTableConfig / *Binding / DataBusConfig
└─ 调度层：一份数据要发哪几张卡片、按什么顺序 apply
    ├─ models/data_link/data_link.py           策略常量、组件矩阵、白名单生成、apply_data_link
    └─ models/data_link/constants.py            kind / status / 名字短码三张字典
```

上层入口只有两个：V3 走 `DataSource.to_json(is_consul_config=True)` + `refresh_consul_config()`；V4 走 `create_bkbase_data_link()` → `DataLink.apply_data_link()`。

章节来源：[data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L319)、[data_link.py:652-700](file://bkmonitor/metadata/models/data_link/data_link.py#L652-L700)

## 关键类与函数

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `DataSource.to_json` | [data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L319) | 组装 V3 说明书顶层 JSON | [专用] |
| `DataSource.get_transfer_storage_conf` | [data_source.py:205-221](file://bkmonitor/metadata/models/data_source.py#L205-L224) | 逐表产出 `shipper_list`，四条跳过分支 | [专用] |
| `DataSource.datalink_version` | [data_source.py:174-178](file://bkmonitor/metadata/models/data_source.py#L173-L178) | 只凭 `created_from` 判定 V3 / V4 | [专用] |
| `DataSource.can_refresh_consul_and_gse` | [data_source.py:919-923](file://bkmonitor/metadata/models/data_source.py#L919-L923) | V3 下发门禁：启用且来源为 bkgse | [专用] |
| `DataSource.refresh_consul_config` | [data_source.py:1230-1260](file://bkmonitor/metadata/models/data_source.py#L1230-L1260) | 真正写 Consul KV 的入口 | [专用] |
| `DataSource.gse_route_config` | [data_source.py:321-333](file://bkmonitor/metadata/models/data_source.py#L320-L333) | 生成 GSE 侧流式路由名 | [专用] |
| `ResultTable.to_json` | [result_table.py:2060-2092](file://bkmonitor/metadata/models/result_table.py#L2060-L2092) | 表元信息序列化，键名为 `scheme_type` | [专用] |
| `ResultTableField.batch_get_fields` | [result_table.py:2842-2922](file://bkmonitor/metadata/models/result_table.py#L2842-L2899) | 批量取字段 + 别名对调 + 精简裁剪 | [专用] |
| `HashConsul.put` | [consul_tools.py:87-150](file://bkmonitor/metadata/utils/consul_tools.py#L87-L150) | md5 比对后的幂等 KV 写入 | [通用] + [专用] |
| `DataIdConfig.compose_predefined_config` | [data_link_configs.py:127-143](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L127-L143) | V4 卡片 A：DataId 声明 | [专用] |
| `ResultTableConfig.compose_config` | [data_link_configs.py:188-240](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L188-L240) | V4 卡片 B：ResultTable 声明（fields 可为 null） | [专用] |
| `ESStorageBindingConfig.compose_config` | [data_link_configs.py:298-388](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L298-L388) | V4 ES 绑定，`json_field_list` 必须数组 | [专用] |
| `VMStorageBindingConfig.compose_config` | [data_link_configs.py:406-510](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L406-L510) | V4 VM 绑定，含白名单 filter | [专用] |
| `DataBusConfig.compose_config` | [data_link_configs.py:642-860](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L642-L860) | V4 清洗任务声明，消费 + sink 列表 | [专用] |
| `generate_result_table_field_list` | [data_link/utils.py:425-480](file://bkmonitor/metadata/models/data_link/utils.py#L425-L480) | V4 字段列表生成 + 类型归一 | [专用] |
| `_compose_time_series_field_whitelist` | [data_link.py:2682-2768](file://bkmonitor/metadata/models/data_link/data_link.py#L2682-L2768) | 生成指标/维度白名单 | [专用] |
| `DataLink.apply_data_link` | [data_link.py:3083-3200](file://bkmonitor/metadata/models/data_link/data_link.py#L3083-L3200) | V4 逐卡片落库并下发 | [专用] |

章节来源：[data_link_configs.py:113-388](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L113-L388)、[data_link.py:2682-2768](file://bkmonitor/metadata/models/data_link/data_link.py#L2682-L2768)

## 依赖关系

内部依赖是一条直线，没有反向引用：

```mermaid
flowchart TD
  DS[DataSource] -->|V3| CONF[to_json]
  CONF --> RT[ResultTable.to_json]
  CONF --> SHP[get_transfer_storage_conf]
  SHP --> ST[storage.consul_config]
  RT --> FLD[ResultTableField.batch_get_fields]
  CONF --> HC[HashConsul.put]

  DL[DataLink.apply_data_link] -->|V4| CMP[compose_configs]
  CMP --> IDC[DataIdConfig]
  CMP --> RTC[ResultTableConfig]
  CMP --> BND[ES/VM/Doris/Surreal Binding]
  CMP --> DBC[DataBusConfig]
  RTC --> GFL[generate_result_table_field_list]
  BND --> WL[whitelist filter]
```

外部依赖只有两个：Django ORM 读写元数据库；`jinja2.sandbox.SandboxedEnvironment` 渲染 V4 的 spec 模板。沙箱环境会拦截属性访问、方法调用、可变结构修改，不安全访问抛 `SecurityError`（这是 V4 选择"模板 + 受控参数"而非字符串拼接的直接原因）。

> 📖 通用知识已核对（核对于 2026-12 ｜ 来源：Jinja2 官方文档 Sandbox 章节、Consul KV HTTP API 文档）

章节来源：[data_link/utils.py:155-160](file://bkmonitor/metadata/models/data_link/utils.py#L155-L160)、[consul_tools.py:87-150](file://bkmonitor/metadata/utils/consul_tools.py#L87-L150)

## 设计模式与不变量

**模式一：模板 + 受控参数（V4）。** 每类卡片是一个 `compose_config` 方法，内部持有 jinja2 字符串模板，只把白名单参数灌进去。好处是 spec 结构能随计算平台演进改模板，坏处是模板写错只在运行时才炸。

**模式二：幂等 KV 写（V3）。** `HashConsul.put` 先读旧值，把旧值 `json.loads` 后算 md5，与新值 md5 相同就直接返回不写。这解决了"反复下发同一份配置把 Consul watch 打爆"的问题，但也意味着**内容完全相同的改动不会触发下游重载**。

**模式三：策略矩阵驱动（V4 调度层）。** `STRATEGY_RELATED_COMPONENTS` 是一个 `策略 → 要发哪些卡片` 的字典，`get_related_component_classes` 对其去重后返回有序列表。新增一种链路只需在矩阵里加一行。

**不变量清单：**

| 不变量 | 依据 | 破坏后果 |
|---|---|---|
| V3 只发 ES / InfluxDB / Kafka 三类存储 | [data_source.py:79](file://bkmonitor/metadata/models/data_source.py#L79) | 其它存储的配置静默丢失，链路看起来成功但查不到数据 |
| Consul 路径由 transfer 集群 id + data_id 拼成 | [data_source.py:181-186](file://bkmonitor/metadata/models/data_source.py#L181-L186) | 写错路径则该 data_id 永远无人消费 |
| 说明书里 `field_name` 存的是查询侧别名 | [result_table.py:2872-2874](file://bkmonitor/metadata/models/result_table.py#L2872-L2874) | 按 JSON 字面理解字段含义，结论会完全反过来 |
| V4 的 `json_field_list` 缺省必须传 `[]` 不能传 `null` | [data_link_configs.py:383](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L371) | 计算平台侧反序列化报错 |
| V4 白名单只下发「已显式关闭字段黑名单」的表 | [data_link.py:2712-2716](file://bkmonitor/metadata/models/data_link/data_link.py#L2712-L2716) | 本不该拦的表被拦，指标莫名消失 |

章节来源：[result_table.py:2878-2900](file://bkmonitor/metadata/models/result_table.py#L2878-L2900)、[data_link.py:605-624](file://bkmonitor/metadata/models/data_link/data_link.py#L605-L624)

## V3 格式逐字段清单

顶层结构（`to_json(is_consul_config=True)` 返回值）：

| 键 | 来源 | 说明 |
|---|---|---|
| `bk_data_id` / `data_id` | 同名字段 | 两个键同值，兼容新旧消费方 |
| `bk_tenant_id` | 数据源字段 | 多租户隔离键 |
| `mq_config` | `mq_config` + `mq_cluster.consul_config` 合并 | 含 `storage_config.topic/partition`、`batch_size`、`flush_interval`、`consume_rate`，以及集群连接信息 |
| `etl_config` | 数据源字段 | 清洗配置名，决定消息解析方式 |
| `option` | `DataSourceOption.get_option` | 数据源级开关（时间精度、是否注入本地时间等） |
| `type_label` / `source_label` / `data_name` | 数据源字段 | 标识与展示名 |
| `token` | 数据源字段 | 自定义上报校验用，非自定义链路为空 |
| `transfer_cluster_id` | 数据源字段 | 决定哪个 transfer 消费 |
| `space_type_id` / `space_uid` / `bk_biz_id` | 运行时反查 | 归属空间，说明书中冗余一份便于消费侧免查库 |
| `is_platform_data_id` | 数据源字段 | 平台级数据源标记 |
| `result_table_list[]` | 见下 | 仅当 `with_rt_info=True` 才有 |

`result_table_list[]` 每项：

| 键 | 来源 | 说明 |
|---|---|---|
| `bk_biz_id` / `bk_tenant_id` | RT 元信息 | 结果表归属 |
| `result_table` | RT 的 `table_id` | 表名 |
| `shipper_list` | `get_transfer_storage_conf` | 该表可写入的存储配置数组，只含三类 |
| `field_list` | `batch_get_fields`；自定义时序上报时为 `[]` | 字段清单 |
| `schema_type` | RT 的 `schema_type` | 注意此处拼写为 `schema_type` |
| `option` | `ResultTableOption.batch_result_table_option` | 表级开关 |

**`field_list` 单项字段：** `field_name`、`type`、`tag`、`default_value`、`is_config_by_user`、`description`、`unit`、`alias_name`、`option`、`is_disabled`。

**别名对调规则（最容易读错的一处）：** 仅当 `is_consul_config=True` 且该字段 `alias_name` 非空时，写出去的 `field_name` 取库里的 `alias_name`，写出去的 `alias_name` 取库里的 `field_name`。也就是说：**说明书里 `field_name` 是给人看的别名，`alias_name` 才是真实写入名**。代码注释说明这是 transfer 与 metadata 对这两个字段含义相反所致。

**精简模式裁剪：** `ENABLE_CONSUL_LITE_MODE`（默认 `False`）为真且处于 consul 模式时，无条件 `pop` 掉 `unit` 与 `description`，并对 `default_value is None`、`option == {}`、`alias_name == ""`、`is_disabled == False` 四项做条件裁剪。

章节来源：[data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L319)、[result_table.py:2060-2092](file://bkmonitor/metadata/models/result_table.py#L2060-L2092)、[result_table.py:2842-2922](file://bkmonitor/metadata/models/result_table.py#L2842-L2899)、[config/default.py:1653](file://bkmonitor/config/default.py#L1653)

## V4 格式逐字段清单

V4 不是"一份 JSON"，而是**一组独立的资源声明**，每份都符合统一的信封结构：

```text
{ "kind": <Kind>, "metadata": {name, namespace, tenant?, labels}, "spec": { ... } }
```

| Kind | 卡片作用 | spec 关键字段 | 代码位置 |
|---|---|---|---|
| `DataId` | 声明数据源 | `alias`、`bizId`、`description`、`maintainers`、`eventType`、可选 `preferCluster`；预定义场景还有 `spec.predefined = {dataId, channel, topic}` | [data_link_configs.py:127-168](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L127-L168) |
| `ResultTable` | 声明表结构 | `fields`（可为 `null`）、`alias`、`bizId`、`dataType`、`description`、`maintainers` | [data_link_configs.py:188-240](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L188-L240) |
| `ElasticSearchBinding` | 表 → ES 存储绑定 | `data`、`storage`、`doc_type`、`write_alias.TimeBased.{format,timezone}`、`unique_field_list`、`json_field_list` | [data_link_configs.py:298-388](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L298-L388) |
| `VmStorageBinding` | 表 → VM 存储绑定 | `data`、`storage`、`filter.{kind=Whitelist,metrics,tags}`、`metricGroupDimensions`、`ddVersion` | [data_link_configs.py:406-510](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L406-L510) |
| `DorisBinding` | 表 → Doris 存储绑定 | 存储配置取自 `storage.doris_storage_config`，`expires="{expire_days}d"`，`db` 缺省 `mapleleaf_{data_biz_id}` | [data_link_configs.py:1026-1140](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L1026-L1140) |
| `SurrealDBBinding` | 图 → SurrealDB（已标注 deprecated） | 沿用统一信封 | [data_link_configs.py:1148-1270](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L1148-L1270) |
| `Databus` | 清洗任务声明 | `sinks`、`sources`、`transforms`、可选 `consumerGroup` | [data_link_configs.py:642-860](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L642-L860) |
| `LogClusteringSink` | 日志聚类 Sink 包裹 | 引用 raw_sink | [data_link_configs.py:1273-1380](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L1273-L1380) |
| `ConditionalSink` | 条件分流 Sink | `conditions`，namespace 取 `DEFAULT_VM_DATA_LINK_NAMESPACE` | [data_link_configs.py:872-920](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L872-L920) |
| `BasereportSink` | 主机基础采集按 usage 派生 | 按 `BASEREPORT_USAGES` 逐项生成 `VmStorageBinding`，含 `include_cmdb` 时加 `<usage>_cmdb` | [data_link_configs.py:925-990](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L925-L990) |

**V4 字段列表的生成规则（`generate_result_table_field_list`）：** 直接读 `ResultTableField`，产出 `{field_name, field_alias, field_type, is_dimension, field_index}`。`field_alias` 取 `description`，为空时回落 `field_name`。遇到 `flattened` 类型映射为 `string`（ES mapping 专属类型，计算平台不认）。遇到 `dtEventTimeStamp` 时，**只有它出现在 `unique_field_list` 里才保留**，否则跳过（下游通常自动补时间字段）。

**V4 白名单生成规则（`_compose_time_series_field_whitelist`）：** 三个条件同时满足才产出白名单——结果表选项 `enable_field_black_list == "false"`（即显式开启白名单模式）、`TimeSeriesGroup` 未被软删、`TimeSeriesMetric` 中 `is_active=True` 且 `scope_id != DISABLE_SCOPE_ID`。tags 需要从 `TimeSeriesMetric.tag_list` 补全，因为建指标时维度只落在 `tag_list`，不会同步进 `ResultTableField`。

章节来源：[data_link/utils.py:425-480](file://bkmonitor/metadata/models/data_link/utils.py#L425-L480)、[data_link.py:2682-2768](file://bkmonitor/metadata/models/data_link/data_link.py#L2682-L2768)、[data_link.py:2790-2830](file://bkmonitor/metadata/models/data_link/data_link.py#L2790-L2830)

## 两侧字段对照表

同一件事在两套格式里的叫法与位置：

| 概念 | V3 说明书里的表达 | V4 卡片里的表达 | 语义差异提示 |
|---|---|---|---|
| 数据源标识 | 顶层 `bk_data_id` + `data_id` 双键同值 | `DataId.metadata.name` + `spec.predefined.dataId` | V3 复用同一个数字；V4 额外分配一个资源名 |
| 队列/通道 | `mq_config.storage_config.topic`，集群信息平铺在 `mq_config.cluster_config` | `DataId.spec.predefined.channel`（`KafkaChannel`）+ `topic` | V3 一个键里混装数据与连接信息，V4 拆成 channel 声明 |
| 表结构 | `result_table_list[].field_list` | `ResultTable.spec.fields` | V3 用 `field_name/alias_name`，V4 用 `field_name/field_alias` |
| 表名 | `result_table` | `ResultTable.metadata.name` + `spec.alias` | V3 表名即 RT 的 `table_id`；V4 另有独立资源名 |
| 写入目标 | `shipper_list[]`（逐存储列举） | 独立的 `*Binding.spec.storage` | V3 写在说明书内部；V4 是同级独立卡片，可单独改 |
| 是否拦字段 | 无此概念 | `VmStorageBinding.spec.filter`（Whitelist） | V3 全靠消费侧自律 |
| 清洗规则 | `etl_config` 一个名字 | `Databus.spec.transforms` 完整声明 | V3 只能选平台预置；V4 可声明 transform 细节 |
| 是否启用 | 数据源 `is_enable` | `DataLink` 资源状态（8 种 phase） | V3 布尔值；V4 有 INITIALIZING / CREATING / PENDING / OK / FAILED / TERMINATING / TERMINATED / RECONCILING |

章节来源：[data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L319)、[data_link_configs.py:113-388](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L113-L388)、[constants.py:84-125](file://bkmonitor/metadata/models/data_link/constants.py#L84-L125)

## 影响格式形态的开关

| 开关 | 默认值 | 影响哪套格式的哪个字段 | 打开后丢什么 |
|---|---|---|---|
| `ENABLE_CONSUL_LITE_MODE` | `False` | V3 `field_list` | 无条件 pop `unit`、`description`；`default_value is None` / `option == {}` / `alias_name == ""` / 未禁用 四项条件裁剪 |
| `ENABLE_MULTI_TENANT_MODE` | `False` | V3 `mq_config`、V4 各卡片 `metadata.tenant` | 关闭时两侧都不写租户字段；`get_user_display_name` 在单租户下恒等 |
| `ENABLE_PLUGIN_ACCESS_V4_DATA_LINK` | `True`（取环境变量，缺省 true） | V4 准入白名单 `ENABLE_V4_DATALINK_ETL_CONFIGS` | 关闭时 `bk_exporter` / `bk_standard` 仍走 V3；打开后追加进 V4 列表 |
| `created_from`（数据，非开关） | 由创建路径写入 | V3 / V4 分流唯一判据 | 无 |

另外两条硬编码边界：`victoria_metrics` 类型存储的 `consul_config` 为空，V3 侧直接 `continue` 跳过；data_id 1002–1006 是 transfer 不处理的内部数据源，`refresh_consul_config` 直接 return。

章节来源：[config/default.py:1653](file://bkmonitor/config/default.py#L1653)、[result_table.py:2878-2922](file://bkmonitor/metadata/models/result_table.py#L2878-L2922)、[space/constants.py:153-166](file://bkmonitor/metadata/models/space/constants.py#L153-L166)、[constants.py:436-439](file://bkmonitor/metadata/models/constants.py#L436-L439)、[data_source.py:1250-1253](file://bkmonitor/metadata/models/data_source.py#L1250-L1253)