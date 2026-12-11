# 性能分析报告 — K8s 列表接口（list_resources / resource_trend）

> 读者档位：开发档　模式：S1（`list_resources` 有实测 trace；`resource_trend` 与 OOM 机理、收益推算标 🟡）
> 分析对象：
> - `POST rest/v2/k8s/resources/list_resources/`（`ListK8SResources`），代表样本：`with_history=true`、`page=2`、`page_size=20`、`page_type=scrolling`、`resource_type=container`、7 天窗口、`method=sum`
> - 同源接口：`POST rest/v2/k8s/resources/resource_trend/`（`ResourceTrendResource`）
> 分析日期：2026-12-09（2026-12-11 修订：纳入 `resource_trend`、5 天 OOM 根因与双接口分治方案）　代码版本：工作区 `4adc5e62f0e`（trace 采集版本 [待补]）
> 文件位置 `.codebuddy/perf/`（`.gitignore:215` 已忽略）。**报告不含集群 / 业务标识，参数已脱敏；不得提交**

## 目录

- [一、执行摘要](#一执行摘要)
- [二、性能画像](#二性能画像)
- [三、耗时构成](#三耗时构成)
- [四、主瓶颈与归因](#四主瓶颈与归因)
- [五、优化建议](#五优化建议)
- [六、待验证清单](#六待验证清单)
- [七、验证计划](#七验证计划)
- [附录](#附录)

---

## 一、执行摘要

顶部时间窗与图表、列表共用，列头可切 `avg`/`max`/`min` 看整段聚合。问题是后端列表页的 **`list_resources` 与 `resource_trend` 都写死 `interval=60` 走整段 `range`，最后却只取末点**——7 天慢查（12.99s）和 5 天 VM 内存超限（OOM）是同一根因。

| 项 | 结论 | 证据级 |
|---|---|---|
| 主瓶颈 1（慢查 & OOM） | 查询形态：固定 `interval=60` 走整段 `range`。默认 `sum` 7 天 = 10080 步 → VM 耗时 **6.21s（47.8%）**；切 `avg/max/min` 时内层窗口扩成整段（如 `[5d:]`）叠外层 7200 步 → 平方级求值触发 **VM OOM** | 🟢 trace（`sum`）；🟡 代码可证（`avg/max/min` 与 `resource_trend`） |
| 主瓶颈 2（Python 耗时） | 40.3 万点的 Python 逐点处理，合计 **4.65s（35.8%）**：反序列化成 dict 1.41s + 图表化 3.24s | 🟢 trace 差值；点数 🟡 推算 |
| 调用面约束 | `list_resources(with_history=true)` 被**列表页、图表 TopN、告警详情页** 3 处共用，不能一刀切砍历史 | 🟡 前端源码核实 |
| 已排除 | 元数据 SQL（最慢 20.9ms）、N+1、多次下游调用、`topk`/`slimit`/`limit` 触顶 | 🟢 / 🟡 |
| 推荐方案 | **k8s 侧同步改造 `list_resources` + `resource_trend`**（取代原 O1-a）：默认 `sum` 先查末尾短窗口，够页数不扫多天、不够再按自适应步长回退补历史；`avg/max/min` 改单点 + 自适应步长；统一绕开图表格式化 | 🟡 推算 |

**方案演进说明（2026-12-11 修订）**：

| 方案 | 能解决 7 天慢查？ | 能解决 5 天 VM OOM？ | 端到端预计（7 天 `sum` 样本） | 结论 |
|---|---|---|---|---|
| 原 O1-a（`instant + [7d:1m]`） | 部分（省 Python 4.65s） | **不能**（`topk` 在外层，全集群序列仍按 `1m` 展开 10080 步） | 7.0~8.0s | **废弃** |
| **新主推：O1 双接口分治改造** | **能**（短窗口命中省去多天扫描 + 去图表化） | **能**（`sum` 常规不扫多天；回退与 `avg/max/min` 用自适应步长） | **短窗口命中 ~0.5~1.5s**；回退/聚合 ~1.5~3.5s | **主推 ★★★★★** |
| 保守兜底：O2（仅跳过图表化） | 有限（只省 3.24s） | **不能** | 9.75s | 仅作不改查询时的临时方案 |

**传输机理（源码已核实）**：10080 次求值**不是 unify-query 循环发的**，而是一次 HTTP 请求交给 VictoriaMetrics 按 `step=60s` 内部求值。unify-query 对 VM 存储走 `IsDirectQuery()` 直查分支，把整条 PromQL 原样透传（`promql.GlobalEngine` 只用于 InfluxDB / ES / Doris / BkSql）。因此**页面 PromQL 查询框跑同一条语句是忠实复现**。

---

## 二、性能画像

| 指标 | 现状 | 目标 / SLO | 基线参照 | 状态 |
|---|---|---|---|---|
| `list_resources` 单次耗时（7 天 `sum`） | 12.99s（**单样本**） | [待补] | 左侧列表（`with_history=false`）走纯 SQL，未采集 | 🟢 单样本 |
| `avg/max/min` 5 天查询 | 线上反馈触发 VM OOM | 不 OOM 且秒级返回 | — | 🟡 代码可证平方级放大 |
| `resource_trend` 单次耗时 | [待补：前端每指标列并发一次] | [待补] | 同源 `interval=60` + `range` | 🔴 |
| P50 / P95 / P99 | [待补：≥20 次同参数采样] | [待补] | — | 🔴 |
| 并发 / QPS | [待补] | — | — | 🔴 |
| 数据规模（`sum` 样本） | 10080 求值点/序列 × ≤40 序列 ≈ 40.3 万点 | — | — | 🟡 代码推算 |
| 错误率 | 7 天 `sum` trace 无错误 span | — | — | 🟢 |

**适用场景**：`with_history=true` 的列表/TopN/告警详情 + 列表指标列 `resource_trend` 在长窗口（数天级）下的查询。步数 = 窗口秒数 / 60，窗口越长越慢，`avg/max/min` 按窗口平方增长。

> ⚠️ `list_resources` 仅有 1 条 trace（`sum` 场景），无 P95、无对照组；`resource_trend` 与 5 天 OOM 尚未采集独立 trace。所有收益按占比推算，须复测确认。

---

## 三、耗时构成

7 天 `sum` 样本链路纯串行，各段直接累加（无并行段，故不用 gantt）。

| # | 链路段 | 内容 | 耗时 | 占比 | 来源 | 证据级 |
|---|---|---|---|---|---|---|
| 1 | `ListK8SResources` 自身 | 元数据 SQL、filter 拼装、结果补齐 | 0.18s | 1.4% | 12.99 − 12.81 | 🟢 |
| 2 | `GraphUnifyQueryResource` 自身 | `get_metric_info` + `data_format` + 5 个 Processor + `translate_dimensions` | 3.24s | 24.9% | 12.81 − 9.57 | 🟢 |
| 3 | `QueryDataByPromqlResource` 自身 | 请求准备 + `process_unify_query_data`（40 万 dict）+ `series_stat` | 1.41s | 10.9% | 9.57 − 8.16 | 🟢 |
| 4 | 网络与序列化 | `bkmonitorv3_web` → `unify-query` | 0.84s | 6.5% | 8.16 − 7.32 | 🟢 |
| 5 | `unify-query` 自身 | 鉴权、元数据处理、结果格式转换 | 0.90s | 6.9% | 7.32 − 6.42 | 🟢 |
| 6 | `query-ts` 编排 | 除 VM 调用外 | 0.21s | 1.6% | 6.42 − 6.21 | 🟢 |
| 7 | **`victoria-metrics-query-range`** | 其中 HTTP POST 5.36s、VM 内部 ~0.85s | **6.21s** | **47.8%** | trace span | 🟢 |
| — | 合计 | | **12.99s** | **100%** | | |

```
随数据点数线性增长的部分（第 2+3+4+5 段） = 6.39s（49.2%）
VM 求值本身（第 7 段）                    = 6.21s（47.8%）
固定开销（第 1+6 段）                      = 0.39s（3.0%）
```

> 第 2~5 段都含 40 万点带来的成本：Python dict 构造、JSON 序列化 / 反序列化、图表结构组装。点数降下来，这 6.39s 会一起塌。

---

## 四、主瓶颈与归因

```
POST rest/v2/k8s/resources/list_resources/   12.99s
└─ ResourcesViewSet → ListK8SResources                    自身 0.18s
   ├─ load_resource_meta / filter / get_from_meta SQL       ≤20.9ms   ✅ 已排除
   └─ resource.grafana.graph_unify_query                  自身 3.24s  ⛔ 瓶颈 2
      └─ UnifyQueryRawResource._perform_query
         ├─ get_metric_info（MetricListCache）             小         ✅ 已排除
         └─ api.unify_query.query_data                    自身 1.41s  ⛔ 瓶颈 2
            └─ POST → unify-query                         0.84s
               └─ POST /query/ts/promql                   0.90s
                  └─ query-ts → victoria-metrics-query-range   6.21s   ⛔ 瓶颈 1
                     └─ HTTP POST（VM 内部 ~0.85s）
```

### 瓶颈 1：写死 `interval=60` 走整段 `range`，且仅消费末点（6.21s / 47.8%，并引发 OOM）

**根因**：步长写死 60 秒，与窗口长度无关。

```287:314:bkmonitor/packages/monitor_web/k8s/core/meta.py
    def get_from_promql(self, start_time, end_time, order_by="", page_size=20, method="sum"):
        self.set_agg_method(method)
        interval = get_interval_number(start_time, end_time, interval=60)
        ...
            "type": "range",
            "slimit": 10001,
```

`get_interval_number` 只在 `interval` 不是 int（如 `"auto"`）时才自适应，传 `60` 原样返回：

```100:118:bkmonitor/packages/apm_web/utils.py
def get_interval_number(start_time, end_time, interval="auto"):
    if not interval or interval == "auto":
        ...
    return 60 if not isinstance(interval, int) else interval
```

7 天 ÷ 60 秒 = **10080 个求值点**，一路透传到 unify-query（`"step": "60s"`）。

#### 两种 `method` 下的不同爆炸形态

```214:228:bkmonitor/packages/monitor_web/k8s/core/meta.py
    def set_agg_interval(self, start_time, end_time):
        if self.method == "sum":
            # 默认sum表示当前最新值 sum ( last_over_time )
            time_passed = get_interval_number(start_time, end_time, interval=60)
        else:
            # 其余方法表示时间范围内的聚合 sum( avg_over_time ), sum (max_over_time), sum(min_over_time)
            time_passed = end_time - start_time
        agg_interval = hms_string(time_passed, upper=True)
```

1. **默认 `method="sum"`（慢查主因）**：`agg_method="last"`、`agg_interval="1m"`，生成：
   ```promql
   topk(40,
     sum by (workload_kind, workload_name, namespace, container_name, pod_name) (
       last_over_time(
         rate(container_cpu_usage_seconds_total{bcs_cluster_id="<集群>",container_name!="POD"}[1m])
       [1m:])
     )
   )
   ```
   每个求值点只看前 1 分钟，外层 `range` 跑 10080 步 → **10080 次求值**，但 `get_from_promql` 只取每条序列**最后一个非空点**（`meta.py:330-340`），同时用 `last_non_null_time == latest_point_time` 区分 `current`（当前在报）与 `historical`（历史出现过），排序时 **`current_value_lines` 永远排在 `historical_value_lines` 前面**（`meta.py:353-360`）。

2. **列头切 `avg`/`max`/`min`（5 天 OOM 主因）**：`set_agg_interval` 走 `else` 分支，`agg_interval` 变成**整个时间窗**（5 天 = `5d`、7 天 = `7d`），生成 `avg_over_time(rate(...[1m])[5d:])`；外层仍是 `type="range"` + `interval=60`（7200 步）。结果变成 **7200 步 × 每步子查询 `[5d:1m]`（7200 内部点）≈ 5000 万次求值**，且 `topk` 在最外层，VM 必须把全集群容器全部展开再聚合，直接触发 **VM 内存超限（OOM）**。

   > 这也解释了为什么原报告的 O1-a（`instant + [7d:1m]`）救不了 OOM：即便把外层压成 1 步，只要子查询分辨率仍是 `1m`，VM 仍需对全集群所有匹配容器各自展开 `7d / 1m = 10080` 个点再做 `sum by` 和 `topk`，内存峰值依然随 `容器数 × (窗口/1m)` 线性膨胀。

#### 同源接口：`resource_trend`（`ResourceTrendResource`）

`bkmonitor/packages/monitor_web/k8s/resources.py:765-944` 存在一模一样的问题：

- `get_series_with_promql`（`resources.py:922-944`）同样写死 `interval = get_interval_number(start_time, end_time, interval=60)` + `type="range"` 查整段 `start_time` 到 `end_time`；
- 返回时**只保留最后一个点**（`resources.py:849-852`）：
  ```python
  if line["datapoints"][-1][1] == max_data_point:
      datapoints = line["datapoints"][-1:]
  else:
      datapoints = []
  ```
- 前端列表页（`k8s-table-new.tsx:865, 992`）为每个指标列并发调用一次 `resource_trend`，只读 `datapoints[0][0]` 渲染单值单元格。长窗口下切 `avg/max/min` 时，多列并发更易叠加打爆 VM。

#### 调用方盘点（约束边界）

`list_resources(with_history=true)` 在前端共有 3 处业务调用方，**不能一刀切砍历史**：

| 调用方 | 源码位置 | 用途与消费字段 |
|---|---|---|
| K8s 列表页 | `monitor-pc/.../k8s-table-new/k8s-table-new.tsx:711` | 渲染分页表格，读 `items` 与 `count` |
| 图表 TopN | `monitor-pc/.../k8s-charts/k8s-charts.tsx:370` | 筛 TopN/BottomN 资源画图，只读 `items` |
| 告警详情页 | `trace/.../alarm-center/services/alarm-detail.ts:204` | 拉取关联 Workload 的 Pod 列表，只读 `items` |

#### 传输机理（已核实源码，`bkmonitor-datalink`）

这 10080 步**不是 unify-query 循环发出的**，而是**一次 HTTP 请求交给 VictoriaMetrics 内部按 step 求值**。

| 环节 | 代码位置 | 行为 |
|---|---|---|
| 入口 | `service/http/handler.go:609` `HandlerQueryPromQL` | 开 span `handler-query-promql` |
| 编排 | `service/http/query.go:1067` `queryTsWithPromEngine` | 开 span `query-ts` |
| 分支判定 | `metadata/query_params.go:115` `IsDirectQuery` | `StorageType.Existed(VictoriaMetricsStorageType)` |
| VM 直查分支 | `service/http/query.go:1016-1031` | 整条表达式走 `GetTsDbInstance`，**不经过 `promql.GlobalEngine`** |
| 下发 | `tsdb/victoriaMetrics/instance.go:699` `DirectQueryRange` | `APIType=query_range`，`Query/Start/End/Step` 一次打包 |
| HTTP | `tsdb/victoriaMetrics/instance.go:636` | **单次** `curl.Request`，仅传输失败才重试（`Attempt:2`） |

`promql.GlobalEngine`（内部引擎逐点求值）只出现在 `else` 分支，那是 InfluxDB / ES / Doris / BkSql 的路径。**VM 不走它。**

由此确认两点：
1. 在页面 PromQL 查询框跑同一条语句，与线上发给 VM 的是同一条语句，是忠实复现；
2. 子查询回看时长会被 unify-query 正确识别用于存储路由（`query/structured/query_ts.go:764` 把 `RouteSubqueryRange` 计入总窗口），因此 `[7d:<step>]` 配 instant 仍会去 VM 拉满 7 天，不会被误判成只查 1 分钟。

### 瓶颈 2：40.3 万点两次逐点遍历（4.65s，35.8%）

`topk(40)` × 10080 ≈ **403,200 点**，被完整走两遍：

1. **第一遍（第 3 段，1.41s）**：`_query_unify_query` → `process_unify_query_data`（`bkmonitor/bkmonitor/data_source/unify_query/query.py:224-250`），每个点构造成独立 Python dict（40 万个 dict）。
2. **第二遍（第 2 段，3.24s）**：`GraphUnifyQueryResource.perform_request`（`unify_query.py:1285-1315`）按折线图拼装：

| 处理步骤 | 本次是否执行 | 成本特征 |
|---|---|---|
| `data_format` | ✅ 全量 | 40 万点，每点做一次 `sorted()` 生成维度 tuple → 最贵 |
| `TimeCompareProcessor` | ✅ 轻量 | 40 万点逐条打 `time_offset` 标记 |
| `RankProcessor` | ❌ 直接返回 | `filter_dict.rank` 为空 |
| `AddNullDataProcessor` | ✅ 全量 | 40 序列 × 10080 时间戳 = 40 万次补点遍历 |
| `HeatMapProcessor` | ❌ 直接返回 | `format != heatmap` |
| `QueryTypeProcessor` | ❌ 直接返回 | `type != instant` |
| `translate_dimensions` | ✅ 全量 | 40 万行逐个查字段，但映射集为空 |

**根因是设计选型**：列表与单元格单值接口复用了折线图接口 `GraphUnifyQueryResource`，付了全套图表渲染代价。

### 已排除项

| 项 | 结论 | 依据 |
|---|---|---|
| 元数据 SQL | 最慢 20.9ms，占 0.16% | 🟢 trace |
| N+1 / 循环内查库 | 无 | 🟡 代码走读 |
| `topk` 规模 | 已是 `topk(40)` | 🟡 代码 |
| `slimit=10001` / `limit=500000` | 均未触顶（输出 ≤40 序列、≤10080 点） | 🟡 代码 |
| 重复下游调用 | `list_resources` 只有 1 次 `graph_unify_query`；`series_num` 为 None，未触发二次 topk | 🟡 代码 |
| scrolling 分页换算 | 只在 `with_history=false` 分支生效，本请求不走 | 🟢 代码 |
| 联邦集群判定 | `supports_federated_charts` 只改元数据 SQL 条件，不改 PromQL | 🟡 代码 |

---

## 五、优化建议

> 主推方案 **O1** 覆盖 `list_resources` 与 `resource_trend` 两个接口，同时解决 7 天慢查与 5 天 VM OOM，并替代原报告中的 O1-a。O1 与 O2 作用于同一批数据，**收益不可相加**。

### 五·一 技术优化（不改核心功能语义）

#### O1（主推）— 双接口按 `method` 分治 + 自适应步长 + 轻量取数通道 ★★★★★

**一句话**：默认 `sum` 先查末尾短窗口（够页数不扫多天，不够再按自适应步长回退补历史），`avg/max/min` 改单点 + 自适应步长，且双接口统一绕开图表格式化；省掉多天逐分钟求值（解决慢查与 VM OOM）及 40 万点 Python 图表化。

拆成三个协同子项，在 k8s 侧一并落地：

##### O1-1：默认 `method="sum"` — 末尾短窗口优先 + 不足回退

| 接口 | 改造逻辑 | 等价性依据 |
|---|---|---|
| `list_resources` | ① 先查 `[max(start_time, end_time - W), end_time]`（建议 `W = 5m~10m`，`interval=60` 或单点），覆盖采集周期与上报抖动；<br>② 统计末尾有效点集合 `current_value_lines`：**若 `len(current_value_lines) >= page_count`，直接返回，不扫多天**；<br>③ 若不足 `page_count`（如历史时间窗末尾容器已销毁或活跃数不足），按**自适应步长**对 `[start_time, end_time]` 做一次回退查询补齐历史资源并去重合并。 | `get_from_promql` 原本排序就是 **`current_value_lines` 恒排在 `historical_value_lines` 前面**（`meta.py:353-360`）。只要当前活跃数够 `page_count`，历史资源本来就排不进前 `page_count` 条，返回 `items` 与顺序等价。 |
| `resource_trend` | 直接只查末尾短窗口 `[max(start_time, end_time - W), end_time]`（或直接单点查询），**无需回退扫历史**。 | `resources.py:849-852` 原本就只保留时间戳等于 `max_data_point` 的末点，其余历史序列均返回 `[]`。 |

- **预期效果（7 天 `sum` 样本）**：常规命中短窗口时，VM 求值从 10080 步降到 **5~10 步**（或 1 步），返回点数从 ~40.3 万降到 **≤400**（或 40），端到端 **12.99s → 约 0.5~1.5s**（受限于固定开销 0.39s + 单次短窗 VM 查询，复测确认）；触发回退时按自适应步长走，端到端 **约 1.5~3.5s**，且不触发 VM OOM。

##### O1-2：`method` 为 `avg` / `max` / `min`（及 `count`）— 单点查询 + 自适应步长

> **落地口径修正**：最终实现中 `count` 不走 `instant` 单点——其 `agg_interval` 恒为空、模板本身即为瞬时计数，与 `sum` 同走末尾短尾窗 `range` 路径即可，无需单点。以设计文档（`k8s-list-resources-o1-design-20261211`）为准。

- **改什么 → 省掉什么**：
  1. `list_resources` 与 `resource_trend` 对 `avg`/`max`/`min`（以及 `count`）改走**单点查询（`instant`）**，消除外层 7200~10080 步 range 重复求值；
  2. 为 k8s 侧定义独立的**平滑自适应步长阶梯**（不直接用 `apm_web` 的 `auto`），例如：
     - `≤1h → 1m`、`≤6h → 5m`、`≤24h → 15m`、`≤72h → 30m`、`≤7d → 1h`、`>7d → 2h`（上线前按实测微调）；
  3. 表达式里**显式写入子查询步长**，且内层 `rate` / `increase` 窗口随步长对齐，例如 `avg_over_time(rate(m[1h])[7d:1h])`；
  4. `tpl_prom_with_nothing` 对内存等**原始 gauge 指标**去掉子查询冒号，直接写 `avg_over_time(metric{...}[7d])`（仅 `pod_memory_usage` 这类复合表达式保留子查询），VM 不展开网格、内存更低、结果更准。
- **预期效果**：5 天 `avg/max/min` 从 `7200 × 7200 ≈ 5000 万` 步压到 `1 × ~120~240` 步，**消除 VM OOM**，端到端预计 **1.5~3.5s**（复测确认）。
- **功能等价性**：整段聚合语义保留；长窗口下 `rate` 窗口随步长平滑，避免 `rate([1m])[7d:1h]` 抽样失真，但极短秒级毛刺会被窗口平滑（`max` 略低于 1m 粒度，属防 OOM 的必要工程口径）。

##### O1-3：统一轻量取数通道（绕开 `GraphUnifyQueryResource` 图表化）

- **改什么 → 省掉什么**：`list_resources` 与 `resource_trend` 抽取共享的轻量 PromQL 取数函数，直接调用 `UnifyQuery` / `api.unify_query.query_data_by_promql`（支持 `instant=True`），跳过 `data_format` + 5 个 Processor + `translate_dimensions` + 40 万 dict 展开。
- **预期效果**：直接消除第 2、3 段 Python 侧的 **4.65s** 开销，并避开 `QueryTypeProcessor` 对 instant 的两个破坏性副作用。

##### 落地必避的 6 个代码坑（逐条核对清单）

| # | 坑点 | 源码位置 | 处理要求 |
|---|---|---|---|
| 1 | 省略子查询分辨率 `[5d:]` 仍按 `1m` 展开导致 OOM | `meta.py` 约 20 处 `[{self.agg_interval}:]` + 4 处写死 `[1m:]`（865/921/1165/1222） | 全部显式写成 `[{self.agg_interval}:{step}]`；4 处容量比表达式与 `method="count"` 一并检查 |
| 2 | 步长拉大但 `rate(...[1m])` 未同步 | `meta.py` 各 `tpl_prom_with_rate` 与 `cfs_throttled_ratio` | 内层 `rate`/`increase` 窗口与子查询步长对齐；裸 gauge（`tpl_prom_with_nothing`）去掉冒号直接 `[7d]` |
| 3 | `apm_web` 的 `interval="auto"` 阶梯过粗 | `bkmonitor/packages/apm_web/utils.py:100-118` | `>72h` 直接跳 `1d`（7 天仅 7 点），**不要复用**，k8s 侧单独定平滑阶梯 |
| 4 | `GraphUnifyQueryResource(type="instant")` 截断窗口并抹平时间戳 | `unify_query.py:484`（`start_time` 截成 `end_time - 5*interval`）、`unify_query.py:501`（时刻改写成 `end_time`） | **不要走 `GraphUnifyQueryResource` 的 instant**；若需区分历史/当前，通过轻量通道或 `tlast_over_time` 透传真实末次上报时刻 |
| 5 | 短窗口“够不够页数”误判 | `meta.py:326-360` | 宽度取 **5m~10m** 防上报抖动；必须按 **`len(current_value_lines) >= page_count`** 判够数，不能用总返回条数（否则刚停报资源凑够数会挤掉更早的高值历史资源） |
| 6 | 短窗口命中时 `total_count` 轻微变化 | `resources.py:714-715` | `count` 原由 `meta_resource_list \| promql_history` 得出；不回退时已销毁的历史资源不计入 `count`。图表 TopN 和告警详情页只读 `items` 不受影响；列表页翻页时现网 `count` 本就会随 `topk(page_count)` 变化，影响有限但需知会确认 |

> **历史方案说明（原 O1-a 已废弃）**：原报告中的 O1-a（`instant + [7d:1m]`）能省 Python 侧 ~5s，但因为 `topk` 在最外层、子查询仍按 `1m` 展开全集群容器，**无法解决 5 天 VM OOM**，现由上述 O1 方案取代。

#### O2（保守兜底）— 仅跳过图表格式化，不动查询形态 ★★★☆☆

**改什么 → 省掉什么**：保留现有 range 查询，仅让 `list_resources` / `resource_trend` 跳过 `data_format` + Processor + `translate_dimensions`。

- **预期效果**：7 天 `sum` 端到端 **12.99s → 9.75s**（省 3.24s；连同反序列化绕开可到 ~8.3s）。
- **局限**：**不解决 VM 慢查（6.21s 不动）和 5 天 VM OOM**。若落地 O1，本项已包含在 O1-3 内，无独立叠加收益。

#### O3（锦上添花）— 翻页复用同一条查询 ★★★☆☆

**改什么 → 省掉什么**：`topk(page × page_size)` 导致第 1/2/3 页查的是同一条曲线。按“除 `page` 外全部参数”做短 TTL（≤60s）缓存，翻页直接命中。

- **预期效果**：翻页耗时降到毫秒级；整体收益取决于翻页占比 [待补]。
- **风险**：数据陈旧 ≤60s，需确认可接受。

**不要做**：为这两个接口加索引或改表 —— SQL 只占 0.16%。

### 五·二 产品侧调整（需产品决策）

> ⚠️ 以下两项**未经产品分析**，不作为决策依据。由于顶部时间窗与图表/列表共用，且 `list_resources(with_history=true)` 被 3 处业务复用，**不建议一刀切砍掉历史数据或强制缩小默认时间窗**。

- **待确认项 1（`total_count` 语义）**：O1-1 命中短窗口不回退时，列表页 `count` 不再包含已销毁的历史资源（`items` 与顺序不变），需确认列表页总数展示可接受。
- **待确认项 2（长窗口聚合粒度）**：`avg/max/min` 在 5~7 天窗口下按自适应步长（如 30m/1h）聚合，尖峰会被平滑，需确认产品侧可接受该精度口径。

### 改前 → 改后（链路对照）

```
改前 — 7 天 sum（12.99s）
  app 0.18s │ 图表化 3.24s │ 反序列化 1.41s │ 网络 0.84s │ uq 0.90s │ query-ts 0.21s │ VM 6.21s
             └── 40.3 万点全程搬运 ──────────┘             └─ 10080 次求值 ─┘

改前 — 5 天 avg/max/min（VM OOM）
  外层 7200 步 range × 内层 [5d:1m]（7200 内部点）≈ 5000 万次求值 → VM 内存超限

O1 落地 — 7 天 sum（常规命中短窗口，预计 ~0.5~1.5s）
  app 0.18s │ 轻量取数 <0.05s │ 网络/uq ~0.2s │ VM 5~10 步短窗 ~0.2~0.8s
              （跳过多天扫描与图表化，前 page_count 条与改前等价）

O1 落地 — 7 天 sum（不足页数触发回退，预计 ~1.5~3.5s）
  短窗探测 + 自适应步长回退（~168 步，输出 ≤40 点）+ 轻量取数

O1 落地 — 5 天 avg/max/min（单点 + 自适应步长，预计 ~1.5~3.5s，消除 OOM）
  app 0.18s │ 轻量取数 <0.05s │ 网络/uq ~0.3s │ VM 单点 × 自适应步长（~120~240 内部点）

仅做 O2（不改查询，9.75s，不解 OOM）
  app 0.18s │ 图表化 ~0.05s │ 反序列化 1.41s │ 网络 0.84s │ uq 0.90s │ query-ts 0.21s │ VM 6.21s
```

---

## 六、待验证清单

| # | 假设 / 风险 | 为何未证实 | 怎么验证 |
|---|---|---|---|
| H-1 | `get_metric_info`（MetricListCache）占比可忽略 | 无独立 span | 查 trace SQL span 或临时计时 |
| H-2 | 实际点数 ≈ 40 × 10080 = 40.3 万（或并集更大） | 按代码推算，未数真实返回 | 打点 `len(points)`、`len(series)` |
| H-3 | 12.99s 是常态还是偶发尖峰 | 只有 1 条 trace | ≥20 次同参数采样取 P50/P95 |
| H-4 | 短窗口 `W = 5m` vs `10m` 能否覆盖采集延迟、且常规请求命中率高 | 未统计线上活跃容器数分布 | 在目标集群实测 5m / 10m 窗口返回活跃数与 `len(current)` |
| H-5 | `avg/max/min` 改单点 + 自适应步长（如 `[5d:30m]` / `[7d:1h]`）在 5~7 天大集群下 VM 内存安全、不 OOM | 未在 VM 侧实测峰值内存 | 在大集群跑单点 `avg_over_time(rate(...[30m])[5d:30m])` 观测耗时与 VM 内存 |
| H-6 | `tlast_over_time`（如需）及直接走 `query_data_by_promql(instant=True)` 的契约兼容性 | 只读了 bkmonitor 与 datalink 代码 | 实发一条测试 PromQL 校验返回结构与时间戳 |
| H-7 | 4 处写死 `[1m:]` 的容量比表达式与 `pod_memory_usage` 复合表达式在单点 + 自适应步长下结果正确 | 仅静态扫描发现 | 逐指标构造单测与实测对比 |
| H-8 | `topk` 在 range 下返回的是并集，且本次并集大小 | 未数实际返回序列 | 页面跑基线语句看返回序列总数 |
| H-9 | VM 耗时与内存随步长放宽近似线性下降 | 未实测 | 同语句只改步长（1m / 5m / 30m / 1h）对比耗时 |

---

## 七、验证计划

### 7.1 页面实测（开发/排查自助，最快）

在 PromQL 查询页对比以下 4 条语句，记录**耗时 / 返回序列数与点数 / top40 名单**：

| 编号 | 目的 | 语句形态 | 查询类型 | 必填参数 |
|---|---|---|---|---|
| A（基线 `sum`） | 复现 7 天慢查与并集规模 | `topk(40, sum by(...) (last_over_time(rate(...[1m])[1m:])))` | **range** | 7 天 + **step=60s** |
| B（O1-1 短窗口） | 验证短窗口命中速度与 top40 等价性 | 同上，仅把查询范围改为 `[end_time - 10m, end_time]` | **range**（或 instant） | 末尾 10m + step=60s |
| C（O1-1 回退 / `sum` 粗粒度） | 验证回退路径速度与名单差异 | `topk(40, sum by(...) (last_over_time(rate(...[1h])[7d:1h])))` | **instant** | 时刻 = `end_time` |
| D（O1-2 聚合防 OOM） | 验证 5~7 天 `avg/max/min` 速度与内存安全 | `topk(40, sum by(...) (avg_over_time(rate(...[30m])[5d:30m])))` | **instant** | 时刻 = `end_time` |

> ⚠️ **C / D 必须用 instant**。`[5d:*]` / `[7d:*]` 配 range + 60s step 会再次触发平方级爆炸与 OOM。

**核心判据**：
- **A vs B**：当 B 的 `current` 容器数 ≥ 40 时，B 的 top40 名单与值应与 A 最后一个时间点的 top40 **逐条一致**，且耗时从秒级降到百毫秒~1 秒级；
- **A 返回序列总数**：确认 7 天并集是否大于 40，评估翻页与历史补位频率；
- **D（5 天 `avg`）**：不再 OOM，且耗时落入 1~3 秒级。

### 7.2 代码验证（落地后）

| 验证项 | 怎么测 | 判据 | 前置条件 |
|---|---|---|---|
| `list_resources`（`sum` 命中短窗） | 同参数（7 天、`page=2`、`page_size=20`）改前改后对比 | 前 40 条 `items` 标识与顺序逐条一致；P95 ≤1.5s | 可复现环境 |
| `list_resources`（`sum` 触发回退） | 选已销毁资源的旧时间窗（末尾活跃数 < `page_count`） | 正确触发回退并补齐历史资源，不漏不重 | 同上 |
| `list_resources` & `resource_trend`（`avg/max/min`） | 5 天 / 7 天窗口切 `avg`/`max`/`min` 并发请求列表 + 全部指标列 | 无 VM OOM，P95 ≤3.5s；`resource_trend` 仅返回单值且与列表排序一致 | 同上 |
| 三处调用方回归 | 列表页、图表 TopN、告警详情页分别走查 | 列表排序/翻页、图表 TopN 筛选、告警关联 Pod 展示均正常 | 同上 |
| 特殊指标与边界 | 内存（gauge、`pod_memory_usage`）、4 处容量比、`cfs_throttled_ratio`、`method="count"` | PromQL 合法无语法错，返回值与单位正确 | 单测 + 实测 |
| 分页一致性 | `page=1..3` 各跑一次 | 三页合并去重后无重复、无遗漏 | 可复现环境 |

**验证三要素**：同负载、同数据量、同观测窗口，三者不齐的对比不成立。

---

## 附录

### 证据来源

- 分布式 trace 两张（火焰图 + 瀑布图）：7 天 `sum` 唯一实测数据源；采集版本与时间 [待补]
- 代码走读（bk-monitor 后端）：`bkmonitor/packages/monitor_web/k8s/resources.py`（`ListK8SResources`、`ResourceTrendResource`）、`bkmonitor/packages/monitor_web/k8s/core/meta.py`、`bkmonitor/packages/monitor_web/grafana/resources/unify_query.py`、`bkmonitor/bkmonitor/data_source/unify_query/query.py`、`bkmonitor/packages/apm_web/utils.py`、`bkmonitor/config/default.py`
- 代码走读（bk-monitor 前端调用面）：`k8s-table-new.tsx`、`k8s-charts.tsx`、`alarm-detail.ts`
- 代码走读（bkmonitor-datalink 传输机理）：`pkg/unify-query/service/http/handler.go`、`service/http/query.go`、`metadata/query_params.go`、`tsdb/victoriaMetrics/instance.go`、`query/structured/query_ts.go`

### 关键数字回对

| 数字 | 来源 | 校验 |
|---|---|---|
| 12.99 / 12.81 / 9.57 / 8.16 / 7.32 / 6.42 / 6.21 / 5.36 | trace span | 逐段相减，七段相加 = 12.99 ✓ |
| 10080 | (end_time − start_time)/60 = 604800/60 | ✓ |
| 40.3 万 | 40 × 10080 | ✓ |
| 4.65s | 3.24 + 1.41 | ✓ |
| 6.39s | 3.24 + 1.41 + 0.84 + 0.90（第 2~5 段） | ✓ |
| 9.75s | 12.99 − 3.24 | ✓ |
| ~5000 万步（5 天 `avg/max/min`） | 7200 × 7200（`5d / 1m = 7200`） | 51,840,000 ✓ |

### 待补数据

- [ ] P50 / P95 / P99（≥20 次采样）
- [ ] `resource_trend` 单次与并发实测 trace
- [ ] trace 对应版本与采集时间
- [ ] `get_metric_info` 实际耗时
- [ ] 实际返回点数与 7 天 `topk` 并集序列数
- [ ] 5 天 `avg/max/min` 改单点 + 自适应步长后的 VM 内存与耗时实测
- [ ] 翻页请求占比（决定 O3 收益）

### 探针记录

未执行。本地 Django 环境初始化失败（`ModuleNotFoundError: No module named 'bkcrypto'`），无法 import 业务代码做外部复现。所有收益均为按 trace 占比与查询复杂度推算，标 🟡。

### 交付自查

第 5 轮通过（2026-12-11）。本轮更新：纳入同源接口 `resource_trend` 与 5 天 `avg/max/min` 平方级求值触发 VM OOM 的根因；废弃原 O1-a（无法防 OOM），替换为「默认 `sum` 短窗口优先+回退、`avg/max/min` 单点+自适应步长、双接口统一轻量取数通道」的新主推方案 O1，并补充 3 处调用方盘点与落地必避的 6 个代码坑；同步更新对照树、待验证清单与验证计划。核对项：目录锚点完整、摘要与耗时表/对照树数字一致、🟢🟡🔴 未混用、收益未跨项相加、无未标注来源的数字、无真实业务标识。
