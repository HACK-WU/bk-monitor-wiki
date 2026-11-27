---
groupPath: teach/datalink-v4
relation: 01-代码wiki
exportedAt: "2026-11-27T05:05:01.864Z"
---
# 代码 Wiki：metadata · V4 数据链路

**本文引用的文件**
- [metadata/models/result_table.py](file://bkmonitor/metadata/models/result_table.py)
- [metadata/models/data_link/data_link.py](file://bkmonitor/metadata/models/data_link/data_link.py)
- [metadata/models/data_link/data_link_configs.py](file://bkmonitor/metadata/models/data_link/data_link_configs.py)
- [metadata/models/data_link/constants.py](file://bkmonitor/metadata/models/data_link/constants.py)
- [metadata/models/data_link/component_reuse.py](file://bkmonitor/metadata/models/data_link/component_reuse.py)
- [metadata/models/data_link/service.py](file://bkmonitor/metadata/models/data_link/service.py)
- [metadata/models/data_link/utils.py](file://bkmonitor/metadata/models/data_link/utils.py)
- [metadata/models/vm/utils.py](file://bkmonitor/metadata/models/vm/utils.py)
- [metadata/models/vm/record.py](file://bkmonitor/metadata/models/vm/record.py)
- [metadata/models/bkdata/result_table.py](file://bkmonitor/metadata/models/bkdata/result_table.py)
- [metadata/task/tasks.py](file://bkmonitor/metadata/task/tasks.py)
- [metadata/task/datalink.py](file://bkmonitor/metadata/task/datalink.py)
- [metadata/task/bkbase.py](file://bkmonitor/metadata/task/bkbase.py)
- [metadata/models/space/constants.py](file://bkmonitor/metadata/models/space/constants.py)
- [metadata/models/data_source.py](file://bkmonitor/metadata/models/data_source.py)
- [metadata/api/bkdata/default.py](file://bkmonitor/api/bkdata/default.py)

## 目录
1. [项目结构](#项目结构)
2. [关键类与函数](#关键类与函数)
3. [依赖关系](#依赖关系)
4. [设计模式与不变量](#设计模式与不变量)

## 项目结构

V4 在 `metadata` 里的实现是「准入判定 → 声明组装 → 复用与事务 → 远端下发 → 对账」五层。层与层之间靠 `DataLink` 对象串起来。

```text
metadata/
├── models/result_table.py          # 准入层 + 分叉入口 ResultTable.apply_datalink()
├── models/data_source.py           # 准入判据 datalink_version + register_to_bkbase()
├── models/space/constants.py       # ENABLE_V4_DATALINK_ETL_CONFIGS 准入白名单
├── models/data_link/
│   ├── constants.py                # DataLinkKind(19) / DataLinkResourceStatus(8) / DataLinkNameScene(10)
│   ├── data_link.py                # DataLink 主体：compose_* + apply_data_link + sync_metadata
│   ├── data_link_configs.py        # 各类组件声明模型（DataIdConfig/ResultTableConfig/DataBusConfig/各类 Binding）
│   ├── component_reuse.py          # 复用开关 + ExistingComponentContext + ComponentReuseError
│   ├── service.py                  # DataId 申请/详情/状态查询
│   └── utils.py                    # 资源名生成、随机命名策略、消费组命名
├── models/vm/
│   ├── utils.py                    # access_v2_bkdata_vm / create_bkbase_data_link（V4 主入口）
│   └── record.py                   # AccessVMRecord / SpaceVMInfo
├── models/bkdata/result_table.py   # BkBaseResultTable 对账表
├── api/bkdata/default.py           # 远端 API：ApplyDataLink / DeleteDataLink / ListDataLink
└── task/
    ├── datalink.py                 # 自定义格式/图关系/日志/事件组链路的 Celery 任务
    ├── tasks.py                    # _access_bkdata_vm：V3/V4 二选一调度点
    └── bkbase.py                   # bulk_refresh_data_link_status 周期对账
```
章节来源：[metadata/models/data_link](file://bkmonitor/metadata/models/data_link)、[metadata/models/vm](file://bkmonitor/metadata/models/vm)、[metadata/task](file://bkmonitor/metadata/task)

## 关键类与函数

### 一、准入层：这条链路走 V4 吗

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `DataSource.datalink_version` | [data_source.py:174-178](file://bkmonitor/metadata/models/data_source.py#L174-L178) | `created_from == "bkdata"` 才判 V4，其余（含默认 `bkgse`）判 V3 | [专用] |
| `ENABLE_V4_DATALINK_ETL_CONFIGS` | [space/constants.py:153-165](file://bkmonitor/metadata/models/space/constants.py#L153-L165) | 允许接入 V4 的清洗类型白名单 | [专用] |
| `settings.ENABLE_V2_VM_DATA_LINK` | [config/default.py:1818](file://bkmonitor/config/default.py#L1818) | 全局开关，默认 true；只决定「允不允许启用 V4」 | [专用] |
| `settings.ENABLE_INFLUXDB_STORAGE` | [config/default.py:1835](file://bkmonitor/config/default.py#L1835) | 默认 false，影响 influxdb 分支走向 | [专用] |
| `ResultTable.apply_datalink` | [result_table.py:592-724](file://bkmonitor/metadata/models/result_table.py#L592-L724) | 按 ETL / RT option / 存储类型分四类分叉 | [专用] |
| `ResultTable.delete_datalink` | [result_table.py:573-590](file://bkmonitor/metadata/models/result_table.py#L573-L590) | 只停 Databus，保留 RT/绑定/映射 | [专用] |
| `_access_bkdata_vm` | [tasks.py:631-660](file://bkmonitor/metadata/task/tasks.py#L631-L660) | `ENABLE_V2_VM_DATA_LINK && allow_access_v2_data_link` 才走 V4 | [专用] |

准入分叉的实际判定代码（四类，注意顺序）：

```python
# result_table.py:609-724（节选，保留判定主干）
if datasource.etl_config == EtlConfigs.BK_CUSTOM_FORMAT.value:      # ① 自定义格式
    if not options.get(OPTION_ENABLE_CUSTOM_FORMAT_V4_DATA_LINK, False):
        if OPTION_ENABLE_CUSTOM_FORMAT_V4_DATA_LINK in options:
            self.delete_datalink()
        return
    ...
    apply_custom_format_datalink(...)                                 # delay=True 时走 on_commit
    return

if OPTION_GRAPH_RELATION_V4_DATA_LINK in options:                     # ② 图关系，同步应用
    apply_graph_relation_v4_datalink(...)
elif self.default_storage == ClusterInfo.TYPE_INFLUXDB:               # ③ 时序 → VM
    is_v4 = (datasource.created_from == BKDATA and datasource.etl_config in ENABLE_V4_DATALINK_ETL_CONFIGS)
    if OPTION_METRIC_GROUP_DIMENSIONS in options or options.get(OPTION_ENABLE_PLUGIN_V4_DATA_LINK, False):
        is_v4 = True                                                  # 维度配置/插件开关可强制 V4
    if not ENABLE_INFLUXDB_STORAGE or (ENABLE_V2_VM_DATA_LINK and is_v4):
        if datasource.created_from == BKGSE and is_v4:
            consumer_group = compose_transfer_consumer_group(datasource)
            datasource.register_to_bkbase(...)                        # created_from 翻转点
        on_commit(lambda: access_bkdata_vm(..., is_v4, ...))
elif self.default_storage in [ClusterInfo.TYPE_ES, ClusterInfo.TYPE_DORIS]:   # ④ 日志 / 事件组
    if options.get(OPTION_ENABLE_V4_LOG_DATA_LINK, False):
        apply_log_datalink(...)
    elif datasource.etl_config == EtlConfigs.BK_STANDARD_V2_EVENT.value:
        apply_event_group_datalink(...)
```

这里有个容易踩的细节：第 ③ 类里，「created_from 已经是 bkdata」会直接走进 V4 分支，但只有 `created_from == bkgse` 时才去 `register_to_bkbase()`——不会重复注册。

### 二、声明组装层：把本地对象渲染成远端 JSON

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `DataLink` | [data_link.py:437-587](file://bkmonitor/metadata/models/data_link/data_link.py#L437-L587) | 一条链路：策略 + 组件集合 + 租户/namespace | [通用] |
| `DATA_LINK_STRATEGY_CHOICES` | [data_link.py:458-474](file://bkmonitor/metadata/models/data_link/data_link.py#L458-L474) | 15 种策略，决定需要哪些组件 | [专用] |
| `STRATEGY_RELATED_COMPONENTS` | [data_link.py:477-516](file://bkmonitor/metadata/models/data_link/data_link.py#L477-L516) | 每种策略对应的组件清单 | [专用] |
| `STORAGE_TYPE_MAP` | [data_link.py:518-534](file://bkmonitor/metadata/models/data_link/data_link.py#L518-L534) | 策略 → 写入存储类型 | [专用] |
| `REUSE_LEFTOVER_POLICY` | [data_link.py:547-582](file://bkmonitor/metadata/models/data_link/data_link.py#L547-L582) | `(strategy, kind)` → `strict/keep/delete` | [专用] |
| `_get_compose_method` | [data_link.py:626-650](file://bkmonitor/metadata/models/data_link/data_link.py#L626-L650) | 策略 → compose 方法映射 | [专用] |
| `compose_configs` | [data_link.py:652-672](file://bkmonitor/metadata/models/data_link/data_link.py#L652-L672) | 用 `bind_partial` 取实参，按需透传复用上下文 | [通用] |
| `compose_standard_time_series_configs` | [data_link.py:2589+](file://bkmonitor/metadata/models/data_link/data_link.py#L2589) | 标准单指标单表时序 | [专用] |
| `compose_bk_plugin_time_series_config` | [data_link.py:2788+](file://bkmonitor/metadata/models/data_link/data_link.py#L2788) | 采集插件时序 | [专用] |
| `compose_system_proc_configs` | [data_link.py:1663+](file://bkmonitor/metadata/models/data_link/data_link.py#L1663) | 进程性能/端口 | [专用] |
| `compose_basereport_time_series_configs` | [data_link.py:1804+](file://bkmonitor/metadata/models/data_link/data_link.py#L1804) | 主机基础采集 | [专用] |
| `compose_log_configs` | [data_link.py:1384+](file://bkmonitor/metadata/models/data_link/data_link.py#L1384) | 日志链路 | [专用] |
| `compose_custom_format_configs` | [data_link.py:688+](file://bkmonitor/metadata/models/data_link/data_link.py#L688) | 自定义格式 | [专用] |
| `compose_graph_relation_v4_time_series_configs` | [data_link.py:1076+](file://bkmonitor/metadata/models/data_link/data_link.py#L1076) | 图关系 | [专用] |
| `compose_bcs_federal_proxy_time_series_configs` | [data_link.py:2139+](file://bkmonitor/metadata/models/data_link/data_link.py#L2139) | 联邦父集群 | [专用] |
| `compose_bcs_federal_subset_time_series_configs` | [data_link.py:2276+](file://bkmonitor/metadata/models/data_link/data_link.py#L2276) | 联邦子集 | [专用] |
| `VMStorageBindingConfig.compose_config` | [data_link_configs.py:528-650](file://bkmonitor/metadata/models/data_link/data_link_configs.py#L528-L650) | 渲染 VM 存储绑定 JSON | [通用] |

组件种类与状态是读这条链路的两张「字典」：

```text
DataLinkKind(19)：DataId / ResultTable / ChannelBinding / VmStorageBinding / GraphRelationBinding /
                  ElasticSearchBinding / DorisBinding / Databus / KafkaChannel / ConditionalSink /
                  BasereportSink / Sink / VmStorage / VmQueryCluster / ElasticSearch / Doris /
                  SurrealDB / SurrealDBBinding / LogClusteringSink
DataLinkResourceStatus(8)：Initializing(0) → Creating(2) → Pending(3) → Ok(1)
                          Failed(4) / Reconciling(5) / Terminating(6) / Terminated(7)
                          其中 Initializing / Creating 为监控侧自定义态，
                          Pending / Reconciling / Terminating / Failed / Ok 为计算平台态，
                          Terminated 为监控侧批量刷新时写入（远端已不存在）
```
章节来源：[constants.py:31-110](file://bkmonitor/metadata/models/data_link/constants.py#L31-L110)

### 三、复用与事务层：apply 不通过就本地无副作用

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `apply_data_link` | [data_link.py:3074-3280](file://bkmonitor/metadata/models/data_link/data_link.py#L3074-L3280) | 六步主流程（见下） | [通用] + [专用] |
| `is_reuse_supported_for` | [component_reuse.py:86-103](file://bkmonitor/metadata/models/data_link/component_reuse.py#L86-L103) | 代码侧「已接入复用」白名单 | [通用] |
| `is_reuse_enabled_for` | [component_reuse.py:105-142](file://bkmonitor/metadata/models/data_link/component_reuse.py#L105-L142) | 运行时开关（策略灰度 + 单表 option） | [通用] |
| `ExistingComponentContext` | [component_reuse.py:168-269](file://bkmonitor/metadata/models/data_link/component_reuse.py#L168-L269) | 既有组件池：`from_datalink` 装载、`claim` 认领、`leftover` 残余 | [通用] |
| `_check_leftover_or_raise` | [data_link.py:3446+](file://bkmonitor/metadata/models/data_link/data_link.py#L3446) | `strict` 策略下抛 `ComponentReuseError` | [通用] |
| `_get_absent_components_to_delete` / `_cleanup_absent_components` | [data_link.py:3486+ / 3539+](file://bkmonitor/metadata/models/data_link/data_link.py#L3486) | `delete` 策略清理；Databus 只停止 | [专用] |
| `merge_existing_component_configs` | [data_link.py:3406+](file://bkmonitor/metadata/models/data_link/data_link.py#L3406) | 远端旧配置补缺合并，保证重试读到同一组名称 | [专用] |

`apply_data_link` 的六步（[data_link.py:3074-3280](file://bkmonitor/metadata/models/data_link/data_link.py#L3074-L3280)）：

```mermaid
flowchart TD
  S1[1 取 label/参数与 compose 实参] --> S2[2 策略相关校验<br/>图关系必须带 option]
  S2 --> S3[3 定 storage_type<br/>事件链路用 RT.default_storage / 其余查 STORAGE_TYPE_MAP]
  S3 --> S4[4 BkBaseResultTable.get_or_create<br/>登记对账凭证]
  S4 --> S5[5 事务内 compose_configs + leftover 校验<br/>strict 不通过抛 ComponentReuseError 并整体回滚]
  S5 --> S6[6 下发 apply_data_link_with_retry<br/>清理 absent 组件 + TERMINATING 改回 INITIALIZING]
```
图表来源：[data_link.py:3074-3280](file://bkmonitor/metadata/models/data_link/data_link.py#L3074-L3280)
> 看图：第 4 步在事务之外先落对账凭证，第 5 步才是写组件声明，第 6 步才真正调远端。顺序决定了「远端失败时本地还剩什么」。

### 四、下发层与对账层

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `ApplyDataLink` | [api/bkdata/default.py:1208+](file://bkmonitor/api/bkdata/default.py#L1208) | `/v4/apply/`，多租户前缀，`use_tenant_admin=True` | [通用] |
| `ListDataLink` / `DeleteDataLink` | [api/bkdata/default.py:1240+ / 1265+](file://bkmonitor/api/bkdata/default.py#L1240) | 查链路 / 删链路 | [通用] |
| `apply_data_link_with_retry` | [data_link.py:3575+](file://bkmonitor/metadata/models/data_link/data_link.py#L3575) | 单次下发 + 日志，重试由 tenacity 上层承担 | [专用] |
| `sync_metadata` | [data_link.py:3588-3710](file://bkmonitor/metadata/models/data_link/data_link.py#L3588-L3710) | 远端结果 → `BkBaseResultTable` | [通用] + [专用] |
| `BkBaseResultTable` | [models/bkdata/result_table.py:21+](file://bkmonitor/metadata/models/bkdata/result_table.py#L21) | 对账表：`monitor_table_id` / `bkbase_data_name` / `bkbase_table_id` / `storage_type` / `status` | [专用] |
| `bulk_refresh_data_link_status` | [task/bkbase.py:1890+](file://bkmonitor/metadata/task/bkbase.py#L1890) | 周期批量对账，`share_lock` 保护 | [专用] |
| `refresh_data_link_status` | [task/refresh_data_link.py:1-30](file://bkmonitor/metadata/task/refresh_data_link.py#L1-L30) | 定时入口，只做 dispatch | [专用] |

`sync_metadata` 的三条不变式（原文注释，[data_link.py:3588-3605](file://bkmonitor/metadata/models/data_link/data_link.py#L3588-L3605)）：

```text
bkbase_rt_name == ResultTableConfig.name
bkbase_table_id == f"{rt.datalink_biz_ids.data_biz_id}_{rt.name}"
联邦子集链路无独立 ResultTable → 上述两字段置空
bkbase_data_name == DataBusConfig.data_id_name
storage_type / storage_cluster_id 必须与 ClusterInfo 实际记录一致
```

### 五、VM 接入层（V4 主入口）

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `access_v2_bkdata_vm` | [vm/utils.py:613-750](file://bkmonitor/metadata/models/vm/utils.py#L613-L750) | V4 接 VM：biz 兜底 → 空间 → 取 DS → 复用判定 → 建链路 → 删 Consul | [专用] |
| `create_bkbase_data_link` | [vm/utils.py:751-1039](file://bkmonitor/metadata/models/vm/utils.py#L751-L1039) | 组装 DataLink 并 apply + sync_metadata | [专用] |
| `_get_configured_bkbase_result_table` | [vm/utils.py:53-127](file://bkmonitor/metadata/models/vm/utils.py#L53-L127) | 复用已存链路身份 | [通用] |
| `get_data_source` | [vm/utils.py:606-612](file://bkmonitor/metadata/models/vm/utils.py#L606-L612) | tenacity 重试规避事务未提交 | [通用] |
| `get_timestamp_len` | [vm/utils.py:575-605](file://bkmonitor/metadata/models/vm/utils.py#L575-L605) | 纳秒/秒/毫秒判定 | [通用] |
| `AccessVMRecord` / `SpaceVMInfo` | [record.py](file://bkmonitor/metadata/models/vm/record.py) | VM 接入凭证 / 空间与 VM 关联 | [专用] |

`create_bkbase_data_link` 里策略选择与复用的关键分支（[vm/utils.py:751-830](file://bkmonitor/metadata/models/vm/utils.py#L751-L830)）：

```python
data_link_strategy = BK_STANDARD_V2_TIME_SERIES            # 缺省
if etl_config == BK_EXPORTER:  data_link_strategy = BK_EXPORTER_TIME_SERIES
elif etl_config == BK_STANDARD: data_link_strategy = BK_STANDARD_TIME_SERIES

with transaction.atomic(...):
    rt = ResultTable.objects.select_for_update().get(...)
    configured = _get_configured_bkbase_result_table(...)  # 命中就复用身份
    if configured:
        data_link_name, bkbase_data_name = configured...
    else:
        DataLink.objects.get(...) or create(...)
    BkBaseResultTable.objects.get_or_create(..., defaults={... status=Initializing})
    data_link_ins.apply_data_link(..., cleanup_absent_components=(策略变了))
    sync_metadata(table_id, storage_cluster_name)
    ClusterInfo.objects.get(...)  # 取 storage_cluster_id
```

### 六、DataId 申请（V2 接口，V4 链路的起点）

| 名称 | 路径 | 职责 | 范围 |
|---|---|---|---|
| `apply_data_id_v2` | [service.py:67-110](file://bkmonitor/metadata/models/data_link/service.py#L67-L110) | `@atomic`，`DataIdConfig.update_or_create` → compose → `api.bkdata.apply_data_link` | [专用] |
| `get_data_id_v2` | [service.py:112-159](file://bkmonitor/metadata/models/data_link/service.py#L112-L159) | 仅当 `phase == Ok` 才回填 `bk_data_id` 并 save | [专用] |
| `get_data_link_component_status` | [service.py:200+](file://bkmonitor/metadata/models/data_link/service.py#L200) | 异常/RetryError 一律返回 `FAILED` | [通用] |
| `get_bkbase_component_status_with_retry` | [service.py:251+](file://bkmonitor/metadata/models/data_link/service.py#L251) | tenacity 4 次指数退避 | [通用] |

## 依赖关系

| 方向 | 对象 | 说明 |
|---|---|---|
| 依赖 | `ResultTable` / `DataSource` / `TimeSeriesGroup` | V4 由这些对象触发（`apply_datalink` / `register_to_bkbase`） |
| 依赖 | `ClusterInfo` / `SpaceVMInfo` | 存储集群与空间-VM 绑定 |
| 依赖 | `api.bkdata.ApplyDataLink` 等 | 远端 `/v4/apply/`、`/v4/tenants/{id}/namespaces/{ns}/{kind}/` |
| 依赖 | Celery（`celery_metadata_task_worker`） | `access_bkdata_vm`、`apply_*_datalink` 异步执行 |
| 被依赖 | 前端/接口层的「链路状态」 | `GetDataLinkMetadataResource`、`QueryDataLinkInfoResource` 读 `BkBaseResultTable` |
| 被依赖 | 读侧元数据 | `space_table_id_redis` 按 `datalink_version` 过滤 v4 指标组（`is_active=True` 或 `last_modify_time >= begin_time`） |

跨层调用顺序（V3 数据源升级到 V4 时的真实路径）：

```mermaid
sequenceDiagram
  participant RT as ResultTable
  participant T as Celery
  participant VM as vm.utils
  participant DL as DataLink
  participant BB as BKBase

  RT->>RT: apply_datalink() 判 is_v4
  RT->>RT: datasource.register_to_bkbase()  (仅 created_from==bkgse)
  RT->>T: on_commit(access_bkdata_vm.delay)
  T->>VM: _access_bkdata_vm(allow_access_v2_data_link=True)
  VM->>VM: access_v2_bkdata_vm()
  VM->>DL: create_bkbase_data_link()
  DL->>BB: POST /v4/apply/
  DL->>DL: sync_metadata() 回填 BkBaseResultTable
  VM->>VM: ds.delete_consul_config()  清理旧 V3 配置
```
图表来源：[result_table.py:592-724](file://bkmonitor/metadata/models/result_table.py#L592-L724)、[tasks.py:631-660](file://bkmonitor/metadata/task/tasks.py#L631-L660)、[vm/utils.py:613-750](file://bkmonitor/metadata/models/vm/utils.py#L613-L750)
> 看图：V4 建成后最后一步是删掉旧的 Consul 配置——这是 V3/V4 切换的收尾动作，不是新功能。

## 设计模式与不变量

| # | 不变量 / 模式 | 代码落点 |
|---|---|---|
| 1 | V4 判定只看 `created_from == "bkdata"`；`datalink_version` 是派生值，不是可写字段 | [data_source.py:174-178](file://bkmonitor/metadata/models/data_source.py#L174-L178) |
| 2 | 全局开关只表达「允不允许」，不决定单条走向 | [config/default.py:1818](file://bkmonitor/config/default.py#L1818)、[tasks.py:640-642](file://bkmonitor/metadata/task/tasks.py#L640-L642) |
| 3 | apply 与 leftover 校验在同一 `transaction.atomic` 内，失败整体回滚 | [data_link.py:3168-3205](file://bkmonitor/metadata/models/data_link/data_link.py#L3168-L3205) |
| 4 | 资源名由 `generate_bkdata_resource_name` 首次生成后必须持久化复用 | [utils.py:52-80](file://bkmonitor/metadata/models/data_link/utils.py#L52-L80)、[data_source.py:423-437](file://bkmonitor/metadata/models/data_source.py#L423-L437) |
| 5 | `strict/keep/delete` 三者语义不同：`keep` 不参与下发但仍占用名称 | [data_link.py:558-582](file://bkmonitor/metadata/models/data_link/data_link.py#L558-L582) |
| 6 | 只有远端 `phase == Ok` 才回填 `bk_data_id` | [service.py:112-159](file://bkmonitor/metadata/models/data_link/service.py#L112-L159) |
| 7 | 状态机是本地 8 态，与计算平台状态非一一对应 | [constants.py:84-110](file://bkmonitor/metadata/models/data_link/constants.py#L84-L110) |
| 8 | 自定义格式链路有权重最高的独立分叉，开关未开时只会 `delete_datalink()` 不会新建 | [result_table.py:609-640](file://bkmonitor/metadata/models/result_table.py#L609-L640) |
| 9 | 联邦子集无独立 ResultTable，对账时两个 RT 字段置空而非报错 | [data_link.py:3690-3700](file://bkmonitor/metadata/models/data_link/data_link.py#L3690-L3700) |
| 10 | `sync_metadata` 的 `storage_cluster_id` 优先按显式 ID 定位集群，未传才按 name+type 兜底 | [data_link.py:3606-3630](file://bkmonitor/metadata/models/data_link/data_link.py#L3606-L3630) |

> 📖 通用知识已核对（核对于 2026-11 ｜ 来源：Martin Kleppmann《Designing Data-Intensive Applications》第 11 章关于声明式与命令式系统的区分、Celery 官方文档 `task.ignore_result` / `share_lock` 语义）：「声明式期望状态 + 周期对账」是通用成熟模式，本节只说明本项目把期望状态放在 `DataLink` 表、对账放在 `bulk_refresh_data_link_status`。

章节来源：[data_link.py:3074-3710](file://bkmonitor/metadata/models/data_link/data_link.py#L3074-L3710)、[component_reuse.py:86-269](file://bkmonitor/metadata/models/data_link/component_reuse.py#L86-L269)、[service.py:67-260](file://bkmonitor/metadata/models/data_link/service.py#L67-L260)