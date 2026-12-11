# 技术方案设计 — K8s 列表与指标单值查询优化（O1 双接口分治方案）

> 关联分析报告：`.codebuddy/perf/k8s-list-resources-20261209.md`
> 适用接口：
> - `POST rest/v2/k8s/resources/list_resources/`（`ListK8SResources`）
> - `POST rest/v2/k8s/resources/resource_trend/`（`ResourceTrendResource`）
> 文档日期：2026-12-11（评审修订：修正回退合并口径、补齐 `K8sOverviewResource` 鉴权/`match`/两阶段状态重置、移除 `slimit` 死参数与两步发布回滚策略；实现对齐修订：函数名、`count` 走短窗、`instant` 的 `start` 口径、转换层不做末点过滤）　基线代码版本：工作区 `4adc5e62f0e`
> 文档位置：`.codebuddy/perf/`（`.gitignore` 已忽略；文档不含任何真实业务、集群标识与线上数据）

## 目录

- [一、背景、问题与设计目标](#一背景问题与设计目标)
- [二、总体方案与路由策略](#二总体方案与路由策略)
- [三、详细设计](#三详细设计)
  - [3.1 K8s 独立自适应步长与短窗口规则](#31-k8s-独立自适应步长与短窗口规则)
  - [3.2 PromQL 模板与特殊指标改造](#32-promql-模板与特殊指标改造)
  - [3.3 list_resources 两阶段查询设计](#33-list_resources-两阶段查询设计)
  - [3.4 resource_trend 查询改造设计](#34-resource_trend-查询改造设计)
  - [3.5 统一轻量取数通道（绕开图表格式化）](#35-统一轻量取数通道绕开图表格式化)
- [四、改动清单与影响面分析](#四改动清单与影响面分析)
- [五、边界场景、风险与降级策略](#五边界场景风险与降级策略)
- [六、测试与验收方案](#六测试与验收方案)
- [七、分阶段实施计划](#七分阶段实施计划)

---

## 一、背景、问题与设计目标

### 1.1 现状问题

K8s 监控页顶部时间范围由图表与表格共享，列头支持在默认 `sum`（最新值）与 `avg`/`max`/`min`（整段聚合）之间切换。当前后端实现中，`list_resources` 与 `resource_trend` 两个同源接口均存在「查询粒度与消费方式严重错配」的问题：

| 现象 | 触发场景 | 根因定位 |
|---|---|---|
| **7 天慢查（12.99s）与 5 天 VM 内存超限（OOM）** | `list_resources(with_history=true, method="sum")` 与 `resource_trend(method="sum")` 长窗口查询（昨天线上反馈的 5 天 OOM 实际即由默认 `sum` 触发） | `meta.py:292` 与 `resources.py:923` 均写死 `interval=60` + `type="range"`，5~7 天产生 **7200~10080 步**求值，且 `topk` 在最外层导致 VM 必须全集群序列展开；7 天样本中 VM 耗时 **6.21s（47.8%）**、Python 反序列化 + `GraphUnifyQueryResource` 图表化耗时 **4.65s（35.8%）**，大集群 5 天直接触发 VM OOM，而业务最终只取每条序列**最后一个非空点**。 |
| **聚合切换下的平方级 OOM 风险** | 切列头 `avg`/`max`/`min` 查 5~7 天（列表 + 多列并发 `resource_trend`） | `set_agg_interval`（`meta.py:224-228`）在非 `sum` 时将 `agg_interval` 设为整段窗口（如 `5d`），拼出 `avg_over_time(rate(...[1m])[5d:])`；外层仍是 `interval=60` 的 `range`（7200 步），触发 **7200 × 7200 ≈ 5000 万次**平方级求值，并发下进一步打爆 VM 内存。本方案（O1）同步消除默认 `sum` 与 `avg/max/min` 两类 OOM 风险。 |

### 1.2 核心约束（为何必须采用 O1 分治方案）

1. **不能一刀切砍历史数据**：`list_resources(with_history=true)` 被前端 3 处业务共用，均依赖历史已上报资源的召回能力：
   - K8s 列表页：`bkmonitor/webpack/src/monitor-pc/pages/monitor-k8s/components/k8s-table-new/k8s-table-new.tsx:711`（读 `items`、`count`）
   - 图表 TopN：`bkmonitor/webpack/src/monitor-pc/pages/monitor-k8s/components/k8s-charts/k8s-charts.tsx:370`（只读 `items`）
   - 告警详情页：`bkmonitor/webpack/src/trace/pages/alarm-center/services/alarm-detail.ts:204`（只读 `items`）
2. **不能只改外层 `instant` 而不放宽子查询步长**：即使把外层 `range` 改为 `instant`，`avg_over_time(rate(...[1m])[5d:1m])` 在 VM 内仍需按 `1m` 展开全集群所有容器 7200 个内部点后再 `sum by` / `topk`，**无法消除 5 天 VM OOM**。
3. **不能复用 `GraphUnifyQueryResource(type="instant")`**：`QueryTypeProcessor.process_params`（`unify_query.py:484`）会把 `start_time` 截成 `end_time - 5 * interval`，且 `process_formatted_data`（`unify_query.py:494-501`）会把所有点的时间戳覆写为 `end_time`，破坏历史/当前判定语义，且仍承担不必要的图表格式化开销。

### 1.3 设计目标与非目标

| 维度 | 目标 |
|---|---|
| **性能目标（7 天 `sum`）** | 常规命中短窗口时端到端从 12.99s 降至 **0.5~1.5s**；触发历史回退时控制在 **1.5~3.5s** |
| **稳定性目标（5~7 天 `avg/max/min`）** | 消除平方级求值与全集群 `1m` 子查询展开，**彻底解决 VM OOM**，单次耗时控制在 **1.5~3.5s** |
| **语义一致性** | 保持前端接口入参/出参契约不变；`sum` 命中短窗时返回 `items` 与排序与改前**完全等价**；`avg/max/min` 保留整段聚合语义 |
| **非目标（本次不做）** | 不改前端接口协议；不改元数据 SQL / 表索引（SQL 仅占 0.16%）；不改造 `get_pod_resource_relation`（`resources.py:375`，固定 1h 查关联关系，非长窗瓶颈）；不引入翻页跨请求缓存（O3 作为独立后续项） |

---

## 二、总体方案与路由策略

O1 方案由 **3 个协同子模块** 组成，统一落地在 k8s 后端与 `unify_query` API 契约层：

1. **O1-1（默认 `sum` 短窗口优先 + 自适应步长回退）**：利用 `current_value_lines` 恒排在 `historical_value_lines` 前面的既有排序规则，先查末尾短窗口（默认 10 分钟）；活跃资源数满足 `page_count` 则直接返回、不扫多天，不足时才按自适应步长回退补历史；`resource_trend` 因仅消费末点，永远只查末尾短窗口、无需回退。
2. **O1-2（`avg`/`max`/`min` 单点查询 + 自适应步长 + PromQL 对齐）**：外层改为 `instant=True` 单点求值；k8s 侧维护独立的平滑自适应步长阶梯；所有子查询显式写入 `[{agg_interval}:{step}]` 且内层 `rate`/`increase` 窗口同步放大；纯裸 gauge 指标去掉子查询冒号直接走向量区间 `[{agg_interval}]`。`count` 不参与单点：其 `agg_interval` 为空、模板本身即瞬时计数，与 `sum` 同走短尾窗路径。
3. **O1-3（统一轻量取数通道）**：补齐 `QueryDataByPromqlResource` 对 `instant`、`not_time_align` 参数的透传（作为前置门禁，避免 DRF 静默丢弃），k8s 双接口通过共享函数直接调用 `api.unify_query.query_data_by_promql`（透传 `match` cookies 过滤）并做极简 `series` 映射，绕开 `GraphUnifyQueryResource`（消除 4.65s Python 开销与 `QueryTypeProcessor` 副作用）；同时将 `ResourceTrendResource` 改继承 `K8sOverviewResource`（`ApiAuthResource` 子类）补齐 token 鉴权与 overview 分享边界。

### 2.1 查询策略路由矩阵

| 接口 | `method` | 窗口条件 | 查询阶段 | 查询类型 | 查询区间 | 步长 / 窗口 | 预计 VM 步数（7 天样本） |
|---|---|---|---|---|---|---|---|
| `list_resources` | `sum` | 任意 | **阶段 1：末尾短窗探测** | `range` | `[max(start, end - W), end]`（默认 `W=600s`） | `step=60s`，`agg_interval=1m`，`rate=1m` | **≤ 10 步**（常规直接返回） |
| `list_resources` | `sum` | 短窗 `len(current) < page_count` 且 `start < end - W` | **阶段 2：历史回退补齐** | `range` | `[start, end]` | `step=adaptive_step`，`agg_interval=adaptive_step`，`rate=adaptive_step` | **≤ 168 步**（7 天用 `1h`） |
| `list_resources` | `avg` / `max` / `min` | 任意 | 单阶段 | **`instant`** | `[start, end]`（unify-query 取 `end` 为求值时刻） | `agg_interval=hms(end-start)`，子查询步长与 `rate` = `adaptive_step` | **1 步 × ≤168 内部点**（裸 gauge 无网格展开） |
| `list_resources` | `count` | 任意 | **阶段 1：末尾短窗探测** | `range` | `[max(start, end - W), end]`（`W=600s`） | `step=60s`，`agg_interval=""`，`rate=1m` | **≤ 10 步** |
| `list_resources` | `count` | 短窗 `len(current) < page_count` 且 `start < end - W` | **阶段 2：历史回退补齐** | `range` | `[start, end]` | `step=adaptive_step`，`agg_interval=""`，`rate=1m` | **≤ 168 步**（7 天用 `1h`） |
| `resource_trend` | `sum` | 任意 | 单阶段（不回退） | `range` | `[max(start, end - W), end]`（`W=600s`） | `step=60s`，`agg_interval=1m`，`rate=1m` | **≤ 10 步** |
| `resource_trend` | `avg` / `max` / `min` | 任意 | 单阶段 | **`instant`** | `[start, end]`（unify-query 取 `end` 为求值时刻） | `agg_interval=hms(end-start)`，子查询步长与 `rate` = `adaptive_step` | **1 步 × ≤168 内部点** |
| `resource_trend` | `count` | 任意 | 单阶段（不回退） | `range` | `[max(start, end - W), end]`（`W=600s`） | `step=60s`，`agg_interval=""`，`rate=1m` | **≤ 10 步** |

### 2.2 端到端执行流

```text
[1] list_resources(with_history=true)
     │
     ├─ method == "sum"
     │    ├─ 阶段1: 轻量通道 range 查末尾短窗 [max(start, end-600), end], step=60s
     │    ├─ 提取 current_value_lines（最后非空点时间戳 == latest_point_time）
     │    ├─ len(current_value_lines) >= page_count 或 start >= end - 600 ？
     │    │     ├─ YES ──▶ 直接排序截断并返回（不扫多天，预计 ~0.5~1.5s）
     │    │     └─ NO  ──▶ 阶段2: 轻量通道 range 查 [start, end], step=adaptive_step
     │    │                 ├─ 合并阶段1的 current_value_lines（保留 1m 精确值）
     │    │                 ├─ 与阶段2补齐的历史序列按资源键去重
     │    │                 └─ 按 current 优先 + historical 次级排序返回（预计 ~1.5~3.5s）
     │    └─ 仍不足 page_count 时沿用原有逻辑从 DB meta_resource_list 补齐
     │
     ├─ method in {"avg", "max", "min"}
     │    └─ 轻量通道 instant 查 end_time, agg_interval=hms(end-start), step=adaptive_step
     │         └─ 单点值直接排序返回（消除 5000 万步平方放大，预计 ~1.5~3.5s）
     │
     └─ method == "count"
          └─ 轻量通道 instant 查 end_time, agg_interval=""

[2] resource_trend
     │
     ├─ method == "sum"
     │    └─ 轻量通道 range 查末尾短窗 [max(start, end-600), end], step=60s（不回退）
     │         └─ 保留末点 == max_data_point 的最后一个非空点
     │
     └─ method in {"avg", "max", "min", "count"}
          └─ 轻量通道 instant 查 end_time（avg/max/min 用 adaptive_step 整段聚合）
               └─ 直接取单点返回值
```

---

## 三、详细设计

### 3.1 K8s 独立自适应步长与短窗口规则

#### 为什么不能复用 `apm_web.utils.get_interval_number`

`bkmonitor/packages/apm_web/utils.py:100-118` 中 `get_interval_number(..., interval="auto")` 的阶梯在 `> 72h` 时直接跳至 `86400s`（`1d`），7 天仅有 7 个采样桶，对于 K8s 列表聚合与历史补位过于粗糙；而传 `interval=60` 时则直接返回 `60`，毫无自适应能力。因此必须在 k8s 模块内独立定义平滑阶梯函数。

#### 新增辅助函数（位置：`bkmonitor/packages/monitor_web/k8s/core/promql_query.py`）

```python
K8S_SHORT_WINDOW_SECONDS = 600  # 10 分钟：覆盖 1m 采集周期、上报延迟及 1~2 周期抖动
K8S_BASE_STEP_SECONDS = 60

# (窗口时长上限秒数, 步长秒数) —— 保证任意常见窗口内步数稳定在 60 ~ 168 之间
K8S_ADAPTIVE_STEP_LADDER: tuple[tuple[int, int], ...] = (
    (1 * 3600, 60),         # ≤ 1h   -> 1m  (≤ 60 步)
    (6 * 3600, 300),        # ≤ 6h   -> 5m  (≤ 72 步)
    (24 * 3600, 900),       # ≤ 24h  -> 15m (≤ 96 步)
    (72 * 3600, 1800),      # ≤ 72h  -> 30m (≤ 144 步)
    (7 * 86400, 3600),      # ≤ 7d   -> 1h  (≤ 168 步)
    (14 * 86400, 7200),     # ≤ 14d  -> 2h  (≤ 168 步)
    (30 * 86400, 14400),    # ≤ 30d  -> 4h  (≤ 180 步)
)
K8S_MAX_STEP_SECONDS = 21600  # > 30d -> 6h（防超长窗口步数失控）


def get_k8s_adaptive_step(start_time: int, end_time: int) -> int:
    duration = max(int(end_time) - int(start_time), K8S_BASE_STEP_SECONDS)
    for max_duration, step in K8S_ADAPTIVE_STEP_LADDER:
        if duration <= max_duration:
            return step
    return K8S_MAX_STEP_SECONDS


def get_k8s_short_window(start_time: int, end_time: int, window_seconds: int = K8S_SHORT_WINDOW_SECONDS) -> tuple[int, int]:
    """返回末尾短窗口 [short_start, end_time]，不超过调用方原始 start_time。"""
    short_start = max(int(start_time), int(end_time) - window_seconds)
    return short_start, int(end_time)
```

#### 步长约束与校验

- **5 天样本（432,000s）**：命中 `≤ 7d → 1h`（或如需更细，可将 `≤ 5d` 设为 `30m` = 240 步；两种档位均将求值次数从 **5000 万步压至 120~240 步**，降幅 5 个数量级，待 H-5 实测 VM 峰值内存后微调阈值）。
- **步长与 `rate` / `increase` 窗口对齐**：当子查询步长放大为 `step`（如 `1h`）时，内层 `rate(metric[1m])[7d:1h]` 每小时仅抽样 1 分钟，会导致 98.3% 的时间区间被跳过造成统计失真。因此必须同步将内层 `rate` / `increase` 窗口设为 `rate_interval = max(step, 60s)`（即 `1h` 步长配 `rate(...[1h])`）。
- **下界保护**：当 `end_time - start_time < 60` 时，兜底 `duration = 60`、`step = 60`，防止出现 `0s` 导致 PromQL 语法错误。

---

### 3.2 PromQL 模板与特殊指标改造

#### 3.2.1 `K8sResourceMeta` 状态扩展（`bkmonitor/packages/monitor_web/k8s/core/meta.py`）

在 `K8sResourceMeta` 上引入受控的步长与窗口属性，取代当前所有模板里写死的 `[1m]` 和省略步长的 `[{self.agg_interval}:]`：

```python
class K8sResourceMeta:
    def __init__(self, bk_biz_id, bcs_cluster_id):
        ...
        self.agg_interval = ""
        self.agg_step = "1m"        # 子查询步长（如 "1m" / "30m" / "1h"）
        self.rate_interval = "1m"   # rate/increase 内层窗口，与 agg_step 对齐
        self.set_agg_method()

    def set_agg_interval(self, start_time, end_time, step_seconds: int | None = None):
        """设置时间聚合窗口、子查询步长与 rate 窗口。"""
        if self.method == "count":
            self.agg_interval = ""
            self.agg_step = "1m"
            self.rate_interval = "1m"
            return

        if step_seconds is None:
            step_seconds = K8S_BASE_STEP_SECONDS if self.method == "sum" else get_k8s_adaptive_step(start_time, end_time)

        step_str = hms_string(step_seconds, upper=True)
        self.agg_step = step_str
        self.rate_interval = step_str

        if self.method == "sum":
            # sum 语义为每个求值步内的最新值：短窗探测 step=1m -> [1m:1m]；回退 step=1h -> [1h:1h]
            self.agg_interval = step_str
        else:
            # avg/max/min 语义为整个查询时间范围的聚合：[5d:1h] / [7d:1h]
            duration = max(int(end_time) - int(start_time), step_seconds)
            self.agg_interval = hms_string(duration, upper=True)
```

> **兼容性保证**：`set_agg_interval(start_time, end_time)` 保持原有 2 参数签名兼容，`step_seconds` 为可选参数，不影响既有外部调用与测试签名；`get_from_promql` 结束时通过 `try ... finally` 复位 `set_agg_method()`（重置 `agg_interval` / `agg_step` / `rate_interval`），防止异常后污染复用实例。

#### 3.2.2 三类表达式生成规范（消除所有隐式 `:1m` 展开）

| 表达式类别 | 改前形态 | 改后形态 | 原理与收益 |
|---|---|---|---|
| **1. `rate` / `increase` 类**（CPU、网络流量/包/错误、`cfs_throttled_ratio`） | `{agg}_over_time(rate(m{...}[1m])[{agg_interval}:])` | `{agg}_over_time(rate(m{...}[{rate_interval}])[{agg_interval}:{agg_step}])` | 显式子查询步长防 VM 按 `1m` 展开；内层 `rate` 窗口同步放大防抽样失真 |
| **2. 裸向量选择器 gauge 类**（内存、GPU 单源、节点内存/Pod 数等 `tpl_prom_with_nothing`） | `{agg}_over_time(metric{...}[{agg_interval}:])` | `{agg}_over_time(metric{...}[{agg_interval}])`（**去掉冒号**） | 裸选择器可直接用普通 Range Vector Selector，VM 直接扫原始样本聚合，无需构建子查询网格，**内存最低、精度最高** |
| **3. 复合表达式 gauge 类**（`pod_memory_usage`、`gpu_or` 命中 `GPU_DCGM_EQUIV` 时、4 处容量比 `pod_requests_with_sidecar_expr`） | `{agg}_over_time((expr)[{agg_interval}:])` 或 `[1m:]` | `{agg}_over_time((expr)[{agg_interval}:{agg_step}])` | 复合表达式不能去掉冒号（否则 PromQL 语法报错），必须显式绑定 `{agg_step}` |

> **关键坑点核对（`gpu_or` 双源识别）**：`bkmonitor/packages/monitor_web/k8s/core/gpu_compat.py:94-109` 中，`gpu_or(metric_name, filter_string)` 在 `metric_name in GPU_DCGM_EQUIV` 时返回复合表达式 `({native} or (... unless on() ...))`，否则返回裸选择器 `{metric_name}{{{filter_string}}}`。因此 `tpl_prom_with_nothing` 应抽一个统一辅助方法：
>
> ```python
> def format_over_time(self, expr: str, is_selector: bool = False) -> str:
>     """统一拼装 *_over_time(...)：纯向量选择器去掉冒号，复合表达式显式绑定步长。"""
>     if is_selector:
>         return f"{self.agg_method}_over_time({expr}[{self.agg_interval}])"
>     return f"{self.agg_method}_over_time(({expr})[{self.agg_interval}:{self.agg_step}])"
> ```
>
> 当使用 `gpu_or` 时，通过 `metric_name not in GPU_DCGM_EQUIV` 判断 `is_selector`，彻底杜绝语法错误。

#### 3.2.3 `meta.py` 全量 8 个子类 + 特殊指标改造逐点清单

逐行扫描 `bkmonitor/packages/monitor_web/k8s/core/meta.py` 后，**所有需要改造的位置**如下（共 8 个子类、24 处模板点）：

| 子类 | 行号 | 方法 / 属性 | 改造方式 |
|---|---|---|---|
| `K8sPodMeta` | L617-626 | `nw_tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]`（无 `agg_interval` 分支的 `rate` 也用 `{self.rate_interval}`） |
| `K8sPodMeta` | L628-643 | `tpl_prom_with_rate` | 同上 |
| `K8sPodMeta` | L645-665 | `tpl_prom_with_nothing` | `POD_MEMORY_METRICS` 分支 `usage` 为复合表达式 → `format_over_time(usage, is_selector=False)`；普通指标分支为裸选择器 → `format_over_time(..., is_selector=True)` |
| `K8sPodMeta` | L668-681 | `meta_prom_with_container_cpu_cfs_throttled_ratio` | 分子分母 `increase(...[{self.rate_interval}])`，外层 `[{self.agg_interval}:{self.agg_step}]` |
| `K8sClusterMeta` | L859-880 | `meta_prom_with_node_cpu_capacity_ratio` | 原写死 `if self.agg_method: ... [1m:]` → 改为 `if self.agg_interval: ... format_over_time(pod_requests_with_sidecar_expr, is_selector=False)`（修复 `count` 模式误加 `[1m:]` 及长窗 `avg/max/min` 只聚合 `1m` 的老缺陷） |
| `K8sClusterMeta` | L915-937 | `meta_prom_with_node_memory_capacity_ratio` | 同上 |
| `K8sClusterMeta` | L1124-1131 | `tpl_prom_with_nothing` | `is_selector = metric_name not in GPU_DCGM_EQUIV`，走 `format_over_time(leaf, is_selector=is_selector)` |
| `K8sClusterMeta` | L1133-1142 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sNodeMeta` | L1158-1180 | `meta_prom_with_node_cpu_capacity_ratio` | 同 `K8sClusterMeta` 容量比改造 |
| `K8sNodeMeta` | L1216-1237 | `meta_prom_with_node_memory_capacity_ratio` | 同上 |
| `K8sNodeMeta` | L1340-1347 | `tpl_prom_with_nothing` | `is_selector = metric_name not in GPU_DCGM_EQUIV`，走 `format_over_time` |
| `K8sNodeMeta` | L1349-1358 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sNamespaceMeta` | L1454-1461 | `nw_tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sNamespaceMeta` | L1536-1547 | `tpl_prom_with_rate` | 同上 |
| `K8sNamespaceMeta` | L1549-1556 | `tpl_prom_with_nothing` | `is_selector = metric_name not in GPU_DCGM_EQUIV`，走 `format_over_time` |
| `K8sNamespaceMeta` | L1558-1568 | `meta_prom_with_container_cpu_cfs_throttled_ratio` | `increase(...[{self.rate_interval}])` + `[{self.agg_interval}:{self.agg_step}]` |
| `K8sIngressMeta` | L1590-1600 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sServiceMeta` | L1608-1618 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sWorkloadMeta` | L1632-1641 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sWorkloadMeta` | L1643-1652 | `tpl_prom_with_nothing` | 裸选择器 → `format_over_time(..., is_selector=True)` |
| `K8sWorkloadMeta` | L1654-1668 | `meta_prom_with_container_cpu_cfs_throttled_ratio` | `increase(...[{self.rate_interval}])` + `[{self.agg_interval}:{self.agg_step}]` |
| `K8sContainerMeta` | L1877-1887 | `tpl_prom_with_rate` | `rate(...[{self.rate_interval}])[{self.agg_interval}:{self.agg_step}]` |
| `K8sContainerMeta` | L1889-1900 | `tpl_prom_with_nothing` | 裸选择器 → `format_over_time(..., is_selector=True)` |
| `K8sContainerMeta` | L1902-1916 | `meta_prom_with_container_cpu_cfs_throttled_ratio` | `increase(...[{self.rate_interval}])` + `[{self.agg_interval}:{self.agg_step}]` |

**须同步处理/确认的 3 类特殊指标**：
1. **写死聚合方法的 8 处属性（防 `self.method` 状态污染）**：`K8sClusterMeta`（`node_cpu_usage_ratio` L900、`node_gpu_usage_ratio` L1002、`node_gpu_mem_usage_ratio` L1009、`node_gpu_temperature` L1028）与 `K8sNodeMeta` 对应 4 处（L1201、L1287、L1294、L1313）在属性求值时会直接调用 `self.set_agg_method(...)` 并置空 `self.agg_interval`。若不隔离，阶段 1 求值后 `self.method` 会被永久改写（如变成 `"avg"`），导致阶段 2 的 `set_agg_interval` 误走非 `sum` 分支把 `agg_interval` 扩成整个 7 天窗口。**改造要求**：① 在这 8 个属性内部用 `try ... finally` 还原 `self.method`/`self.agg_interval`（或将聚合参数改为显式不可变上下文传入 `meta_prom_by_sort`）；② `get_from_promql` 阶段 2 前仍显式调用 `self.set_agg_method(method)` 做双保险；③ 在 `tpl_prom_with_rate` 的 `else`（无 `agg_interval`）分支固定使用 `[1m]`，避免写死聚合方法或 `count` 模式下 `rate` 窗口被意外拉宽。
2. **`node_gpu_anomaly_count`（L1046 / L1332）**：内部有硬编码的掉卡基线 `max_over_time({gpu_count_leaf}[1d:])`。在 `instant` 下仅求 1 次（如进一步防大集群压力，可顺手改为 `[1d:5m]`）；在 `sum` 短窗下由 10080 步降为 10 步，压力已降 1000 倍。
3. **比率组合指标**（`kube_pod_cpu_requests_ratio`、`kube_pod_cpu_limits_ratio`、`kube_pod_memory_requests_ratio`、`kube_pod_memory_limits_ratio`、`nw_container_network_*_errors_ratio`）：分子调用 `meta_prom_with_*`，自动继承优化；分母（requests / limits）是瞬时标量，在 `instant` 与短窗下均仅求 1~10 步，无放大风险。

---

### 3.3 `list_resources` 两阶段查询设计

改造位置：`K8sResourceMeta.get_from_promql`（`bkmonitor/packages/monitor_web/k8s/core/meta.py:287-376`）。

#### 3.3.1 `method == "sum"` 的两阶段策略与等价性证明

现有排序逻辑（`meta.py:326-360`）把返回序列分成三档：
1. `current_value_lines`：最后一个非空点时间戳 **等于** `latest_point_time`（当前仍在活跃上报），按值排序；
2. `historical_value_lines`：最后一个非空点时间戳 **早于** `latest_point_time`（历史出现过但窗口末尾已停报），按 `(value, last_non_null_time)` 排序；
3. `empty_value_lines`：全为空，仅当候选数 `<= page_size` 时保留。

最终输出拼接顺序恒为 `current_value_lines + historical_value_lines + empty_value_lines`，且外层 `ListK8SResources` 最多取前 `page_count`（即 `page * page_size`）条。

**推论（严格等价条件）**：
- 在末尾短窗口 `[short_start, end_time]`（`short_start = max(start_time, end_time - 600)`、`step=60s`）下执行原 PromQL，提取满足 `last_non_null_time == latest_point_time` 的 `current_value_lines`；
- **判定条件必须是 `len(current_value_lines) >= page_size`**（注意：`get_from_promql` 的参数名 `page_size` 实际由 `ListK8SResources` 传入的是 `page_count = page * page_size`），**绝不能用 `len(series) >= page_size`**！原因：如果短窗口内有 35 个当前活跃容器 + 5 个 3 分钟前刚停报的容器，总返回 40 条，但那 5 个刚停报的属于 `historical`，可能比 2 天前停报的更高值历史容器排序靠后；只有 `current_value_lines` 本身就达到 `page_count` 时，才能保证任何历史容器都不可能排进前 `page_count` 条。

#### 3.3.2 回退阶段的查询方式选型与口径取舍

当 `len(current_value_lines) < page_size` 且 `start_time < short_start` 时，需要回退扫描 `[start_time, end_time]` 补齐历史资源。对比三种候选实现：

| 方案 | 做法 | 优点 | 缺点与取舍 |
|---|---|---|---|
| **推荐：`range(step=adaptive_step)` + `rate(m[step])[step:step]`** | 以 `step = get_k8s_adaptive_step(start_time, end_time)` 对 `[start_time, end_time]` 执行轻量 `range` 查询（7 天仅 168 步，输出 ≤40×168 ≈ 6720 点），并与阶段 1 的 `current_value_lines` 合并去重 | ① 覆盖整个时间窗无抽样盲区（每小时桶内的 `rate` 均被纳入）；<br>② 不依赖 VM 扩展函数 `tlast_over_time`；<br>③ 168 步经轻量通道解析仅耗时数毫秒，VM 无 OOM 风险 | **需显式接受口径近似**：仅对**触发回退后的历史补位部分**，值口径由 `1m` 速率降为 `adaptive_step`（如 `1h`）平均速率，次级时间排序键粒度由 `1m` 降为 `adaptive_step`；**阶段 1 已识别的 `current` 活跃资源仍保持 `1m` 精确口径且严格排在最前** |
| 否决：`range(step=adaptive_step)` + `last_over_time(rate(m[1m])[1m:1h])` | 保留 `1m` 速率、放大子查询步长为 `1h` | 试图保持 `1m` 速率口径 | **不可用**：PromQL 子查询 `range < step`（`[1m:1h]`）在求值时间戳未严格对齐 `1h` 网格时，`[t-1m, t]` 内落不到任何网格点会**直接返回空序列**；即便对齐也仅抽样每小时 1 分钟，98.3% 窗口漏召回 |
| 备选：`instant + last_over_time(...[7d:step])` | 一次 `instant` 拿末值，另发一次 `tlast_over_time` 拿最后时间戳 | 返回点数仅 ≤40 | 需要 2 次请求或放弃次级时间排序键；依赖 VM 支持 `tlast_over_time` 且需额外维护另一套模板 |

因此**采用 `range(step=adaptive_step)` + `rate(m[step])[step:step]` 作为阶段 2 回退查询**。合并时必须遵守一条硬约束：**阶段 1 的 `current_lines` 恒排最前（保留 `1m` 精确值），阶段 2 返回的所有序列（包括阶段 2 末桶有值的 `fb_current`）一律降级为历史候选，与 `short_hist_lines` 合并按 `(value, last_non_null_time)` 排序并去重**——防止停报不足 `1h` 的资源因阶段 2 宽桶末点有值而被误判为 `current`、挤到刚停报数分钟的资源前面。

#### 3.3.3 `get_from_promql` 核心伪代码

```python
def get_from_promql(self, start_time, end_time, order_by="", page_size=20, method="sum"):
    self.set_agg_method(method)
    try:
        # 灰度关闭：整段回退旧通道（全窗口 range，interval 固定 60s）
        if not is_k8s_list_query_optimize_enabled(self.bk_biz_id):
            self.set_agg_interval(start_time, end_time, step=K8S_BASE_STEP_SECONDS)
            series = query_k8s_promql_legacy(...)
            return self._series_to_resource_objs(series, order_by=order_by, page_size=page_size)

        # avg / max / min：单点求值（聚合窗口仍由 agg_interval 承载）
        if method in {"avg", "max", "min"}:
            adaptive_step = get_k8s_adaptive_step(start_time, end_time)
            self.set_agg_interval(start_time, end_time, step=adaptive_step)
            series = query_k8s_promql_series(..., step=adaptive_step, instant=True)
            return self._series_to_resource_objs(series, order_by=order_by, page_size=page_size)

        # sum / count：阶段 1 末尾短窗探测（step=60s，≤10 步）
        short_start, short_end = get_k8s_short_window(start_time, end_time)
        self.set_agg_interval(short_start, short_end, step=K8S_BASE_STEP_SECONDS)
        short_series = query_k8s_promql_series(..., start_time=short_start, end_time=short_end,
                                               step=K8S_BASE_STEP_SECONDS, instant=False)
        short_current, short_historical, short_empty = self._classify_promql_series(short_series, page_size)
        # 排序 + 去重后，active 已够页数或原窗口本身不超过短窗 → 直接返回，不扫多天
        current_objs, seen = self._lines_to_resource_objs(short_current)
        if len(current_objs) >= page_size or short_start <= start_time:
            ... return current_objs + extra_objs

        # 阶段 2：不足 page_size，先显式复位 method（防 8 处硬编码聚合属性污染）
        # 再按自适应步长回退全窗口补历史；fb_current 一律降级为历史候选
        adaptive_step = get_k8s_adaptive_step(start_time, end_time)
        self.set_agg_method(method)
        self.set_agg_interval(start_time, end_time, step=adaptive_step)
        fallback_series = query_k8s_promql_series(..., step=adaptive_step, instant=False)
        fb_current, fb_historical, fb_empty = self._classify_promql_series(fallback_series, page_size)
        fb_current_as_historical = [
            (sort_value, last_valid_ts, line) for sort_value, line in fb_current
        ]
        merged_historical = short_historical + fb_current_as_historical + fb_historical
        ...  // 按 (value, last_non_null_time) 排序后与 short_empty / fb_empty 合并去重
        return current_objs + extra_objs
    finally:
        # 复位聚合状态，避免污染同实例后续查询
        self.set_agg_method()
        self.agg_interval = ""
        self.agg_step = ""
        self.rate_window = "1m"
```

> **与最终实现的函数名对齐**：分类与排序复用既有的 `_classify_promql_series` / `_lines_to_resource_objs` / `_series_to_resource_objs`，未新增 `_get_from_promql_sum` / `_get_from_promql_instant` 两个私有方法——两阶段逻辑内联在 `get_from_promql` 中，以减少状态传递层级。

---

### 3.4 `resource_trend` 查询改造设计

改造位置：`ResourceTrendResource`（`bkmonitor/packages/monitor_web/k8s/resources.py:765-944`）。

#### 现状逻辑核对

`ResourceTrendResource.perform_request`（L833-859）在拿到 `series` 后：
- 找出全局最大非空点时间戳 `max_data_point`；
- 仅当 `line["datapoints"][-1][1] == max_data_point` 时返回 `line["datapoints"][-1:]`（单个点），否则返回 `[]`；
- 前端 `k8s-table-new.tsx:992` 只读 `datapoints[0][0]` 渲染单元格数值。

#### 改造策略

| `method` | 改造前 | 改造后 | 语义一致性 |
|---|---|---|---|
| `sum` | `interval=60` + `range` 查 `[start_time, end_time]`（7 天 10080 步） | `step=60s` + `range` 查末尾短窗 `[max(start_time, end_time - 600), end_time]`（≤10 步），**无需回退** | 原逻辑本身就丢弃一切早于 `max_data_point` 的历史点；末尾 10m 内即可拿到当前在报资源的最后一个点，结果完全等价 |
| `avg` / `max` / `min` | `interval=60` + `range` + `[5d:]`（平方级爆炸 OOM） | **`instant=True`** 查 `end_time` + `agg_interval=hms(end-start)` + `step=adaptive_step` | 保留整段聚合语义，每个请求仅 VM 单点求值，多列并发不再触发 VM OOM |
| `count` | `interval=60` + `range` + `agg_interval=""`（7 天 10080 步） | `step=60s` + `range` 查末尾短窗（≤10 步），**无需回退** | `count` 的 `agg_interval` 恒为空、模板即为瞬时计数，末点即 `end_time` 时刻数量，与改前等价 |

#### 末点筛选的小细节修正（防空值尾部误判）

原代码 `resources.py:849` 直接判断 `line["datapoints"][-1][1] == max_data_point`，依赖 `AddNullDataProcessor` 把所有序列补齐到同一末端时间戳。改为轻量通道（无补空点）后，应改为直接取每条序列**最后一个非空点** `last_point`：
- 若 `method == "sum"`：仅当 `last_point is not None and last_point[1] == max_data_point` 时返回 `[last_point]`，否则返回 `[]`；
- 若 `method != "sum"`（`instant` 模式）：单点查询只有 1 个点，只要 `last_point is not None` 即直接返回 `[last_point]`，避免不同序列在极端情况下时间戳差 1ms 导致误判为空。

#### Token 鉴权补齐（重要）

现网链路中 `ListK8SResources` 继承自 `K8sOverviewResource(ApiAuthResource)`（`resources.py:91, 574`），自身在 `validate_request_data` 阶段即触发 `check_api_permission`；而 `ResourceTrendResource` 仅继承普通 `Resource`（`resources.py:765`），原链路唯一的 token 鉴权点位于下游 `GraphUnifyQueryResource → UnifyQueryRawResource(ApiAuthResource)`（`unify_query.py:507`）。切换轻量通道直连 `QueryDataByPromqlResource(UnifyQueryAPIResource)` 后，该下游鉴权点将消失。

**处理方式**：将 `ResourceTrendResource` 改为与 `ListK8SResources` 一致直接继承 `K8sOverviewResource`（`ApiAuthResource` 子类，`resources.py:91-97`，引入于 commit `b3941479598`）。经核对前端唯一调用方仅为总览表格 `k8s-table-new.tsx`，`K8sOverviewResource` 通过注入 `params["type"] = "overview"` 在 overview 分享下正常放行、在 detail 分享下统一拒绝，同时堵住 detail token 携带同 `resource_type` + 任意 `resource_list` 越权查询目标外资源指标的安全缝隙。

同时保留 `ResourceTrendResource.get_series_with_promql` 方法签名向后兼容（新增可选参数 `step: int = 60` / `instant: bool = False` / `use_lightweight: bool | None = None`），便于既有单测平滑过渡；`use_lightweight` 让 `perform_request` 把本次请求已判定的灰度结果透传进来，避免同一次请求内两次读取动态配置产生「外层按优化态拼 PromQL、内层走旧通道」的撕裂。

---

### 3.5 统一轻量取数通道（绕开图表格式化）

#### 3.5.1 补齐 `QueryDataByPromqlResource` 参数契约（前置门禁）

经核对 `bkmonitor-datalink` 源码（`pkg/unify-query/query/structured/query_promql.go:27-57`、`service/http/query.go:1420-1534`、`query/structured/query_ts.go:52-134`）：
- `/query/ts/promql` 的 `promQLToStruct` **已完整透传 `instant` 与 `not_time_align`**（`query.go:1441, 1444` → `query_result.go:39` → VM `/api/v1/query` 单点）；
- **裸 gauge 区间向量 `[5d]` 历史分片路由核验**：`query_promql.go:318-415` 将 `MatrixSelector` 写入 `q.TimeAggregation.Window = "5d"`（`IsSubQuery = false`），`query_ts.go:743-772, 801-824, 1009-1020` 的 `selectorWindowDuration()` → `routeOverlapDuration()` → `GetStorageIDRangesWithDirectionalOverlap(..., routeLookback=5d, ...)` 即使在 `start == end == end_time` 时也会向前扩展 5 天路由历史分片（且当前 `meta.py`/`resources.py` 调用 `instant=True` 时仍传入原始 `[start_time, end_time]` 双保险；预发仍须同时实测 `[5d:1h]` 子查询与 `[5d]` 裸 gauge）。
- **`slimit` 在 `/query/ts/promql` 中不生效**（死参数）：`promQLToStruct` 未拷贝 `QueryPromQL.Slimit`，`QueryTs` 顶层结构体也无 `Slimit` 字段。因此**不依赖 `slimit`**，序列数上限由 PromQL 层的 `topk(page_count)` 兜底。
- `bk-monitor` 侧 `bkmonitor/api/unify_query/default.py:354-403` 的 `QueryDataByPromqlResource.RequestSerializer` 原先缺少 `instant` 与 `not_time_align` 字段。由于 DRF `Serializer.to_internal_value` 会**静默丢弃未声明字段且不报错**，若未补齐即传 `instant=True`，请求会静默退化为 `start == end` 的 range 查询，导致 OOM 防护失效。

因此，**将补齐 `QueryDataByPromqlResource.RequestSerializer` 列为查询形态切换的强制前置门禁**：

```python
instant = serializers.BooleanField(required=False)
not_time_align = serializers.BooleanField(required=False)
```

> 兼容性：均为可选参数，不传时默认行为与现网完全一致，不影响其他任何调用方；需配单测 mock `perform_request` 断言 `req["instant"] is True`。

#### 3.5.2 共享轻量查询函数 `query_k8s_promql_series`

新建模块 `bkmonitor/packages/monitor_web/k8s/core/promql_query.py`，封装 `list_resources` 与 `resource_trend` 共享的取数与格式化逻辑：

```python
def query_k8s_promql_series(
    bk_biz_id: int,
    promql: str,
    start_time: int,
    end_time: int,
    step: int = K8S_BASE_STEP_SECONDS,
    instant: bool = False,
) -> list[dict[str, Any]]:
    """K8s 列表/单值专用轻量 PromQL 查询通道。

    直接调用 api.unify_query.query_data_by_promql，绕开 GraphUnifyQueryResource 的
    data_format / 5 个 Processor / translate_dimensions 及 40 万级 dict 展开开销，
    并规避 QueryTypeProcessor(type="instant") 的窗口截断与时间戳覆写副作用。
    """
    if instant:
        # instant 仅用于 avg/max/min 单点求值；unify-query 取 qb.End 作为求值时刻，
        # start 仍传窗口起点，便于存储路由按 [start, end] 定位历史分片（待预发验证后可收敛为 start=end）
        query_start = int(start_time)
        query_end = int(end_time)
    else:
        query_start = time_interval_align(int(start_time), step)
        query_end = time_interval_align(int(end_time), step)
        if query_start > query_end:
            query_start = query_end

    # 对齐原链路 GraphUnifyQueryResource / GraphPromqlQueryResource，透传分享/KEEPCOOKIES 过滤条件
    cookies_filter = PrometheusTimeSeriesDataSource.filter_dict_to_promql_match(get_cookies_filter())

    params: dict[str, Any] = {
        "bk_biz_ids": [str(bk_biz_id)],
        "promql": promql,
        "match": cookies_filter,
        "start": str(query_start),
        "end": str(query_end),
        "step": f"{step}s",
        "timezone": timezone.get_current_timezone_name(),
        "is_verify_dimensions": False,
    }
    if instant:
        params["instant"] = True

    response = api.unify_query.query_data_by_promql(**params)
    return format_unify_query_promql_series((response or {}).get("series"))
```

#### 3.5.3 原始响应到标准 `series` 的极简转换

`api.unify_query.query_data_by_promql` 返回的原始 `series` 每项格式为：
```json
{
  "group_keys": ["workload_kind", "workload_name", "namespace", "container_name", "pod_name"],
  "group_values": ["Deployment", "demo", "default", "app", "demo-0"],
  "columns": ["_time", "_value"],
  "types": ["time", "double"],
  "values": [[1700000000000, 0.123], [1700000060000, 0.145]]
}
```

极简转换逻辑：
```python
def format_unify_query_promql_series(raw_series: list[dict[str, Any]] | None) -> list[dict[str, Any]]:
    result = []
    for item in raw_series or []:
        # 已是目标结构则直接透传，避免二次转换
        if "datapoints" in item and "dimensions" in item and "values" not in item:
            result.append({"dimensions": dict(item["dimensions"]), "datapoints": item["datapoints"]})
            continue

        columns = item.get("columns") or []
        time_idx = columns.index("_time") if "_time" in columns else 0
        value_idx = columns.index("_value") if "_value" in columns else 1

        datapoints = []
        for row in item.get("values") or []:
            if len(row) <= max(time_idx, value_idx):
                continue
            val = row[value_idx]
            if isinstance(val, float) and math.isnan(val):
                val = None
            datapoints.append([val, _normalize_timestamp_ms(row[time_idx])])

        result.append(
            {"dimensions": _extract_dimensions(item), "datapoints": datapoints}
        )
    return result
```

**关键差异说明**：最终实现不做 `end_time_ms` 末点过滤，而是按 `_normalize_timestamp_ms` 统一时间戳为毫秒、把 `NaN` 归一为 `None`；`method=sum` 的"当前/历史"判定完全依赖 `meta.py` 的 `_classify_promql_series` 取每个序列最后一个**非空**点，因此无需在转换层丢弃末点。

**关键核对项**：
1. **时间戳单位**：`/query/ts/promql` 返回的 `_time` 可能是毫秒整型，也可能是 ISO 字符串；`_normalize_timestamp_ms` 统一按「`0 < ts < 10**11` 视为秒、乘 1000」归一为毫秒，避免混用。
2. **`bk_biz_ids` 类型与租户鉴权**：`UnifyQueryAPIResource` 基类自动注入 `bk_tenant_id` 与请求头（走现有 `api.unify_query` 统一通道），`bk_biz_ids` 传 `[str(bk_biz_id)]`（对齐 `RequestSerializer` 中 `child=serializers.CharField()`）。
3. **`instant` 不下发 `down_sample_range`**：`query_k8s_promql_series` 的参数集只保留 `bk_biz_ids / promql / match / start / end / step / timezone / is_verify_dimensions`（以及 `instant`），不下发 `down_sample_range` 与 `slimit`——后者在 `bkmonitor-datalink` 的 `promQLToStruct` 中不被复制，属死参数。

---

## 四、改动清单与影响面分析

### 4.1 后端代码改动清单

| 文件路径 | 改动类型 | 具体改动内容 |
|---|---|---|
| `bkmonitor/api/unify_query/default.py` | 修改 | `QueryDataByPromqlResource.RequestSerializer` 补充可选字段 `instant`、`not_time_align`（不含不生效的 `slimit`） |
| `bkmonitor/packages/monitor_web/k8s/core/promql_query.py` | **新增** | 封装 `get_k8s_adaptive_step`、`get_k8s_short_window`、`query_k8s_promql_series`（含 `match` cookies 过滤透传）、`format_unify_query_promql_series`、灰度判定 `is_k8s_list_query_optimize_enabled` 与回退通道 `query_k8s_promql_legacy` 及步长/短窗常量 |
| `bkmonitor/packages/monitor_web/k8s/core/meta.py` | 修改 | ① `K8sResourceMeta` 增加 `agg_step` / `rate_interval` / `format_over_time` 与新 `set_agg_interval`；<br>② 8 个子类共 24 处 PromQL 模板改用显式步长、对齐 `rate_interval`、裸 gauge 去冒号、修复 4 处写死 `[1m:]` 容量比，并隔离 8 处硬编码聚合属性对 `self.method`/`self.agg_interval` 的副作用；<br>③ `get_from_promql` 内联三段分流（灰度回退 / `avg`·`max`·`min` 单点 / `sum`·`count` 短窗优先+回退），`fb_current` 归入历史候选且阶段 2 前复位 `method`，并切到 `query_k8s_promql_series` |
| `bkmonitor/packages/monitor_web/k8s/resources.py` | 修改 | ① `ResourceTrendResource` 改继承 `K8sOverviewResource`（`ApiAuthResource` 子类）补齐 token 鉴权并与 `ListK8SResources` 统一 overview 分享边界；<br>② `ResourceTrendResource.perform_request` 与 `get_series_with_promql` 按 `method` 分治（`sum` / `count` 短窗、`avg/max/min` 单点）并切到 `query_k8s_promql_series`，支持灰度开关回退至 `graph_unify_query`，修正末点提取逻辑 |
| `bkmonitor/config/default.py`、`bkmonitor/bkmonitor/define/global_config.py` | 修改 | 注册灰度开关 `K8S_LIST_QUERY_OPTIMIZE_ENABLED`（默认 `True`）与白名单 `K8S_LIST_QUERY_OPTIMIZE_BIZ_WHITE_LIST`（默认 `[]`） |

### 4.2 调用方与存量单测影响面

| 类别 | 对象 | 影响评估 | 处理方式 |
|---|---|---|---|
| 前端调用方（`list_resources` 4 处 + `resource_trend` 1 处） | `list_resources`：`k8s-table-new.tsx`、`k8s-charts.tsx`、`k8s-dimension.ts`、`filter-by-condition/utils.ts`；`resource_trend`：仅 `k8s-table-new.tsx` | 入参/出参结构**完全不变** | 无需改前端代码；`count` 与 `sum` 同走短尾窗，末点即瞬时数量，前端消费口径不变 |
| 后端存量单测 | `bkmonitor/packages/monitor_web/tests/k8s/test_filter.py` | 有 8 处直接 mock `resource.grafana.graph_unify_query` 并断言旧 `query_params`，另有多处断言旧 PromQL 字符串（含 `[{agg_interval}:]`） | 同步将 mock 目标改为 `query_k8s_promql_series`（或 `api.unify_query.query_data_by_promql`），并更新新 PromQL 断言 |
| 后端存量单测 | `bkmonitor/packages/monitor_web/tests/k8s/test_federation.py` | L333-334、376、421、852、860 测试 `get_from_promql` 与 `get_series_with_promql` | 保持方法签名兼容；L333-334 处如需 mock 下层需同步更新 |
| 后端存量单测 | `bkmonitor/packages/monitor_web/tests/k8s/test_capacity_gpu.py`、`test_container_gpu.py`、`test_sidecar_limits.py` | 部分用例可能直接断言 PromQL 表达式片段 | 逐条跑通单测并同步预期表达式（尤其确认 `gpu_or` 保留子查询冒号、`sidecar` 容量比从 `[1m:]` 改为 `[{agg_interval}:{agg_step}]`） |
| 其他 K8s 接口 | `get_pod_resource_relation`（`resources.py:375`） | 仍走原逻辑，不受影响 | 本次不动 |

---

## 五、边界场景、风险与降级策略

### 5.1 边界场景处理矩阵

| # | 边界场景 | 预期行为与处理 |
|---|---|---|
| 1 | **原始查询窗口本身 ≤ 10m**（如用户选「近 5 分钟」） | `short_start == start_time`，`sum` 只跑阶段 1 且不会触发阶段 2 回退；`avg/max/min` 步长为 `1m`，单点聚合 |
| 2 | **旧历史时间窗（如查上周，末尾 10m 已无任何活跃容器）** | 阶段 1 `len(current_lines) == 0 < page_size`，立即进入阶段 2 自适应步长回退，完整召回历史资源并由 DB 补齐 |
| 3 | **短窗内刚停报容器导致总条数 ≥ `page_count` 但 `current` 不足** | 严格按 `len(current_lines) >= page_size` 判定，仍会触发阶段 2 回退，避免刚停报的低值容器挤掉更早的高值历史容器 |
| 4 | **`order_by="asc"` 升序排序** | `meta_prom_by_sort` 原有 `topk(N, expr * -1) * -1` 逻辑保持不变，在短窗、回退与 `instant` 下均可正常取最小 N 条 |
| 5 | **极端短窗口 `start_time == end_time` 或 `< 60s`** | `get_k8s_adaptive_step` 兜底返回 `60`；`query_k8s_promql_series` 在 `range` 下按 `step` 对齐，对齐后若 `query_start > query_end` 则回落到 `query_end`，不会发出非法区间；不额外做末点过滤，末点由 `_classify_promql_series` 取最后一个非空点保证 |
| 6 | **采集上报有 1~2 分钟延迟** | 默认短窗口取 `W = 600s`（10m，覆盖 10 个 1m 周期），即使最新 1~2 分钟尚未落库，仍能在短窗口内取到最近完整上报点作为 `latest_point_time` |
| 7 | **裸 gauge vs 复合表达式** | `format_over_time` 严格区分：`POD_MEMORY_METRICS`、`gpu_or` 双源指标、容量比 `pod_requests_with_sidecar_expr` 保留 `[{agg_interval}:{agg_step}]`，其余裸指标去冒号写 `[{agg_interval}]` |
| 8 | **联邦集群（`supports_federated_charts=true`）** | `get_resource_name` 与 `iter_namespaced_trend_series` 逻辑保持原样，不改变 `namespace|resource` 限定名规则 |

### 5.2 已知口径变化（需同步产品/调用方）

1. **`list_resources` 响应 `count` 字段**：在 `sum` 命中短窗口不回退时，`total_count = len(meta_resource_list | resource_id_set)` 不再计入已销毁的历史资源（`items` 与排序与改前完全一致）。图表 TopN 与告警详情页只读 `items` 无影响；列表页翻页时原实现 `count` 本就会随 `topk(page_count)` 变化，影响有限。
2. **`sum` 触发阶段 2 回退时的历史补位粒度**：当活跃资源不足 `page_count` 触发阶段 2 回退时，阶段 1 活跃资源仍保持 `1m` 精确口径并恒排最前；阶段 2 补充的历史资源按 `adaptive_step`（如 7 天为 `1h`）桶速率与桶时间戳做近似排序（而非逐分钟精度）。
3. **长窗口 `avg`/`max`/`min` 采样粒度**：5~7 天窗口使用 `30m`/`1h` 自适应步长与 `rate` 窗口，极短秒级毛刺会被平滑（`max` 峰值略低于 `1m` 粒度）。这是消除 5000 万步求值与 VM OOM 的必要工程口径。

### 5.3 发布策略、灰度与回滚机制

> **重要边界声明**：24 处 PromQL 模板规范化改造（显式子查询步长、裸 gauge 去冒号、容量比 `[1m:]` 修复、8 处属性污染隔离）**不走运行时开关回退**——避免在 24 处模板中塞入 `if flag:` 分支或出现「新模板 + 旧 range」的不可预期混合态。

采用**两步发布**实现可控上线与清晰回滚：
1. **第 1 次发布（模板规范化 + 契约补齐，通过常规版本回滚）**：上线 `QueryDataByPromqlResource` 补 `instant`/`not_time_align`、24 处 PromQL 模板规范化（在现有 `step=60s` 下与原行为完全兼容）以及 `ResourceTrendResource` 继承 `K8sOverviewResource`（`ApiAuthResource` 子类），全量观测无异常后再进入第 2 步。
2. **第 2 次发布（查询形态切换，可开关灰度/回退）**：通过 `K8S_LIST_QUERY_OPTIMIZE_ENABLED`（总开关）与 `K8S_LIST_QUERY_OPTIMIZE_BIZ_WHITE_LIST`（当总开关为 `False` 时的灰度业务白名单）控制是否启用「`sum` 短窗+回退 / `avg|max|min` 单点 / 轻量取数通道」；关闭时干净回退到 `GraphUnifyQueryResource` 全窗口 `range` 查询，灰度稳定 1~2 个迭代后清理旧分支。

**上线后重点监控指标**：
- `POST rest/v2/k8s/resources/list_resources/` 与 `resource_trend/` 的 P50/P95 耗时与错误率；
- `sum` 阶段 1 短窗命中率 vs 阶段 2 回退触发率（在 `get_from_promql` 打 debug/info 计数日志或 span attribute）；
- VictoriaMetrics 侧 OOM / 慢查询告警次数。

---

## 六、测试与验收方案

### 6.1 单元测试矩阵（新增至 `bkmonitor/packages/monitor_web/tests/k8s/`）

| 测试组 | 覆盖用例 | 断言要点 |
|---|---|---|
| **步长与短窗工具** | 窗口 `0s / 30s / 5m / 1h / 6h / 24h / 72h / 5d / 7d / 30d / 60d`；`start_time > end_time - 600` | 返回阶梯符合预期；短窗不超过原始 `start_time`；无 `0s` 异常 |
| **PromQL 模板生成** | 覆盖全部 8 类 Meta × `method in (sum, avg, max, min, count)` × 长短窗口 | ① 无任何遗留 `[{agg_interval}:]`（空步长）和硬编码 `[1m:]`；<br>② `rate`/`increase` 窗口与子查询步长一致；<br>③ 裸 gauge 无冒号，`POD_MEMORY_METRICS` 与 `GPU_DCGM_EQUIV` 保留冒号与显式步长；<br>④ `count` 及 8 处写死聚合方法指标无语法错误且不污染 `self.method`/`self.agg_interval` |
| **`list_resources` 分治逻辑** | ① `sum` 活跃数 `>= page_count`；<br>② `sum` 总条数够但 `current < page_count`；<br>③ `sum` 旧窗口活跃数为 0；<br>④ `sum` 短窗口请求（`≤ 10m`）；<br>⑤ `avg`/`max`/`min`；<br>⑥ `count`；<br>⑦ **8 处硬编码聚合属性（如 `node_cpu_usage_ratio`、`node_gpu_usage_ratio`）触发阶段 2 回退** | ① 只调用 1 次短窗查询，返回顺序与改前等价；<br>②③ 触发 2 次查询，阶段 1 活跃资源保留精确值且恒排最前，阶段 2 的 `fb_current` 归入历史候选按 `(value, time)` 排序不挤占 `short_historical`，去重正确；<br>④ 只查 1 次不回退；<br>⑤ 走 `instant=True` 仅查 1 次；<br>⑥ `count` 与 `sum` 同走短窗（`agg_interval` 为空，末点即瞬时数量）；<br>⑦ 阶段 2 仍保持 `sum` 语义且 `agg_interval` 不被误扩成 7 天 |
| **`resource_trend` 分治与鉴权** | ① `sum` / `count` 长窗（不回退、末点筛选）；<br>② `avg`/`max`/`min` 单点；<br>③ `workload` / 联邦 `pod`/`container` 限定名；<br>④ **携带 API token 调用 `ResourceTrendResource`** | `sum` / `count` 仅查末尾 10m 窗口，`sum` 只保留 `max_data_point` 对应点、`count` 同规则；`avg/max/min` 走 `instant=True` 时只要末点非空即保留（不按时间戳裁剪，容忍毫秒级差异）；多命名空间限定名映射正确；token 模式下断言 `check_api_permission` 被触发 |
| **轻量取数通道与契约** | ① 毫秒整型/ISO 时间戳、`NaN`→`None`、`instant=True` 不丢点、空 `series`；<br>② **mock `get_cookies_filter()` 返回非空**；<br>③ **mock `QueryDataByPromqlResource.perform_request` 传 `instant=True`** | ① 转换后结构与既有消费方完全兼容（时间戳统一毫秒）；<br>② 请求参数 `match` 非空且与 cookies 条件一致；<br>③ 序列化后传递给 `perform_request` 的参数明确包含 `req["instant"] is True`（不被 DRF 静默丢弃） |

### 6.2 预发 / 线上验证与验收线

上线前先在 PromQL 查询页或测试环境跑 4 组对照（与性能分析报告第七章对齐），上线后做同负载同窗口 A/B 验收：

| 验收场景 | 验证方法 | 通过标准 |
|---|---|---|
| **7 天 `sum`（短窗命中）** | 同参数（`page=2`, `page_size=20`, `resource_type=container`, 7 天）改前改后对比 | 前 40 条 `items` 资源标识与顺序逐条一致；P95 耗时 **≤ 1.5s**（基线 12.99s） |
| **7 天 `sum`（触发回退）** | 选已销毁容器为主的历史窗口（活跃数 `< page_count`） | 正常触发阶段 2 补齐历史资源，无重复、无报错；P95 耗时 **≤ 3.5s** |
| **5~7 天 `avg`/`max`/`min`** | 列表 + 全部指标列 `resource_trend` 并发请求 | **0 次 VM OOM / 0 次超时**；单接口 P95 **≤ 3.5s**；列表排序与指标列数值一致 |
| **全场景指标抽检** | 性能（CPU/内存/CFS/网络/请求限制比）、网络（Service/Ingress/Pod）、容量（Node/Cluster 容量比与 GPU 双源） | 全部 PromQL 解析通过，无语法错误，数值量级与单位正常 |
| **3 处前端入口回归** | 列表页翻页与切聚合、图表 TopN/BottomN 切换、告警详情页关联 Pod 列表 | 功能均正常，无前端报错 |

---

## 七、分阶段实施计划

建议拆为 **3 个小步、可独立验证合入的阶段**（其中阶段 1~2 对应第 1 次与第 2 次发布，避免单次变更过大或回滚混态）：

1. **阶段 1：契约前置门禁 + 模板规范化 + 鉴权补齐（第 1 次发布）**
   - 补齐 `QueryDataByPromqlResource.RequestSerializer` 的 `instant` / `not_time_align`（补单测断言 `perform_request` 收到 `instant=True`）；
   - 新增 `bkmonitor/packages/monitor_web/k8s/core/promql_query.py`（步长阶梯、短窗工具、含 `match` 透传的 `query_k8s_promql_series` 及对应单测）；
   - 完成 `meta.py` 8 个子类 24 处 PromQL 模板规范化与 8 处硬编码聚合属性的状态污染隔离，并将 `ResourceTrendResource` 改继承 `K8sOverviewResource`（`ApiAuthResource` 子类）；
   - 在预发环境验证 `api.unify_query.query_data_by_promql(..., instant=True)` 的真实返回结构与 `_time` 格式（闭环分析报告 H-6）。
2. **阶段 2：双接口查询形态分治切换（第 2 次发布，支持开关灰度）**
   - 上线 `get_from_promql` 两阶段逻辑（`fb_current` 归入历史候选、阶段 2 前显式重置 `method`）与 `ResourceTrendResource` 分治逻辑，由 `K8S_LIST_QUERY_OPTIMIZE_ENABLED` 控制灰度；
   - 同步更新 `test_filter.py` / `test_federation.py` 等存量单测，并补全第六章全部新增单测（含 `match`、`K8sOverviewResource` token 鉴权、8 处特殊指标回退、`instant` 透传）。
3. **阶段 3：灰度验证与收口**
   - 在大集群按 5~7 天 `sum` 与 `avg/max/min` 做实测，确认 VM 峰值内存、P95 耗时及短窗命中率（按实测微调 `K8S_SHORT_WINDOW_SECONDS` 与 `K8S_ADAPTIVE_STEP_LADDER` 阈值）；
   - 完成列表页、图表 TopN、告警详情页 3 处回归验收后全量放开并清理临时开关。
