---
groupPath: 知识地图/05-元数据管理
relation: 内置元数据的出生与接管-migration 与周期刷新
exportedAt: "2026-11-26T10:15:45.417Z"
---
# 内置元数据的出生与接管：migration 与周期刷新

> lifecycle · 生成于 2026-11-26 · 基线 master@825a43b6dc

监控平台自带一批结果表与数据源（init_data.json 里 35 张结果表、12 个数据源、2 个集群），它们在部署时由 Django migration 一次性写入数据库，此后由周期任务接管：补刷数据源外部配置、同步 Kafka topic 信息、刷新 ES 存储状态。所以「内置表查不到」要分清是迁移没跑还是周期任务没跑。

![内置元数据的出生与接管：migration 与周期刷新](./images/metadata_seed_task.svg)

## 怎么读这张图

- **种子文件只有一份**：活跃树只读 metadata/data/init_data.json 一份，由两处迁移各读一次：0002 写集群/数据源/结果表，0029 为内建结果表补 Kafka 存储。
- **迁移只做一次**：migration 生成的记录是普通 ORM 行，重复执行不会重跑；节点扩容或改配置需要靠周期任务补位，而不是重跑迁移。
- **运行期刷新是逐任务加锁**：config_refresh 里的刷新函数各自套 share_lock 去重，多副本同时触发时只有一个真正干活；失败仅记 error 日志，不会回滚已写入的记录。
- **Kafka 与 ES 状态分开刷**：refresh_kafka_topic_info 补 topic 分区等 MQ 侧信息，refresh_es_storage 刷 ES 存储健康；两者失败互不影响，因此可能只坏一半。
- **链路状态另有任务**：refresh_data_link_status 走独立 Celery 任务批量对账链路组件，与 config_refresh 不是一条线，排障时别混着看。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/metadata/migrations/0002_create_initial_metadata.py:35-60` · migration

init_data 迁移：从 metadata/data/init_data.json 读种子并逐类写入集群与数据源

```python
def init_data(apps, schema_editor):
    """初始化元数据信息"""

    # 获取APP models
    for model_name in list(models.keys()):
        models[model_name] = apps.get_model("metadata", model_name)

    # 读取初始化配置信息
    init_data_path = os.path.join(settings.BASE_DIR, "metadata/data/init_data.json")
    with open(init_data_path) as init_file:
        init_data = json.load(init_file)

    # 写入到数据库
    # 1. 写入集群信息
    cluster_info = init_data["cluster_list"]
    for cluster in cluster_info:

        # 将域名和端口去掉，写入占位信息，实际域名和端口信息，由定时任务刷入
        cluster["domain_name"] = ""
        cluster["port"] = 0

        models["ClusterInfo"].objects.create(**cluster)
        logger.info("cluster->[%s] now is inited done." % cluster["cluster_name"])

    # 2. 写入datasource信息
    kafka_cluster = models["ClusterInfo"].objects.get(cluster_type="kafka")
```

### `bkmonitor/metadata/migrations/0029_create_kafka_storage_for_init_rt.py:27-55` · tables

为内建结果表补 Kafka 存储的迁移，含已存在则跳过的幂等判断

```python
def append_kafka_storage(apps, *args, **kwargs):
    """为所有的内建结果表追加kafka结果表"""

    # 获取APP models
    for model_name in list(models.keys()):
        models[model_name] = apps.get_model("metadata", model_name)

    KafkaStorage = models["KafkaStorage"]
    ClusterInfo = models["ClusterInfo"]

    kafka_cluster = ClusterInfo.objects.get(cluster_type="kafka")

    # 读取初始化配置信息
    init_data_path = os.path.join(settings.BASE_DIR, "metadata/data/init_data.json")
    with open(init_data_path) as init_file:
        init_data = json.load(init_file)

    # 遍历所有的内建结果表，创建kafka存储
    for result_table_info in init_data["result_table_list"]:

        table_id = result_table_info["table_id"]
        # 默认增加上kafka_topic的前缀
        topic = "_".join([config.KAFKA_TOPIC_PREFIX_STORAGE, table_id])

        # 如果这个结果表已经配置过kafka存储配置了，可以直接跳过
        if KafkaStorage.objects.filter(table_id=table_id).exists():
            continue

        KafkaStorage.objects.create(
```

### `bkmonitor/metadata/task/config_refresh.py:214-245` · refreshds

refresh_datasource：过滤启用结果表、clean_cache 后补刷外部配置，异常只记日志

```python
def refresh_datasource():
    # 更新datasource的外部依赖 及 配置信息
    # NOTE: 过滤有结果表的数据源并且状态是启动
    # 过滤到有结果表的数据源
    ds_rt_map = {
        ds_rt["table_id"]: ds_rt["bk_data_id"]
        for ds_rt in models.DataSourceResultTable.objects.values("bk_data_id", "table_id")
    }
    # 过滤启用的结果表
    enabled_rts = models.ResultTable.objects.filter(
        table_id__in=ds_rt_map.keys(), is_deleted=False, is_enable=True
    ).values_list("table_id", flat=True)
    # 过滤到对应的数据源 ID
    ds_with_rt = {data_id for rt, data_id in ds_rt_map.items() if rt in enabled_rts}
    # 补充无rt表的data_ids
    ds_with_rt.update(NEED_REFRESH_DATA_IDS)
    for datasource in models.DataSource.objects.filter(is_enable=True, bk_data_id__in=ds_with_rt).order_by(
        "-last_modify_time"
    ):
        try:
            # 更新前，需要从DB读取一次最新的数据，避免脏数据读写
            datasource.clean_cache()
            # 2. 更新ETL及datasource的配置
            datasource.refresh_outer_config()
            logger.debug(f"data_id->[{datasource.bk_data_id}] refresh all outer success")
        except Exception:
            logger.error(
                f"data_id->[{datasource.bk_data_id}] failed to refresh outer config for->[{traceback.format_exc()}]"
            )


@share_lock(identify="metadata_refreshKafkaStorage")
```

### `bkmonitor/metadata/task/refresh_data_link.py:19-25` · consul

refresh_data_link_status 入口：share_lock 去重后投递 bulk reconcile 任务

```python
@share_lock(identify="metadata_refreshDataLink", ttl=1800)
def refresh_data_link_status():
    """
    批量发现并同步链路组件，同时刷新组件状态及链路整体状态。
    """
    logger.info("refresh_data_link_status: cron task started, dispatch bulk reconcile task")
    bulk_refresh_data_link_status.delay()
```

## 参考文档

- bk-monitor-wiki/module-experts/元数据管理专题/元数据种子数据与数据字典专家/C0-使用总览.md
- bk-monitor-wiki/module-experts/元数据管理专题/元数据种子数据与数据字典专家/C1-能力契约.md
- bk-monitor-wiki/module-experts/元数据管理专题/任务调度与运维专家/C1-能力契约.md
