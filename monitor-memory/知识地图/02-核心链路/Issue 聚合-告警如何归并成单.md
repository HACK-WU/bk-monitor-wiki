---
groupPath: 知识地图/02-核心链路
relation: Issue 聚合-告警如何归并成单
exportedAt: "2026-11-26T10:15:45.417Z"
---
# Issue 聚合：告警如何归并成单

> dataflow · 生成于 2026-11-26 · 基线 master@825a43b6dc

Issue 不是按时间窗合并，而是按指纹归并：指纹由策略 id 与聚合维度计算，同指纹的告警落进同一张活跃 Issue。主链路只负责绑定，统计回填、影响面重算与标题生成都走异步旁路。

![Issue 聚合：告警如何归并成单](./images/issue_flow.svg)

## 怎么读这张图

- **指纹决定归属**：gen_issue_fingerprint 对每个维度值加 prefix 后排序哈希，避免键值错位与跨策略碰撞；任一维度缺失直接返回 None 让调用方跳过。
- **查找有三级兜底**：_find_active_issue 先查 Redis，再按 fingerprint + strategy_id 查 ES，最后在迁移窗口期只读关联旧 Issue。
- **旁路不占主链路时延**：sync_issue_alert_stats 周期任务补漏关联、回填 alert_count / last_alert_time、重算 impact_scope，并给孤儿 Issue 报警。
- **活动日志只追加**：IssueActivityDocument 是 append-only，REINDEX_ENABLED 关闭，写活动失败要重试而不是回滚整单。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/bkmonitor/documents/alert.py:32-45` · alerts · AlertDocument

告警文档结构，是聚合输入的唯一来源

```python
@registry.register_document
class AlertDocument(BaseDocument):
    REINDEX_ENABLED = True
    REINDEX_QUERY = Search().filter("term", status=EventStatus.ABNORMAL).to_dict()

    # mget 单批 id 上限：超过则分批普通 search（替代 scroll），避免单次 size 过大
    MGET_BATCH_SIZE = 5000

    bk_tenant_id = field.Keyword()
    id = field.Keyword(required=True)
    seq_id = field.Long()

    alert_name = field.Text(fields={"raw": field.Keyword()})
    strategy_id = field.Keyword()
```

### `bkmonitor/alarm_backends/service/fta_action/issue_processor.py:82-118` · processor · IssueAggregationProcessor

IssueAggregationProcessor.process：配置校验 → 指纹 → 查找 → 创建/关联

```python
class IssueAggregationProcessor:
    """Issue 聚合处理器：在 fta_action 阶段将告警聚合到 Issue"""

    def __init__(self, alert: AlertDocument, strategy: dict):
        self.alert = alert
        self.strategy = strategy
        self.strategy_id = strategy.get("id") or (int(alert.strategy_id) if alert.strategy_id else 0)

    def process(self) -> bool:
        """主入口：配置校验 → 计算指纹 → 查找活跃 Issue → 创建 / 关联。

        指纹改造后：同策略下按 aggregate_dimensions 切分活跃 Issue。
        缺维度告警直接跳过；空 aggregate_dimensions 退化为 1 策略 1 Issue（兼容）。
        """
        if not self.strategy_id:
            return False

        config = self._get_strategy_config()
        if not config or not config.get("is_enabled"):
            return False
        if not self._check_alert_level(config):
            return False
        if not self._check_conditions(config):
            return False

        # 指纹生成：从 origin_alarm.data.dimensions 取值（adapter 收编前的原始维度，
        # 命名层级与 issue_config.aggregate_dimensions 一致），与 gen_issue_fingerprint 同源
        data_dimensions = self._get_origin_data_dimensions()
        aggregate_dimensions = config.get("aggregate_dimensions") or []
        fingerprint = gen_issue_fingerprint(self.strategy_id, aggregate_dimensions, data_dimensions)
        if fingerprint is None:
            metrics.ISSUE_FINGERPRINT_BLOCKED.labels(
                bk_biz_id=str(self.strategy.get("bk_biz_id", 0) or 0), reason="missing_dim"
            ).inc()
            logger.debug(
                "[issue] missing aggregate dimension, skip, strategy(%s) alert(%s) data_dim_keys=%s required=%s",
                self.strategy_id,
```

### `bkmonitor/alarm_backends/service/fta_action/issue_processor.py:40-79` · fingerprint

gen_issue_fingerprint：prefix 防错位/防碰撞的具体实现

```python
def gen_issue_fingerprint(strategy_id: int, aggregate_dimensions: list[str], data_dimensions: dict) -> str | None:
    """生成 Issue 唯一指纹（count_md5 形态，每个元素带 prefix 防错位 / 跨策略碰撞）。

    入参 data_dimensions 取自 ``alert.event.extra_info.origin_alarm.data.dimensions``——
    adapter 收编前的原始维度集合，命名层级与 issue_config.aggregate_dimensions（即
    query_configs.agg_dimension 的子集，含 bk_target_ip / bk_target_cloud_id 等策略层
    原始命名）严格一致。

    取值源选型说明：
    - 不能用 alert.dimensions：trigger 阶段会把主机维度收编为 target_type/target、并由
      enricher 单独补 ip / bk_cloud_id / bk_host_id，命名层级错位会导致 lookup 永久失败
    - 不能用 event 顶层：adapter.extract_target 已 pop 走 bk_host_id / bk_target_ip /
      bk_target_cloud_id 等关键字段，event 顶层不再保留这些维度
    - origin_alarm.data 来自 adapter 收编前的原始 record，dimensions 字段保留完整原始命名

    payload 形态选型说明：
    - count_md5 内部默认 list_sort=True，对 list 元素 sorted 后再 hash。若 payload 形如
      ``["123", "X", "Y"]``，则 ``{a:X,b:Y}`` 与 ``{a:Y,b:X}`` 排序后相同 → 同一指纹
      （维度键值错位错合并）；strategy_id 与某个 dim 值字面相等时还会跨策略碰撞
    - 解决方案：每个元素带不可重叠的 prefix——``f"strategy:{id}"`` 与 ``f"{key}={value}"``
      永不字面相同，sorted 后顺序虽变但元素本身无歧义，hash 稳定且唯一

    规则：
    - aggregate_dimensions 为空 → ``count_md5([f"strategy:{id}"])``，仅含策略前缀
      （catch-all 退化路径，仍按 strategy 隔离）
    - 任一维度在 data_dimensions 中缺失 / None / "" / 全空白 → 返回 None，调用方据此
      跳过该告警（同策略下"维度凑不齐"的告警不进入任何 Issue 池，避免污染聚合）
    - 维度按 key 排序后参与，保证配置项顺序不影响指纹稳定性
    - 值统一 str(...).strip() 归一化，与 dimension_values 快照口径完全一致
    """
    values = [f"strategy:{strategy_id}"]
    for key in sorted(aggregate_dimensions):
        value = data_dimensions.get(key)
        if value is None or value == "":
            return None
        normalized = str(value).strip()
        if not normalized:
            return None
        values.append(f"{key}={normalized}")
    return count_md5(values)
```

### `bkmonitor/alarm_backends/service/fta_action/issue_processor.py:298-325` · active_issue

_find_active_issue：Redis → ES → legacy 只读兜底三级查找

```python
    def _find_active_issue(self, fingerprint: str) -> IssueDocument | None:
        """按 fingerprint 查找活跃 Issue：Redis → ES → 部署窗口期 legacy 兜底。

        正常运行期：所有活跃 Issue 都有 fingerprint（部署时 post_migrate hook
        `migrate_legacy_active_issues` 已一次性 RESOLVE 旧 1:1 数据），Step 1/2 即可命中。

        部署窗口期：fta_web 的 post_migrate hook 仅在 web/api role 触发，worker pod 滚动
        部署时可能先于 web migrate 完成 → ES 中仍存在 fingerprint=null 的活跃 Issue。
        Step 3 read-only 兜底：直接关联到该旧 Issue（**不写 fingerprint、不调缓存、不抢锁**），
        部署窗口期表现等价旧 1:1 模型；migrate 跑完后旧 Issue 变 RESOLVED 不再被命中，
        无并发抢绑风险（多个 fingerprint 共绑同一旧 Issue 与旧模型语义一致）。
        """
        cache_key = ISSUE_ACTIVE_CONTENT_KEY.get_key(fingerprint=fingerprint)
        cached = ISSUE_ACTIVE_CONTENT_KEY.client.get(cache_key)
        if cached:
            try:
                data = json.loads(cached)
                return IssueDocument(**data)
            except Exception:
                pass

        # Step 1: 标准路径 — 按 fingerprint + strategy_id 查 ES 活跃 Issue。
        # strategy_id 过滤是防御性双保险：fingerprint payload 已含 ``strategy:{id}`` prefix
        # 应保证唯一性，但加索引侧过滤可防御未来 fingerprint 算法回归 / hash 碰撞 / 误绑事故。
        search = (
            IssueDocument.search(all_indices=True)
            .filter("term", fingerprint=fingerprint)
            .filter("term", strategy_id=str(self.strategy_id))
```

### `bkmonitor/alarm_backends/service/fta_action/tasks/issue_tasks.py:47-70` · sidecar

sync_issue_alert_stats 周期旁路：补关联、回填统计、重算影响面

```python
@app.task(ignore_result=True, queue="celery_action_cron")
def sync_issue_alert_stats():
    """
    定期对活跃 Issue 执行：
      1) 漏关联补偿（回填 AlertDocument.issue_id）
      2) 统计 alert_count / last_alert_time
      3) 重算 impact_scope
      4) 检测 orphan issue 并触发监控告警
      5) 续命 legacy 迁移哨兵（避免 30 天 TTL 失效后 processor 退化到 fallback ES 查询）
    """
    start_ts = time.time()
    processed = 0
    failed = 0
    total = 0
    # 同一周期内同 strategy 仅做一次批量 backfill（O(N×M) → O(N+M) 性能优化）；
    # 详见 _backfill_unlinked_alerts_for_strategy。set 用 str 化的 strategy_id 做 key 防止 int/str 混淆。
    backfilled_strategies: set[str] = set()

    # 续命 legacy 迁移哨兵：30 天 TTL 内若无 deploy 触发 migrate，哨兵会过期 → processor 退化到
    # 走 fallback ES 查询。本周期任务定期检查，若哨兵不存在 + 当前确实无 fingerprint=null 活跃 Issue,
    # 主动续命避免性能退化。失败 fail-safe（不阻塞周期任务主流程）。
    _renew_legacy_migration_done_sentinel_if_needed()

    for hit, total in _iter_issue_hits_with_total():
```

### `bkmonitor/bkmonitor/documents/issue.py:979-1006` · activity · IssueActivityDocument

IssueActivityDocument：append-only 活动日志的索引与字段

```python
@registry.register_document
class IssueActivityDocument(BaseDocument):
    """Issue 活动/评论日志（append-only，对齐 AlertLog）"""

    REINDEX_ENABLED = False

    id = field.Keyword(required=True)
    issue_id = field.Keyword()
    bk_biz_id = field.Keyword()
    activity_type = field.Keyword()
    content = field.Text()
    operator = field.Keyword()
    from_value = field.Keyword()
    to_value = field.Keyword()
    time = Date(format=BaseDocument.DATE_FORMAT)
    create_time = Date(format=BaseDocument.DATE_FORMAT)

    class Index:
        name = "bkfta_fta_issue_act"
        settings = ES_INDEX_SETTINGS.copy()

    class Meta:
        dynamic = MetaField("false")

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        if self.id is None:
            self.id = generate_issue_style_id(self.create_time)
```

## 参考文档

- bk-monitor-wiki/module-experts/issue专家/C0-使用总览.md
- bk-monitor-wiki/module-experts/issue专家/C4-数据流向与消费.md
