---
groupPath: 专题记忆/采集配置/文档
relation: datalink-link-status-fix-plan-20261123
exportedAt: "2026-11-23T09:33:47.497Z"
---
# 链路状态页缺陷修复方案报告

> 关联缺陷：TAPD `1010158081166344854`（采集详情「链路状态」页：采样表有数据、趋势图空白）
> 前置文档：[datalink-trend-no-data-debug-20261117.md](/root/bk-monitor/review/datalink-trend-no-data-debug-20261117.md)（根因取证）、[datalink-link-status-code-walkthrough-20261123.md](/root/bk-monitor/review/datalink-link-status-code-walkthrough-20261123.md)（代码走查）
> 状态：**方案阶段，未修改任何产品代码**；实施需产品/研发确认
> 日期：2026-11-23

---

## 一、结论摘要

1. **缺陷定责**：D1（采样表不按配置过滤）是缺陷主体与唯一误导来源；D5/D6（时间窗口）是放大器；D2/D3/D4/D7/D8/D9 是独立缺陷。趋势图空白本身是**正确行为**（配置 22 被复制后已停止写入）。
2. **修复分四批**：批次一（后端 D1+D2+D3，闭环本次提单）、批次二（前端 D5+D6+D8）、批次三（D7 时区，需先补实测）、批次四（D4/D9 产品与确认项）。
3. **关键技术发现（本轮新识别）**：**D3（多表）不能只删 `[-1:]`**。多 PromQL 用 ` + ` 拼接时，PromQL 中 `or` 优先级低于 `+`，`a or vector(0) + b or vector(0)` 实际解析为 `a or ((vector(0)+b) or vector(0))`，第一张表有数据时其余表**完全被忽略**；且改 `(a or vector(0)) + (b or vector(0))` 后删兜底会出现「一张表空则整体空」。必须改为**单正则合并所有表**（见 3.3）。
4. **回归重点**：`migration_status_check.py`（`transfer_count_series` 的后端消费方）的 `has_data` / `value` / `latest_time` 字段语义变化；D1 修复后「空采样表」的产品文案。
5. **需拍板项**：D1 过滤后空表语义与文案；D5 默认窗口是否调整；D7 采用后端 ISO 方案还是前端解析方案。

---

## 二、缺陷总表与修复批次

| 编号 | 缺陷 | 位置 | 严重度 | 修复批次 | 需拍板 |
|---|---|---|---|---|---|
| D1 | 采样表不按 `bk_collect_config_id` 过滤，展示其他配置的数据 | [resources.py:571-582](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L571-L582)、[697-713](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L697-L713) | 高 | 一 | 是（空表文案） |
| D2 | `or vector(0)` 把「无数据」变成「值为 0」，空状态永不触发 | [resources.py:535](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L535) | 中 | 一（与 D3 联动） | 否 |
| D3 | `get_metrics_json()[-1:]` 只查最后一张表 | [resources.py:542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L542) | 中 | 一（与 D2 联动） | 否 |
| D4 | 共表的多配置无法从 UI 区分数据归属 | 设计层面 | 中 | 四 | 是 |
| D5 | 默认窗口固定且极短（1h/6h），无引导 | [link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70) | 高（放大器） | 二 | 是 |
| D6 | 小时图快捷选项最长仅 72h | [link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192) | 中 | 二 | 否 |
| D7 | 采样时间 naive 字符串 + 前端二次解析，跨时区错位 | [resources.py:647-670](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L647-L670) + [timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89) | 中 | 三 | 是（方案 A/B） |
| D8 | `oneDayInMilliseconds` 变量名与单位（秒）不符 | [link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147) | 低 | 二 | 否 |
| D9 | 「分位数图」tooltip 文案来源不明 | 运行时/外部注入 | 低 | 四 | 是（确认归属） |

---

## 三、逐项修复方案

### 3.1 D1：采样表按配置过滤（缺陷主体）

**现状**：`TransferLatestMsgResource.perform_request` 循环所有表调 `query_latest_metric_msg`，后者调 `api.metadata.kafka_tail({"table_id": table_id, "size": size})`，**只传 table_id，不传配置**。同一插件下所有配置共表，因此展示的是该 topic 上任意配置的消息（实测 10/10 条属于配置 26）。

**方案 A（推荐）**：在 `TransferLatestMsgResource` 层做客户端过滤（消息体实测含 `bk_collect_config_id` 字段）。

```python
# perform_request：多取再筛
def perform_request(self, validated_request_data):
    self.init_data(validated_request_data["bk_biz_id"], validated_request_data["collect_config_id"])
    messages = []
    for table in {t["table_id"] for t in self.get_metrics_json()}:
        messages.extend(self.query_latest_metric_msg(table, size=100))   # 10 → 100，多取再筛
        if len(messages) >= 10:
            break
    return messages[:10]

def query_latest_metric_msg(self, table_id: str, size: int = 100) -> list[dict]:
    """查询一个指标的最新数据（仅保留属于当前采集配置的消息）"""
    series: list[dict] = api.metadata.kafka_tail({"table_id": table_id, "size": size})
    msgs = []
    for s in series:
        if not self._belongs_to_current_config(s):
            continue
        time = self.find_timestamps(s)      # 先过滤再解析，避免无效 BFS 与日志放大
        msgs.append({"message": json.dumps(s), "time": time, "raw": s})
        if len(msgs) >= 10:
            break
    return msgs

def _belongs_to_current_config(self, msg: dict) -> bool:
    """消息体含 bk_collect_config_id 时按当前配置过滤；无该字段时放行（兼容其他插件类型）"""
    value = msg.get("bk_collect_config_id") or (msg.get("data") or {}).get("bk_collect_config_id")
    if value is None:
        return True
    return str(value) == str(self.collect_config_id)
```

**实现要点**：

1. `size` 由 10 提高到 50~100（多取再筛；按实际消息密度校准，页面加载耗时线性增长，50~100 条可接受）。
2. **先过滤、再做 `find_timestamps`**：原实现每条消息都会 `logger.info` 完整 JSON + BFS 遍历，多取后必须调整顺序控制开销。
3. **不修改 `KafkaTailResource`**（[metadata/resources/resources.py:2916](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L2916)）：它是通用 metadata 接口，被 `migration_status_check.py` 等多处复用，不应加业务参数。
4. **兼容策略**：无 `bk_collect_config_id` 字段的消息放行（保持现状），避免对不支持该字段的插件类型造成「永远空表」回归。可在放行分支加 debug 日志观察覆盖度。
5. 不改变返回结构（`message`/`time`/`raw` 三字段不变），前端无感知。

**方案 B（兜底，改动最小）**：保持不过滤，UI 明确标注「本表展示该采集插件的最新原始上报，不限于当前采集配置」。不推荐：用户打开「采集详情」是想确认**该配置**的数据通不通，看到其他配置的数据会误判为「我的数据通了」，这是比图表空白更严重的误导。

**风险**：

- 修复后，对已停写配置（如 22）采样表将变空，与趋势图一起呈现「双空」。这是**正确语义**，但需产品配套文案（如空表提示「当前配置近期无上报数据，请确认采集是否仍在进行」）。
- 过滤后取不足 10 条属正常（返回实际条数，不补足）。

**验证**：

- 配置 22：修复后采样表为空（当前 10 条实为 26 的数据）。
- 配置 26：修复后采样表仍有数据（本就是自己的）。
- 同业务其他正常配置页面回归。

### 3.2 D2：删除 `or vector(0)`

**现状**（[resources.py:530-543](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L530-L543)）：PromQL 末尾 `or vector(0)` 把「无数据」变成「值为 0 的一条序列」。

**改法**：删除 `or vector(0)`（与 D3 的改法一体，见 3.3）。

**可行性（已实证）**：

- [process_formatted_data](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L248-L270) 的补点逻辑只遍历**已返回**的 row，`null_as_zero` 本接口未传（默认 False），VM 返回 0 条 series 时不会凭空补点。
- 前端 [link-status-chart.tsx:260-278](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L260-L278) 已有 `this.data.length ? <BaseEchart> : <EmptyStatus />` 分支，`series=[]` → `datapoints` 为 undefined → `data.length=0` → 空态正常触发。

**验证**：对无数据配置，修复前 `series` 长度 1、值全 0、画贴底线；修复后 `series` 长度 0、渲染「查无数据」。

### 3.3 D3：单正则合并所有表（与 D2 联动，关键改动）

**现状**（[resources.py:542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L542)）：`get_metrics_json()[-1:]` 只取最后一张表（注释写「最多 20 个表」，实现与注释矛盾）。

**为什么不能只删 `[-1:]`**（本轮新识别的坑）：

PromQL 运算符优先级：`^` > `* / %` > `+ -` > 比较 > `and/unless` > `or`。`or` 最低且左结合。现有写法把多条 PromQL 用 `" + ".join(promqls)` 拼接，每项结尾是 `or vector(0)`，拼接后 `+` 先绑定、`or` 再左结合，两项时实际结构是：

```promql
sum(A) or vector(0) + sum(B) or vector(0)
≡ (sum(A) or (vector(0) + sum(B))) or vector(0)
```

语义是**按序 fallback 链**而非求和：`A` 有数据 → 结果 = `sum(A)`，**`B` 被忽略**；`A` 空 → 取 `B`；全空 → `vector(0)`。三表及以上同理（依次顺延）。

这带来两个问题：

- **语义错误**：多表并查时本意是「各表数据量求和」（如 perf + port 的总上报量），实际变成「取第一个有数据的表」，后续表的量被系统性忽略。当前因 `[-1:]` 只查单表而未暴露；**一旦只删 `[-1:]` 不同时改拼接方式，就会引入新的数值偏低缺陷**。
- **括号化也不能直接配删兜底**：改为 `(sum(A) or vector(0)) + (sum(B) or vector(0))` 后，配合 D2 删掉兜底，则 `A` 空 `B` 有 → 空向量 + 非空 = **空**（`+` 两侧需都有匹配元素）→ 整体空，同样错误。

**推荐改法**：所有表合并为**一条正则**，天然求和、无优先级问题：

```python
# 组装表名正则（沿用原三元逻辑：非 default 表剥离后缀）
table_patterns = set()
for table in {t["table_id"] for t in self.get_metrics_json()}:
    if not table.endswith(".__default__"):
        table = table.split(".")[0]
    table_patterns.add(re.escape(table))

promql = 'sum(count_over_time({{__name__=~"bkmonitor:(?:{tables}):.*", bk_collect_config_id="{cid}"}}[{interval}{unit}]))'.format(
    tables="|".join(sorted(table_patterns)),
    cid=self.collect_config_id,
    interval=interval,
    unit=interval_unit,
)

# 没有指标配置，返回空序列
if not table_patterns:
    return []

query_params = {...}   # 单条 promql，无需 " + ".join
```

**要点**：

1. `re.escape` 处理 table_id 中的 `.` 等正则元字符（现实现直接字符串插值，单表正则里 `.` 已是通配符，合并时务必转义）。
2. 单条 PromQL 覆盖全部表，语义 = 窗口内该配置在所有表上的数据点总和（与原「多表求和」意图一致）。
3. 与 D2 配合：窗口内无数据 → 空序列 → 前端空态。
4. 保留「无指标配置返回 `[]`」的既有分支。

**回归（重要）**：`transfer_count_series` 的后端消费方 [migration_status_check.py:1273-1298](/root/bk-monitor/bkmonitor/packages/monitor_web/data_migrate/migration_status_check.py#L1273-L1298)：

- [1291 行](/root/bk-monitor/bkmonitor/packages/monitor_web/data_migrate/migration_status_check.py#L1291) `has_data = any((datapoint[0] or 0) > 0 ...)`：空列表 → `False`，与修复前（全 0 序列 → `False`）**语义一致**，正向。
- [1293 行](/root/bk-monitor/bkmonitor/packages/monitor_web/data_migrate/migration_status_check.py#L1293) `latest_time` / `value`：无数据时由 `(0, ts) / 0` 变为 `None / None`，`series_count` 由 1 变 0。需确认该诊断字段的外部消费方对 `None` 兼容（字段本身语义更准确）。
- 取值范围：由「只看最后一张表」变为「全部表求和」，`value` 数值可能变大。该方法定位是「是否有数据」而非精确定量，影响可接受，但需回归。

### 3.4 D7：采样时间时区（批次三，需先补实测）

**现状链路**：

- 后端 [resources.py:647-670](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L647-L670)：`convert_to_string` 强制 UTC 换算后 `strftime("%Y-%m-%d %H:%M:%S")` 输出 **naive 字符串**（无 `Z`、无偏移）。
- 前端 [timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89) `formatWithTimezone`：对 naive 串按**浏览器本地时区**解析，再 `.tz(目标时区)` 转换 → 二次转换，跨时区场景偏移 8 小时。

**改法（推荐 A）**：

- A. **后端输出 ISO 8601 带 Z**：`dt.strftime("%Y-%m-%dT%H:%M:%SZ")`（`dt` 已为 UTC）。前端 `formatWithTimezone` 已有以 `Z` 结尾的专门分支（[timezone.ts:77-79](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L77-L79)：`dayjs.utc(date).tz(timezone)`），**前端零改动**。
- B. 后端输出带偏移的本地化串（需前端同步适配，不推荐）。

**前置与兼容**：

- **先补实测**：采集一条真实消息，对比原始 `utctime` 与页面显示值，取得偏移实据（当前 Q7 未闭环）再改。
- `transfer_latest_msg` 仅前端一处消费（[link-status.tsx:258](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L258)），改动面小。
- `convert_to_string` 只改返回格式串，不动时间解析逻辑。

### 3.5 D5：默认窗口与引导（批次二，需拍板）

**现状**（[link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70)）：分钟图默认 `now-1h`、小时图默认 `now-6h`，固定不感知数据分布。

**方案（推荐小改）**：保持默认窗口，配合 D2 生效后优化**空态文案**为引导性文案。`EmptyStatus` 组件支持 `textMap` 属性与默认插槽，可直接定制（[empty-status.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/empty-status/empty-status.tsx)）：

```tsx
<EmptyStatus
  type='empty'
  textMap={{ ...defaultTextMap, empty: this.$t('当前时间范围内无数据，可尝试扩大时间范围') }}
/>
```

**备选**：默认窗口放大（如分钟 24h / 小时 7d）——加载慢、绝大多数正常配置不需要，不推荐作为默认；「自适应探测数据分布」实现成本高、行为不可预期，不建议。

**说明**：D5 的完整解决需要产品决定「用户看到空图时如何知道数据是否在别的时间段」，技术侧只能提供引导文案与更长的快捷选项（D6）。

### 3.6 D6：小时图快捷选项加长（批次二）

**现状**（[link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192)）：小时图仅 `now-3h / 6h / 24h / 72h`，超过 3 天的数据在 UI 上够不到。

**改法**：`defaultShortcuts` 追加 `['now-7d', 'now']`、`['now-30d', 'now']`。

**注**：`now-30d` @ 60 分钟粒度 ≈ 720 点，`slimit: 500` 限制的是 series 数（结果只有 1 条聚合序列）不是点数，无截断风险；如担心渲染压力可只在小时图加 `now-7d`，30d 视需要再加。

### 3.7 D8：变量改名（批次二）

**现状**（[link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147)）：`const oneDayInMilliseconds = 24 * 60 * 60;` —— `handleTransformToTimestamp` 经 `TimeRange.unix()` 返回**秒级**时间戳（[utils.ts:54-57](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L54-L57)），`86400` 秒 = 1 天，**逻辑正确**，仅变量名误导（后人「修正」成 `* 1000` 会退化为永远 false）。

**改法**：改名 `oneDayInSeconds`，不加逻辑改动。

### 3.8 D4 / D9（批次四：产品与确认项）

- **D4**：D1 修复后「采样表展示当前配置数据」语义已对齐；如产品要求显式标注数据归属，可在采样表加「采集配置」列（消息 `raw.bk_collect_config_id` 已有）。共表带来的查询侧 422 约束（`duplicate output timeseries`）已被现有 `sum()` 覆盖，无需改动。
- **D9**：截图「分位数图」tooltip 文案在本仓库源码中检索不到（仅 metrics-manager 页面有「分位数统计」），需先确认截图归属；若来自本页，再查运行时/外部图表库注入来源。

---

## 四、测试补强建议

现状：`TransferCountSeriesResource` / `TransferLatestMsgResource` 的**业务逻辑无单测**（[tests/datalink/](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/datalink) 现有用例覆盖权限层与其他资源）。修复必须同步补回归护栏，建议新增 `test_transfer_resources.py`：

1. D1：mock `api.metadata.kafka_tail` 返回混入不同 `bk_collect_config_id` 的消息，断言仅保留当前配置；覆盖「无字段放行」与「过滤后不足 10 条」两个分支。
2. D2：mock `graph_unify_query` 返回 `{"series": []}`，断言资源返回 `[]`；并断言 PromQL 字符串**不含** `or vector(0)`。
3. D3：配置含 2 张表，断言只发一条 PromQL、正则同时覆盖两张表（含 `re.escape` 与 `.__default__` 剥离逻辑）。
4. D7（若实施）：断言输出为 `...Z` 结尾的 ISO 格式。

运行：`cd bkmonitor && DJANGO_CONF_MODULE=conf.web.development.community .venv/bin/pytest packages/monitor_web/tests/datalink -q`

---

## 五、回归清单

1. `migration_status_check.py` 数据迁移状态检查（D2/D3 语义变化，见 3.3 回归节）。
2. 链路状态页：趋势图空态（D2）、采样表过滤（D1）、采样时间显示（D7）。
3. 正常配置（如 26）页面回归：采样表与趋势图均应正常。
4. 全量检索确认 `transfer_latest_msg` 消费方只有前端一处（已确认）；`transfer_count_series` 消费方为前端 + `migration_status_check`（两处）。

---

## 六、交付边界与拍板项

- **本报告为方案文档，未修改任何产品代码**；实施需另行确认后进行。
- **建议实施顺序**：批次一（D1+D2+D3，同一 PR）→ 补测试 → 批次二（D5+D6+D8）→ 批次三（D7，先补实测）→ 批次四（D4/D9，产品决策）。
- **需拍板**：
  1. D1 过滤后「空采样表」的产品文案（如「当前配置近期无上报数据」）；
  2. D5 默认窗口保持现状 + 空态引导文案，还是调整默认窗口；
  3. D7 采用后端 ISO 方案（A，推荐）还是其他；
  4. D4 是否需要「数据归属」显式标注。
- **未闭环的前置取证**：D7 偏移实测（需一条真实消息）；D9 截图归属确认。
