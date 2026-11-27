---
groupPath: 项目踩坑点
relation: PromQL双引号字面量内点号必须双层转义_re.escape单反斜杠非法
exportedAt: "2026-11-24T02:16:04.199Z"
---
# PromQL 双引号字面量内点号必须双层转义（re.escape 单反斜杠非法）

## 结论

拼 PromQL 正则时**不能直接把 `re.escape()` 的结果塞进双引号字符串字面量**。`re.escape("a.b")` 产出 `a\.b`（单反斜杠），而 PromQL 字符串遵循 Go 转义规则，`\.` 不是合法转义序列，解析报 `unknown escape sequence U+002E '.'`。正确文本须写成 `a\\.b`（源码里 4 个反斜杠，字符串解码后为 `\.`，正则再解码为 `\.` 即字面点号）。

## 仓库内正确先例

`bkmonitor/packages/monitor_web/k8s/core/filters.py` 的 `escape_promql_regex()`：先用 `_PROMQL_REGEX_METACHAR` 正则转义，再用 `encode_basestring(escaped)[1:-1]` 做第二层转义。其 docstring 明确写了「单写 `\.` 不是合法转义序列（解析报 unknown escape sequence）」。需要拼 PromQL 正则一律复用它，不要自己 `re.escape`。

## 反面案例（2026-11-24 code review）

`datalink/resources.py` 的 `TransferCountSeriesResource` 新增 `re.escape(table.split(".")[0] ...)` 拼 `__name__=~"bkmonitor:(?:...):.*"`。分表模式下 table_id 形如 `2_bkm_ts_1_def.__default__`，点号必然出现 → 该路径**可达且必现**。对应新测试 `test_default_table_name_is_kept_and_escaped` 反而把 `r"2_bkm_ts_1_def\.__default__"` 固化成断言，等于给错误行为上了锁。

## 例外

用精确等值 `__name__="..."` 而非 `=~` 时不需要转义点号（如 `apm_web/metric_handler.py`），这是最省事的规避方式。

## 存疑

Prometheus 官方文档列出的合法转义序列含 `.`，与实际报错、Grafana issue #4234、VictoriaMetrics 社区结论矛盾。落在 VictoriaMetrics 上究竟是否 100% 报错，需以真实查询实测确认（未实测）。

## 教训

测试断言里出现 `r"...\."` 这种单反斜杠要立刻警觉；把「产物字符串」直接 assertIn 前，先确认产物本身是否合法。