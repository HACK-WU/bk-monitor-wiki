---
groupPath: 错误库/采集配置
relation: 只读排查脚本直连vmselect的两个坑
exportedAt: "2026-11-24T04:14:24.740Z"
---
【错误库｜采集配置】只读排查脚本直连 vmselect 的两个坑（补验 Process/perf-port 全 0 的真因）

- 场景：为验证「链路状态页趋势图为何查不出」写补验脚本，直连 vmselect（`http://bkbase-vm-vmselect.bkbase.svc.cluster.local:8481/select/0/prometheus/api/v1/`）查 22/26 在 perf/port 两张表的数据，结果 22/26 两表、now-1h/now-24h **全部非零点=0**，仅 now-30d 报 `HTTP 422 Unprocessable Entity`。**这不是数据为空，是脚本两处错误。**
- 【坑 1：照搬趋势图 PromQL 模板，把 unify-query 才有的 `bkmonitor:` 前缀带进了 raw vmselect】趋势图模板是 `sum(count_over_time({__name__=~"bkmonitor:<table_id>:.*", bk_collect_config_id="<cid>"}[1m]))`，其中 `bkmonitor:<table_id>:<metric>` 是 **unify-query 查询层拼出的映射名，raw VM 里不存在**（佐证：`metadata/models/record_rule/utils.py:107` 就有 `promql.replace("bkmonitor:", "")` 的去掉前缀转换）。故该正则恒不匹配 → 所有窗口恒 0。**修法：raw vmselect 上不要用 `__name__` 前缀过滤，改用真实存在的 label**——按 `bk_collect_config_id` 先经 `/api/v1/series` 动态发现该配置涉及的 `result_table_id`（短名如 `1_bkm_ts_1578232_utx2k1sp4o3g`），再用 `result_table_id="..."` 过滤。
- 【坑 2：时间窗放大但 step 没跟着放大，超 VM 单序列点数上限 → HTTP 422】脚本用 step=60s 扫 30d = 43200 点/序列，超上限被拒；1h(60点)/24h(1440点) 正常返回但仍因坑 1 恒 0，排查时容易被「只有 30d 报错」误导成数据问题。**修法：窗口放大时同步放大 step**，30d 用 step=3600（720 点）足够。
- 【对照】同次排查里 v3 脚本 D 段之所以能成功拿到 `cfg=26 series=553 最新采样=2026-11-24 11:34:26`，正因为它用的是 `match[]={bk_collect_config_id="26"}`（**不带任何 `__name__` 前缀**）+ `max(timestamp(...))`，绕开了坑 1。
- 【另一并记住】共表场景下纯 label selector 上 `count_over_time` 会报 `duplicate output timeseries`（HTTP 422），需最外层套 `sum()` 或显式指定 `__name__`。此 422 与坑 2 的 422 易混，需按查询语句形状区分。
- 【通用结论】写直连 vmselect 的只读排查脚本时，① 不要从产品代码里搬 PromQL 模板（产品走 unify-query，脚本走 raw VM，命名层不同）；② 窗口/step 要成对缩放；③ 表过滤优先用 `result_table_id` label 而非 `__name__`。
- 修好的脚本：`.debug/datalink-copy-compare-20261124/probe_process_two_tables_v2.py`
- 检索词：vmselect, 直连, bkmonitor 前缀, __name__, result_table_id, 短名, HTTP 422, step, 点数上限, duplicate output timeseries, 只读排查脚本, promql 模板
