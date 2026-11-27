# 元数据种子数据与数据字典专家

> **专题**: 元数据管理专题
> **创建时间**: 2026-07-29
> **最后更新**: 2026-11-26
> **类型**: 专家（无子专家）

---

## 一、专家名片

| 属性 | 值 |
|------|-----|
| **名称** | 元数据种子数据与数据字典专家 |
| **职责** | 管理 bk-monitor 所有内置种子数据（JSON/YAML）的定义、加载机制，以及作为 UnifyQuery 查询链路的"数据字典"层——提供 table/field/unit/description 的映射来源 |
| **目录** | `.module-experts/元数据管理专题/元数据种子数据与数据字典专家/` |

## 二、覆盖文件清单

> ⚠️ **关键前提：本专题涉及两套互斥的 metadata app**
>
> - **活跃树**（运行时真源）：`/root/bk-monitor/bkmonitor/metadata/`，Django app label = `metadata`
> - **冻结树**（V2 时代快照）：`/root/bk-monitor/bk-monitor-base/src/bk_monitor_base/metadata/`，Django app label = `old_metadata`
>
> `bkmonitor/settings.py:121-128` 通过 `if app != "bk_monitor_base.metadata"` 把冻结树从 `INSTALLED_APPS` 剔除，
> 因此**当前运行时实际生效的是活跃树**。两套 Migration 互斥使用，包内引用需按树分别理解。

### 2.1 活跃树（`bkmonitor/metadata/`，运行时生效）

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `data/init_data.json` | 2198 行 / 53KB | 综合种子数据（`result_table_list` 35 条 + `cluster_list` 2 条 + `datasource_list` 12 条） |
| `data/description_unit.json` | 2686 行 / 99KB | 指标描述与单位（`result_table_id` + `item` → `conversion_unit`, `description`, `item_display`） |
| `data/description_append.json` | 177 行 / 5KB | 字段描述补充（由 0048 迁移消费） |
| `data/heartbeat_data.json` | 132 行 / 3.4KB | 心跳上报元数据（由 0014 迁移消费） |
| `data/k8s_metrics/` | 27 个 YAML | K8s 各组件内置指标定义（apiserver, kubelet, etcd, container, gpu, pod_memory 等） |
| `data/k8s_events.json` | 391 行 / 8KB（末行无换行，实际 392 行） | K8s 内置事件定义（26 个事件名 + 维度列表） |
| `data/bkci_data.json` | 231 行 / 7KB | BKCI 数据指标定义（由管理命令消费，不在 Migration 中） |
| `data/metadata_resulttablefield.txt` | 97 行 / 5KB | 表字段速查（制表符分隔） |
| `migrations/0002_create_initial_metadata.py` | 238 行 / 8KB | **活跃树种子数据加载入口**（读 `init_data.json`） |
| `migrations/0008_import_field_descriptions.py` | 227 行 / 8KB | `description_unit.json` 导入 + system.load + ip 字段 |
| `migrations/0014_add_heartbeat_monitor_data.py` | 217 行 / 7KB | `heartbeat_data.json` 心跳上报元数据 |
| `migrations/0025_init_label_info.py` | 227 行 / 5KB | Label 初始化（**硬编码 17 条 `Lable.objects.create`，不读 JSON**） |
| `migrations/0028_init_datasource_label.py` | 65 行 / 2KB | 批量 `update(type_label, source_label)` + 3 个事件源改 `bk_event` |
| `migrations/0029_create_kafka_storage_for_init_rt.py` | 68 行 / 2KB | 为 `init_data.json` 中全部结果表补建 Kafka 存储 |
| `migrations/0048_update_field_description.py` | 69 行 / 2KB | `description_append.json` 更新字段描述与表中文名 |
| `utils/`（15 个 py） | — | 工具函数库，**不含 k8s_metric.py** |

### 2.2 冻结树（`bk-monitor-base/src/bk_monitor_base/metadata/`，当前不生效）

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `data/init_datasource.json` | 491 行 / 11KB | 内置数据源定义（28 条） |
| `data/init_resulttable.json` | 8541 行 / 209KB | 内置结果表及字段定义（52 条） |
| `data/init_label.json` | 199 行 / 4KB | 标签分类体系（22 条，三级 label_type） |
| `data/init_storage.json` | 39 行 / 0.7KB | 存储路由配置（`kafka_storage` 36 个表） |
| `data/init_ts_or_event_group.json` | 84 行 / 2KB | 时序组 9 条 + 事件组 1 条 |
| `data/init_data.json` | 6835 行 / 177KB | 综合种子数据（52 + 3 + 28） |
| `data/description_unit.json` | 2684 行 / 98KB | 指标描述与单位 |
| `data/k8s_metrics/` | 25 个 YAML | K8s 内置指标（无 gpu.yaml / pod_memory.yaml） |
| `data/k8s_events.json` | 6233 B | K8s 内置事件 |
| `migrations/0002_initial_data.py` | 201 行 / 7KB | 冻结树种子加载入口（`apps.get_model("old_metadata", X)`） |
| `utils/k8s_metric.py` | 43 行 / 1.2KB | K8s 指标/事件运行时加载（`__file__` 定位 BASE_DIR） |

### 2.3 双侧同名文件对照

| 文件 | 活跃树 | 冻结树 |
|------|--------|--------|
| K8s 指标加载 | `bkmonitor/bkmonitor/utils/k8s_metric.py`（53 行 / 1.9KB，`os.getcwd()` 定位） | `bk_monitor_base/metadata/utils/k8s_metric.py`（43 行 / 1.2KB，`__file__` 定位） |
| 种子加载入口 | `metadata/migrations/0002_create_initial_metadata.py` | `metadata/migrations/0002_initial_data.py` |
| migration_util | `metadata/migration_util.py`（23.6KB） | `metadata/migration_util.py`（10.6KB） |

## 三、无子专家

本专家直接覆盖所有种子数据文件，不设子专家。

## 四、与其他专家的关系

### 4.1 上游依赖

| 上游专家 | 依赖内容 | 用途 |
|---------|---------|------|
| 元数据核心模型专家 | DataSource、ResultTable、ResultTableField、Label 等模型定义 | 种子数据加载时创建/更新这些模型的实例 |
| 存储与数据链路专家 | ClusterInfo、InfluxDBStorage、ESStorage、KafkaStorage | 种子数据中的集群配置和存储路由 |

### 4.2 下游消费者

| 下游模块 | 引用方式 | 影响 |
|---------|---------|------|
| `monitor_web/cc/resources/cmdb.py` | `load_data_source("bk_monitor", "time_series")` → `table="system.cpu_summary"` → `field="usage"` | 种子数据是 UnifyQuery 查询的"数据字典"层 |
| `metadata/resources/resources.py` | `get_built_in_k8s_metrics()` / `get_built_in_k8s_events()` | K8s 指标/事件查询接口 |
| `monitor_web/strategies/metric_list_cache.py` | `get_built_in_k8s_metrics()` | 策略指标列表缓存 |
| `metadata/management/commands/check_k8s_metrics.py` | `get_built_in_k8s_metrics()` | K8s 指标校验命令 |

## 五、使用指南

### 5.1 何时查阅本专家

- 需要了解内置数据源/结果表/字段的定义来源
- 需要了解种子数据的 JSON 结构和加载机制
- 需要了解 UnifyQuery 查询时 table/field/unit 的映射来源
- 需要新增/修改内置种子数据
- 需要了解 K8s 内置指标/事件的定义和加载方式
- 需要了解 description_unit 的格式和导入流程

### 5.2 文档导航

| 文档 | 类型 | 说明 |
|------|------|------|
| [C0-使用总览.md](C0-使用总览.md) | 契约层 | 黑盒使用文档：能力概览、典型场景、快速上手 |
| [C1-能力契约.md](C1-能力契约.md) | 契约层 | 种子数据文件结构契约、加载函数契约、UnifyQuery 对接契约 |
| [implementation/01-架构.md](implementation/01-架构.md) | 实现层 | 种子数据整体架构：三层映射、加载机制、Mermaid 架构图 |
| [implementation/02-实现.md](implementation/02-实现.md) | 实现层 | 各加载函数实现细节、格式转换、全局缓存机制 |
| [implementation/03-数据流转.md](implementation/03-数据流转.md) | 实现层 | 种子数据从 JSON → Model → DB → UnifyQuery 全链路 |
| [implementation/04-模型.md](implementation/04-模型.md) | 实现层 | 各 JSON 文件数据结构详解、tag 角色分类、label 体系 |
| [implementation/05-接口.md](implementation/05-接口.md) | 实现层 | 加载函数接口签名、K8s 指标/事件接口、调用关系 |

---

> **下一步**: 查阅 [C0-使用总览.md](C0-使用总览.md) 了解本专家覆盖的能力和典型使用场景。
