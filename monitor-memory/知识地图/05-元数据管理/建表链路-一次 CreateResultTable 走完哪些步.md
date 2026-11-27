---
groupPath: 知识地图/05-元数据管理
relation: 建表链路-一次 CreateResultTable 走完哪些步
exportedAt: "2026-11-26T10:15:45.417Z"
---
# 建表链路：一次 CreateResultTable 走完哪些步

> sequence · 生成于 2026-11-26 · 基线 master@825a43b6dc

外部系统想接入一份数据，要先后调两个网关接口：CreateDataID 造数据源（建 Kafka topic、刷 Consul），CreateResultTable 造结果表（写表与字段、按 default_storage 建真实存储、刷 ETL 配置、挂数据链路）。两步都成功才算接入完成；任一步失败都会留下「有数据源没表」或「有表没存储」的半成品。

![建表链路：一次 CreateResultTable 走完哪些步](./images/metadata_create_flow.svg)

## 怎么读这张图

- **两个接口必须成对调用**：CreateDataID 返回 bk_data_id，CreateResultTable 要带着它去建表；只有 bk_data_id 没有结果表时，数据能进 Kafka 但查不到，是接入排查最常见的半成品状态。
- **数据源侧顺带建 MQ**：create_data_source 内部调 create_mq 做 ensure_topic_exists，topic 名来自 mq_config；MQ 集群必须已存在，否则抛异常而不是自动降级。
- **存储类型不猜**：create_result_table 在 create_storage=True 时按 default_storage 去 REAL_STORAGE_DICT 取子类，取不到直接 ValueError；调用方必须显式给出受支持的存储方案。
- **ETL 与链路是后置动作**：写表成功后依次 refresh_etl_config 与 apply_datalink：前者把清洗配置推到计算侧，后者按策略展开组件；两者失败不会回滚已写入的表记录。
- **返回值只是 id**：接口回包里给的是 bk_data_id 与 table_id，不是完整对象；想确认是否真落库，要回查元数据库或走链路状态接口。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/api/metadata/default.py:26-40` · apigw · MetaDataAPIGWResource

网关资源基类：module_name=metadata_v3，决定转发目标

```python
class MetaDataAPIGWResource(KernelAPIResource):
    base_url_statement = None
    base_url = (
        settings.NEW_MONITOR_API_BASE_URL or f"{settings.BK_COMPONENT_API_URL}/api/bk-monitor/{settings.APIGW_STAGE}/"
    )
    # 模块名
    module_name = "metadata_v3"

    @property
    def label(self):
        return self.__doc__

    def _request_local_resource(self, resource_class, validated_request_data):
        from rest_framework.response import Response
```

### `bkmonitor/metadata/models/data_source.py:583-610` · ds

create_data_source 的签名与参数：清洗模板、MQ 配置、租户与空间都在这里进入

```python
    def create_data_source(
        cls,
        data_name,
        etl_config: str,
        operator,
        source_label,
        type_label,
        bk_tenant_id=DEFAULT_TENANT_ID,
        bk_data_id=None,
        mq_cluster=None,
        mq_config=None,
        data_description="",
        is_custom_source=True,
        is_refresh_config=True,
        custom_label=None,
        option=None,
        transfer_cluster_id=None,
        source_system=settings.SAAS_APP_CODE,
        space_type_id=None,
        space_id=None,
        is_platform_data_id=False,
        authorized_spaces=None,
        space_uid=None,
        created_from=DataIdCreatedFromSystem.BKGSE.value,
        bk_biz_id: int | None = None,
        bcs_cluster_id=None,
    ):
        """
```

### `bkmonitor/metadata/models/result_table.py:324-350` · rt

create_result_table 入口：create_storage 标志决定是否真实建存储

```python
    def create_result_table(
        cls,
        bk_data_id,
        table_id: str,
        table_name_zh,
        is_custom_table,
        schema_type,
        operator,
        default_storage,
        bk_tenant_id=DEFAULT_TENANT_ID,
        default_storage_config=None,
        field_list=(),
        is_sync_db=True,
        bk_biz_id=0,
        include_cmdb_level=False,
        label=Label.RESULT_TABLE_LABEL_OTHER,
        external_storage=None,
        is_time_field_only=False,
        option: dict[str, Any] | None = None,
        time_alias_name=None,
        time_option=None,
        create_storage=True,
        data_label: str | None = None,
        labels: dict[str, Any] | None = None,
        is_builtin=False,
        bk_biz_id_alias=None,
    ):
```

### `bkmonitor/metadata/models/result_table.py:987-1010` · storage

create_storage：按 default_storage 从 REAL_STORAGE_DICT 取子类，取不到即 ValueError

```python
    def create_storage(
        self, storage, is_sync_db, external_storage=None, bk_tenant_id=DEFAULT_TENANT_ID, **storage_config
    ):
        """
        创建结果表的一个实际存储
        :param storage: 存储方案
        :param is_sync_db: 是否需要将配置实际同步到DB
        :param storage_config: 存储方案的配置参数
        :param external_storage: 额外存储方案配置
        :param bk_tenant_id: 租户ID
        :return: True | raise Exception
        """
        # 1. 创建该存储方案对应的实体类并创建存储
        try:
            real_storage = self.REAL_STORAGE_DICT[self.default_storage]
        except KeyError:
            logger.error(f"storage->[{storage}] now is not supported.")
            raise ValueError(_("存储[{}]暂不支持，请确认后重试").format(self.default_storage))

        real_storage.create_table(
            table_id=self.table_id, bk_tenant_id=bk_tenant_id, is_sync_db=is_sync_db, **storage_config
        )
        logger.info(
            f"result_table->[{self.table_id}] of bk_tenant_id->[{bk_tenant_id}] has create real storage on type->[{storage}]"
```

### `bkmonitor/metadata/models/data_source.py:1257-1266` · mq

create_mq：ensure_topic_exists，topic 不存在则新建，MQ 集群不可用即失败

```python
    def create_mq(self):
        """
        初始化准备消息队列环境，预期中获取消息队列的配置，创建之
        :return: True | raise Exception
        """
        kafka_hosts = f"{self.mq_cluster.domain_name}:{self.mq_cluster.port}"
        client = kafka.SimpleClient(hosts=kafka_hosts)
        # 只是确保TOPIC存在，如果不存在则会创建之
        client.ensure_topic_exists(f"{self.mq_config.topic}")
        logger.info(f"data_id->[{self.bk_data_id}] now must has topic->[{self.mq_config.topic}]")
```

### `bkmonitor/metadata/models/data_source.py:1230-1250` · consul

refresh_consul_config：把数据源配置推到 Consul 供下游读取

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
```

## 参考文档

- bk-monitor-wiki/module-experts/元数据管理专题/API与工具库专家/sub-experts/API资源子专家/C0-使用总览.md
- bk-monitor-wiki/module-experts/元数据管理专题/API与工具库专家/C1-能力契约.md
- bk-monitor-wiki/module-experts/元数据管理专题/存储与数据链路专家/implementation/04-模型.md
