K8s 资源列表（list_resources）与资源数据视图（resource_trend）长窗口 PromQL 查询优化：把「全窗口 × 固定 60s 步长」的图表取数改为「短尾窗/单点 + 自适应步长 + 轻量反序列化」，消除列表接口 12.99s 与 sum 聚合 OOM。

设计要点
- 问题本质：列表只用每序列最后一个非空点，却按 method=sum 走 range 全窗口取数（7 天 / 60s = 10080 点每序列，约 40 万点），VM 求值 6.21s，返回后又在 Python 侧逐点反序列化与补点格式化共 4.65s，产出的图表结构最后被丢弃。
- 分流口径：sum / count 属「最新态」，先查 10 分钟短尾窗，命中 page_size 条当前活跃资源即直接返回；不足且总窗口大于短尾窗时，按自适应步长回退全窗口补历史。avg / max / min 属「时间范围聚合」，改 instant 单点查询，聚合语义由 PromQL 内 over_time 加显式子查询步长承载。count 不参与单点：其 agg_interval 恒为空、模板本身即瞬时计数。
- 自适应步长阶梯 1m/5m/15m/30m/1h/2h（≤1h/6h/24h/72h/7d/>7d）；不复用 get_interval_number 的 auto，因其 >72h 直接跳 1d，聚合会严重失真。
- 模板口径：裸 gauge 用 [7d] 矩阵选择器（去冒号），复合表达式保留显式子查询 [7d:1h]；回退阶段用 rate(m[step])[step:step] 而不是 [1m:1h]，后者在对齐点为空时会丢掉整个窗口。
- 状态隔离：K8sClusterMeta / K8sNodeMeta 中 8 处写死聚合方法的 ratio/gpu 属性改用 _fixed_agg 上下文管理器，防阶段 1 求值污染 self.method，进而把阶段 2 的聚合窗口拉成整段。
- 被否决：直接复用图表通道的 type=instant。QueryTypeProcessor.process_formatted_data 会把每个点时刻改写成 end_time，使 with_history 的历史资源全部误判为 current；process_params 还会把 start_time 收窄到 end_time-interval*5 截断子查询窗口。

调用链
```mermaid
graph LR
  A[list_resources / resource_trend] --> B[K8sResourceMeta.get_from_promql]
  B -->|sum/count 最新态| C[短尾窗 range]
  C -->|不足 page_size| D[自适应步长回退全窗口]
  B -->|avg/max/min| E[instant 单点]
  C --> F[query_k8s_promql_series]
  D --> F
  E --> F
  F --> G[unify-query /query/ts/promql]
  B -->|灰度关闭| H[query_k8s_promql_legacy]
```
结论：所有优化路径统一收敛到 promql_query.py 的轻量通道，灰度关闭时整体退回 graph_unify_query 的全窗口 range 查询。

代码落点
- bkmonitor/packages/monitor_web/k8s/core/promql_query.py：轻量通道 query_k8s_promql_series 与 format_unify_query_promql_series、自适应步长 get_k8s_adaptive_step、短尾窗 get_k8s_short_window、灰度判定 is_k8s_list_query_optimize_enabled、回退通道 query_k8s_promql_legacy。
- bkmonitor/packages/monitor_web/k8s/core/meta.py：set_agg_interval（按 method 决定 agg_interval / agg_step / rate_window）、_fixed_agg（8 处 ratio/gpu 属性使用）、get_from_promql 的三段分流（灰度回退 / avg·max·min 单点 / sum·count 短窗优先+回退）。
- bkmonitor/packages/monitor_web/k8s/resources.py：ListK8SResources 与 ResourceTrendResource 的查询编排；ResourceTrendResource 改继承 K8sOverviewResource，注入 type=overview 阻断 detail 分享令牌查任意 resource_list。
- bkmonitor/api/unify_query/default.py：QueryDataByPromqlResource 增加 instant 与 not_time_align。
- bkmonitor/config/default.py 与 bkmonitor/bkmonitor/define/global_config.py：K8S_LIST_QUERY_OPTIMIZE_ENABLED 与 K8S_LIST_QUERY_OPTIMIZE_BIZ_WHITE_LIST。

边界与坑
- instant 查询的 start 仍传窗口起点而非 end_time：unify-query 求值取 qb.End 语义正确，但存储路由按 [start, end] 再向前扩 lookback，会多扫一段历史分片；待预发 trace 验证路由无漏片后再收敛 start=end_time，属未确认项。
- 灰度开关单次请求只读一次：perform_request 判定后经 use_lightweight 传入 get_series_with_promql，避免中途翻转出现「外层按 instant 拼 PromQL、内层走 legacy range」的撕裂。
- instant 模式下不按最大时间戳裁剪单点：不同序列时间戳可能有毫秒级差异，按时间戳相等裁剪会误清空。
- 模板规范化（显式子查询步长、裸 gauge 去冒号、8 处属性污染隔离）不回退运行时开关，采用两次发布：先模板规范化与接口契约补齐（step=60s 下与原行为兼容），观测量正常后再打开优化分流。
- count 不设 agg_interval、只记录 agg_step；固定窗口指标（如 node_gpu_anomaly_count）仍需显式步长。

导航
- 事件 #6（性能优化 · 优化中）；同主题详细文档见 monitor-memory → 性能优化分析/文档 → k8s-list-resources-20261209（性能分析）与 k8s-list-resources-o1-design-20261211（设计）。