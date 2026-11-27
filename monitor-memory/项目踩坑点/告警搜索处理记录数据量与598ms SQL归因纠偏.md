---
groupPath: 项目踩坑点
relation: 告警搜索处理记录数据量与598ms SQL归因纠偏
exportedAt: "2026-11-12T09:50:59.782Z"
---
# 告警搜索性能归因纠偏（2026-11-12）

## 结论

处理记录快捷筛选显示：成功 83503、失败 10508，执行状态合计 94011；套餐类型和触发信号可见项各合计 94017，整体约 9.4 万条，差值 6 条口径未明。该数字属于处理记录侧 `status` / `action_plugin_type` / `signal` 的聚合计数，不是 `/fta/alert/v2/alert/search/` 本次返回或逐条处理的数据量。

## 已验证边界

- 本次告警搜索请求是单个 `处理记录ID: <ACTION_ID>`、`page_size=10`、`show_overview=false`、`show_aggs=false`、`record_history=false`。`ActionInstanceDocument.mget` 只传 1 个 ID，并按 ID 前 10 位时间戳限定索引窗口；即使记录总量约 9.4 万，也不会变成 9.4 万条扫描。
- 仅当 `mget` 返回少于请求 ID 数时才走 `ActionInstance.objects.filter(id__in=...)`。`ActionInstance.id` 是 `BigAutoField(primary_key=True)`，单 ID 回退按主键点查，不能据此认定为 `action_instance` 全表扫，也不要因此给该表加索引。
- Trace 中 598.06ms SELECT 组位于两次 ES 之后且带“5”标记；缺少脱敏 `db.statement`、执行次数和执行计划前，只能确定该阶段有数据库耗时，不能唯一归因到某条 SQL。
- 处理记录面板若另发请求，约 9.4 万条会放大 `track_total_hits=True` 与三组 `terms` 聚合成本；应单独采集该接口 Trace，不能与告警搜索 Resource 的收益合并计算。

## 排查纪律

不要因看到“成功 83503 / 约 9.4 万条”就按数据量直觉改 `action_instance` 索引。先补权限、翻译、空间加载、SQL 组函数级 Span，展开 SELECT 语句，并确认截图接口与慢查询是否同属一条 Trace。

## 相关文档

- `性能优化分析/文档/alert-search-action-id-20261112`
- `性能优化分析/文档/alert-search-action-id-data-volume-addendum-20261112`
- `性能优化分析/文档/alert-search-v2-trace-20261112`
