---
groupPath: 专题记忆/元数据管理
relation: 结果表ResultTable的职责与查询侧词表作用
exportedAt: "2026-11-27T01:47:28.808Z"
---
【专题记忆｜元数据管理】ResultTable 的职责：schema 声明 + 默认落点声明，不进数据面

- 三层模型分工：DataSource 负责 MQ 侧（集群、topic、清洗模板 etl_config），ResultTable 负责 schema 侧（table_id、字段、default_storage），Storage 子类才持有真实连接与建表/写 MQ 实现。改采集不动 schema，改 schema 不动采集。
- 唯一挂接点 DataSourceResultTable，三联合唯一 (bk_data_id, table_id, bk_tenant_id)：一个数据源可挂多张结果表，一张结果表也可能由多个数据源写入；查询侧靠它从 table_id 反查 bk_data_id。只有 data_id 而无结果表时，数据能进 Kafka 但查不到。
- 表名与字段：table_id 规则为 DB.TABLE_NAME；写空间路由前 reformat_table_id 会把单段名补成 `xxx.__default__`，非二段式则原样返回（metadata/models/space/utils.py:96-118）。ResultTableField 以 table_id + field_name 联合唯一，tag 区分 metric（可聚合、带 unit）/ dimension（分组过滤）/ timestamp / group / const；schema_type 取 free、dynamic、fixed。
- default_storage 决定落点：create_storage 用它从 REAL_STORAGE_DICT 取具体存储子类（ES / Doris / InfluxDB / Redis / Kafka / SurrealDB / BkData / Argus），取不到直接 ValueError「存储暂不支持」，不静默降级（result_table.py:987-1010）。该字典未注册 VM 子类，时序 VM 落点由 V4 侧 VmStorageBinding 承担，这也解释了为何 VM 结果表必属 V4。
- 对外契约：to_json() 输出 table_id、schema_type、default_storage、storage_list、field_list、label、option、bk_data_id（:2060-2100），查询模块与平台据此读表。
- V3 与 V4 下的差异：V3 时结果表的存储绑定随 refresh_consul_config 写入 Consul 供 transfer 读取；V4 时由 apply_datalink 组装「结果表 + VmStorageBinding + DataBus」声明，经 apply_data_link 下发，本地只保留 DataLink 身份与 AccessVMRecord 的本地 RT ↔ bk_base_data_id 映射。
- 走向判定代码点（result_table.py:653-665）：default_storage 为 influxdb 且 created_from==bkdata 且 etl_config 命中 ENABLE_V4_DATALINK_ETL_CONFIGS 才按 V4 接入；注释明确要求 created_from 必须为 bkdata，避免开关开启后存量结果表被回溯切换链路。
- 查询侧定位：ResultTable 是查询参数的词表来源而非执行者——查询描述的 table → table_id、metrics[].field → tag=metric 的字段、group_by → tag=dimension 的字段；表要真正可查还依赖空间路由把 table_id 写进 Redis 供下游刷新，存储与集群配置走 Consul 下发。

图：查询侧用词表定位数据，执行落在存储

```plantuml
@startuml
actor "图表 / 告警" as chart
component "unify-query" as uq

package "metadata 中的定义" {
  artifact "ResultTable table_id/字段/option" as rt
  artifact "Storage 配置 Consul: unify-query/data/storage" as conf
}

database "Redis 空间路由 table_id" as redis
database "VM / ES / InfluxDB" as store

chart --> uq : table_id + metrics[].field + group_by
uq --> rt : 取表定义与字段
uq --> redis : 确认表归属空间
uq --> conf : 取集群与存储配置
uq --> store : 执行查询
@enduml
```