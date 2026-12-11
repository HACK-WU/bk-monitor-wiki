# 07 · PromQL 语句详解

> 快照：2026-12 @ 工作区 `4adc5e62f0e`
>
> 本篇只讲语言本身：这条链路产出的每一条 PromQL 由哪些构件拼成、每个构件什么意思、什么场景该用哪个。
> **为什么这么拼、拼错了会慢多少，见 [02-核心机制](./02-核心机制.md#步骤-3拼-promql)**；参数在四层之间怎么变名字，见 [04-数据流与形态](./04-数据流与形态.md#形态-3-·-查询窗口参数)。

## 一句话

本链路产出的所有 PromQL 都在回答同一个问题——「这批资源里，每个资源**在这段时间的某个代表值**是多少」，而这句话在 PromQL 里没有现成写法，必须用「聚合函数 + 时间聚合 + 排序包装 + 子查询」四样东西拼出来。

## 表达式骨架

任何一条由 `meta_prom_with_*` 产出的表达式，剥掉细节后都是同一个形状：

```promql
topk(N,                                    ← ④ 排序包装：只留前 N 个
  sum by (维度集合) (                        ← ③ 聚合：把多容器/多实例压成一个资源一个值
    last_over_time(                        ← ② 时间聚合：把一串点压成一个点
      rate(指标名{标签选择器}[窗口])          ← ① 选择器 + 函数：选出原始样本并归一化
      [时间范围:分辨率]                       ← ⑤ 子查询：把 ②③ 的结果按 step 再展开成一串
    )
  )
) * -1  ← 升序时的取反还原
```

五个构件的位置是固定的，因为 PromQL 的类型系统强制了它：

```mermaid
flowchart LR
    A["瞬时向量<br/>指标{标签}"] --> B["rate / increase<br/>区间向量 → 瞬时向量"]
    B --> C["*_over_time<br/>区间向量 → 瞬时向量"]
    C --> D["sum by (...) / max by (...)<br/>多个瞬时向量 → 一个瞬时向量"]
    D --> E["topk(N, ...)<br/>瞬时向量 → 前 N 个"]
```

读图指引：**箭头每走一步，元素个数要么不变要么变少，永远不会变多**。真正让元素个数变多的是图外的那个动作——把整条表达式包成子查询再加一个外层 step，那一刻结果就从「一个向量」变成了「一串向量」。

`[通用]` 上述类型约束是 PromQL 的语言规范，与具体项目无关；`[专用]` 五个构件里各挑哪一个（`last_over_time` 还是 `avg_over_time`、`sum by` 里放哪些维度），由本项目的模板决定。

## 构件一 · 标签选择器

> **一句话**：决定「从几千万条时间序列里挑出哪些」。

四种匹配符，语义不可互换：

| 写法 | 名称 | 匹配行为 | 本项目里谁在用 |
|---|---|---|---|
| `k="v"` | 相等 | 标签值必须**恰好等于** `v`；标签**不存在**时不匹配 | 单值过滤、集群过滤 |
| `k!="v"` | 不等 | 标签值不等于 `v`；**标签不存在时也算匹配** | 排除 pause 容器 |
| `k=~"re"` | 正则匹配 | 标签值**完整匹配**正则（等价于 `^(?:re)$`） | 多值 `in` 查询、模糊查询 |
| `k!~"re"` | 正则不匹配 | 上者取反；标签不存在也算匹配 | 排除整类指标名 |

最容易踩的一条是 `!=` 与 `!~` 对「标签不存在」的处理：Prometheus 把「标签不存在」视为空字符串，而空字符串不等于 `v`，所以匹配成功。因此 `container_name!="POD"` 会连带把**完全没有 `container_name` 标签的序列**也放进来——这在本项目里是有意为之（节点级指标本来就没有容器维度），但如果你用它做「排除某类容器」，会漏掉本该排除的对象。

**多值怎么写**：本项目不用 `k=~"a|b"` 裸拼，而是先转义再锚定：

```python
def filter_string(self) -> str:
    if self.fuzzy:
        return self.fuzzy_filter_string()
    if len(self.value) == 1:
        return f"{self.filter_field}={encode_basestring(self.value[0])}"
    value_regex = "|".join(escape_promql_regex(value) for value in self.value)
    return f'{self.filter_field}=~"^({value_regex})$"'
```

—— `ResourceFilter.filter_string` @ [filters.py:71-77](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/filters.py#L71-L77)

三件事值得学：单值走 `=` 而不是 `=~"^(x)$"`（更省索引）；多值先逐个 `escape_promql_regex` 再拼接（否则资源名里的 `.` `+` 会被当正则元字符）；外层补 `^()` 锚定（否则 `ns-a` 会匹配到 `ns-ab`）。

模糊查询是另一条路，它**故意不锚定**：

```python
def fuzzy_filter_string(self) -> str:
    return f"{self.filter_field}=~{encode_basestring('(' + '|'.join(self.value) + ')')}"
```

—— `ResourceFilter.fuzzy_filter_string` @ [filters.py:79-80](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/filters.py#L79-L80)

`[通用]` 不锚定 = 子串匹配（`namespace=~"(blue)"` 能命中 `blueking`）；`[专用]` 本项目把「精确」与「模糊」分成两个 filter 类，靠 `self.fuzzy` 开关切换，所以同一个资源名在不同入口下可能走不同正则。

标签选择器里还有两个特殊名字：`__name__` 是指标名的正式标签名，可以写 `{__name__=~"(a|b)"}` 来同时选多个指标（本项目做 Pod 内存双源时用到）；`__name__!~"container_memory_.*"` 则是排除整类。

## 构件二 · 区间选择器与 `rate`

> **一句话**：`[1m]` 不是「查最近一分钟」，而是「每个求值点上，往回抓 1 分钟内的样本」。

这是全篇最容易误解的一处。`metric[1m]` 单独出现时是**区间向量**，不能直接返回给前端（PromQL 不允许把区间向量作为最终结果），必须套函数才能变成瞬时向量。

`rate(m[1m])` 做的事：在这 1 分钟窗口内取所有样本，用首尾差值除以窗口秒数，得到「每秒增量」，并把 counter 重置（值突然变小）当作一次归零处理。

三条硬规则：

| 规则 | 后果 |
|---|---|
| 窗口内至少 2 个样本 | 只有 1 个样本时该点直接缺失，图上出现断点 |
| 窗口长度建议 ≥ 4 × 采集间隔 | 采集间隔 1 分钟时，`[1m]` 只覆盖 1~2 个样本，抖动会被放大成尖刺 |
| 窗口是「往回看」，与求值步长无关 | step=1h 时仍是每 1 小时求值一次，每次只回看 1 分钟 → 98% 的区间没被采样 |

第三条就是 00 篇坑 4 的数学来源。本项目模板里 `rate(...[1m])` 的 `1m` 是硬编码的，而外层 step 会随窗口拉长而变大（方案里放大到 3600s），两者必须同步放大，否则精度崩塌。

`increase(m[1m])` 与 `rate` 同源，只是结果乘了窗口秒数（`rate × 60`），语义是「这段时间累计增加了多少」。本项目的 CPU 限流比用的是 `increase` 而不是 `rate`——因为分子分母同窗口，比值与窗口无关，用哪个都对，但用 `increase` 读起来更贴近「被限流的周期数」：

```promql
increase(container_cpu_cfs_throttled_periods_total{...}[1m])
/
increase(container_cpu_cfs_periods_total{...}[1m])
```

—— `meta_prom_with_container_cpu_cfs_throttled_ratio` @ [meta.py:668-681](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/meta.py#L668-L681)

注意这个比值表达式里**没有 `sum by`**：两个 `increase` 各自按原始标签集对齐，除法是「同标签逐条相除」。如果分子分母的标签集不一致（比如一边多了 `cpu` 标签），除法会一条都对不上，结果为空而不是报错。

## 构件三 · `*_over_time` 系列

> **一句话**：把一个区间内的多个样本压成一个值，`*` 号位置决定压的规则。

| 函数 | 压法 | 本项目用在 | 语义人话 |
|---|---|---|---|
| `last_over_time(m[d])` | 取窗口内**最后一个**样本 | `method=sum` | 「现在是多少」 |
| `avg_over_time(m[d])` | 算术平均 | `method=avg` | 「这段时间平均多少」 |
| `max_over_time(m[d])` | 取最大 | `method=max` | 「这段时间峰值多少」 |
| `min_over_time(m[d])` | 取最小 | `method=min` | 「这段时间谷值多少」 |
| `sum_over_time(m[d])` | 累加 | 本项目**不用** | 「这段时间一共多少」（对 gauge 无意义） |

这里有一个必须讲清的命名错位：入参叫 `method=sum`，但生成的是 `last_over_time`。

```python
@property
def agg_method(self):
    return "last" if self.method == "sum" else self.method
```

—— `K8sResourceMeta.agg_method` @ [meta.py:504-506](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/meta.py#L504-L506)

为什么要这层映射：`sum_over_time(rate(...))` 在数学上是「把 1 分钟内的各个瞬时速率加起来」，量纲没有意义；而列表页要的是「当前速率」，恰好是 `last_over_time`。所以入参沿用前端习惯叫 `sum`，模板里换成 `last`。

`count` 是唯一完全不进时间聚合的分支：它数的是「有多少条序列」，不是「序列上的样本」，所以窗口为空，表达式直接是 `count by (...) (m{...})`。

`[通用]` `*_over_time` 的窗口参数与 `rate` 的窗口参数是两个独立参数，引擎不会替你联动；`[专用]` 本项目让两者共用同一个 `agg_interval`（`rate` 那个是写死 `[1m]`，`*_over_time` 那个读实例状态），所以「一个窗口两个值」是常态。

## 构件四 · 聚合与分组

> **一句话**：`sum by (维度)` = 把这些维度**保留**，其余全部压掉；`sum without (维度)` = 反过来。

本链路几乎所有聚合都写在最外层，作用是「一个容器多条序列 → 一个 Pod 一个值」：

```promql
sum by (workload_kind, workload_name, namespace, pod_name) (...)
```

`by` 里的维度集合随资源子类不同，这是判断「当前是哪类资源」最快的信号：

| 资源子类 | `by` 里的维度 | 含义 |
|---|---|---|
| Pod | `workload_kind, workload_name, namespace, pod_name` | 一个 Pod 的多个容器相加 |
| Container | `workload_kind, workload_name, namespace, container_name, pod_name` | 保留容器粒度，不再相加 |
| Workload | `workload_kind, workload_name, namespace` | 一个工作负载的所有 Pod 相加 |
| Namespace | `namespace` | 整个命名空间相加 |
| Node / Cluster | 各自层级维度 | 节点/集群级相加 |

三个必须记住的语义细节：

第一，`by` 里写了但序列上**不存在**的标签，聚合结果里就没有这个标签（不是补空串）。所以 Pod 级 `sum by (..., workload_kind, ...)` 要求上游指标真的带了 `workload_kind`——如果数据源没这个标签，聚合后维度直接消失，`get_resource_name` 拼名字时会 `KeyError`，该序列被静默丢弃。

第二，`sum by` 会把**NaN 当 0**参与求和，但 `max by` / `min by` 会跳过 NaN。同一批数据在 `sum` 与 `max` 下「有没有值」的判断可能不一致。

第三，聚合函数与时间聚合函数**名字很像但作用层不同**：`sum(...)` 是跨序列横向聚合，`sum_over_time(...)` 是同序列纵向聚合。本项目的 `sum by (...) (last_over_time(...))` 就是「先纵向压成一个点，再横向相加」。

## 构件五 · 子查询

> **一句话**：`[时长:分辨率]` 把一条**表达式**当成一个「虚拟指标」，再按分辨率重新求值成一串点。

这是本链路最关键、也最容易写错的一处语法。

为什么需要它：`[1m]` 这种区间选择器只能贴在**裸向量选择器**（`指标名{标签}`）后面。一旦你要给「已经算过的结果」再套一层时间窗口，就必须用子查询：

```promql
last_over_time( rate(m{...}[1m]) [1m:] )
              └──── 裸选择器可配 [1m] ────┘└ 表达式必须用 [时长:分辨率] ┘
```

三种写法对比：

| 写法 | 合法性 | 分辨率取什么 | 7 天窗口下的求值次数 |
|---|---|---|---|
| `avg_over_time(m{...}[7d])` | 合法（裸选择器） | 不涉及 | 由外层 step 决定，扫原始样本 |
| `avg_over_time((expr)[7d:])` | 合法（子查询） | **全局评估间隔**（本环境 1m） | 外层步数 × 7 天/1m |
| `avg_over_time((expr)[7d:1h])` | 合法（子查询） | 显式 `1h` | 外层步数 × 7 天/1h |

第三行与第二行的差别是 60 倍。这就是方案里「去掉冒号」或「在冒号后写分辨率」的全部意义。

`[通用]` 分辨率省略时取全局评估间隔，与外层 step 无关——这条规则来自 Prometheus 子查询规范，VictoriaMetrics 兼容该语义；`[专用]` 本环境的全局评估间隔是 1m，所以省略分辨率等于按住 1m 展开。

还有一个常被忽略的约束：子查询的时长必须是分辨率的整数倍，否则最后一个不完整的格会被丢掉。`[7d:1h]` 合法（168 倍），`[7d:1000s]` 也能跑但边界会对不齐。

## 构件六 · 排序包装 `topk`

> **一句话**：`topk(N, expr)` 保留值最大的 N 条序列，其余丢弃；它不下推，必须全算完才能排。

本项目的用法是一对镜像：

```python
if order_by.startswith("-"):
    # desc
    return f"topk({page_size}, {getattr(self, meta_prom_func)})"
else:
    return f"topk({page_size}, {getattr(self, meta_prom_func)} * -1) * -1"
```

—— `K8sResourceMeta.meta_prom_by_sort` @ [meta.py:406-416](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/meta.py#L406-L416)

升序为什么要「取反 → topk → 再取反」：`topk` 只会挑大的，没有 `bottomk` 的等价写法能保持稳定的标签集与顺序。取反后「原来的最小值」变成「最大值」，被 `topk` 选中；外层再乘 `-1` 把符号还原。两个细节：`* -1` 作用在整条向量上（每条序列的值都变号，标签不变）；内层 `* -1` 必须在 `topk` **内部**，写在外面就变成「先取最大 N 个再变号」了。

`topk` 有三个行为要知道：

第一，`N` 是**每个分组**的数量，不是全局数量。`topk(5, ...)` 在没套 `by` 时是全局前 5；套了 `sum by (cluster)` 之后就变成「每个 cluster 各 5 个」。本项目 `topk` 套在最外层、没有 `by`，所以是全局前 N。

第二，`topk` 的排序发生在**每次求值的那个时刻**，不是整段时间。所以 `topk(N, range_query)` 在 step=60s、7 天窗口下，是「10080 个时刻各排一次序」，每次都要拿到全部候选序列的当前值。

第三，`topk` 结果条数可能少于 N（候选本来就少），也可能因为「第 N 名并列」而多于 N（PromQL 规范允许把并列值全部返回）。后者会让「够不够页」的判断出现边界情况。

## 构件七 · 集合运算符与向量匹配

> **一句话**：`or` 是并集、`and` 是交集、`unless` 是差集；`on(...)` 决定按哪些标签对齐，`group_left/right` 决定多对一时保留哪一侧的标签。

本链路有三处真实用到，且每处的理由都不同。

**第一处：GPU 双源合并。**

```python
native = f"{metric_name}{{{filter_string}}}"
equiv = GPU_DCGM_EQUIV.get(metric_name)
if equiv is None:
    return native
return f"({native} or (({equiv(filter_string)}) unless on() ({native})))"
```

—— `gpu_or` @ [gpu_compat.py:94-109](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/gpu_compat.py#L94-L109)

拆开读：`{equiv}` 是 dcgm 侧等价表达式，`unless on() ({native})` 表示「当集群里存在任何一条原生序列时，把 dcgm 支整体置空」。`on()` 括号里为空 = 用**空标签集**做匹配，而「任意标签集都包含空集」，所以这是一个恒真的全局条件——效果是集群级互斥而非逐条互斥。最后外层 `or` 把两支并起来：有原生就只剩原生，没有原生就用 dcgm。

为什么要这么绕：同一集群迁移期可能两套 schema 并存，裸 `or` 会把两支值相加，指标翻倍。`unless on()` 是本项目为「指标名不同、标签集也不同」这种场景想出来的互斥手法。

**第二处：sidecar 与 init 容器的 request 补齐。**

```python
running_sidecar = (
    f"kube_pod_init_container_resource_requests{{{filter_string}}}"
    " * on(namespace,pod,container) group_left() "
    f"(kube_pod_init_container_status_running{{{self.bcs_cluster_id_filter}}} == 1)"
)
return f"(kube_pod_container_resource_requests{{{filter_string}}} or ({running_sidecar}))"
```

—— `pod_requests_with_sidecar_expr` @ [meta.py:562-567](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/meta.py#L562-L567)

`* on(namespace,pod,container) group_left()` 是「按这三个标签做多对一乘法」：左侧（init 容器的 request，每个容器一条）保留自身全部标签，右侧（`status_running == 1`，每个容器一条布尔）用作过滤器——乘 0 的项消失，乘 1 的项保留。`group_left()` 括号里为空表示「右侧不额外贡献标签」。

`== 1` 这个比较是 PromQL 的「过滤式比较」：不带 `bool` 修饰符时，比较结果会**丢弃不满足的序列**，而不是返回 0。所以它只留下正在运行的 init 容器，普通 init（跑完即止）的 `status_running` 已归 0，被滤掉——这就实现了「只补常驻 sidecar」。

**第三处：网络场景的 Pod 与 Service/Ingress 关联。**

```python
return f"""(count by (bk_biz_id, bcs_cluster_id, namespace, ingress, service, pod)
    (ingress_with_service_relation{{{label_filters.filter_string(exclude=filter_exclude)}}}) * 0 + 1)
    * on (namespace, service) group_left(pod)
    (count by (service, namespace, pod) (pod_with_service_relation))"""
```

—— `NetworkWithRelation.label_join` @ [meta.py:151-161](file:///root/bk-monitor/bkmonitor/packages/monitor_web/k8s/core/meta.py#L151-L161)

`count by (...) (...)` 拿到「每个组合一条」，`* 0 + 1` 把值抹成常量 1（只保留标签信息），再用 `* on (namespace, service) group_left(pod)` 做多对一关联：右侧（service→pod 关系）提供 `pod` 标签，左侧把它带出来。这是「用乘法做标签拼接」的标准写法。

`[通用]` 三个运算符的语义与向量匹配规则是 PromQL 规范；`[专用]` 「用 `unless on()` 做全局互斥」「用 `* on() group_left()` 做标签带出」这两种手法在本项目里是固定套路，换项目不一定这么写，但思路可移植。

## 真实语句逐段拆解

下面两段取自存量单测的真实断言，不是手写示例。

**样本 A —— 默认 `sum`、未设聚合窗口**（`set_agg_interval` 未调，`agg_interval` 为空串）：

```promql
sum by (workload_kind, workload_name, namespace, container_name, pod_name)
(rate(container_cpu_usage_seconds_total{bcs_cluster_id="BCS-K8S-00000",
  container_name!="POD",namespace="blueking",workload_name="bk-monitor-web",
  container_name=~"(monitor)"}[1m]))
```

**样本 B —— 同一对象，调过 `set_agg_interval(t, t+1800)` 之后**：

```promql
sum by (workload_kind, workload_name, namespace, container_name, pod_name)
(last_over_time(rate(container_cpu_usage_seconds_total{bcs_cluster_id="BCS-K8S-00000",
  container_name!="POD",namespace="blueking",workload_name="bk-monitor-web",
  container_name=~"(monitor)"}[1m])[1m:]))
```

—— 两段断言均取自 [test_filter.py:1432-1448](file:///root/bk-monitor/bkmonitor/packages/monitor_web/tests/k8s/test_filter.py#L1432-L1448)

逐段读：

`sum by (...)` 是横向聚合，把同一 Pod 的多个容器（排除 pause）压成一行；`by` 里保留了 `container_name`，说明这是 Container 级视角（Pod 级模板里没有这个维度）。

`rate(m{...}[1m])` 把 counter 转成每秒速率，窗口 1 分钟。

样本 A 到样本 B 的差别只有一处：多包了 `last_over_time(...)` 并把 `[1m]` 换成了子查询 `[1m:]`。因为 `method=sum` → `agg_method=last`，所以是 `last_over_time`；`agg_interval` 在 30 分钟窗口下恰好等于 `1m`（`sum` 分支取 `get_interval_number(..., 60)`），于是内外两个窗口碰巧都是 `1m`。

这个「碰巧相等」是最有欺骗性的地方：**看着像写错了，其实是两个不同参数恰好同值**。窗口拉到 7 天时，外面还是 `1m`（步长没变），里面仍是 `1m`（`sum` 分支恒返回 60），但外层 step 变成 10080 步——真正的放大发生在 step，不在任何一个 `1m` 上。

## 场景选择矩阵

「我要表达什么」→「用哪个构件」：

| 我要表达 | 正确写法 | 常见错写 | 错在哪 |
|---|---|---|---|
| 当前速率 | `last_over_time(rate(m[1m])[W:])` | `sum_over_time(rate(m[1m])[W:])` | 速率求和无量纲意义 |
| 窗口平均 | `avg_over_time((expr)[W:S])` | `avg_over_time(expr[W])` | `expr` 非裸选择器时语法错误 |
| 窗口峰值 | `max_over_time(m[W])` | `max_over_time(m[W:S])` | 裸选择器不需要冒号，写了反而多一层展开 |
| 排除某容器 | `container_name!="POD"` | `container_name!~"POD"` | 前者是精确不等，后者是正则不等，本例等价但可读性差 |
| 多选资源 | `k=~"^(a\|b)$"` | `k=~"a\|b"` | 不锚定会误命中 `ab`、`xa` |
| 取前 N | `topk(N, expr)` | `limitk(N, expr)` | `limitk` 按哈希取，不是按值排序 |
| 升序前 N | `topk(N, expr * -1) * -1` | `bottomk(N, expr)` | `bottomk` 在部分实现上排序稳定性不同，本项目选了取反 |
| 集群级互斥 | `(A or (B unless on() (A)))` | `(A or B)` | 裸 `or` 会把两支值相加 |
| 带出关联标签 | `x * on(k) group_left(l) y` | `x * on(k) y` | 缺 `group_left` 时多对一直接报错 |

## 坑：五个语法陷阱

**陷阱 1 · 区间选择器贴在表达式上。** `rate(sum(m)[1m])` 直接语法错误。`sum(m)` 的结果不是裸选择器，必须写 `rate((sum(m))[1m:])`，且此时 `rate` 意义也不对（`sum` 已把 counter 加总，再 `rate` 虽然可行但窗口语义要自己想清楚）。

**陷阱 2 · 子查询分辨率省略。** `[5d:]` 合法但等于「按全局间隔 1m 展开 5 天」。若本意是「5 天窗口、1 小时分辨率」，必须写 `[5d:1h]`。漏写冒号后面的东西不会报错，只会慢 60 倍。

**陷阱 3 · `by` 写了不存在的标签。** 不会报错，聚合后该标签直接消失，下游按名字拼 key 时 `KeyError`，序列被静默跳过——表现为「列表少了几行」。

**陷阱 4 · `on()` 写成 `on(标签)` 做全局互斥。** `unless on()` 是空标签集（全局），`unless on(bcs_cluster_id)` 是「同集群内互斥」。两者结果差别极大，且都不会报错。本项目 `gpu_or` 明确用空 `on()`，理由写在注释里（不同 schema 的标签集没有交集，只能全局比）。

**陷阱 5 · `* -1` 写在了 `topk` 外面。** `topk(N, expr) * -1` 是「取最大 N 个，然后全部变号」——得到的是降序的前 N 个负数，不是升序。升序必须是 `topk(N, expr * -1) * -1`。

## 改表达式时怎么验证

三步，从便宜到贵：

第一步，把表达式贴在**页面 PromQL 查询框**里跑。因为下发路径是 `IsDirectQuery()` → VM 直查、整条原样透传，所以页面跑的结果与线上一致。这一步用 5 分钟窗口，不要用 7 天。

第二步，抓 `meta.meta_prom` 的字符串做断言比对。存量单测就是这么做的（[test_filter.py:1432-1448](file:///root/bk-monitor/bkmonitor/packages/monitor_web/tests/k8s/test_filter.py#L1432-L1448)），改模板后跑一次就知道生成物变了没有。

第三步，用同一批合成数据跑改前改后，比对 `items` 长度与 `count`。等价性判据是 `len(current_value_lines) >= page_size`，不是 `len(series) >= page_size`。

## 与 O1 方案的关系

方案对 PromQL 的改动只有三类，逐一对应到本篇的构件：

| 改动 | 触及构件 | 为什么有效 |
|---|---|---|
| 短尾窗探测：只查末尾 600 秒 | 构件二（窗口）、构件五（不做子查询） | 外层 step 从 10080 降到 10，VM 要算的格子少了三个数量级 |
| 自适应步长阶梯：7 天用 1h | 构件五（分辨率） | 10080 步降到 168 步；注意必须同时放大 `rate` 的 `[1m]` |
| `avg`/`max`/`min` 改 instant 单点 | 构件三（`*_over_time` 保留）、构件四（`sum by` 保留） | 外层只剩 1 格，乘积变加法；但必须走自己的通道，不能用图表链路的 instant |

第三类要特别提醒：`instant` 在 PromQL 协议里是一个**请求参数**，不是表达式语法。改表达式解决不了「step 只剩 1」这件事，必须同时把请求的 `instant` 传到位——而当前 `QueryDataByPromqlResource.RequestSerializer` 没有声明这个字段（见 [05-场景与边界 · 坑 5](./05-场景与边界.md#坑-5-·-上层-resource-未声明-instant传了也会被静默丢弃)）。表达式改对了、参数没传进去，现象是「一点没变快」，很容易被误判成方案无效。

## 篇末自检

**Q1**：`avg_over_time(m[7d:])` 与 `avg_over_time(m[7d])` 的差别是什么？

<details><summary>答案与解析</summary>

前者是子查询，按全局评估间隔（1m）把 7 天展开成 10080 个中间点再平均；后者是裸选择器的普通区间选择，直接扫 7 天内的原始样本算平均（假设 `m` 是裸指标名）。

前者慢得多，且结果受全局间隔影响；后者最快，但对「已经算过的表达式」用不了。
</details>

**Q2**：`method=sum` 为什么生成 `last_over_time` 而不是 `sum_over_time`？

<details><summary>答案与解析</summary>

因为 `agg_method` 做了映射：`return "last" if self.method == "sum" else self.method`。`sum` 在这里是前端传来的「取当前值」语义，不是数学求和。`sum_over_time(rate(...))` 把多个瞬时速率相加，量纲无意义。
</details>

**Q3**：`(A or (B unless on() (A)))` 和 `(A or B)` 在什么情况下结果不同？

<details><summary>答案与解析</summary>

当 A、B 两支**同时有数据**时不同。裸 `or` 按标签集去重：标签集相同才合并，标签集不同就两条都留——如果两支的标签集不同（GPU 原生与 dcgm 就是这种情况），结果会翻倍。加 `unless on()` 后，只要 A 有任意一条，B 整支被清空，至多一支贡献。
</details>

**Q4**：把 7 天窗口的 step 从 `1m` 放大到 `1h`，表达式里哪一处必须同步改？不改会怎样？

<details><summary>答案与解析</summary>

`rate(...[1m])` 里的 `1m`。step=1h 表示每小时求值一次，每次只回看 1 分钟，则一小时里 59 分钟的数据从未被采样。`rate` 的窗口与子查询步长是两个独立参数，引擎不会联动。经验值是窗口 ≥ 4 × 采集间隔，采集间隔 1 分钟时至少 `4m`，与 1h 步长对齐则应为 `1h`。
</details>
