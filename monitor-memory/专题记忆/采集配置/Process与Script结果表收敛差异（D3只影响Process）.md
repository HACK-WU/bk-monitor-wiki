---
groupPath: 专题记忆/采集配置
relation: Process与Script结果表收敛差异（D3只影响Process）
exportedAt: "2026-11-24T06:33:46.699Z"
---
【专题记忆｜采集配置】Process 与 Script 的结果表收敛差异 —— 「Script 能查出、Process 查不出」的机制与**已被否定**的因果

- 【2026-11-24 现象主体订正｜重要】本记忆初版把现象主体写成「26 空白」，**方向错误、已订正**。实际：**26 一直有数据**（它是 22 的 copy，接管采集，11-23 仍活跃 553 series）；**查不出数据的是 22**（原配置）。22 于 2026-11-12 10:29 停写，页面默认窗口 now-1h/now-6h 够不到 → 空白属**正确行为**（与事件 #2 闭环结论一致）。**D3 与空白无关。**
- 【D3 的真实影响：数据量低估，非空白】D3 = `get_metrics_json()[-1:]` 只取最后一张表（Process 类 metrics=["perf","port"] → 只查 port），丢掉 perf 表（16 指标、cfg22=455 / cfg26=517 series）→ 图上数据量偏小。**不造成空白。**
- 【线上实测（v3 P3，biz=1，11-24）】直调 `TransferCountSeriesResource.perform_request`：**cfg=26** now-1h 非零=60、now-6h=6、now-16d/30d=192（**有数据**）；**cfg=22** now-1h/6h=0（已停写）、now-16d/30d=21（11-11~11-12 历史峰值）。与「26 有数据、22 空白」完全一致。
- 【关键事实纠正：port 表并不稀疏】port 表（VM 短名 `1_bkm_ts_1578233_jk4u4lqyv54b`）真实指标只有 1 个 `alive_value`（端口探活），**每分钟上报**；perf 表（`1_bkm_ts_1578232_utx2k1sp4o3g`）16 个进程性能指标（cpu_total_ticks_value / memory_rss_bytes_value / io_read_speed_value …）。初版「port 稀疏」是据表名臆测，错误。
- 【v3 P1/P2 排除「过滤失效」】P1 按表数 series：gather_up=1、perf=455/517、port=32/35，三表条数完全不同 → `result_table_id` 过滤生效。P2 负对照 cfg1×port 表=0、cfg26×不存在表=0。故 v2「三表非零点数相同」属正常（同配置各表同开同停），非脚本错误。
- 【仍然成立的事实】`BaseStatusResource.get_metrics_json()`（datalink/resources.py:238）：Script 类查 TSG `{plugin_type}_{plugin_id}` 命中 → group_default/Group1 收敛为同一 `script_{plugin_id}.__default__`（1 张）；Process 类走静态方法 `get_result_table_id` 的 `process_{table_name}` 分支 → perf↔ts_1578232、port↔ts_1578233，**两张不收敛**。线上 `{t["table_id"] for t in self.get_metrics_json()[-1:]}` 只取后者，PromQL 形如 `bkmonitor:system_1_bkmonitor_time_series_1578233.__default__:.*`。
- 【遗留疑点】P3 的 now-16d 对 26 仅 192 个非零小时（若 11-13 起连续活跃应≈264），说明 26 的 **port 表**中间约 3 天空档（perf 表是否同样空档待查）；因 26 在 now-1h 有数据，该空档不影响「26 有数据」的定性。需查 26 port 表首点时间。
- 检索词：Process, Script, 结果表收敛, get_metrics_json, D3, -1:, process_perf, process_port, alive_value, port表不稀疏, TransferCountSeriesResource, 结论订正, 现象主体22