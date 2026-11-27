---
groupPath: teach/datalink-v3
relation: 01-代码wiki
exportedAt: "2026-11-27T05:05:01.864Z"
---
# 代码 Wiki：metadata · V3 数据链路

**本文引用的文件**
- [metadata/models/data_source.py](file://bkmonitor/metadata/models/data_source.py)
- [metadata/models/storage.py](file://bkmonitor/metadata/models/storage.py)
- [metadata/models/constants.py](file://bkmonitor/metadata/models/constants.py)
- [metadata/config.py](file://bkmonitor/metadata/config.py)
- [metadata/utils/consul_tools.py](file://bkmonitor/metadata/utils/consul_tools.py)
- [metadata/models/vm/utils.py](file://bkmonitor/metadata/models/vm/utils.py)
- [metadata/models/vm/record.py](file://bkmonitor/metadata/models/vm/record.py)
- [metadata/models/data_link/utils.py](file://bkmonitor/metadata/models/data_link/utils.py)
- [metadata/task/tasks.py](file://bkmonitor/metadata/task/tasks.py)
- [metadata/README.md](file://bkmonitor/metadata/README.md)

## 目录
1. [项目结构](#项目结构)
2. [关键类与函数](#关键类与函数)
3. [依赖关系](#依赖关系)
4. [设计模式与不变量](#设计模式与不变量)

## 项目结构

V3 链路在 `metadata` 模块内不是一层，而是「标识分配 → 说明书组装 → 下发 → 元数据登记」四段横切。按职责切分如下（只列 V3 相关部分）：

```text
metadata/
├── models/data_source.py        # V3 主干：DataSource 主体、to_json 说明书、Consul 下发、GSE 路由
├── models/storage.py            # Sink 侧：各类存储的 consul_config 由这里产出，topic 命名规则也在这里
├── models/space/space_table_id_redis.py  # 读侧：按 datalink_version 把指标组拆成 v3/v4 两批元数据
├── models/vm/utils.py           # V3 数据源接 VM 的独立通路（access_bkdata / access_vm_by_kafka）
├── models/vm/record.py          # AccessVMRecord：VM 接入凭证
├── models/data_link/utils.py    # compose_transfer_consumer_group：V3→V4 迁移时的消费组命名
├── utils/consul_tools.py        # HashConsul：Consul KV 幂等读写
├── config.py                    # CONSUL_PATH 与 data_id 路径格式
├── task/tasks.py                # _access_bkdata_vm：V3/V4 二选一的调度点
└── README.md                    # data_id 区间分配规则与内置 data_id 登记表
```
章节来源：[metadata 目录](file://bkmonitor/metadata)、[README.md](file://bkmonitor/metadata/README.md#L1-L60)

四段的输入输出关系：

```mermaid
flowchart LR
  A[采集端上报] -->|data_id 已在 GSE 注册| B[GSE 路由到 Kafka topic]
  B --> C[Transfer 消费]
  C --> D[ETL 按说明书清洗]
  D --> E[Shipper 写 ES / InfluxDB / KafkaStorage]
  F[metadata: DataSource.to_json] -.说明书.-> C
  G[metadata: HashConsul.put] -.下发 KV.-> F
  H[metadata: AccessVMRecord] -.另有一条 VM 通路.-> I[计算平台 databus]
```
图表来源：[data_source.py:244-330](file://bkmonitor/metadata/models/data_source.py#L244-L330)、[vm/utils.py:157-260](file://bkmonitor/metadata/models/vm/utils.py#L157-L260)
> 看图：实线是本仓库之外的运行链路（Transfer 及之后不在本仓库），虚线才是 metadata 真正做的事——组装说明书、写 KV、登记凭证。

## 关键类与函数

`DataSource` 是整个 V3 的主体。它的字段决定了说明书的内容，也决定了这条数据源的版本归属。

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `DataSource` | [data_source.py:69-150](file://bkmonitor/metadata/models/data_source.py#L69-L150) | 一条采集链路的主体记录 | [专用] |
| `DataSource.TRANSFER_STORAGE_LIST` | [data_source.py:79](file://bkmonitor/metadata/models/data_source.py#L79) | 声明 transfer 能写的三类存储 | [专用] |
| `DataSource.MQ_CONFIG_DICT` | [data_source.py:87](file://bkmonitor/metadata/models/data_source.py#L87) | MQ 类型到 topic 配置类的映射 | [通用] |
| `DataSource.NS_TIMESTAMP_ETL_CONFIG` | [data_source.py:90](file://bkmonitor/metadata/models/data_source.py#L90) | 需要纳秒时间戳的 ETL 配置集合 | [专用] |
| `DataSource.datalink_version` | [data_source.py:174-178](file://bkmonitor/metadata/models/data_source.py#L174-L178) | 由 `created_from` 派生 V3/V4 | [专用] |
| `DataSource.consul_config_path` | [data_source.py:181-186](file://bkmonitor/metadata/models/data_source.py#L181-L186) | 拼出 KV 路径 | [专用] |
| `DataSource.consul_fields_path` | [data_source.py:188-190](file://bkmonitor/metadata/models/data_source.py#L188-L190) | 字段信息单独一个 KV | [专用] |
| `DataSource.get_transfer_storage_conf` | [data_source.py:205-221](file://bkmonitor/metadata/models/data_source.py#L205-L221) | 只遍历三类存储取 consul_config | [专用] |
| `DataSource.to_json` | [data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L320) | 组装说明书全文 | [专用] |
| `DataSource.gse_route_config` | [data_source.py:322-334](file://bkmonitor/metadata/models/data_source.py#L322-L334) | GSE 路由配置 | [专用] |
| `DataSource.can_refresh_consul_and_gse` | [data_source.py:919-923](file://bkmonitor/metadata/models/data_source.py#L919-L923) | 双门禁：启用 且 由 bkgse 创建 | [专用] |
| `DataSource.refresh_consul_config` | [data_source.py:1230-1255](file://bkmonitor/metadata/models/data_source.py#L1230-L1255) | 写 KV（幂等） | [专用] |
| `DataSource.refresh_gse_config` | [data_source.py:1083-1095](file://bkmonitor/metadata/models/data_source.py#L1083-L1095) | 同步路由到 GSE | [专用] |
| `DataSource.refresh_outer_config` | [data_source.py:1383-1408](file://bkmonitor/metadata/models/data_source.py#L1383-L1408) | GSE + Consul 一次刷完 | [专用] |
| `DataSource.create_mq` | [data_source.py:1257-1266](file://bkmonitor/metadata/models/data_source.py#L1257-L1266) | 确保 topic 存在 | [通用] |
| `DataSource.create_data_source` | [data_source.py:583-880](file://bkmonitor/metadata/models/data_source.py#L583-L880) | 创建入口，`created_from` 默认 bkgse | [专用] |
| `DataSource.register_to_bkbase` | [data_source.py:402-457](file://bkmonitor/metadata/models/data_source.py#L402-L457) | 翻转 `created_from` 为 bkdata | [专用] |
| `DataSourceResultTable` | [data_source.py:1510+](file://bkmonitor/metadata/models/data_source.py#L1510) | 数据源与结果表的 N 对 N 映射 | [专用] |
| `DataSourceResultTable.refresh_consul_config_by_table_id` | [data_source.py:1579-1600](file://bkmonitor/metadata/models/data_source.py#L1579-L1600) | RT 变更反查 data_id 再刷 | [专用] |
| `HashConsul` | [consul_tools.py:37+](file://bkmonitor/metadata/utils/consul_tools.py#L37) | 写前 md5 比对，内容相同不重复写 | [通用] |
| `CONSUL_PATH` / `CONSUL_DATA_ID_PATH_FORMAT` | [config.py:21-29](file://bkmonitor/metadata/config.py#L21-L29) | KV 路径模板 | [专用] |
| `IGNORED_CONSUL_SYNC_DATA_IDS` | [constants.py:439](file://bkmonitor/metadata/models/constants.py#L439) | 1002-1006 不同步 Consul | [专用] |
| `KAFKA_TOPIC_PREFIX` | [config.py:54](file://bkmonitor/metadata/config.py#L54) | topic 前缀 `0bkmonitor_` | [专用] |
| `access_bkdata` | [vm/utils.py:157-260](file://bkmonitor/metadata/models/vm/utils.py#L157-L260) | V3 数据源接 VM 的入口 | [专用] |
| `access_vm_by_kafka` | [vm/utils.py:302-390](file://bkmonitor/metadata/models/vm/utils.py#L302-L390) | 组装 databus 清洗 + 存储任务 | [专用] |
| `compose_transfer_consumer_group` | [data_link/utils.py:267-276](file://bkmonitor/metadata/models/data_link/utils.py#L267-L276) | `TRANSFER_CONSUMER_GROUP_ID + topic` | [专用] |
| `_access_bkdata_vm` | [tasks.py:631-660](file://bkmonitor/metadata/task/tasks.py#L631-L660) | V3/V4 二选一 | [专用] |

### 说明书的组成

`to_json()` 拼出的 JSON 是 Transfer 唯一的输入。它的结构可以直接读出来（[data_source.py:244-320](file://bkmonitor/metadata/models/data_source.py#L244-L320)）：

```text
{
  bk_data_id / data_id      # 同一个编号，两处冗余
  bk_tenant_id              # 租户
  mq_config                 # topic、partition、batch_size、flush_interval、consume_rate + 集群配置
  etl_config                # 清洗规则名或 JSON
  option                    # DataSourceOption 表里的键值
  type_label / source_label # 数据类型与来源标签
  token                     # 上报校验
  transfer_cluster_id       # 由哪个 transfer 消费
  space_type_id / space_uid / bk_biz_id   # 空间归属
  result_table_list[        # 1 -- N，遍历 DataSourceResultTable
    { result_table, shipper_list, field_list, schema_type, option }
  ]
}
```

其中 `shipper_list` 来自 `get_transfer_storage_conf(rt)`，而该函数固定遍历 `TRANSFER_STORAGE_LIST`。这就是「Transfer 只写 ES / InfluxDB / Kafka」在代码上的落点。函数内共有四条跳过分支（[data_source.py:205-224](file://bkmonitor/metadata/models/data_source.py#L205-L224)）：

| 分支 | 条件 | 结果 |
|---|---|---|
| 存储对象不存在 | `real_storage.DoesNotExist` | `continue`，不产生 shipper |
| 配置为空 | `not consul_config` | `continue`，最常见的 VM 场景（`victoria_metrics` 的 `consul_config` 为空） |
| 集群类型被忽略 | `consul_config["cluster_type"] in IGNORED_STORAGE_CLUSTER_TYPES`（即 `["victoria_metrics"]`，[constants.py:436](file://bkmonitor/metadata/models/constants.py#L436)） | `continue` |
| InfluxDB 白名单外 | `cluster_type == TYPE_INFLUXDB and table_id in settings.SKIP_INFLUXDB_TABLE_ID_LIST` | `continue` |

> 注意语义差异：这四处都是 `continue`（装配阶段跳过），与 `refresh_consul_config()` 里「内置 data_id 不写」的 `return`、以及「双门禁不通过返回 `True`」不是同一层——前者影响说明书内容，后两者决定要不要下发。

> 📖 通用知识已核对（核对于 2026-11 ｜ 来源：HashiCorp Consul KV API 文档、Apache Kafka 官方文档）：「写 KV 下发、消费方 watch 感知」是配置中心的通用做法，并非本项目特有；本节只说清本项目把它用在了哪一层。

### 下发链路的实际顺序

```mermaid
sequenceDiagram
  participant Caller as 调用方(创建/变更 RT)
  participant DS as DataSource
  participant HC as HashConsul
  participant Consul as Consul KV
  participant Transfer as Transfer(本仓库外)

  Caller->>DS: create_data_source() / refresh_consul_config()
  DS->>DS: can_refresh_consul_and_gse() 双门禁
  alt 未启用 或 created_from != bkgse
    DS-->>Caller: 直接 return True（不刷）
  else 通过门禁
    DS->>DS: to_json(is_consul_config=True)
    DS->>HC: put(key=consul_config_path, value=json)
    HC->>Consul: get 旧值 + md5 比对
    alt 内容一致
      HC-->>DS: True（不写）
    else 内容不同
      HC->>Consul: kv.put
    end
    Transfer->>Consul: watcher 感知
    Transfer->>Transfer: 动态重建 pipeline（无需重启）
  end
```
图表来源：[data_source.py:919-923](file://bkmonitor/metadata/models/data_source.py#L919-L923)、[data_source.py:1230-1255](file://bkmonitor/metadata/models/data_source.py#L1230-L1255)、[consul_tools.py:87-140](file://bkmonitor/metadata/utils/consul_tools.py#L87-L140)
> 看图：注意 alt 分支——V4 数据源（`created_from == bkdata`）走到这里会被门禁挡住，所以同环境 V3/V4 并存时不会互相踩配置。

## 依赖关系

内部依赖（V3 侧）：

| 方向 | 对象 | 说明 |
|---|---|---|
| 依赖 | `ClusterInfo` | 取 MQ 集群与存储集群配置（[storage.py:99+](file://bkmonitor/metadata/models/storage.py#L99)） |
| 依赖 | `ESStorage` / `InfluxDBStorage` / `KafkaStorage` | 三类 Sink 的 `consul_config`（[storage.py:2591](file://bkmonitor/metadata/models/storage.py#L2591)、[storage.py:1532](file://bkmonitor/metadata/models/storage.py#L1532)、[storage.py:2457](file://bkmonitor/metadata/models/storage.py#L2457)） |
| 依赖 | `DataSourceOption` / `DataSourceResultTable` | 说明书里的 option 与 RT 列表（[data_source.py:1411](file://bkmonitor/metadata/models/data_source.py#L1411)、[data_source.py:1510](file://bkmonitor/metadata/models/data_source.py#L1510)） |
| 依赖 | `api.gse.add_route/query_route` | 注册与同步路由（[data_source.py:1110-1140](file://bkmonitor/metadata/models/data_source.py#L1110-L1140)） |
| 依赖 | `api.bkdata.databus_cleans/start_databus_cleans/create_data_storages` | V3 接 VM 时提清洗与存储任务（[vm/utils.py:302-390](file://bkmonitor/metadata/models/vm/utils.py#L302-L390)） |
| 被依赖 | `space_table_id_redis` | 读侧按 `datalink_version` 拆 v3/v4 元数据（[space_table_id_redis.py:2103-2146](file://bkmonitor/metadata/models/space/space_table_id_redis.py#L2103-L2146)） |
| 被依赖 | `tasks._access_bkdata_vm` | 调度到 `access_bkdata`（V3）或 `access_v2_bkdata_vm`（V4）（[tasks.py:631-660](file://bkmonitor/metadata/task/tasks.py#L631-L660)） |

外部依赖：

- Consul（KV + watch）：说明书的载体
- Kafka：数据通道，topic 名 `f"{KAFKA_TOPIC_PREFIX}{bk_data_id}0"`
- GSE：通道注册与路由（`query_route` / `add_route` / `update_route`）
- bkbase databus：V3 数据源接入 VM 时的下游任务

章节来源：[data_source.py](file://bkmonitor/metadata/models/data_source.py#L244-L320)、[vm/utils.py](file://bkmonitor/metadata/models/vm/utils.py#L302-L390)、[storage.py](file://bkmonitor/metadata/models/storage.py#L1430-L1460)

## 设计模式与不变量

| # | 不变量 / 模式 | 代码落点 |
|---|---|---|
| 1 | `data_id` 一经分配不再变更；topic 名把它写死，所以改编号等于换链路 | [data_source.py:92-94](file://bkmonitor/metadata/models/data_source.py#L92-L94)、[storage.py:1437](file://bkmonitor/metadata/models/storage.py#L1437) |
| 2 | 说明书的组装与下发分离：`to_json()` 纯组装，`refresh_consul_config()` 负责写 | [data_source.py:244](file://bkmonitor/metadata/models/data_source.py#L244)、[data_source.py:1230](file://bkmonitor/metadata/models/data_source.py#L1230) |
| 3 | 下发前必过双门禁：`is_enable` 与 `created_from == bkgse` | [data_source.py:919-923](file://bkmonitor/metadata/models/data_source.py#L919-L923) |
| 4 | KV 写入幂等：内容 md5 一致则不写，降低刷新频率 | [consul_tools.py:87-140](file://bkmonitor/metadata/utils/consul_tools.py#L87-L140) |
| 5 | 内置 data_id（1002-1006）永不同步 Consul | [constants.py:439](file://bkmonitor/metadata/models/constants.py#L439)、[data_source.py:1244-1246](file://bkmonitor/metadata/models/data_source.py#L1244-L1246) |
| 6 | `TRANSFER_STORAGE_LIST` 是 Transfer 写入能力上限，不代表全链路存储种类 | [data_source.py:79](file://bkmonitor/metadata/models/data_source.py#L79) |
| 7 | 一个 DataSource 可挂 N 个 ResultTable，说明书要合并全部 RT 配置 | [data_source.py:275-320](file://bkmonitor/metadata/models/data_source.py#L275-L320) |
| 8 | RT 变更不从 RT 侧直接下发，而是反查 `DataSourceResultTable` 找到 data_id 再刷 | [data_source.py:1579-1600](file://bkmonitor/metadata/models/data_source.py#L1579-L1600) |
| 9 | V3 数据源接入 VM 走的是 bkbase databus，不是 transfer 直写；成不成立看 `AccessVMRecord` 是否有记录 | [vm/utils.py:157-260](file://bkmonitor/metadata/models/vm/utils.py#L157-L260)、[record.py](file://bkmonitor/metadata/models/vm/record.py) |
| 10 | 消费组命名统一 `TRANSFER_CONSUMER_GROUP_ID + topic`，迁移到 V4 时由这里生成 | [data_link/utils.py:267-276](file://bkmonitor/metadata/models/data_link/utils.py#L267-L276) |

关于第 9 条的措辞边界（本教程最易被误读的一点）：`TRANSFER_STORAGE_LIST` 不含 VictoriaMetrics 是「Transfer 能写什么」的事实，它不能推出「V3 数据源的数据不会进 VM」。V3 数据源要进 VM，是由 `access_bkdata()` 调 bkbase 把下游改到 databus 完成的，metadata 在这一步只提交清洗与存储任务（[vm/utils.py:302-390](file://bkmonitor/metadata/models/vm/utils.py#L302-L390)）。

章节来源：[data_source.py:79-221](file://bkmonitor/metadata/models/data_source.py#L79-L221)、[consul_tools.py:26-140](file://bkmonitor/metadata/utils/consul_tools.py#L26-L140)、[vm/utils.py:157-390](file://bkmonitor/metadata/models/vm/utils.py#L157-L390)