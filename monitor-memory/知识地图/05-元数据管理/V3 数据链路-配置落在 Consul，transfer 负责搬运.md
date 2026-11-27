---
groupPath: 知识地图/05-元数据管理
relation: V3 数据链路-配置落在 Consul，transfer 负责搬运
exportedAt: "2026-11-26T10:15:45.417Z"
---
# V3 数据链路：配置落在 Consul，transfer 负责搬运

> workflow · 生成于 2026-11-26 · 基线 master@825a43b6dc

同一条数据源走 V3 还是 V4，判据只有 DataSource.created_from 一个字段：不等于 bkdata 就走 V3。V3 下 metadata 模块只做两件事——把结果表与存储绑定关系组装成 JSON 写进 Consul 的 data_id 路径，以及必要时重建 MQ topic 与 GSE 路由。真正消费 Kafka 并把数据落到 ES / InfluxDB / KafkaStorage 的是独立的 transfer 进程，本仓库里没有搬运数据的代码。

![V3 数据链路：配置落在 Consul，transfer 负责搬运](./images/metadata_datalink_v3.svg)

## 怎么读这张图

- **判据只在 DataSource 上**：datalink_version 是一个 property，created_from == bkdata 返回 V4，其余一律 V3，全链路没有第二处版本判断。
- **配置存在 Consul 而不在数据库里**：consul_config_path 拼出 {APP_CODE}_{PLATFORM}_{ENV}/metadata/v1/{transfer_cluster_id}/data_id/{bk_data_id}，transfer 只认这个路径下的 KV。
- **配置体由 to_json 组装**：mq_config 带 topic、partition、consume_rate；result_table_list 每项带 shipper_list，shipper_list 由 get_transfer_storage_conf 遍历 TRANSFER_STORAGE_LIST 得来。
- **victoria_metrics 被显式排除**：get_transfer_storage_conf 里 cluster_type 命中 IGNORED_STORAGE_CLUSTER_TYPES 或 influxdb 落在 SKIP_INFLUXDB_TABLE_ID_LIST 时直接 continue，这是 V3 通路最常见的空 shipper 来源。
- **刷新有前置门禁**：refresh_consul_config 先过 can_refresh_consul_and_gse（is_enable 且 created_from=bkgse），再跳过 IGNORED_CONSUL_SYNC_DATA_IDS 里的内置 data_id，否则静默不写。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/metadata/models/data_source.py:173-190` · ds_version

datalink_version 与 consul_config_path：V3 判据和 Consul 路径格式的唯一来源

```python
    @property
    def datalink_version(self):
        """数据源对应的数据链路版本"""
        if self.created_from == DataIdCreatedFromSystem.BKDATA.value:
            return DATA_LINK_V4_VERSION_NAME
        return DATA_LINK_V3_VERSION_NAME

    @property
    def consul_config_path(self):
        """返回当前consul的配置路径"""
        return config.CONSUL_DATA_ID_PATH_FORMAT.format(
            transfer_cluster_id=self.transfer_cluster_id, data_id=self.bk_data_id
        )

    @property
    def consul_fields_path(self):
        """返回当前consul字段的配置路径"""
        return f"{self.consul_config_path}/fields"
```

### `bkmonitor/metadata/config.py:18-36` · consul_key

CONSUL_PATH / CONSUL_DATA_ID_PATH_FORMAT / CONSUL_CRON_LOCK_PATH 常量定义

```python
)

# META配置的Consul路径
CONSUL_PATH = "{}_{}_{}/{}".format(settings.APP_CODE, settings.PLATFORM, settings.ENVIRONMENT, "metadata")
# SERVICE 配置的Consul路径
CONSUL_SERVICE_PATH = "{}_{}_{}/{}".format(settings.APP_CODE, settings.PLATFORM, settings.ENVIRONMENT, "service")
# migration通常由web模块执行，需要使用后台app code
MIGRATION_CONSUL_PATH = "{}_{}_{}/{}".format(
    settings.BACKEND_APP_CODE, settings.PLATFORM, settings.ENVIRONMENT, "metadata"
)
# consul data_id 路径模板
CONSUL_DATA_ID_PATH_FORMAT = f"{CONSUL_PATH}/v1/{{transfer_cluster_id}}/data_id/{{data_id}}"

# consul transfer 路径模板
CONSUL_TRANSFER_PATH = f"{CONSUL_SERVICE_PATH}/v1/"

# 配置CRONTAB任务定时任务锁的路径
CONSUL_CRON_LOCK_PATH = f"{CONSUL_PATH}/cron_lock"
# 配置CONSUL定时更新的间隔时间, 单位秒
```

### `bkmonitor/metadata/models/data_source.py:244-318` · consul_body

to_json(is_consul_config=True)：写入 Consul 的配置体结构，含 mq_config 与 result_table_list

```python
    def to_json(self, is_consul_config=False, with_rt_info=True):
        """返回当前data_id的配置字符串"""

        mq_config = {
            "storage_config": {"topic": self.mq_config.topic, "partition": self.mq_config.partition},
            "batch_size": self.mq_config.batch_size,
            "flush_interval": self.mq_config.flush_interval,
            "consume_rate": self.mq_config.consume_rate,
        }
        # 添加集群信息
        mq_config.update(self.mq_cluster.consul_config)
        mq_config["cluster_config"].pop("last_modify_time")
        bk_biz_id, space_uid = get_space_uid_and_bk_biz_id_by_bk_data_id(self.bk_tenant_id, self.bk_data_id)
        result_config = {
            "bk_data_id": self.bk_data_id,
            "data_id": self.bk_data_id,
            "bk_tenant_id": self.bk_tenant_id,
            "mq_config": mq_config,
            "etl_config": self.etl_config,
            "option": DataSourceOption.get_option(self.bk_data_id),
            "type_label": self.type_label,
            "source_label": self.source_label,
            "token": self.token,
            "transfer_cluster_id": self.transfer_cluster_id,
            "data_name": self.data_name,
            "is_platform_data_id": self.is_platform_data_id,
            "space_type_id": self.space_type_id,
            "space_uid": space_uid,
            "bk_biz_id": bk_biz_id,
        }

        if with_rt_info:
            # 获取ResultTable的配置,1001等数据存在 1--N 结果表映射关系
            result_table_id_list = [
                info.table_id
                for info in DataSourceResultTable.objects.filter(
                    bk_data_id=self.bk_data_id, bk_tenant_id=self.bk_tenant_id
                )
            ]

            result_table_info_list = []
            # 获取存在的结果表
            real_table_ids = {
                rt["table_id"]: rt
                for rt in ResultTable.objects.filter(
                    table_id__in=result_table_id_list, is_deleted=False, is_enable=True
                ).values("table_id", "bk_biz_id", "schema_type", "bk_tenant_id")
            }

            real_table_id_list = list(real_table_ids.keys())

            # 批量获取结果表级别选项
            table_id_option_dict = ResultTableOption.batch_result_table_option(
                real_table_id_list, bk_tenant_id=self.bk_tenant_id
            )
            # 获取字段信息
            table_field_dict = ResultTableField.batch_get_fields(
                real_table_id_list, is_consul_config, bk_tenant_id=self.bk_tenant_id
            )
            # 判断需要未删除，而且在启用状态的结果表
            for rt, rt_info in real_table_ids.items():
                result_table_info_list.append(
                    {
                        "bk_biz_id": rt_info["bk_biz_id"],
                        "bk_tenant_id": rt_info["bk_tenant_id"],
                        "result_table": rt,
                        "shipper_list": self.get_transfer_storage_conf(rt),
                        # 如果是自定义上报的情况，不需要将字段信息写入到consul上
                        "field_list": table_field_dict.get(rt, []) if not self.is_custom_timeseries_report else [],
                        "schema_type": rt_info["schema_type"],
                        "option": table_id_option_dict.get(rt, {}),
                    }
                )
            result_config["result_table_list"] = result_table_info_list
```

### `bkmonitor/metadata/models/data_source.py:1230-1255` · consul_put

refresh_consul_config：门禁判断 + 忽略表 + HashConsul.put 的实际写入位置

```python
    def refresh_consul_config(self):
        """
        更新consul配置，告知ETL等其他依赖模块配置有所更新
        :return: True | raise Exception
        """
        if not self.can_refresh_consul_and_gse():
            logger.info(
                "data->[%s] is not enable or has been moved to new data link, nothing will refresh to outer systems.",
                self.bk_data_id,
            )
            return True

        # transfer不处理data_id 1002--1006的数据，忽略推送到consul
        if self.bk_data_id in IGNORED_CONSUL_SYNC_DATA_IDS:
            logger.info(f"data_id->[{self.bk_data_id}] update config to consul skip.")
            return

        hash_consul = consul_tools.HashConsul()

        # 2. 刷新当前data_id的配置
        hash_consul.put(
            key=self.consul_config_path,
            value=self.to_json(is_consul_config=True),
            bk_data_id=self.bk_data_id,
        )
        logger.info(f"data_id->[{self.bk_data_id}] has update config to ->[{self.consul_config_path}] success")
```

### `bkmonitor/metadata/models/data_source.py:205-223` · storage_target

get_transfer_storage_conf：遍历 TRANSFER_STORAGE_LIST 取 consul_config，并跳过 VM 与 SKIP_INFLUXDB 表

```python
    def get_transfer_storage_conf(self, table_id: str) -> list:
        """获取transfer向后端写入的存储的配置"""
        conf_list = []
        for real_storage in self.TRANSFER_STORAGE_LIST:
            try:
                rt_st = real_storage.objects.get(table_id=table_id)
                consul_config = rt_st.consul_config
                # # NOTE: 现阶段 transfer 识别不了 `victoria_metrics`，针对 `victoria_metrics` 类型的存储，跳过写入 consul
                if not consul_config:
                    continue
                if (consul_config.get("cluster_type") in IGNORED_STORAGE_CLUSTER_TYPES) or (
                    consul_config.get("cluster_type") == ClusterInfo.TYPE_INFLUXDB
                    and table_id in settings.SKIP_INFLUXDB_TABLE_ID_LIST
                ):
                    continue
                conf_list.append(consul_config)
            except real_storage.DoesNotExist:
                continue
```

### `bkmonitor/metadata/models/data_source.py:919-924` · gate_enable

can_refresh_consul_and_gse：V3 链路是否允许刷新的启用与来源门禁

```python
    def can_refresh_consul_and_gse(self):
        """判断是否可以刷新consul和gse"""
        if self.is_enable and self.created_from == DataIdCreatedFromSystem.BKGSE.value:
            return True
        return False
```

### `bkmonitor/metadata/models/constants.py:435-441` · gate_vm

IGNORED_STORAGE_CLUSTER_TYPES 含 victoria_metrics、IGNORED_CONSUL_SYNC_DATA_IDS 含内置 data_id，两者都导致不写 Consul

```python
# 忽略的结果表类型
IGNORED_STORAGE_CLUSTER_TYPES = ["victoria_metrics"]

# 忽略同步consul的data_id
IGNORED_CONSUL_SYNC_DATA_IDS = [1002, 1003, 1004, 1005, 1006]

# db 重复标识
```

### `bkmonitor/metadata/management/commands/switch_transfer_for_dataid.py:54-63` · switch_cmd

switch_transfer_for_dataid：先删旧 Consul 配置、改 transfer_cluster_id、清缓存再重推

```python
        for datasource in queryset:
            # 需要将老版的consul路径的配置删除
            old_transfer_id = datasource.transfer_cluster_id
            datasource.delete_consul_config()
            datasource.transfer_cluster_id = transfer_cluster_id
            datasource.save(update_fields=["transfer_cluster_id"])
            # 从 db 中重新拉取数据
            datasource.clean_cache()
            # 然后把配置刷到新版consul路径
            datasource.refresh_consul_config()
```

## 参考文档

- bk-monitor-wiki/module-experts/元数据管理专题/存储与数据链路专家/sub-experts/数据链路子专家/C1-能力契约.md
- bk-monitor-wiki/module-experts/元数据管理专题/存储与数据链路专家/C0-使用总览.md
- bk-monitor-wiki/module-experts/元数据管理专题/T0-专题总览.md
