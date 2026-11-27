---
groupPath: 知识地图/05-元数据管理
relation: 空间路由-table_id 如何写进 Redis 让下游可查
exportedAt: "2026-11-26T10:15:45.417Z"
---
# 空间路由：table_id 如何写进 Redis 让下游可查

> sequence · 生成于 2026-11-26 · 基线 master@825a43b6dc

结果表建好后要让它「可被查到」，还得把 table_id 写进空间路由。push_space_table_ids 先按 space_type 分三支组装（BKCC 业务 / BKCI 容器 / BKSAAS 其他），再把每条 table_id 归一成标准两段式，最后 hmset 写入 Redis 哈希并向频道 publish，订阅方收到通知后刷新本地路由。

![空间路由：table_id 如何写进 Redis 让下游可查](./images/metadata_space_router.svg)

## 怎么读这张图

- **三类空间三套组装逻辑**：BKCC 走 _compose_bkcc_space_table_ids，BKCI 走容器分支（集群 + 业务 + 构建机 + 空间内自建插件），BKSAAS 走其余；三者输出结构相同，都是 space_redis_key 到过滤条件的映射。
- **写入前必须归一表名**：reformat_table_id 把单段表名补成 db.table.__default__；不是两段也不是三段的直接原样返回并记 error，因此脏 table_id 不会让写入失败，但会留下查不到的数据。
- **哈希 key 里带租户**：多租户下 space_redis_key 由 space_type__space_id|bk_tenant_id 拼成，同一空间不同租户是两条记录，跨租户读不到彼此的表。
- **写库与通知是两步**：hmset_to_redis 只落哈希，publish 才让订阅方感知；is_publish 传 False 时下游不会刷新，常见于批量补数据场景。
- **读取面是独立入口**：查询侧通过 get_space_config_from_redis 以 space_uid 拼 key、hget 明细，key 不存在只记 error 返回空字典，不抛异常。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/metadata/models/space/space.py:39-70` · space · Space

Space 模型：space_type_id + space_id + bk_tenant_id 构成空间身份

```python
class Space(BaseModel):
    """空间相关信息"""

    # 空间状态
    SPACE_STATUS = (
        (SpaceStatus.NORMAL.value, _lazy("正常")),
        (SpaceStatus.DISABLED.value, _lazy("停用")),
    )

    space_type_id = models.CharField("空间类型 ID", max_length=64)
    space_id = models.CharField("空间 ID", max_length=128, help_text="空间类型下唯一")
    bk_tenant_id = models.CharField("租户ID", max_length=256, null=True, default="system")
    space_name = models.CharField("空间中文名称", max_length=256, help_text="空间类型下唯一")
    space_code = models.CharField(
        "空间英文名称", max_length=64, blank=True, null=True, help_text="针对容器和研发类型，会多存储存储code这个字段"
    )
    status = models.CharField("空间状态", max_length=32, choices=SPACE_STATUS, default=SpaceStatus.NORMAL.value)
    time_zone = models.CharField("时区", max_length=32, default="Asia/Shanghai", help_text="时区，默认为Asia/Shanghai")
    language = models.CharField("默认语言", max_length=16, default="zh-hans", help_text="使用的语言")
    is_bcs_valid = models.BooleanField("BCS 是否可用", default=False)
    is_global = models.BooleanField("跨业务管理可用", default=False)

    objects: ClassVar[SpaceManager] = SpaceManager()

    class Meta:
        unique_together = (("space_type_id", "space_id"), ("space_type_id", "space_name", "bk_tenant_id"))
        verbose_name = "空间信息"
        verbose_name_plural = "空间信息"

    @property
    def space_uid(self):
        """空间 uid
```

### `bkmonitor/metadata/models/space/space.py:130-148` · dsr · SpaceDataSource

SpaceDataSource：空间与数据源的挂接表，三联合唯一

```python
class SpaceDataSource(BaseModel):
    """空间与数据源关系"""

    space_type_id = models.CharField("空间类型英文名称", max_length=64)
    space_id = models.CharField("Space 英文名称", max_length=128, db_index=True)
    bk_tenant_id = models.CharField("租户ID", max_length=256, null=True, default="system")
    bk_data_id = models.IntegerField("数据源 ID", db_index=True)
    from_authorization = models.BooleanField("是否来源于授权", default=False)

    class Meta:
        unique_together = ("space_type_id", "space_id", "bk_data_id")
        verbose_name = "空间与数据源关系配置"
        verbose_name_plural = "空间与数据源关系配置"


class SpaceResource(BaseModel):
    """空间资源信息"""

    space_type_id = models.CharField("空间类型英文名称", max_length=64)
```

### `bkmonitor/metadata/models/space/space_table_id_redis.py:1112-1160` · compose

_compose_bkcc_space_table_ids：业务型空间的组装逻辑样板

```python
    def _compose_bkcc_space_table_ids(
        self,
        space: models.Space,
        from_authorization: bool | None = None,
    ) -> dict[str, dict[str, dict]]:
        """推送 bkcc 类型空间数据"""

        bk_tenant_id: str = space.bk_tenant_id
        space_type: str = space.space_type_id
        space_id: str = space.space_id

        logger.info("start to push bkcc space table_id, space_type: %s, space_id: %s", space_type, space_id)
        logger.info(
            "_push_bkcc_space_table_ids: space_type->[%s],space_id->[%s],bk_tenant_id->[%s]",
            space_type,
            space_id,
            bk_tenant_id,
        )

        _values = self._compose_data(
            space_type=space_type, space_id=space_id, from_authorization=from_authorization, bk_tenant_id=bk_tenant_id
        )

        # 追加预计算结果表
        _values.update(
            self._compose_record_rule_table_ids(space_type=space_type, space_id=space_id, bk_tenant_id=bk_tenant_id)
        )

        # 追加 ES/Doris 结果表
        _values.update(
            self._compose_doris_table_ids(space_type=space_type, space_id=space_id, bk_tenant_id=bk_tenant_id)
        )
        _values.update(self._compose_es_table_ids(space_type=space_type, space_id=space_id, bk_tenant_id=bk_tenant_id))

        # 追加关联的BKCI的ES结果表，适配ES多空间功能
        _values.update(
            self._compose_related_bkci_table_ids(space_type=space_type, space_id=space_id, bk_tenant_id=bk_tenant_id)
        )
        _values.update(self._compose_vm_short_link_table_ids(space))
        _values.update(self._compose_global_table_ids(space))
        return _values

    def _compose_bkci_space_table_ids(
        self,
        space: models.Space,
    ) -> dict[str, dict[str, dict]]:
        """推送 bcs 类型空间下的关联业务的数据"""
        space_type: str = space.space_type_id
        space_id: str = space.space_id
```

### `bkmonitor/metadata/models/space/utils.py:96-118` · reformat

reformat_table_id：单段补 __default__、异常原样返回并记 error 的归一规则

```python
def reformat_table_id(table_id: str) -> str:
    """检查并补充 table_id 中的 '.__default__'"""
    parts = table_id.split(".")

    if len(parts) == 1:
        # 如果长度为 1，表示缺少点，补充 '.__default__'
        logger.info("reformat_table_id: table_id->[%s] missing '.', add '.__default__'", table_id)
        return f"{table_id}.__default__"
    elif len(parts) != 2:
        # 如果长度不是 2，表示不符合二段式规则，记录错误日志并返回原始值
        logger.error("reformat_table_id: table_id->[%s] is not two parts, return original value", table_id)
        return table_id  # 保持原样

    # 如果已经是二段式，直接返回
    return table_id


def list_spaces(
    bk_tenant_id: str,
    space_type_id: str | None = None,
    space_id: str | None = None,
    space_name: str | None = None,
    id: int | None = None,
```

### `bkmonitor/metadata/models/space/space_table_id_redis.py:78-128` · redis

push_space_table_ids 全流程：三分支组装 → 归一 → hmset → publish

```python
    def push_space_table_ids(self, space_type: str, space_id: str, is_publish: bool | None = False):
        """
        推送空间及对应的结果表和过滤条件
        多租户环境下,需要统一在table_id后拼接租户ID
        """
        logger.info("start to push space table_id data, space_type: %s, space_id: %s", space_type, space_id)
        # NOTE: 为防止 space_id 传递非字符串，转换一次
        space_id = str(space_id)

        space = models.Space.objects.get(space_type_id=space_type, space_id=space_id)
        bk_tenant_id = space.bk_tenant_id
        if settings.ENABLE_BMW_ROUTE_REFRESH:
            api.bmw.refresh_space_route(bk_tenant_id=bk_tenant_id, space_type=space_type, space_id=space_id)
            return

        # 过滤空间关联的数据源信息
        if space_type == SpaceTypes.BKCC.value:
            redis_values = self._compose_bkcc_space_table_ids(space)
        elif space_type == SpaceTypes.BKCI.value:
            # 开启容器服务，则需要处理集群+业务+构建机+其它(在当前空间下创建的插件、自定义上报等)
            redis_values = self._compose_bkci_space_table_ids(space)
        elif space_type == SpaceTypes.BKSAAS.value:
            redis_values = self._compose_bksaas_space_table_ids(space)
        else:
            logger.error("not found space_type: %s, space_id: %s", space_type, space_id)
            raise ValueError("not found space type")

        # 二段式校验&补充
        values_to_redis = {}
        for key, value in redis_values.items():
            values_to_redis[reformat_table_id(key)] = value

        # 组装redis key
        if settings.ENABLE_MULTI_TENANT_MODE:
            space_redis_key = f"{space_type}__{space_id}|{bk_tenant_id}"
        else:
            space_redis_key = f"{space_type}__{space_id}"

        # 推送数据
        if values_to_redis:
            RedisTools.hmset_to_redis(SPACE_TO_RESULT_TABLE_KEY, {space_redis_key: json.dumps(values_to_redis)})

        logger.info(
            "push redis space_to_result_table, space_type: %s, space_id: %s",
            space_type,
            space_id,
        )

        # 通知使用方
        if is_publish:
            RedisTools.publish(SPACE_TO_RESULT_TABLE_CHANNEL, [space_redis_key])
```

### `bkmonitor/metadata/models/space/constants.py:62-80` · channel

SPACE_REDIS_KEY / SPACE_TO_RESULT_TABLE_KEY / CHANNEL 三个常量定义，含租户前缀

```python
SPACE_REDIS_KEY = os.environ.get("SPACE_REDIS_KEY", "bkmonitorv3:spaces")
# redis 中空间详情的前缀 key
SPACE_DETAIL_REDIS_KEY_PREFIX = os.environ.get("SPACE_DETAIL_REDIS_KEY_PREFIX", "bkmonitorv3:spaces")
# 空间变动的发布频道, unify-query 监听到有变化后，会重新通过redis获取对应的数据
SPACE_CHANNEL = os.environ.get("SPACE_CHANNEL", "bkmonitorv3:spaces")

# 空间唯一标识连接符
SPACE_UID_HYPHEN = "__"

# 优化后的空间路由配置
SPACE_REDIS_PREFIX_KEY = "bkmonitorv3:spaces"
# 空间关联的结果表
SPACE_TO_RESULT_TABLE_KEY = os.environ.get(
    "SPACE_TO_RESULT_TABLE_KEY", f"{SPACE_REDIS_PREFIX_KEY}:space_to_result_table"
)
SPACE_TO_RESULT_TABLE_CHANNEL = os.environ.get(
    "SPACE_TO_RESULT_TABLE_CHANNEL", f"{SPACE_REDIS_PREFIX_KEY}:space_to_result_table:channel"
)
# 数据标签关联的结果表
```

### `bkmonitor/metadata/service/space_redis.py:34-46` · reader

get_space_config_from_redis：读取侧的 key 拼法与缺失时的降级行为

```python
def get_space_config_from_redis(space_uid: str, table_id: str) -> dict:
    """从 redis 中获取空间配置信息"""
    key = f"{SPACE_REDIS_KEY}:{space_uid}"
    data = RedisTools.hget(key, table_id)
    if not data:
        logger.error("space_uid: %s, table_id: %s not found space config", space_uid, table_id)
        return {}
    # Byte 转换格式，返回数据
    return json.loads(data.decode("utf-8"))


def get_kihan_prom_field_list(domain: str) -> list:
    # NOTE: 因为是临时接口，访问的域名配置到 apigw，通过header 传递进来
```

## 参考文档

- bk-monitor-wiki/module-experts/元数据管理专题/空间与自定义上报专家/sub-experts/空间管理子专家/C1-能力契约.md
- bk-monitor-wiki/module-experts/元数据管理专题/空间与自定义上报专家/C0-使用总览.md
- bk-monitor-wiki/module-experts/元数据管理专题/元数据核心模型专家/C1-能力契约.md
