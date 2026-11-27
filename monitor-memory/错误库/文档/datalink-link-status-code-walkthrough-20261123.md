---
groupPath: 错误库/文档
relation: datalink-link-status-code-walkthrough-20261123
exportedAt: "2026-11-23T03:11:01.494Z"
---
# 采集详情 · 链路状态页「数据量趋势」与「数据采样」不一致：问题说明与代码走查

> 文档用途：面向**后续排查数据链路代码**的技术底稿。既描述问题现象与证据，也完整梳理该页面两条数据通路的代码实现、关键参数、已知缺陷与验证方法。
>
> 编写时间：2026-11-23 ｜ 对应需求：采集详情链路状态页有数据采样记录但数据量趋势图未显示数据（TAPD 1010158081166344854）
>
> 前置报告：[datalink-trend-no-data-debug-20261117.md](/root/bk-monitor/review/datalink-trend-no-data-debug-20261117.md)（含 11-17 时点的完整取证过程与脚本）。本文档不重复取证细节，侧重**代码结构说明**与**排查手册**。
>
> 全文结论均来自代码静态阅读与只读取证，**未改动任何产品代码，未提交任何变更**。

---

## 一、问题现象

### 1.1 一句话描述

「链路状态」页面上下两块数据自相矛盾：上方「数据量趋势」两张图没有数据，下方「数据采样」表格却有 10 条真实上报记录。

### 1.2 复现步骤

1. 进入 监控平台 → 数据采集，打开任一采集配置的「采集详情」
2. 切换到「链路状态」标签
3. 同时观察上方「数据量趋势」（分钟数据量 + 小时数据量两张图）与下方「数据采样」表格

### 1.3 实际结果

- 「数据采样」表格有 10 条原始数据记录，采集时间集中在同一秒
- 两张「数据量趋势」图无数据点/曲线；分钟图 hover 提示为「2026-11-10 06:59:00+0800 分位数图: 0」这类 0 值
- 图表展示的时间范围与表格里的采集时间**完全不在同一区间**

### 1.4 期望结果

已有采样数据时，趋势图应渲染出对应曲线；若确实无数据，应给出明确的无数据提示，而不是空白图（现状确实会渲染 `EmptyStatus`，但因后端 `or vector(0)` 兜底，几乎永远返回非空序列，详见 8.1 缺陷总表 D2）。

### 1.5 两次截图对比（关键）

同一采集配置，相隔 6 天的两次观察：

| 维度 | 11-17 截图 | 11-23 截图（本文档附图） |
|---|---|---|
| 分钟图时间范围 | 近 1 小时（默认） | **近 16 天**（自定义区间） |
| 分钟图内容 | 贴底 0 线（无起伏） | **11-11 ~ 11-12 出现一个 ≈30 的方波峰，其余时间为 0** |
| 小时图时间范围 | 近 6 小时（默认） | 近 6 小时（默认） |
| 小时图内容 | 完全空白 | 完全空白（Y 轴 0~1，无柱） |
| 采样时间显示 | `2026-11-17 01:05:26 +0000` | `2026-11-23 02:19:26 +0800` |
| 采样条数 | 10 条，消息体与时间戳完全相同 | 6 条可见（截图截断），消息体与时间戳完全相同 |

附图（11-23）：

![链路状态页 11-23 截图](https://assets.with.tencent.com/knot/1c046212-a86d-480e-91d2-3cc470b63f89/image.png)

三个直接读出的结论：

1. **查询通路是好的**。把分钟图时间范围放宽到「近 16 天」后曲线出现了，说明 unify-query → VM 这条链路、PromQL 语法、`bk_collect_config_id` 过滤条件全部正确。原先「查不出来」的假设被排除。
2. **数据不是没有，而是极度稀疏**。近 16 天窗口里只在 11-11 ~ 11-12 出现一个窄峰，之后至今全是 0。默认窗口（分钟图默认近 1 小时、小时图默认近 6 小时）落在 0 区间，所以看不到。

   交叉验证：前置报告中 30 天回扫测得配置 22 的非零点共 21 个（step=1h），时间窗为 `2026-11-11 14:00 ~ 11-12 11:00`。11-17 的「近 8 天」实验与 11-23 的「近 16 天」截图，两次独立观察到的峰值位置都与这 21 小时精确吻合，互为佐证。

   补充说明 `count_over_time` 的放大效应：图上峰值约 30 而非 1，是因为 `count_over_time(...[1m])` 统计的是每分钟内的样本条数，实际值取决于上报频率与参与求和的指标数。由于 D3 只查 `[-1:]` 即最后一张表，这个 30 只反映被选中那张表的采样量。精确构成前置报告未逐项拆解，此处仅作为「该时段确有持续上报」的证据，不作定量结论（详见前置报告 4.9.2）。

3. **采样表与趋势图的时间对不上**。采样表显示 11-23 02:19 有上报，且消息体完全一致。这两块数据源不同（见第三章），不是同一个事实的两种呈现。

> 关于第 3 点能否进一步推断：11-23 截图的分钟图窗口是「近 16 天」，理论上覆盖 11-23 02:19，但**该点是否真在 VM 中无法从截图判定**。16 天跨度下，1 分钟的数据点在视觉上被压缩到亚像素宽（约 0.03px），必然不可见；只有持续 21 小时的峰（约 30px 宽）才画得出来。要判断 02:19 是否已落库，必须用覆盖该时刻的窄窗口（如 02:00~03:00）单独查询。
>
> 至于右侧小时图（横轴 04:00~09:00）为何没有 02:19 的柱子：`02:19` 在该 6 小时窗口之外，本就是两回事，不构成「同刻矛盾」。详见 11.2 节 Q6。

> 注：11-17 与 11-23 采样时间的时区标记从 `+0000` 变为 `+0800`，推测为浏览器时区（或 `sessionStorage` 中的时区设置）不同导致的显示差异，同时暴露出后端时间格式化的时区缺陷，见 8.3。

---

## 二、页面与代码地图

### 2.1 页面结构

「链路状态」是采集详情页的第三个 tab，挂在 `collector-detail.tsx` 的 `bk-tab-panel` 中：

- Tab 定义与组件挂载：[collector-detail.tsx:431-449](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/collector-detail.tsx#L431-L449)

页面主体由两个组件构成：

- 容器组件：[link-status.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx) — 负责发起请求、持有两份图表状态、渲染采样表
- 图表组件：[link-status-chart.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx) — 负责单张图的渲染、时间范围选择、空状态

### 2.2 文件清单

| 层 | 文件 | 职责 |
|---|---|---|
| 前端页面 | [collector-detail.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/collector-detail.tsx) | 采集详情页 tab 容器 |
| 前端容器 | [link-status.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx) | 请求编排、状态持有、采样表渲染 |
| 前端图表 | [link-status-chart.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx) | ECharts 配置、时间范围、空态 |
| 前端 API | [datalink.js](/root/bk-monitor/bkmonitor/webpack/src/monitor-api/modules/datalink.js) | 两个接口的 URL 定义 |
| 前端时区 | [timezone.ts](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts) | `formatWithTimezone` 实现 |
| 后端路由 | [urls.py](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/urls.py) | 模块路由注册 |
| 后端视图 | [views.py](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/views.py) | ResourceRoute + IAM 权限 |
| 后端资源 | [resources.py](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py) | 趋势图查询、采样表查询 |
| 底层取数 | [metadata/resources/resources.py](/root/bk-monitor/bkmonitor/metadata/resources/resources.py) | `KafkaTailResource`，按 table_id 消费 Kafka |

### 2.3 接口地址

两个接口都是 GET，定义在 [datalink.js:6-7](/root/bk-monitor/bkmonitor/webpack/src/monitor-api/modules/datalink.js#L6-L7)：

```text
GET rest/v2/datalink_status/transfer_count_series/   # 趋势图
GET rest/v2/datalink_status/transfer_latest_msg/     # 采样表
```

对应的 ResourceRoute 注册在 [views.py:51-53](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/views.py#L51-L53)，权限统一走 `CollectConfigActionPermission`，按 `collect_config_id` 反查业务做 IAM 校验（[views.py:23-39](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/views.py#L23-L39)）。

---

## 三、数据通路全景（最关键的一张图）

这是理解整个问题的核心：**上下两块数据来自两条完全独立的通路，彼此没有任何交集。**

```plantuml
@startuml
title 链路状态页两条数据通路

package "前端" {
  [link-status.tsx\n容器组件] as FE
  [link-status-chart.tsx\n图表组件] as CHART
}

package "后端 monitor_web.datalink" {
  [TransferCountSeriesResource\n数据量趋势] as TREND
  [TransferLatestMsgResource\n数据采样] as SAMPLE
}

package "底层" {
  database "unify-query\n查询网关" as UQ
  database "VictoriaMetrics\n时序库" as VM
  database "Kafka\n原始消息队列" as KAFKA
  [KafkaTailResource\nmetadata] as TAIL
}

FE --> TREND : transfer_count_series\n带 start_time/end_time
FE --> SAMPLE : transfer_latest_msg\n无时间参数
CHART --> FE : getChartData()

TREND --> UQ : graph_unify_query\nPromQL
UQ --> VM : 时序查询

SAMPLE --> TAIL : kafka_tail(table_id, size=10)
TAIL --> KAFKA : seek 到末尾前 10 条

note right of TREND
  按时间窗口 + label 过滤
  数据来自已落库的时序点
end note

note right of SAMPLE
  不按时间查询
  只取队列尾部快照
end note

note bottom of KAFKA
  Agent 上报 → Kafka → Transfer 消费落库 → VM
  落库时间差就是"表格有、图表无"的窗口
end note

@enduml
```

三条要点：

1. **趋势图**按时间窗口向 VM 查已落库的时序点。时间范围内没有点，就是空。
2. **采样表**不查 VM，直接读 Kafka 队列尾部的 10 条原始消息，**与时间范围无关**。只要队列里有消息就会显示，哪怕这些消息还没被 Transfer 落库到 VM。
3. 因此「采样表有数据 + 趋势图无数据」在语义上**并不必然矛盾**：可能是落库延迟，也可能是数据虽已落库但落在窗口之外（本次实际是后者）。

---

## 四、前端代码详解

### 4.1 状态与默认时间范围

容器组件 `LinkStatus` 持有两份独立的图表状态（[link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70)）：

```typescript
minuteChartConfig: ChartConfigModel = {
  timeRange: ['now-1h', 'now'],   // 分钟图默认近 1 小时
  data: [],
};
hourChartConfig: ChartConfigModel = {
  timeRange: ['now-6h', 'now'],   // 小时图默认近 6 小时
  data: [],
};
```

**这是问题的直接触发点之一**：两个默认窗口都很短。当采集配置只在很久以前上报过（如本次的 11-12），默认窗口必然落在全 0 区间，图表看起来就是"没数据"。

### 4.2 请求编排

`getChartData(type)`（[link-status.tsx:113-137](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L113-L137)）：

```typescript
const [startTime, endTime] = handleTransformToTimestamp(
  type === 'minute' ? this.minuteChartConfig.timeRange : this.hourChartConfig.timeRange
);
return this.chartRequests[type].run(
  signal => transferCountSeries({
    collect_config_id: this.collectId,
    interval_option: type,      // 'minute' | 'hour'
    start_time: startTime,      // 秒级时间戳
    end_time: endTime,
  }, { signal, needMessage: false }),
  res => {
    if (type === 'minute') {
      this.minuteChartConfig.data = res[0]?.datapoints || [];
    } else {
      this.hourChartConfig.data = res[0]?.datapoints || [];
    }
  }
);
```

注意 `res[0]?.datapoints`：只取**第一个 series** 的数据点。后端把所有表的 PromQL 用 `+` 拼成一个表达式、`alias` 固定为 `result`，所以正常情况下只有一个 series。

`getTableData()`（[link-status.tsx:139-155](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L139-L155)）：只传 `collect_config_id`，**不传任何时间参数**。这从接口签名就能看出采样表不按时间查询。

### 4.3 图表渲染

`link-status-chart.tsx` 的 `options` getter 里，**同一份 data 按类型渲染成不同图形**（[link-status-chart.tsx:148-168](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L148-L168)）：

```typescript
const minute: MonitorEchartSeries = {
  name: this.$tc('分钟数据量'),
  data: this.data.map(item => [item[1], item[0]]) || [],
  type: 'line',        // 分钟图 = 折线
  symbol: 'none',
};
const hour: MonitorEchartSeries = {
  name: this.$tc('小时数据量'),
  data: this.data.map(item => [item[1], item[0]]) || [],
  type: 'bar',         // 小时图 = 柱状
  barMaxWidth: 30,
};
```

`data.map(item => [item[1], item[0]])`：后端 `datapoints` 是 `[value, timestamp]`，这里翻转成 ECharts 需要的 `[timestamp, value]`。

**这条差异解释了一个困惑点**：当后端因 `or vector(0)` 返回全 0 序列时，折线图会画出可见的贴底平线，柱状图柱高为 0 则完全不可见。所以「分钟图有线、小时图空白」不代表两者数据不同，是**同一份 0 数据的不同渲染结果**。

空状态判定（[link-status-chart.tsx:260-278](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L260-L278)）：

```typescript
{this.data.length ? (
  <div class='chart-wrap'><BaseEchart ... options={this.options} /></div>
) : (
  <EmptyStatus />
)}
```

只有 `data.length === 0` 才显示 `EmptyStatus`。由于后端 `or vector(0)` 兜底，series 恒为 1，`data` 恒非空，**这个空状态几乎永远不会触发**，用户永远看到的是"一条 0 线"而不是"无数据提示"。

### 4.4 时间范围快捷选项

分钟图与小时图的可用快捷选项不同（[link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192)）：

```typescript
get defaultShortcuts(): DateValue[] {
  if (this.type === 'minute') return shortcuts.map(item => item.value) as DateValue[];
  return [
    ['now-3h', 'now'],
    ['now-6h', 'now'],
    ['now-24h', 'now'],
    ['now-72h', 'now'],
  ];
}
```

- 分钟图：复用全局 `shortcuts`（[时间范围 utils.ts:90+](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L90)），包含 5m/15m/30m/1h/3h/6h/12h/24h/2d/7d/30d/今天/昨天/前天/本周
- 小时图：**只有 3h / 6h / 24h / 72h 四档**，最长 3 天

> 两处与截图对不上，需注意：
> 1. 全局 `shortcuts` 里**没有「近 16 天」**，小时图更是最长只到 72h。截图中的「近 16 天」是通过自定义日期区间选出来的，不是快捷选项。
> 2. 小时图最长 72h，若某配置的数据在 3 天以前，**小时图在 UI 上根本无法看到**（除非自定义区间）。这构成一个产品可用性缺口，见 8.1 缺陷总表 D6。

### 4.5 X 轴标签与跨天判断

`isDifferentDay`（[link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147)）：

```typescript
get isDifferentDay() {
  if (this.timeRange) {
    const oneDayInMilliseconds = 24 * 60 * 60;   // 变量名叫毫秒，值是秒
    const [startTime, endTime] = handleTransformToTimestamp(this.timeRange);
    return endTime - startTime > oneDayInMilliseconds;
  }
  return false;
}
```

`handleTransformToTimestamp` 返回**秒级**时间戳（[utils.ts:55-57](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L55-L57) 的 `unix()` 注释明确写「格式化成秒」）。所以 `24*60*60 = 86400` 秒 = 1 天，判断逻辑**结果正确**，但变量名 `oneDayInMilliseconds` 与单位不符，是命名缺陷而非功能缺陷。

X 轴 formatter 据此在 `MM-DD` 与 `HH:mm` 之间切换（[link-status-chart.tsx:170-180](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L170-L180)）。

---

## 五、后端代码详解：趋势图

### 5.1 入口与参数

`TransferCountSeriesResource` 定义在 [resources.py:506](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L506)，请求参数（[resources.py:508-514](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L508-L514)）：

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `bk_biz_id` | int | 是 | 业务 ID |
| `collect_config_id` | int | 是 | 采集配置 ID |
| `start_time` | int | 是 | 开始时间（秒） |
| `end_time` | int | 是 | 结束时间（秒） |
| `interval_option` | str | 否 | `minute` / `hour` / `day`，默认 `minute` |

### 5.2 区间换算

[resources.py:517-528](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L517-L528)：

```python
if interval_option == IntervalOption.MINUTE:
    interval = 1;      interval_unit = "m"
elif interval_option == IntervalOption.HOUR:
    interval = 60;     interval_unit = "m"
else:
    interval = 1440;   interval_unit = "m"
```

注意：`minute`/`hour`/`day` 三档的差别是**`count_over_time` 的窗口宽度**（1 分钟 / 60 分钟 / 1440 分钟），不是聚合粒度。所有档位的 PromQL 都按分钟粒度求值。

> 截图里「分钟图近 16 天出现方波峰」，是因为 16 天跨度下每个数据点被压缩成亚像素宽度，加上 `count_over_time(...[1m])` 在峰值时段恒为 ~30，视觉上就成了一块方波。

### 5.3 PromQL 构造

[resources.py:530-543](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L530-L543)：

```python
promqls = [
    """sum(count_over_time({{
        __name__=~"bkmonitor:{table_id}:.*",
        bk_collect_config_id="{collect_config_id}"}}[{interval}{unit}])) or vector(0)
    """.format(
        table_id=table.split(".")[0] if not table.endswith(".__default__") else table,
        collect_config_id=self.collect_config_id,
        interval=interval,
        unit=interval_unit,
    )
    for table in {t["table_id"] for t in self.get_metrics_json()[-1:]}
]
```

三处需要重点记住：

1. **`bk_collect_config_id` 是数据侧的 label 过滤**，不是 SQL 层过滤。它决定"查哪些时序点"，不影响"查哪张表"。
2. **`or vector(0)` 是兜底**。匹配不到任何序列时，返回一条值恒为 0 的假序列。这让"无数据"从 `series=0` 变成 `series=1, 值全 0`，前端因此不会显示无数据提示（见 4.3 与 8.1 总表 D2、8.2 节）。
3. **`self.get_metrics_json()[-1:]` 只取最后一张表**。这是明确的代码缺陷，见 8.1 总表 D3。

### 5.4 最终查询

[resources.py:545-568](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L545-L568)：把多个表的 PromQL 用 ` + ` 拼成一个表达式，交给 `graph_unify_query`：

```python
query_params = {
    "bk_biz_id": self.collect_config.bk_biz_id,
    "query_configs": [{
        "data_source_label": "prometheus",
        "data_type_label": "time_series",
        "promql": " + ".join(promqls),
        "interval": interval * 60,      # 注意是秒
        "alias": "result",
    }],
    "expression": "",
    "alias": "result",
    "start_time": start_time,
    "end_time": end_time,
    "slimit": 500,
    "down_sample_range": "",
}
return resource.grafana.graph_unify_query(query_params)["series"]
```

返回值结构：`series` 是数组，每个元素含 `datapoints`（`[[value, timestamp], ...]`，注意**值是第 0 位、时间是第 1 位**），前端在 4.3 做了翻转。

### 5.5 表是怎么定出来的

`get_metrics_json()`（[resources.py:238-258](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L238-L258)）：

```python
def get_metrics_json(self) -> list[dict]:
    metric_json = copy.deepcopy(self.collect_config.deployment_config.metrics)
    plugin = self.collect_config.plugin
    # 如果插件id在time_series_group能查到，则可以认为是分表的，否则走原有逻辑
    group_list = api.metadata.query_time_series_group(
        time_series_group_name=f"{plugin.plugin_type}_{plugin.plugin_id}"
    )
    for table in metric_json:
        # 分表模式下，这里table_id都为__default__
        table["table_name"] = table["table_name"] if not group_list else "__default__"
        table["table_id"] = self.get_result_table_id(self.bk_biz_id, plugin, table["table_name"])
        ...
    return metric_json
```

`get_result_table_id`（[resources.py:261-272](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L261-L272)）处理了进程采集的特殊情况（`plugin_type == PROCESS` 时按 `process_{table_name}` 反查 time_series_group），其余走 `PluginVersionHistory.get_result_table_id(plugin, table_name).lower()`。

**关键点**：`deployment_config.metrics` 可能有多个表（如 perf 表 + port 表）。趋势图只取 `[-1:]` 即最后一张，采样表取全量。这是两条通路在"表范围"上的第一个结构性差异。

---

## 六、后端代码详解：采样表

### 6.1 入口与循环

`TransferLatestMsgResource` 定义在 [resources.py:571](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L571)，`perform_request`（[resources.py:576-582](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L576-L582)）：

```python
def perform_request(self, validated_request_data):
    self.init_data(validated_request_data["bk_biz_id"], validated_request_data["collect_config_id"])
    messages = []
    for table in {t["table_id"] for t in self.get_metrics_json()}:
        messages.extend(self.query_latest_metric_msg(table))
        if len(messages) > 10:
            return messages[:10]
    return messages
```

与趋势图对比：

| 维度 | 趋势图 | 采样表 |
|---|---|---|
| 表范围 | `get_metrics_json()[-1:]`（最后一张） | `get_metrics_json()`（全部） |
| 过滤条件 | `bk_collect_config_id` label | **无**（只看 table_id） |
| 时间范围 | `start_time`/`end_time` | **无**（读队列尾部） |
| 条数 | 不限（`slimit: 500`） | **最多 10 条** |

### 6.2 取数实现

`query_latest_metric_msg`（[resources.py:697-710](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L697-L710)）：

```python
def query_latest_metric_msg(self, table_id: str, size: int = 10) -> list[dict]:
    series: list[dict] = api.metadata.kafka_tail({"table_id": table_id, "size": size})
    msgs = []
    for s in series:
        time = self.find_timestamps(s)
        msgs.append({"message": json.dumps(s), "time": time, "raw": s})
    return msgs
```

注意 `api.metadata.kafka_tail({"table_id": table_id, ...})` **没有传 `bk_collect_config_id`**。这个接口的签名里根本没有这个参数。

### 6.3 底层：KafkaTailResource

定义在 [metadata/resources/resources.py:2916](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L2916)。请求参数（`RequestSerializer`）：

| 参数 | 说明 |
|---|---|
| `bk_tenant_id` | 租户 |
| `table_id` | 结果表 ID |
| `bk_data_id` | 数据源 ID（与 table_id 二选一） |
| `size` | 拉取条数，默认 10 |
| `namespace` | 命名空间，默认 `bkmonitor` |
| `use_gse_config` | 是否走 GSE 配置 |

按 `table_id` 取数时（[metadata/resources/resources.py:2955-2959](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L2955-L2959)）：

```python
table_id = validated_request_data["table_id"]
result_table = models.ResultTable.objects.filter(table_id=table_id, bk_tenant_id=bk_tenant_id).first()
if not result_table:
    return []
datasource = result_table.data_source
```

**关键语义**：`table_id → ResultTable → data_source`。一个 data_source 对应一个 Kafka topic，而这个 topic 里**装着该结果表所有采集配置的消息**。所以采样表看到的消息，不一定属于当前采集配置。

kafka-python 分支的 offset 策略（[metadata/resources/resources.py:3204-3216](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L3204-L3216)）：

```python
tp = TopicPartition(topic=topic, partition=partition)
low_offset = consumer.beginning_offsets([tp])[tp]
high_offset = consumer.end_offsets([tp])[tp]
if size <= 0 or high_offset <= low_offset:
    continue
start_offset = max(low_offset, high_offset - size)

consumer.seek(tp, start_offset)
```

`high_offset - size` → **从队列末尾往前取 10 条**。这解释了截图里 10 条记录时间戳完全相同：它们是同一批瞬间涌入的消息，正常现象，不是缺陷。

> 注意：不同 Kafka 版本/分支（confluent、bkdata、gse config）的实现细节不同，上面是 kafka-python 分支。排查时若发现行为不符，先确认走了哪个分支（日志关键字 `KafkaTailResource: using ...`）。

### 6.4 时间提取

`find_timestamps`（[resources.py:585-695](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L585-L695)）用 BFS 遍历消息结构，找 `utctime` / `timestamp` / `@timestamp` 三个键，取**第一个**命中值格式化为字符串。

`convert_to_string`（[resources.py:647-670](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L647-L670)）的核心：

```python
if isinstance(ts, str):
    if len(ts) == 10:      dt = datetime.fromtimestamp(int(ts), tz=timezone.utc)
    elif len(ts) == 13:    dt = datetime.fromtimestamp(int(ts) / 1000, tz=timezone.utc)
    else:
        if re.match(r"^\d{4}-\d{2}-\d{2}[T ]\d{2}:\d{2}:\d{2}(\.\d{1,3})?Z$", ts):
            dt = datetime.fromisoformat(ts[:-1])
        else:
            dt = datetime.fromisoformat(ts)
elif isinstance(ts, int):
    if len(str(ts)) == 10: dt = datetime.fromtimestamp(ts, tz=timezone.utc)
    elif len(str(ts)) == 13: dt = datetime.fromtimestamp(ts / 1000, tz=timezone.utc)

return dt.strftime("%Y-%m-%d %H:%M:%S")     # 注意：没有时区标记
```

两个要点：

1. 数值时间戳一律按 **UTC** 换算（`tz=timezone.utc`）。
2. 输出格式 `%Y-%m-%d %H:%M:%S` **不带时区后缀**，是一个 naive 字符串。

前端拿到这个字符串后做了什么，见 8.3 D7。

---

## 七、关键数据结构速查

### 7.1 趋势图响应

```json
{
  "series": [
    {
      "alias": "result",
      "datapoints": [[0, 1794389854], [0, 1794389914], [30, 1794389974]]
    }
  ]
}
```

`datapoints` 每个元素是 `[value, timestamp_seconds]`。前端翻转成 `[timestamp, value]` 交给 ECharts。

### 7.2 采样表响应

```json
[
  {
    "message": "{\"bizid\":0,\"bk_agent_id\":\"...\",\"bk_biz_id\":1,\"data\":{...}}",
    "time": "2026-11-23 02:19:26",
    "raw": { "...原始消息对象..." }
  }
]
```

`message` 是给表格「原始数据」列与「复制」用的字符串；`raw` 是给「查看上报数据」侧滑窗用的对象；`time` 是后端提取并格式化的采集时间。

### 7.3 前端 `ChartConfigModel`

```typescript
interface ChartConfigModel {
  data: any[];              // 直接来自 res[0].datapoints
  timeRange: TimeRangeType; // ['now-1h', 'now'] 这类表达式或绝对时间
}
```

---

## 八、缺陷清单

编号沿用前置报告 [datalink-trend-no-data-debug-20261117.md](/root/bk-monitor/review/datalink-trend-no-data-debug-20261117.md)，新增项从 D5 起。

### 8.1 总表

| 编号 | 缺陷 | 位置 | 严重度 | 状态 |
|---|---|---|---|---|
| D1 | 采样表不按 `bk_collect_config_id` 过滤，展示的是该 topic 上任意配置的数据 | [resources.py:579-580](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L579-L580)、[700](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L700) | 高 | 待修，需产品拍板 |
| D2 | `or vector(0)` 把「无数据」变成「值为 0」，空状态永不触发 | [resources.py:535](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L535) | 中 | 待修，无争议 |
| D3 | `get_metrics_json()[-1:]` 只查最后一张表，其余表被丢弃 | [resources.py:542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L542) | 中 | 待修，无争议 |
| D4 | 共用 result table 的多个采集配置无法从 UI 区分数据归属 | 设计层面 | 中 | 随 D1 缓解 |
| **D5** | **默认时间窗口固定且极短，不感知数据实际分布，无任何引导** | [link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70) | **高（本次核心）** | 待修，需产品拍板 |
| **D6** | **小时图快捷选项最长仅 72h，超过 3 天的数据在 UI 上无法查看** | [link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192) | 中 | 待修 |
| **D7** | **采样时间输出为 naive 字符串，前端按本地时区二次解析，跨时区显示错位** | [resources.py:674](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L674) + [timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89) | 中 | 待确认 |
| **D8** | **`isDifferentDay` 变量名 `oneDayInMilliseconds` 与单位（秒）不符** | [link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147) | 低（命名） | 待修 |
| **D9** | **「分位数图」tooltip 文案在本仓库源码中检索不到** | 运行时/外部注入 | 低 | 待确认（Q1） |

### 8.2 D5：默认时间窗口（本次空图的直接原因）

这是 11-23 截图给出的**最重要的新结论**。

问题不在查询，在窗口。默认值写死为「分钟图近 1 小时、小时图近 6 小时」：

```typescript
minuteChartConfig: ChartConfigModel = { timeRange: ['now-1h', 'now'], data: [] };
hourChartConfig:  ChartConfigModel = { timeRange: ['now-6h', 'now'], data: [] };
```

而实际数据分布是：11-11 ~ 11-12 有一个约 30 的窄峰（21 小时），之后近 11 天完全无写入。默认窗口必然落在 0 区间。

用户看到的界面没有任何提示告诉他「这个配置曾经有数据，只是不在当前窗口内」。配合 D2（`or vector(0)` 让空状态永不触发），用户只能看到一条贴底 0 线，**无法区分以下三种情况**：

1. 配置从未上报过数据
2. 配置曾上报，但当前时段停止
3. 配置正在上报，但落库延迟

这是本次问题的产品本质：**不是查不到，而是无法自证**。

### 8.3 D7：采样时间的时区缺陷（两次截图差异的解释）

11-17 截图显示 `2026-11-17 01:05:26 +0000`，11-23 截图显示 `2026-11-23 02:19:26 +0800`。同一份代码为何时区标记不同？

链路如下：

**第一段：后端 UTC 换算，输出不带时区的字符串**（[resources.py:647-670](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L647-L670)）

```python
dt = datetime.fromtimestamp(int(ts), tz=timezone.utc)   # 强制 UTC
return dt.strftime("%Y-%m-%d %H:%M:%S")                 # 无 ZZ，naive 字符串
```

若原始时间戳是北京时间 2026-11-17 09:05:26（UTC+8），后端会输出 `"2026-11-17 01:05:26"`（UTC 时间，已减 8 小时，但字符串里看不出这一点）。

**第二段：前端按本地时区解析并再补时区标记**（[timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89)）

```typescript
export const formatWithTimezone = (date, format) => {
  const timezone = getDefaultTimezone();
  let formatString = format || 'YYYY-MM-DD HH:mm:ssZZ';   // 默认带 ZZ
  ...
  return dayjs(!Number.isNaN(Number(date)) ? parseTimestamp(date) : date)
    .tz(timezone)
    .format(formatString);
};
```

对 `"2026-11-17 01:05:26"` 这种不含时区标记的字符串，`dayjs(...)` 会**按浏览器本地时区解释**它，然后 `.tz(timezone)` 再转换一次。

于是产生两个后果：

1. **显示的时区标记随浏览器而变**（+0000 vs +0800），这解释了两次截图的差异。
2. **时间数值本身可能已偏移**。若浏览器在 UTC+8，后端输出的 UTC 值 `01:05:26` 被当作北京时间解释，最终显示 `01:05:26+0800`，而真实北京时间是 `09:05:26`，**差了 8 小时**。

> 这是「后端做 UTC 转换 + 输出 naive 字符串 + 前端再按本地时区解析」的典型双重转换缺陷。修复方向是二者取一：要么后端输出带 `Z` 的 ISO 8601（`2026-11-17T01:05:26Z`），让前端走 `formatWithTimezone` 中已实现的 Z 结尾分支（[timezone.ts:77-79](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L77-L79)，会先 `dayjs.utc` 解析再转目标时区）；要么后端直接输出本地时间并明确约定不做时区转换。
>
> 严格证明需要采集一次真实上报，对比 Kafka 消息里的原始 `utctime` 与页面显示值。本次未取得该样本，故 D7 标记为「待确认」。

### 8.4 D8：命名与单位不符

```typescript
const oneDayInMilliseconds = 24 * 60 * 60;   // 实际是 86400 秒，不是毫秒
const [startTime, endTime] = handleTransformToTimestamp(this.timeRange);  // 返回秒
return endTime - startTime > oneDayInMilliseconds;
```

`handleTransformToTimestamp` 经 `TimeRange.unix()` 返回**秒级**时间戳（[utils.ts:54-57](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L54-L57)，注释「格式化成秒」）。

所以 `24*60*60 = 86400` 秒 = 1 天，**逻辑正确**，只是变量名会误导后续维护者。若有人"修正"成 `24 * 60 * 60 * 1000`，判断就会退化为"永远为 false"，X 轴永久显示 `HH:mm`。

属于低危但易踩的类型，建议改名为 `oneDayInSeconds`。

### 8.5 两条通路的差异汇总（排查时的第一诊断表）

| 维度 | 数据量趋势 | 数据采样 |
|---|---|---|
| 数据源 | VictoriaMetrics（已落库） | Kafka（原始队列） |
| 查询方式 | 按 `start_time`/`end_time` 时间窗 | 队列尾部 10 条快照 |
| 配置过滤 | 有（`bk_collect_config_id` label） | **无** |
| 表范围 | 最后一张（D3） | 全部 |
| 空数据表现 | 贴底 0 线（D2） | 空表格 |
| 时区处理 | 由 unify-query 返回时间戳，前端格式化 | 后端 UTC 转换后输出 naive 字符串（D7） |
| 本次是否命中问题 | 是（D5 窗口 + D2 兜底） | 否（有数据） |

---

## 九、排查手册

面向后续接手者，按「现象 → 定位 → 验证」给出可执行路径。

### 9.1 第一步：先分清是哪条通路的问题

打开浏览器 DevTools Network，筛 `datalink_status`，看两个请求：

- `transfer_count_series` 返回 `series[0].datapoints` 是否为空、值是否全 0
- `transfer_latest_msg` 返回数组是否为空

判据：

| 趋势图 | 采样表 | 结论方向 |
|---|---|---|
| 全 0 或空 | 有数据 | 两条通路分歧，进 9.2 |
| 有非 0 | 有数据 | 正常 |
| 全 0 或空 | 空 | 大概率真的没上报，查 Agent / 下发 |

### 9.2 第二步：趋势图为空时，区分「窗口外」与「真无数据」

**不要直接用页面上的查询下结论**（`or vector(0)` 会掩盖真相）。用后端 shell 执行裸查询：

```python
# 去掉 or vector(0)，让「无数据」如实表现为 series=0
promql = 'sum(count_over_time({__name__=~"bkmonitor:<table_id>:.*", bk_collect_config_id="<cfg_id>"}[1m]))'
```

- `series=0` → 该窗口内确实没有点。**扩大到 30 天再查一次**，若仍然 0，才是「真无数据」
- `series>0` → 数据存在，问题在窗口（D5）或表选择（D3）

关键提醒：`table_id` 的拼法有三种可能（完整带 `.__default__` / 剥离后缀 / 走 `__name__` 通配），不同插件类型结果不同。已验证的对照见前置报告第五章「前缀对照实测数据」。

### 9.3 第三步：确认表选对了没

```python
from monitor_web.models.collecting import CollectConfigMeta
cfg = CollectConfigMeta.objects.get(id=<cfg_id>)
# plugin 是 property，不是 FK，不能用于 filter
print(cfg.plugin.plugin_type, cfg.plugin.plugin_id)
print([t["table_id"] for t in cfg.deployment_config.metrics])
```

若返回多张表，注意趋势图只查了最后一张（D3），需要手工查其他表确认数据是否落在被丢弃的表上。

### 9.4 第四步：确认数据归属哪个配置

```python
# 查该表所有配置的分布
promql = 'count by (bk_collect_config_id) (count_over_time({__name__=~"bkmonitor:<table_id>:.*"}[1h]))'
```

这一步能同时验证 D1（采样表不区分配置）与「配置共用表」的事实。若结果里只有其他配置的 ID，说明当前配置确实没在写。

### 9.5 第五步：采样表数据是否属于当前配置

采样表响应里的 `raw` 对象含完整消息体，检查 `bk_collect_config_id` 字段：

```javascript
// 浏览器 Console，先拿到接口响应
const rows = /* transfer_latest_msg 的响应 */;
rows.map(r => r.raw?.bk_collect_config_id ?? r.raw?.data?.bk_collect_config_id);
```

若全部不等于当前配置 ID，即命中 D1。

### 9.6 常用排错命令

```bash
# 后端 shell（注意用 venv，并按角色指定 DJANGO_CONF_MODULE）
cd /root/bk-monitor/bkmonitor
DJANGO_CONF_MODULE=conf.web.development.community .venv/bin/python manage.py shell

# 前端定位组件
grep -rn "transferCountSeries\|transferLatestMsg" bkmonitor/webpack/src/
```

---

## 十、验证与复现

### 10.1 复现「窗口外导致空图」

1. 选一个近 24 小时无上报、但历史上报过的采集配置
2. 打开链路状态页，观察默认窗口（分钟 1h / 小时 6h）为贴底 0 线
3. 把分钟图时间范围改为覆盖历史上报时段的区间（如自定义 16 天）
4. 曲线出现 → 确认是 D5，不是查询故障

11-23 截图正是这个实验的结果：近 16 天下 11-11 ~ 11-12 出现约 30 的峰。

### 10.2 验证 D2 修复是否生效

修复（删除 `or vector(0)`）后，对一个无数据的配置：

- 修复前：`series` 长度 1，`datapoints` 全 0，前端画贴底线
- 修复后：`series` 长度 0，`datapoints` 为 undefined，前端 `data.length=0` → 渲染 `EmptyStatus`

注意 [process_formatted_data](/root/bk-monitor/bkmonitor/packages/monitor_web/grafana/resources/unify_query.py#L248-L270) 的补点逻辑只遍历已返回的 row，`null_as_zero` 本接口未传（默认 False），所以删除兜底不会被重新补成 0。

### 10.3 验证 D3 修复是否生效

选一个有 2 张以上表的插件配置，修复后对比：

- 修复前：日志里 PromQL 只有 1 条（对应最后一张表）
- 修复后：PromQL 条数等于表数，多条以 ` + ` 拼接

### 10.4 单测覆盖现状与额外消费方（修复前必读）

**单测现状**：经检索，`TransferCountSeriesResource` 与 `TransferLatestMsgResource` 的**业务逻辑没有单测**：

```bash
grep -rn "transfer_count_series\|transfer_latest_msg" --include=*.py packages/
# 命中：views.py 的注册、data_migrate/migration_status_check.py 的调用，无测试引用
```

`packages/monitor_web/tests/datalink/` 目录下有两个文件，但覆盖的是**权限层**与**其他资源**：

- [test_permissions.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/datalink/test_permissions.py) — `CollectConfigActionPermission` 的 6 个用例（无 `collect_config_id`、配置不存在、无业务 ID、更新动作权限等）
- [test_resources.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/datalink/test_resources.py) — `TestResource` 与 `TestQueryBizByBkBase`，未涉及这两个资源

权限层有保护，但 D1/D2/D3 所在的业务逻辑层**缺少回归护栏**，修复时建议同步补测试。

**额外消费方（重要）**：`transfer_count_series` 除前端页面外，还有一个后端消费方 —— 数据迁移状态检查：

- 调用入口：[migration_status_check.py:1300-1312](/root/bk-monitor/bkmonitor/packages/monitor_web/data_migrate/migration_status_check.py#L1300-L1312)
- 结果解析：[migration_status_check.py:1291](/root/bk-monitor/bkmonitor/packages/monitor_web/data_migrate/migration_status_check.py#L1291)

```python
status["has_data"] = any((datapoint[0] or 0) > 0 for datapoint in datapoints)
```

它用 `any(... > 0)` 判断"是否有数据"，对空序列（`datapoints=[]`）会自然得出 `has_data=False`，语义正确。因此：

- **D2 修复（删除 `or vector(0)`）对它是正向的**：修复后空数据返回 `series=[]`，`has_data=False`；修复前返回全 0 序列，同样 `has_data=False`。行为一致，且链路更短。
- **D3 修复（改查全部表）会改变它的取数范围**：从"只看最后一张表"变成"全部表求和"，`has_data` 与 `value` 的数值可能变大。考虑到该方法本身是"检查是否有数据"而非精确定量，影响可接受，但**建议修复时一并回归该检查逻辑**。

这条影响面此前未被记录，属于修复前必须确认的一个点。

---

## 十一、结论

### 11.1 对本次现象的解释

11-23 截图证明：**查询通路完全正常，数据也确实存在，问题在于默认时间窗口不覆盖数据实际所在的时段**。

- 配置在 11-11 ~ 11-12 上报过一批数据（近 16 天图中可见约 30 的峰，共 21 小时）
- 此后近 11 天无上报，默认窗口（1h / 6h）必然为 0
- `or vector(0)` 让「无数据」表现为「贴底 0 线」而非「无数据提示」，用户无法自证
- 采样表读 Kafka 队列尾部，与时间窗口无关，因此仍显示 11-23 有新消息

「采样表有、趋势图无」在本次并非数据不一致，而是**两条通路的语义差异被默认窗口放大**。

### 11.2 仍需回答的问题

| 编号 | 问题 | 归属 |
|---|---|---|
| Q2 剩余 | 配置为何在 11-12 之后停止上报 | 运维/配置侧，需查 Agent 与下发状态 |
| Q3 | 11-10 消息进队列但未落库的原因 | 数据链路独立故障，已自愈，未定位根因 |
| Q6 | ~~11-23 02:19 有上报，但近 6 小时图无柱，该批消息是否已落库~~ | **已由窗口错位解释**：小时图横轴为 04:00~09:00，采样时间 02:19 在该窗口之外（早约 1h40m），图上本就看不到。这是 D5 的又一实例，不必假定未落库。若仍需确认落库，用覆盖 02:00~03:00 的窄窗口单独查询即可 |
| Q7 | D7 时区双重转换是否实际导致显示偏移 8 小时 | 需采集一条真实消息对比原始 `utctime` |

**Q6 的分析**：11-23 截图显示「采样表有 02:19 记录」与「小时图 04:00~09:00 全 0」。若截图时刻在 09:00 左右（小时图右端为 09:00，说明这很可能就是当前时刻），则 6 小时窗口为 03:00~09:00（或 04:00~09:00，取决于取整），`02:19` 确实落在窗口之外，**由 D5 即可完全解释，无需假定未落库**。只有当截图时刻恰在 02:2x（此时 6 小时窗口必然包含 02:19）才属「进了 Kafka 未落库」，与 Q3 同类。

由于截图不含任务栏时钟，无法 100% 排除第二种情况，但**第一种解释与小时图右端恰为 09:00 这一事实更吻合**（`now-6h` 以当前时刻为右端，右端为 09:00 即当前时刻约 09:00）。

要彻底确认，只需用覆盖 02:00~03:00 的窄窗口单独查一次分钟图。

---

## 十二、附录

### 12.1 相关文件全路径

```text
/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/collector-detail.tsx
/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx
/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx
/root/bk-monitor/bkmonitor/webpack/src/monitor-api/modules/datalink.js
/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts
/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts
/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/views.py
/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py
/root/bk-monitor/bkmonitor/metadata/resources/resources.py
```

### 12.2 关键行号索引

| 内容 | 位置 |
|---|---|
| 默认时间范围 minute `now-1h` | [link-status.tsx:63-66](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L66) |
| 默认时间范围 hour `now-6h` | [link-status.tsx:68-71](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L68-L71) |
| 趋势图请求 | [link-status.tsx:113-137](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L113-L137) |
| 采样表请求 | [link-status.tsx:139-155](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L139-L155) |
| 采样时间格式化调用 | [link-status.tsx:258](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L258) |
| line vs bar 渲染 | [link-status-chart.tsx:148-168](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L148-L168) |
| 空状态判定 | [link-status-chart.tsx:260-278](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L260-L278) |
| 快捷选项差异 | [link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192) |
| PromQL 构造（含兜底） | [resources.py:530-543](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L530-L543) |
| 只查最后一张表 | [resources.py:542](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L542) |
| graph_unify_query 调用 | [resources.py:568](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L568) |
| 采样表循环全表 | [resources.py:576-582](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L576-L582) |
| kafka_tail 调用 | [resources.py:700](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L700) |
| 时间格式化（无时区） | [resources.py:647-670](/root/bk-monitor/bkmonitor/packages/monitor_web/datalink/resources.py#L647-L670) |
| KafkaTailResource | [metadata/resources/resources.py:2916](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L2916) |
| offset 取尾部 | [metadata/resources/resources.py:3204-3216](/root/bk-monitor/bkmonitor/metadata/resources/resources.py#L3204-L3216) |
| formatWithTimezone | [timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89) |
| getDefaultTimezone | [dayjs.ts:66-72](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/i18n/dayjs.ts#L66-L72) |

### 12.3 取证脚本

位于 `/root/bk-monitor/.debug/datalink-trend-no-data-20261117/`，纯只读：

| 脚本 | 用途 |
|---|---|
| `probe_v2.py` | 候选前缀 × 有无过滤对照；兜底放大效应 |
| `probe_v3.py` | `bk_collect_config_id` 取值分布 |
| `probe_v5.py` | 配置 22/26 关系、时间窗回放、Kafka 取样 |
| `probe_v6.py` / `probe_v7.py` | 增量补证 |
| `probe_v8.py` | 全业务 `__name__` 扫描（需线上 unify-query 可达，本地未跑通） |

### 12.4 未完成事项

- `probe_v8.py` 未在本次环境实跑：本地无法连到线上 unify-query（`unify-query.bkmonitorv3.service.consul:10205` 不可达），数据库也无线上数据。全业务扫描这一终局验证仍待在有数据的环境执行。
- D7 时区偏移量未实测（缺真实消息样本）。
- Q6 需向提单人确认截图时刻。
