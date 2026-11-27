---
groupPath: 错误库/文档
relation: datalink-trend-no-data-debug-20261117
exportedAt: "2026-11-23T03:11:01.494Z"
---
# Debug 报告：采集详情 · 链路状态「数据量趋势」图表无数据

| 项目 | 内容 |
|---|---|
| 缺陷 ID | 1010158081166344854 |
| 项目 | 蓝鲸监控（workspace 10158081） |
| 页面 | 数据采集 → 采集详情 → 链路状态 |
| 报告日期 | 2026-11-17 |
| 排查方式 | 线上只读取证（ORM 查询 / PromQL 查询 / kafka 取样），未改动任何产品代码 |
| 取证实例 | `bk_biz_id=1`，`collect_config_id=22`（name=进程12，plugin=bkprocessbeat，type=Process） |
| 结论 | 现象由 1 个时间窗口事实 + 3 个代码缺陷叠加而成，非单一根因 |

> **后续文档**：2026-11-23 补充了新的页面截图（分钟图近 16 天可见 11-11~11-12 峰值），并据此整理了面向代码排查的完整走查文档：[datalink-link-status-code-walkthrough-20261123.md](/root/bk-monitor/review/datalink-link-status-code-walkthrough-20261123.md)。该文档补充了 D5~D9 五个新缺陷（D5 默认时间窗口固定且极短、D6 小时图快捷选项最长 72h、D7 采样时间时区双重转换、D8 `isDifferentDay` 命名单位不符、D9「分位数图」tooltip 文案源码不可检索），并给出覆盖前后端的排查手册与额外消费方影响面。本报告的 D1~D4 结论不变。

---

## 一、结论摘要

提单描述「数据采样表有 10 条记录，但上方两张趋势图无数据点」，实测后确认这不是一个 bug 造成的，而是三个层次叠加：

**第一层（时间窗口）**：配置 22 的数据在 VM 中确实存在，但只集中在 `2026-11-11 14:00 ~ 11-12 11:00` 约 21 小时；此后到排查时点没有任何写入。分钟图默认窗口 `now-1h`、小时图四个选项最大 `now-72h`，都不覆盖这个区间，所以图表为空。**决定性验证：把范围延长后数据立即显示出来**（4.9 节）。

**第二层（缺陷 D1：口径不一致）**：数据采样表只按 `table_id` 取 Kafka 队列尾部消息，完全不按 `bk_collect_config_id` 过滤。同一采集插件下的所有配置共用同一张 result table，因此表格可能展示**其他配置**的数据。实测 11-17 时点，队列尾部 10 条消息全部属于配置 26，而页面传入的是配置 22。

**第三层（缺陷 D2：掩盖空状态）**：趋势图 PromQL 末尾的 `or vector(0)` 把「查询无结果」转成「值为 0 的完整序列」，前端拿到 60 个点，`data.length` 非 0，`EmptyStatus` 永不触发，于是画出贴底 0 线。这与需求期望的「若无数据应展示明确提示」直接冲突。

另有 D3（`get_metrics_json()[-1:]` 只查最后一张表，perf 主表被整张丢弃）与 D4（共用 RT 导致 UI 无法区分数据归属）。

### 补充说明：为何不能说「带兜底的查询证明了 VM 没数据」

需要区分「结论」与「取证方式」。带 `or vector(0)` 的那条 PromQL 本身**不具备判别能力**：它把「零条序列」变成「一条值全为 0 的序列」，两种状态在返回值上无法区分，`series` 恒为 1。

真正的判别证据来自**成对执行**：去掉兜底后 `series=0`（窗口内无数据），以及 label values 返回空列表 `[]`。两者都是 VM 侧一手证据，不依赖聚合语义。详见 4.4.1 节。

进一步说，「没有数据」本身有三种不同含义，必须分开看待：
- **配置维度**：VM 里有该表的数据，但当前时间窗口内没有一条属于 `bk_collect_config_id="22"`。由近 1 小时 label values `['26']` 证明
- **时间窗口维度**：把范围拉长到 8 天，配置 22 的数据就出现了（11-11~11-12）。说明数据存在，只是不在默认窗口内
- **历史时点维度**：11-10 提单时间窗内，整张表（不限配置）都是零序列，且当时消息已在 Kafka 队列中。这是写入链路未落库，与上面两者都不同

这三层含义对应三个不同的问题，不能互相替代。

---

## 二、现象复现与拆解

提单信息拆成四个可独立验证的子现象：

| 编号 | 现象 | 实测结论 |
|---|---|---|
| S1 | 数据采样表有 10 条记录，采集时间 11-10 11:01~11:10 | 表格能显示，但无法证明这 10 条属于当前配置（见 D1） |
| S2 | 两张趋势图均无数据点/曲线 | VM 中该配置该时段确实无数据 |
| S3 | hover 提示显示 `分位数图: 0` | 是 `or vector(0)` 产生的 0 值，非真实数据 |
| S4 | 图表时间与表格中采集时间不一致 | 两者数据源不同，时效性天然不同（见第五章） |

关键观察：S2 与 S3 自相矛盾。如果一个数据点都没有，hover 不该有值；hover 显示 0，说明图表拿到了「值为 0 的点」。这正是 D2 的特征。

---

## 三、两条数据通路的差异

这是理解整个问题的核心。同一页面上的两个组件，走的是完全不同的数据链路：

```mermaid
flowchart TB
    subgraph Table["数据采样表 TransferLatestMsgResource"]
        A1["get_metrics_json()<br/>全部 table_id"] --> A2["api.metadata.kafka_tail<br/>按 table_id 取样"]
        A2 --> A3["Kafka 队列尾部 N 条<br/>不按配置过滤"]
        A3 --> A4["直接展示原始消息"]
    end
    subgraph Chart["数据量趋势 TransferCountSeriesResource"]
        B1["get_metrics_json()[-1:]<br/>只取最后一张表"] --> B2["PromQL 带<br/>bk_collect_config_id 过滤"]
        B2 --> B3["or vector(0)<br/>无数据补 0 序列"]
        B3 --> B4["VM 已落库数据"]
        B4 --> B5["data.length 非 0<br/>画贴底 0 线"]
    end
```

差异有两处致命点：一是过滤条件不一致（A 不过滤、B 严格过滤），二是数据源不一致（A 读原始队列、B 读已落库数据）。

### 3.1 趋势图链路：最终落到 unify-query / VM

[resources.py:567](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L567)：

```python
return resource.grafana.graph_unify_query(query_params)["series"]
```

`graph_unify_query` 打到 [GraphUnifyQueryResource](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L1042)，注册在 [views.py:116](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/views.py#L116)（`endpoint="time_series/unify_query"`）。构造出的 `query_params` 中 `data_source_label="prometheus"`，经 unify-query 转成 PromQL 查询 VM。

**这条路径读取的是已落库的时序数据**。

### 3.2 采样表链路：直接消费 Kafka，根本不经过 VM

[resources.py:579-580](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L579-L580)：

```python
for table in {t["table_id"] for t in self.get_metrics_json()}:
    messages.extend(self.query_latest_metric_msg(table))
```

[resources.py:697-706](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L697-L706)：

```python
def query_latest_metric_msg(self, table_id: str, size: int = 10) -> list[dict]:
    """查询一个指标的最新数据"""
    series: list[dict] = api.metadata.kafka_tail({"table_id": table_id, "size": size})
    msgs = []
    for s in series:
        time = self.find_timestamps(s)
        msgs.append({"message": json.dumps(s), "time": time, "raw": s})
    return msgs
```

`api.metadata.kafka_tail` 对应 [KafkaTailResource](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L2916)，类注释直接写明：

```python
class KafkaTailResource(Resource):
    """
    根据table_id消费kafka数据
    """
```

内部按 `table_id` 反查 `ResultTable` → `data_source` → `mq_cluster_id`，再调用 `_consume_with_confluent_kafka` 或 `_consume_with_kafka_python` **直接消费 Kafka 消息**。

**这条路径与 VM 没有任何交集**。它看到的是「已经到达消息队列、但可能尚未写入 VM」的数据。

### 3.3 两者的时序关系

```mermaid
flowchart LR
    Agent["bkprocessbeat<br/>采集上报"] --> Kafka[("Kafka<br/>消息队列")]
    Kafka -->|"Transfer 消费落库"| VM[("VictoriaMetrics<br/>时序库")]
    Kafka -.->|"采样表直接读<br/>TransferLatestMsgResource"| Table["数据采样表格"]
    VM -.->|"趋势图查询<br/>TransferCountSeriesResource"| Chart["数据量趋势图"]
```

采样表读取 Kafka 的「实时快照」，趋势图读取 VM 的「落库历史」。中间那段 Transfer 消费落库的时间差，就是「表格有数据、图表没数据」的窗口期。

这也是 S4「图表时间与表格采集时间不一致」的成因：采样表的时间来自 Kafka 消息体的 `timestamp` 字段（由 `find_timestamps` 从消息中提取），趋势图的时间是查询窗口 `now-1h` / `now-6h` 的刻度，两者本来就不是同一把尺子。

### 3.4 `collect_config_id` 在后端的实际用途

一个容易误解的点：`collect_config_id` 在两个资源里都声明了、前端也都传了，但它只用于定位配置对象，不参与数据过滤。

[resources.py:188-193](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L188-L193)：

```python
def init_data(self, bk_biz_id: int, collect_config_id: str, stage: DataLinkStage = None):
    self.bk_biz_id = bk_biz_id
    self.collect_config_id = collect_config_id
    self.collect_config: CollectConfigMeta = CollectConfigMeta.objects.get(
        id=self.collect_config_id, bk_biz_id=bk_biz_id
    )
```

只有趋势图把它拼进了 PromQL（`bk_collect_config_id="{collect_config_id}"`），采样表则完全没有使用它。这就是 D1 的代码根源。

---

## 四、根因证据链

### 4.1 配置 22 与 26 共用同一张 result table（D1 前提）

```
配置22: name=进程12       plugin_id=bkprocessbeat  update=2026-11-10 09:34:51 +0800
配置26: name=进程12_copy  plugin_id=bkprocessbeat  update=2026-11-16 14:55:55 +0800

配置22 table_id: perf → system_1_bkmonitor_time_series_1578232.__default__
                port → system_1_bkmonitor_time_series_1578233.__default__
配置26 table_id: perf → system_1_bkmonitor_time_series_1578232.__default__
                port → system_1_bkmonitor_time_series_1578233.__default__
```

两者 table 完全一致。原因在 [resources.py:261-268](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L261-L268)：

```python
if plugin.plugin_type == CollectorPluginMeta.PluginType.PROCESS:
    tsg = api.metadata.query_time_series_group(
        time_series_group_name=f"process_{table_name}", bk_biz_id=bk_biz_id
    )
```

分组名只由 `table_name` 决定（`process_perf` / `process_port`），**不含 collect_config_id**。因此同一业务下所有 bkprocessbeat 配置写入同一张表，唯一区分手段是 `bk_collect_config_id` 标签。

两个表确认为分表模式（`is_split_measurement=True`），分组 ID 为 3499 / 3500。

### 4.2 数据采样表不按配置过滤（D1 铁证）

产品代码 [resources.py:571-584](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L571-L584)：

```python
for table in {t["table_id"] for t in self.get_metrics_json()}:
    messages.extend(self.query_latest_metric_msg(table))
```

[resources.py:697-700](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L697-L700)：

```python
def query_latest_metric_msg(self, table_id: str, size: int = 10) -> list[dict]:
    series: list[dict] = api.metadata.kafka_tail({"table_id": table_id, "size": size})
```

入参只有 `table_id` 和 `size`，没有 collect_config_id。虽然 `RequestSerilizer` 声明了 `collect_config_id` 且前端也传了（[link-status.tsx:139-146](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L139-L146)），但它只用于 `init_data()` 定位配置对象，**没有进入过滤条件**。

实测 11-17 时点，perf 与 port 各取 5 条，共 10 条消息，`bk_collect_config_id` 全部为 `"26"`：

```
#0  "bk_collect_config_id": "26", "bk_target_cloud_id": "0", ...
#1  "bk_collect_config_id": "26", ...
...（10/10 条均为 26，无一条为 22）
```

### 4.3 近 1 小时窗口内只有配置 26 在写该表

```
近 1 小时 bk_collect_config_id 全部取值: ['26']
  26 → 进程12_copy (bkprocessbeat)
  => 配置 22 不在该窗口的取值列表中
```

需注意这是**近 1 小时**窗口的取值，不等于配置 22 从未写入。把窗口延长到 8 天后配置 22 的数据就会出现（见 4.9 节）。两者的差别是时间范围，不是查询能力。

### 4.4 `or vector(0)` 的放大效应（D2）

[resources.py:533-542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L533-L542) 的 PromQL 模板：

```python
"""sum(count_over_time({
    __name__=~"bkmonitor:{table_id}:.*",
    bk_collect_config_id="{collect_config_id}"}}[{interval}{unit}])) or vector(0)
"""
```

同一查询加不加兜底的对照实测：

```
裸查询（bk_collect_config_id="22"）  → series=0   点数=0    非零点=0
加 or vector(0)                     → series=1   点数=61   非零点=0   值全为 0
真实 perform_request                → [minute] series=1 点数=60 值集合=[0]
                                      [hour]   series=1 点数=6  值集合=[0]
```

前端 [link-status-chart.tsx:264](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L264) 的判定：

```tsx
{this.data.length ? (<BaseEchart .../>) : (<EmptyStatus />)}
```

`data.length=60` 恒为真，`EmptyStatus`（第 274 行）永远渲染不到。

### 4.4.1 为什么「证明 VM 无数据」不能用带兜底的查询

这是一个方法论要点，直接决定了取证方式。

`or vector(0)` 是 PromQL 的 fallback 语义：左侧为空时返回一个值为 0 的即时向量。它把「零条序列」和「一条值全为 0 的序列」这两种**本质不同的状态，塌缩成同一个返回值**。加兜底之后，无论 VM 有无数据，`series` 都恒为 1，该查询永久失去判别能力。

因此判别必须**成对执行**：

```python
# 判别版：去掉 or vector(0)，让「无数据」如实表现为 series=0
promql_detect = 'sum(count_over_time({__name__=~"bkmonitor:%s:.*", bk_collect_config_id="%s"}[1m]))' % (table_id, cid)
```

实测结果：

```
配置22 · 去掉兜底  → series=0  点数=0     ← VM 中不存在匹配序列
配置22 · 带兜底    → series=1  点数=61   值全 0
配置26 · 去掉兜底  → series=1  非零点=61  ← 同表同结构，仅 label 不同
```

`series=0` 才是「VM 无数据」的直接证据。配置 26 在同一张表、同一查询结构下返回 61 个非零点，把变量锁定在 `bk_collect_config_id` 上，排除了前缀、表名、查询语法的干扰。

另一种独立佐证是 label values 探测（不涉及序列返回）：

```
get_promql_label_values(match='{__name__=~"bkmonitor:<table_id>:.*"}', label="bk_collect_config_id")
近 1 小时 → ['26']          ← 取值集合中根本没有 '22'
11-10 时间窗 → []           ← 该窗口内整张表零序列
```

取值集合为空列表 `[]` 与「查不到值」是同一件事，同样是 VM 侧的一手证据，不依赖 PromQL 聚合语义。

### 4.5 `get_metrics_json()[-1:]` 只查最后一张表（D3）

[resources.py:541-542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L541-L542)：

```python
# 读取采集相关的指标列表, 最多20个表
promqls = [
    ...
    for table in {t["table_id"] for t in self.get_metrics_json()[-1:]}
]
```

注释写「最多 20 个表」，实际 `[-1:]` 只取最后一张。配置 22 有 perf（18 字段）和 port（5 字段）两张表，只有 port 参与查询，perf 整张被丢弃。

而数据采样表用的是全量 `get_metrics_json()`（第 579 行，无切片），两张表都查。同页两个组件的查询范围不一致。

### 4.6 时间线还原

| 时间（+0800） | 事件 | 依据 |
|---|---|---|
| 2026-11-10 09:34 | 配置 22 创建/更新 | `update_time` |
| 2026-11-10 11:01~11:10 | 提单人看到数据采样 10 条、趋势图空白 | 提单截图 |
| 2026-11-11 14:00 | 配置 22 在 VM 的首个数据点（perf 16324 / port 1073） | 30 天回扫 |
| 2026-11-16 14:55 | 配置 26（进程12_copy）创建 | `update_time` |
| 2026-11-16 14:00 | 配置 26 在 VM 的首个数据点 | 30 天回扫 |
| 2026-11-17 16:46 | 排查时点：近 1 小时仅配置 26 在写 | label values 实测 |

回放 11-10 提单时间窗（两侧各放宽 10 分钟）：

```
[port] 全量（不限配置）→ series=0 点数=0 非零点=0
[port] 配置22 → series=0      [port] 配置26 → series=0
该时间窗内 bk_collect_config_id 取值: []
```

**两个配置在该时间窗都没有数据，且不限配置扫描也是 0**。已排除保留期因素：`VM_RETENTION_TIME = "30d"`（[constants.py:23](/root/bk-monitor/bkmonitor/metadata/models/vm/constants.py#L23)），距 11-10 仅 7 天，且 11-11 14:00 的点可正常查到。

因此 11-10 提单当时的真实情况是：**消息进了 Kafka 队列（表格能看到），但没有落进 VM（图表查不到）**。这不是展示层问题，而是写入链路问题，且在 11-11 14:00 之后自行恢复。

---

### 4.7 截图二次实测的新观察

2026-11-17 用户补充的页面截图（分钟图 08:10~09:05、小时图 03:00~08:00），提供三条新信息：

**观察一：10 条采样记录的消息体与时间戳完全相同**

截图表格中序号 1~10 的原始数据 JSON 前缀一致，采集时间均为 `2026-11-17 01:05:26+0000`。

这是 `kafka_tail` 取队列尾部的典型表现：返回的是同一批写入的连续消息，业务侧看起来就像「重复」。不构成独立缺陷，但说明采样表反映的是某一瞬间的队列快照，而非时间区间内的统计。

**观察二：采样时间与分钟图右端精确对齐**

`01:05:26 +0000` 即北京时间 `09:05:26`，恰好落在分钟图右端点 09:05。而分钟图此时为帖底 0 线。

这构成一组强对照：**同一时刻，Kafka 里有消息，VM 里没有数据**。与第 4.4.1 节的 `series=0` 结论互相印证，也直观展示了 3.3 节「队列与 VM 之间的落库时间差」。

**观察三：分钟图与小时图表现不一致（待确认）**

分钟图有帖底 0 线，小时图完全空白（仅坐标轴与图例，无曲线）。

两者走同一个 `TransferCountSeriesResource`、同一套 PromQL 构造，按 `or vector(0)` 语义都应返回值为 0 的序列并画出平线。实测 `perform_request` 对两者返回的都是 `series=1 值全为 0`（分钟 60 点、小时 6 点），理论上都应绘制。

差异的可能来源（未经证实，需取实际响应体核对）：
- 小时图请求失败或超时，前端 `catch` 后 `data=[]`，走 `EmptyStatus` 但组件渲染异常
- 该次请求的 series 值为 null（走补 `None` 分支），ECharts 遇全 null 不绘制
- 两张图的时间窗不同（`now-1h` 与 `now-6h`），小时图窗口内恰好查询异常

此项列入遗留项 Q4，不影响 D1/D2/D3 的结论。

---

### 4.8 Q4 结案：分钟图有贴底 0 线、小时图空白

不是数据差异，是 ECharts 渲染类型差异。[link-status-chart.tsx:152-163](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L152-L163)：

```tsx
const minute = { name: '分钟数据量', data: ..., type: 'line', symbol: 'none' };
const hour   = { name: '小时数据量', data: ..., type: 'bar', barMaxWidth: 30 };
...
series: [this.type === 'minute' ? minute : hour],   // 第 180 行
```

`or vector(0)` 返回「一条值全为 0 的序列」，两种类型画出来的效果完全不同：

- `type: 'line'` → 0 值连线，沿 X 轴画出一条可见的贴底平线
- `type: 'bar'` → 0 值柱，柱高为 0，视觉上完全空白

实测两边返回的数据一致（分钟 60 点全 0、小时 6 点全 0），所以两图数据相同，只是渲染结果一个有线一个没有。截图里小时图 X 轴正好 6 个刻度（03:00~08:00），与「6 个零值柱」完全吻合。

**Q4 由此结案。** 这同时反向印证了 D2：两张图渲染的都是 `or vector(0)` 产生的零值序列，而非真实空数据。

### 4.9 八天时间范围实验：查询通路正常，问题在时间窗口

**用户补充的决定性证据**：把配置 22 的时间范围延长到近 8 天后，图表立即显示出数据。

截图（2026-11-17）显示：

```
分钟数据量 · 近8天   → 11-11 至 11-12 之间出现约 30 的矩形平台，其余时间贴 0
小时数据量 · 近94小时 → 11-13 ~ 11-17 全 0
```

这一个实验同时给出三个结论。

**第一，查询通路完全正常。** 同一页面、同一资源、同一套 PromQL、同一套 table_id 与 label 过滤，只改 `start_time` / `end_time`，就从「空白」变成「有数据」。这排除了表选错、前缀拼错、label 不匹配等所有「查不出来」的可能。

**第二，数据真实存在于 VM。** 平台段的位置与 4.6 节 30 天回扫的结果精确吻合：配置 22 的非零点只有 21 个（step=1h），起点 `2026-11-11 14:00`，即约 11-11 14:00 到 11-12 11:00 的 21 个小时。图上那段约 30 的台阶，就是这 21 小时。

**第三，默认窗口内确实无数据。** 小时图延长到 94 小时（覆盖 11-13 至 11-17）依然全 0，说明 11-12 之后配置 22 没有再写入过 VM。

**真正的原因是：数据存在于 VM，但不在默认查询窗口内。**

前端时间范围由固定快捷键提供，不是自适应数据分布。源码 [utils.ts:90-150](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L90-L150) 的 `shortcuts` 只提供这些离散选项：

```
近5m / 15m / 30m / 1h / 3h / 6h / 12h / 24h / 2d / 7d / 30d
今天 / 昨天 / 前天 / 本周
```

默认值 `DEFAULT_TIME_RANGE = ['now-1h', 'now']`（[utils.ts:180](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L180)）。

两个关键点：

- **分钟图**支持全部 `shortcuts`（[link-status-chart.tsx:185](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L185)），默认 `now-1h`
- **小时图**只有四个选项 `now-3h` / `now-6h` / `now-24h` / `now-72h`（[link-status-chart.tsx:186-191](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L186-L191)），**没有 8 天选项**

因此截图上的「近8天」「近94小时」并非来自上述 `shortcuts`，而是通过时间选择器自定义区间（或 `now-7d` 经结束时间跨天计算后显示为 8 个自然日、`now-72h` 跨时区/跨天显示为 94 小时这类渲染差异）。无论哪种，落到后端都是 `start_time` / `end_time` 两个时间戳。

**核心结论不受此影响**：同样的查询链路，时间窗覆盖 11-11~11-12 就能查出数据，不覆盖就是空。差异只在时间范围。

由此可得一个可验证的预测：小时图四个选项最大为 `now-72h`，仍不覆盖 11-11~11-12，所以依旧全 0；只有用自定义区间把起点拉到 11-11 之前，小时图才会出现数据。

### 4.9.1 结论修正

此前（4.9 旧版）判定为「当前时点 VM 中确实没有配置 22 的数据」，这个表述不准确，现修正为：

**VM 中有配置 22 的数据，但仅存在于 2026-11-11 14:00 ~ 11-12 11:00 这约 21 小时；此后到排查时点无任何写入。默认查询窗口（`now-1h`）及小时图全部四个选项（最大 `now-72h`）都不覆盖该区间，因此图表为空。**

三个选项的最终定位：

| 候选解释 | 判定 | 依据 |
|---|---|---|
| 确实没有 22 的数据 | 部分成立 | 只是「默认窗口内没有」，VM 中 11-11~11-12 有 21 小时数据 |
| 有 22 的数据但没查出来 | 不成立 | 同一查询改时间范围即可查出，8 天实验已证伪 |
| 有数据但不在查询窗口内 | **成立** | 8 天可见、94 小时不可见，差异仅在时间范围 |

这也解释了一个此前容易混淆的点：配置 23 正常、配置 22 空图，两者并不矛盾——23 在窗口内有持续上报，22 在窗口内没有。

### 4.9.2 关于平台值约 30

图上平台值约 30，代表该时段每分钟的采样条数。其精确构成取决于 unify-query 的降采样方式与参与求和的指标数，本次未逐项拆解，此处只作为「该时段确有持续上报」的证据使用，不作为定量结论。

需要说明的是，由于 D3 只查 `[-1:]` 即最后一张 port 表，这个 30 只反映 port 表的采样量，perf 表的 18 个字段未计入。若修复 D3 改查全部表，该数值会明显变大。

### 4.9.3 与提单场景（11-10）的区分

本节的「有数据但不在窗口内」针对当前时点（11-17）。提单的 11-10 场景性质不同：

- 11-10 时间窗内，port 表**不限配置**全量扫描也是 `series=0`（4.6 节）
- 当时数据采样表能看到 10 条 Kafka 消息
- 数据首次落库是 11-11 14:00

那是「消息进了 Kafka 队列但未落进 VM」的写入链路问题，与当前时点的「窗口内无数据」是两个不同层面的问题，不可混为一谈。但两者在用户侧的表现完全一样：采样表有数据、趋势图空。

---

## 五、缺陷清单

| 编号 | 缺陷 | 位置 | 严重度 | 证据强度 |
|---|---|---|---|---|
| D1 | 数据采样表不按 `bk_collect_config_id` 过滤，展示其他采集配置的数据 | [resources.py:579-580](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L579-L580)、[700](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L700) | 高 | 实测 10/10 条消息均为 26 |
| D2 | `or vector(0)` 把「无数据」转成「值为 0」，空状态永不触发 | [resources.py:535](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L535) | 中 | 裸查 series=0，加兜底 series=1 点数=61 |
| D3 | `get_metrics_json()[-1:]` 只取最后一张表，perf 被丢弃 | [resources.py:542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L542) | 中 | 2 张表仅查 port，注释与实现矛盾 |
| D4 | 共用 result table 的多个采集配置无法从 UI 区分数据归属 | 设计层面 | 中 | 两配置 table_id 完全相同 |

---

## 六、已排除的假设

排查过程中曾提出但被实测推翻的判断，记录在此避免重复走弯路：

| 假设 | 实测结论 | 判定 |
|---|---|---|
| PromQL 前缀拼错，分表时应剥离 `.__default__` | 剥离后 0 命中；保留完整 table_id 有 448/29 非零点 | 推翻，现有三元表达式方向正确 |
| VM 指标名前缀来自 `data_label`，与 table_id 无关，必然零命中 | 两种写法都能查到，unify-query 做了名称映射 | 推翻 |
| 该插件是单指标单表模式 | 实为 `is_split_measurement=True` 分表模式 | 推翻 |
| 前端 `datapoints` 换位错误 | 后端 `[值, 时间]`（[unify_query.py:1445](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L1445)），前端换位正确 | 非缺陷 |
| VM 保留期导致 11-10 数据消失 | `30d`，未过期，11-11 的点仍可查 | 非缺陷 |
| 后端 `process_formatted_data` 会凭空补 0 | 该逻辑只遍历已返回的 row（[unify_query.py:248](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L248)），VM 返 0 条时不补 | 非缺陷，但决定了 D2 修复可行性 |

前缀对照实测数据：

| 前缀写法 | 无过滤 | 加 `bk_collect_config_id="22"` | 加 `="26"` |
|---|---|---|---|
| A 完整 table_id · perf | 448 非零点 | 0 | 61 |
| A 完整 table_id · port | 29 非零点 | 0 | 1770 |
| B `split(".")[0]` 剥离 `.__default__` | 0 | 0 | 0 |

---

## 七、修复方案

### 7.1 D2（建议先做，无争议）

删除 `or vector(0)`。

可行性已验证：[process_formatted_data](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L248-L270) 的补点逻辑只对已返回的 row 执行：

```python
for row in data:              # data 即 series 列表
    for timestamp in range(start_time, end_time, interval):
        if time_to_value[timestamp] is None:
            if params.get("null_as_zero"):   # 本接口未传，默认 False
                row["datapoints"].append([0, timestamp])
```

VM 返回 0 条 series 时 `data` 为空列表，循环不执行，不会凭空补点。因此删除兜底后：`series=0` → `data=[]` → 前端 `res[0]?.datapoints` 为 undefined → `data.length=0` → `EmptyStatus` 正常触发。

### 7.2 D3（建议先做，无争议）

`[-1:]` 改为遍历全部表，与注释「最多 20 个表」一致，也与数据采样表口径（全量 `get_metrics_json()`）对齐。

注意多表时 PromQL 以 `" + ".join(promqls)` 拼接，需确认多表求和语义符合预期（当前数据量趋势本身是「分钟数据量」求和，多表相加应属合理）。

### 7.3 D1（需产品拍板）

方案 A：`TransferLatestMsgResource` 增加按配置 ID 过滤。kafka 消息体中 `bk_collect_config_id` 确实存在，可直接筛。但队列尾部 N 条可能全属于其他配置，过滤后可能为空，需配合「多取再筛」策略（如取 50 条筛出属于当前配置的前 10 条）。

方案 B：保持不过滤，UI 明确标注「本表展示该采集插件的最新原始上报，不限于当前采集配置」。改动小，但用户困惑仍在。

倾向方案 A：用户打开「采集详情 · 链路状态」是想确认该配置的数据通不通，看到其他配置的数据会直接误判为「我的数据通了」，这是比图表空白更严重的误导。

### 7.4 D4

采纳方案 A 后自然缓解；否则需在采样表上补充配置标识列。

---

## 八、需求期望的对应关系

提单期望「已有采样数据时趋势图应正确渲染；若确实无数据应展示明确无数据提示」。

8 天实验证明配置 22 的数据在 VM 中存在（11-11~11-12 共 21 小时），但默认窗口不覆盖：分钟图默认 `now-1h`，小时图四个选项最大 `now-72h`。这暴露出需求与实现之间的两个偏差：

**偏差一：默认窗口固定，不感知数据分布。** 用户看到空白图时，无法判断是「真的没数据」还是「数据在别的时间段」。当前设计没有任何提示引导用户去调整时间范围。这正是提单人延长到 8 天才发现数据的原因——靠的是偶然尝试，而非界面引导。

**偏差二：空状态被 `or vector(0)` 掩盖。** 即使窗口内确实无数据，也画成 0 值曲线而非显示 `EmptyStatus`，用户得不到「无数据」的明确反馈。

修复方向对应：

- D2（删除 `or vector(0)`）解决偏差二，让窗口内无数据时如实展示空状态
- 偏差一需产品决策，可选方案：默认时间范围自适应（探测数据分布后选择能覆盖数据的窗口）、或在空状态文案中提示「当前时间范围内无数据，可尝试扩大时间范围」

另需注意：**「有采样数据」这个前提本身不成立**。采样表显示的 10 条记录很可能不属于配置 22（D1）。修复 D1 后，配置 22 的采样表会如实显示「属于 22 的消息」，此时表格与图表口径一致。用户在 11-10 那种「消息未落库」场景下会同时看到「表格有数据、图表空但有空状态提示」，仍需产品决定是否在空状态文案中说明「数据可能尚在队列中未落库」。

---

## 九、遗留待确认项

| 编号 | 事项 | 影响 |
|---|---|---|
| Q1 | 提单截图中 hover 文案「分位数图」在全仓库源码中检索不到（`分位数统计` 仅见于 metrics-manager 页面） | 截图归属待确认。若截图确实来自本页，说明 tooltip 文案由运行时或外部图表库注入，需另行核对；若来自其他页面，则 S3 现象的归属需重新确认 |
| Q2 | ~~配置 22 在 11-11 14:00 之后是否仍在上报~~ | **已由 8 天实验回答**：11-12 之后无写入，小时图延长到 94 小时仍全 0（4.9 节）。剩余疑问是「为何 11-12 后停止上报」，属运维/配置层面，需查采集下发与 Agent 状态 |
| Q3 | 11-10 消息进队列但未落库的写入链路原因 | 这是数据层面的独立故障，已自行恢复，但根因未定位（可能需查 transfer / VM 写入日志） |
| Q4 | ~~同一时刻分钟图有贴底 0 线、小时图完全空白~~ | **已结案**：渲染类型差异（`line` vs `bar`），见 4.8 节。两图数据相同，均为 `or vector(0)` 产生的零值序列 |
| Q5 | 截图上的「近8天」「近94小时」与源码 `shortcuts` 的离散选项（最大 `now-30d`、小时图最大 `now-72h`）不完全对应 | 推断为自定义区间选择或跨天渲染差异，属表象层，不影响结论。若需精确复现，需确认提单时的具体操作路径 |

Q1、Q3、Q5 不影响本文档 D1/D2/D3 的结论。Q2 的「为何停止上报」需在提单回复中说明属配置/运维侧，非本页缺陷。

---

## 十、附录：取证脚本

均位于 `/root/bk-monitor/.debug/datalink-trend-no-data-20261117/`，纯只读，可复跑：

| 脚本 | 用途 | 状态 |
|---|---|---|
| `probe_v2.py` | 四种候选前缀 × 有无过滤对照；`or vector(0)` 放大效应 | 已执行，产出核心证据 |
| `probe_v3.py` | `bk_collect_config_id` 取值分布；逐 ID 1~30 试探 | 已执行，锁定取值 26 |
| `probe_v5.py` | 配置 22/26 关系、提单时间窗回放、kafka 消息取样 | 已执行，产出 D1 铁证 |

执行方式：

```bash
cd /root/bk-monitor/bkmonitor
python manage.py shell < /root/bk-monitor/.debug/datalink-trend-no-data-20261117/probe_v5.py
```

### 踩坑记录：CollectConfigMeta 的 plugin 不是 FK

```python
# 错误
CollectConfigMeta.objects.filter(plugin__plugin_id="bkprocessbeat")
# FieldError: Cannot resolve keyword 'plugin' into field.

# 正确
CollectConfigMeta.objects.filter(plugin_id="bkprocessbeat")
```

原因：[collecting.py:106-110](/root/bk-monitor/bkmonitor/packages/monitor_web/models/collecting.py#L106-L110) 中 `plugin` 是 `@property`，内部查 `CollectorPluginMeta`，非 ForeignKey，ORM 无法跨表。且源码注释明确写「不要在循环中使用，否则会触发 N+1 问题」。

### 次要观察

未加 `sum()` 聚合直接查 `count_over_time` 时，unify-query 会因同一 target 下多组维度组合（pid / process_name 不同）报错：

```
duplicate output timeseries: {bk_biz_id="1", bk_collect_config_id="26", ..., pid="0", process_name="agent", ...}
```

当前产品代码已用 `sum()` 包裹，不触发此问题，记录备查。

---

## 十一、影响面

- 受影响页面：数据采集 → 采集详情 → 链路状态（`collector-config/collector-detail`）
- 受影响资源：`TransferCountSeriesResource`、`TransferLatestMsgResource`
- 受影响前提：同一业务下存在多个同类型采集配置（共用 result table）。单配置场景下 D1 不显现，但 D2/D3 仍存在
- 数据准确性风险：D1 会让用户看到其他配置的数据，产生「链路正常」的误判，这比图表空白更危险

---

**报告结束。本次排查全程只读，未改动任何产品代码，未提交任何变更。** 修复实施需另行确认。
