# 元数据管理专题 - 分批创建计划

> **创建时间**: 2026-07-27
> **最后更新**: 2026-12-02
> **模块路径**: `/root/bk-monitor/bkmonitor/metadata/`
> **专题路径**: `.module-experts/元数据管理专题/`
> **状态**: ✅ 全部批次完成（Batch 0/1/2/3/4/5）

---

## 一、模块规模评估

### 1.1 整体规模

| 维度 | 数据 |
|------|------|
| 根级子包 | 12 个（agents/data/docs/management/migrations/models/resources/service/task/tests/tools/utils） |
| 根级模块文件 | 10 个（`__init__.py`、`admin.py`、`apps.py`、`builtin_metrics.py`、`config.py`、`health_check.py`、`migration_util.py`、`signals.py`、`views.py`、`README.md`） |
| models/ 子包 | 7 个（bcs/bkdata/custom_report/data_link/record_rule/space/vm）+ 12 个根级模型文件 |
| task/ 文件 | 20 个 py，`tasks.py` 单文件 113,860 B |
| resources/ 文件 | 11 个 py，`resources.py` 单文件 166,360 B |
| utils/ 文件 | 15 个工具模块 |
| management/commands/ | 66 个管理命令 |
| migrations/ | 405 个 py 迁移文件 |
| data/ 种子数据 | 8 项（7 个 JSON/TXT）+ 27 个 k8s_metrics YAML |
| 全模块 py | 803 个 |
| 超大文件（>50KB） | 20 个 |

### 1.2 超大文件 Top 9

> 数据来源：`find bkmonitor/metadata -name '*.py' -size +50k` 实测字节数（2026-11-25 复核），括号内为字节数。

| 文件 | 大小 | 所属专家 |
|------|------|----------|
| `models/storage.py` | **335 KB**（342,724 B） | 存储与数据链路 |
| `management/commands/check_bcs_cluster_status.py` | **173 KB**（177,367 B） | 存储与数据链路（BCS 集群巡检命令） |
| `models/data_link/data_link.py` | **171 KB**（175,349 B） | 存储与数据链路 |
| `resources/resources.py` | **162 KB**（166,360 B） | API与工具库 |
| `models/result_table.py` | **162 KB**（165,916 B） | 元数据核心模型 |
| `models/constants.py` | **140 KB**（142,925 B） | T0 统一索引（全局常量，不归属单一专家） |
| `models/custom_report/time_series.py` | **120 KB**（122,945 B） | 空间与自定义上报 |
| `task/tasks.py` | **111 KB**（113,860 B） | 任务调度与运维 |
| `models/space/space_table_id_redis.py` | **101 KB**（103,227 B） | 空间与自定义上报 |

> 次一级（50 KB ~ 100 KB，共 9 个，其中 5 个为单测）：`resources/bkdata_link.py`(87,785)、`task/bkbase.py`(83,905)、`models/data_link/data_link_configs.py`(81,977)、`models/data_link/relation.py`(77,040)、`models/data_source.py`(69,250)、`models/record_rule/v4/models.py`(62,519)、`models/es_snapshot.py`(56,179)；单测：`tests/data_link/test_data_link.py`(341,476)、`tests/test_models.py`(67,277)、`tests/record_rule/test_v4_operator.py`(66,726)、`tests/test_access_to_bk_data.py`(57,398)、`tests/space/test_mixed_storage_result_table_detail.py`(55,090)。

### 1.3 结论

模块符合 expert-team skill 的**专题条件**（超大模块 >500 源文件、多个独立功能域、每个功能域下有功能子域），采用三级结构：**专题 → 专家 → 子专家**。

---

## 二、专题结构设计

### 2.1 三级层次

```
元数据管理专题/                          ← 专题层
├── topic.md                             ← 专题名片
├── T0-专题总览.md                        ← 跨专家架构图 + 专家导航
├── PLAN.md                              ← 本文件
│
├── 元数据核心模型专家/                    ← 专家层 (Batch 1)
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   ├── implementation/
│   │   ├── 01-架构.md
│   │   ├── 02-实现.md
│   │   ├── 03-数据流转.md
│   │   ├── 04-模型.md
│   │   └── 05-接口.md
│   └── sub-experts/
│       ├── 数据源管理子专家/             ← 子专家层
│       │   ├── agent.md
│       │   ├── C0-使用总览.md
│       │   ├── C1-能力契约.md
│       │   └── implementation/
│       │       ├── 01-架构.md
│       │       ├── 02-实现.md
│       │       ├── 03-数据流转.md
│       │       ├── 04-模型.md
│       │       └── 05-接口.md
│       └── 结果表管理子专家/
│           └── (同上结构)
│
├── 存储与数据链路专家/                    ← 专家层 (Batch 1)
│   ├── (同上结构)
│   └── sub-experts/
│       ├── 存储引擎子专家/               ← storage.py 335KB
│       └── 数据链路子专家/
│
├── 空间与自定义上报专家/                  ← 专家层 (Batch 1)
│   ├── (同上结构)
│   └── sub-experts/
│       ├── 空间管理子专家/
│       └── 自定义上报子专家/
│
├── 任务调度与运维专家/                    ← 专家层 (Batch 2) — 无子专家
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   └── implementation/
│       ├── 01-架构.md ~ 05-接口.md
│
└── API与工具库专家/                      ← 专家层 (Batch 2)
    ├── agent.md
    ├── C0-使用总览.md
    ├── C1-能力契约.md
    ├── implementation/
    │   ├── 01-架构.md ~ 05-接口.md
    └── sub-experts/
        ├── API资源子专家/               ← resources.py 162KB
        └── BCS与工具库子专家/
```

### 2.2 约束

- 专题下不可再有专题（skill 硬规则）
- 子专家下不可再拆（skill 硬规则）
- 每个子专家产出 5 份实现文档（01-架构 ~ 05-接口）
- 每个专家/子专家产出契约层 2 份（C0-使用总览 + C1-能力契约）

---

## 三、专家划分

### 3.1 专家总览

| # | 专家名 | 覆盖范围 | 子专家数 | 批次 |
|---|--------|---------|---------|------|
| 1 | 元数据核心模型 | data_source, result_table, common, entity_relation | 2 | Batch 1 |
| 2 | 存储与数据链路 | storage, data_link, es_snapshot, influxdb_cluster, vm/ | 2 | Batch 1 |
| 3 | 空间与自定义上报 | space/, custom_report/, record_rule/ | 2 | Batch 1 |
| 4 | 任务调度与运维 | task/, management/commands/, service/(数据流转), health_check | 0 | Batch 2 |
| 5 | API与工具库 | resources/, utils/, service/, models/bcs/ | 2 | Batch 2 |
| 6 | 元数据种子数据与数据字典 | data/ 种子数据文件 + 加载机制 | 0 | Batch 4 |

### 3.2 专家 1：元数据核心模型

**职责**：管理监控系统的核心元数据定义——数据源、结果表、字段、标签、集群信息。

**核心文件**：

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `models/data_source.py` | **68 KB**（69,250 B） | DataSource 模型、数据源 CRUD、连接管理 |
| `models/result_table.py` | **162 KB**（165,916 B） | ResultTable、ResultTableField、Label 模型与管理逻辑 |
| `models/common.py` | 10 KB（9,729 B） | 基础模型抽象、公共字段 |
| `models/entity_relation.py` | 19 KB（19,031 B） | 实体关系模型（跨模块：metadata + APM + bkm_ipchooser） |

> ⚠️ **`models/constants.py`（140 KB / 142,925 B）不归属本专家核心文件**。该文件为全局常量，被所有专家引用，将在 T0-专题总览中做结构化索引（按功能域分组），各子专家按需引用，不作为任何子专家的核心文件。

**子专家**：

| 子专家 | 范围 | 重点文件 |
|--------|------|---------|
| 数据源管理 | DataSource 全链路 | `data_source.py`, `common.py` |
| 结果表管理 | ResultTable + Field + Label | `result_table.py` |

### 3.3 专家 2：存储与数据链路

**职责**：管理监控数据的存储引擎配置（InfluxDB/ES/Kafka/VM）、数据链路（清洗/汇聚/流转）、ES 快照、集群管理。

**核心文件**：

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `models/storage.py` | **335 KB**（342,724 B） | InfluxDB/ES/Kafka/VM 存储配置模型、存储管理 |
| `models/data_link/data_link.py` | **171 KB**（175,349 B） | 数据链路主模型 |
| `models/data_link/data_link_configs.py` | 80 KB（81,977 B） | 数据链路配置 |
| `models/data_link/relation.py` | 75 KB（77,040 B） | 数据链路关系 |
| `models/data_link/service.py` | 11 KB（10,818 B） | 数据链路服务层 |
| `models/data_link/utils.py` | 19 KB（19,704 B） | 数据链路工具 |
| `models/es_snapshot.py` | 55 KB（56,179 B） | ES 快照模型与管理 |
| `models/influxdb_cluster.py` | 35 KB（35,404 B） | InfluxDB 集群管理 |
| `models/vm/` | 8 文件 | VM (VictoriaMetrics) 相关 |

**子专家**：

| 子专家 | 范围 | 重点文件 |
|--------|------|---------|
| 存储引擎 | storage + influxdb_cluster + vm + es_snapshot | `storage.py`(335KB!), `es_snapshot.py`, `influxdb_cluster.py`, `vm/` |
| 数据链路 | data_link 全包 | `data_link.py`(171KB), `data_link_configs.py`, `relation.py` |

> ⚠️ **数据链路子专家范围边界**：本子专家仅覆盖 `metadata/models/data_link/` 的模型定义层。APM 层的数据链路操作服务（`apm/views.py`、`apm/models/config.py`、`apm/core/discover/precalculation/storage.py`）不在本专题范围内，如需了解请参考 APM 监控模块专家。

### 3.4 专家 3：空间与自定义上报

**职责**：管理业务空间（Space）、自定义上报（CustomReport）、记录规则（RecordRule）。

**核心文件**：

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `models/space/space.py` | 7 KB（7,502 B） | Space 模型 |
| `models/space/space_table_id_redis.py` | **101 KB**（103,227 B） | Space 与 table_id 的 Redis 缓存映射 |
| `models/space/utils.py` | 47 KB（47,673 B） | 空间工具函数 |
| `models/space/ds_rt.py` | 17 KB（17,701 B） | 空间-数据源-结果表关系 |
| `models/space/managers.py` | 7 KB（6,836 B） | 空间 Manager（仅 `SpaceTypeManager` / `SpaceManager` 两个） |
| `models/space/constants.py` | 8 KB（7,982 B） | 空间常量 |
| `models/custom_report/time_series.py` | **120 KB**（122,945 B） | 时序自定义上报 |
| `models/custom_report/event.py` | 20 KB（19,966 B） | 事件自定义上报 |
| `models/custom_report/base.py` | 23 KB（23,648 B） | 自定义上报基类 |
| `models/custom_report/subscription_config.py` | 46 KB（47,148 B） | 订阅配置 |
| `models/custom_report/log.py` | 6 KB（5,782 B） | 日志自定义上报 |
| `models/record_rule/` | 16 个 py（含 `v4/` 子包 11 个） | 记录规则 |

**子专家**：

| 子专家 | 范围 | 重点文件 |
|--------|------|---------|
| 空间管理 | space/ 全包 | `space_table_id_redis.py`(101KB), `utils.py`, `space.py` |
| 自定义上报 | custom_report/ + record_rule/ | `time_series.py`(120KB), `event.py`, `base.py` |

### 3.5 专家 4：任务调度与运维

**职责**：管理元数据相关的后台任务调度、管理命令、数据流转配置、健康检查。

**核心文件**：

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `task/tasks.py` | **111 KB**（113,860 B） | Celery 任务定义（核心调度） |
| `task/` 其余 19 文件 | — | 任务分解模块（bcs / bkbase / datalink / sync_space / record_rule_v4 / vm 等） |
| `management/commands/` | 66 个命令 | Django 管理命令 |
| `health_check.py` | 30 KB（30,851 B） | 健康检查 |

> ⚠️ **不存在 `metadata/dataflow/` 顶层包**：数据流转配置位于 `service/` 与 `models/data_link/`，`tasks.py` 中的任务通过这两层驱动。

**子专家**：无（功能内聚，无需拆分）

### 3.6 专家 5：API与工具库

**职责**：管理元数据的 API 接口（Resource 层）、工具函数库、BCS 集成。

> ⚠️ **`service/` 服务层定位说明**：`service/` 包含 `space_redis.py` 等核心业务服务，性质不同于 `utils/`（纯工具函数）。本专家负责 service 层的接口契约与调用关系梳理，但 `service/space_redis.py` 的实现细节由"空间管理子专家"覆盖（跨专家引用）。agent.md 中需明确标注此边界。

**核心文件**：

| 文件 | 大小 | 主要内容 |
|------|------|---------|
| `resources/resources.py` | **162 KB**（166,360 B） | 元数据 API Resource 定义 |
| `resources/` 其余 10 文件 | — | Resource 分组（含 `bkdata_link.py` 86 KB、`log_datalink.py`、`log_clustering.py` 等） |
| `utils/` | 15 个 py | 工具函数库 |
| `service/` | — | 服务层（接口契约归本专家，实现细节归对应功能域子专家；如 `result_table_storage_status.py` 45 KB、`resource_storage.py` 35 KB） |
| `models/bcs/` | 5 个 py（4 模块 + `__init__.py`） | BCS（容器服务）集成（`cluster.py` 31 KB / 684 行、`resource.py` 23 KB / 563 行、`replace.py` 6.3 KB、`utils.py` 3.6 KB） |

**子专家**：

| 子专家 | 范围 | 重点文件 |
|--------|------|---------|
| API资源 | resources/ 全包 | `resources.py`(162KB), `bkdata_link.py`(86KB) |
| BCS与工具库 | models/bcs/ + utils/ + service/ | `models/bcs/cluster.py`(31KB), `utils/`, `service/` |

---

## 四、分批执行计划

### 4.1 批次总览

| 批次 | 内容 | 并行度 | 预估耗时 | 状态 |
|------|------|--------|---------|------|
| **Batch 0** | 专题架构先行 | 1 agent | ~3 分钟 | ✅ 已完成 |
| **Batch 1** | 专家 1 + 2 + 3（含子专家） | 3 并行 | ~10 分钟 | ✅ 已完成 |
| **Batch 2** | 专家 4 + 5（含子专家） | 2 并行 | ~8 分钟 | ✅ 已完成 |
| **Batch 3** | 主专家索引 + INDEX.md 汇总 | 1 agent | ~2 分钟 | ✅ 已完成 |
| **Batch 4** | 专家 6：元数据种子数据与数据字典 | 1 agent | ~6 分钟 | ✅ 已完成 |
| **Batch 5** | 专题层：T1-跨专家契约（数据格式补充） | 1 agent | ~8 分钟 | ✅ 已完成 |

### 4.2 Batch 0：专题架构先行 ✅

**目标**：创建专题层文件，确立跨专家架构。

**产出**：

| 文件 | 内容 | 状态 |
|------|------|------|
| `topic.md` | 专题名片：名称、范围、专家列表、创建信息 | ✅ 已创建 |
| `T0-专题总览.md` | 跨专家架构图（Mermaid）、专家导航表、子专家索引、数据流全景图、跨模块依赖边界、`constants.py` 结构化索引 | ✅ 已创建 |
| `PLAN.md` | 本文件 | ✅ 已创建 |

### 4.3 Batch 1：三专家并行创建

**目标**：同时创建专家 1、2、3 及其各自子专家。

**并行策略**：3 个专家同时启动，每个专家内部先产出契约层 + 实现层，再拆子专家。

| 专家 | 子专家数 | 实现文档数 | 契约文档数 | 预估子 agent 数 |
|------|---------|-----------|-----------|----------------|
| 元数据核心模型 | 2 | 5 + 5×2 = 15 | 2 + 2×2 = 6 | 7 |
| 存储与数据链路 | 2 | 5 + 5×2 = 15 | 2 + 2×2 = 6 | 7 |
| 空间与自定义上报 | 2 | 5 + 5×2 = 15 | 2 + 2×2 = 6 | 7 |

**产出总计**：45 份实现文档 + 18 份契约文档

### 4.4 Batch 2：剩余两专家并行创建

**目标**：创建专家 4、5，专家 4 无子专家。

| 专家 | 子专家数 | 实现文档数 | 契约文档数 | 预估子 agent 数 |
|------|---------|-----------|-----------|----------------|
| 任务调度与运维 | 0 | 5 | 2 | 5 |
| API与工具库 | 2 | 5 + 5×2 = 15 | 2 + 2×2 = 6 | 7 |

**产出总计**：20 份实现文档 + 8 份契约文档

### 4.5 Batch 3：汇总收尾

**目标**：更新专题层索引文件。

**产出**：

| 文件 | 内容 |
|------|------|
| `T0-专题总览.md` (更新) | 补充各专家实际产出链接、修正架构图 |
| `INDEX.md` | 全量文件索引（专家/子专家/文档路径） |

---

## 五、产出统计预估

### 5.1 文档数量

| 类型 | 数量 |
|------|------|
| 专题层文档 | 4（topic.md + T0 + T1 + PLAN.md） |
| 专家层 agent.md | 6 |
| 专家层契约文档 | 6×2 = 12 |
| 子专家层 agent.md | 8 |
| 子专家层契约文档 | 8×2 = 16 |
| 实现层文档（专家） | 6×5 = 30 |
| 实现层文档（子专家） | 8×5 = 40 |
| CHANGELOG | 2 |
| 索引文件 | 1（INDEX.md） |
| **总计** | **119 份文档** |

### 5.2 产出目录树

```
元数据管理专题/
├── topic.md
├── T0-专题总览.md
├── T1-跨专家契约.md
├── PLAN.md
├── INDEX.md
│
├── 元数据核心模型专家/
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   ├── implementation/        (5 files)
│   └── sub-experts/
│       ├── 数据源管理子专家/   (agent + C0 + C1 + 5 impl = 8 files)
│       └── 结果表管理子专家/   (8 files)
│
├── 存储与数据链路专家/
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   ├── implementation/        (5 files)
│   └── sub-experts/
│       ├── 存储引擎子专家/     (8 files)
│       └── 数据链路子专家/     (8 files)
│
├── 空间与自定义上报专家/
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   ├── implementation/        (5 files)
│   └── sub-experts/
│       ├── 空间管理子专家/     (8 files)
│       └── 自定义上报子专家/   (8 files)
│
├── 任务调度与运维专家/
│   ├── agent.md
│   ├── C0-使用总览.md
│   ├── C1-能力契约.md
│   └── implementation/        (5 files)
│
└── API与工具库专家/
    ├── agent.md
    ├── C0-使用总览.md
    ├── C1-能力契约.md
    ├── implementation/        (5 files)
    └── sub-experts/
        ├── API资源子专家/     (8 files)
        └── BCS与工具库子专家/ (8 files)

元数据种子数据与数据字典专家/
├── agent.md
├── C0-使用总览.md
├── C1-能力契约.md
├── implementation/        (5 files)
└── CHANGELOG.md
```

---

## 六、执行前置条件

- [x] expert-team skill 已加载（含专题功能）
- [x] 模块规模评估完成
- [x] 分批计划文档撰写完成（本文件）
- [x] 用户确认计划
- [x] Batch 0 完成

---

## 七、风险与注意事项

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| `storage.py`(335KB / 342,724 B) 单文件过大 | 子 agent 上下文溢出 | 存储引擎子专家优先聚焦核心模型，细节按需引用源码行号 |
| `constants.py`(140KB / 142,925 B) 常量过多 | 子 agent 产出冗长 | 契约层只收录高频常量，低频常量按需引用 |
| 并行子 agent 可能重复调研公共模块 | 资源浪费 | T0-专题总览提前标注公共依赖边界 |
| 子专家间有交叉调用 | 文档重复描述 | agent.md 中明确"不负责"边界，交叉部分由上游专家覆盖 |
| 产出文档总量 ~100 份 | 落盘耗时 | 分批落盘，每批完成后立即验收 |

---

## 八、Wiki 参考文档索引

> 以下为 `bk-monitor-wiki/wiki/核心模块架构/元数据管理模块/` 下的已有 Wiki 文档，各专家/子专家创建时可参考对应文档了解架构上下文。

### 8.1 文档清单

| Wiki 文档 | 路径 | 覆盖内容 | 对应专家 | 覆盖深度 |
|-----------|------|---------|---------|---------|
| 元数据管理模块 | `元数据管理模块.md` | apps/config/admin/signals/views 总览 | 专题层 T0 | 概览级 |
| 元数据模型设计 | `元数据模型设计/元数据模型设计.md` | 全模型清单（含跨模块引用说明） | 元数据核心模型 | 概览级 |
| 结果表模型 | `元数据模型设计/结果表模型.md` | ResultTable/ResultTableField/Label 详解 | 元数据核心模型→结果表管理子专家 | 中等 |
| 记录规则模型 | `元数据模型设计/记录规则模型.md` | RecordRule 详解 | 空间与自定义上报 | 中等 |
| 元数据服务层 | `元数据服务层/元数据服务层.md` | service/ 总览 | API与工具库 | 概览级 |
| 实体关系服务 | `元数据服务层/实体关系服务.md` | entity_relation（跨 APM/bkm_ipchooser） | 元数据核心模型 | 中等 |
| 数据链路操作服务 | `元数据服务层/数据链路操作服务.md` | data_link 操作服务（引用 APM 层代码） | 存储与数据链路→数据链路子专家 | 中等 |
| 空间Redis服务 | `元数据服务层/空间Redis服务.md` | space_table_id_redis + Redis 基础设施 | 空间与自定义上报→空间管理子专家 | 中等 |
| 元数据任务调度 | `元数据任务调度.md` | task/ 三个核心文件 | 任务调度与运维 | 中等 |
| 元数据管理命令 | `元数据管理命令.md` | management/commands/ | 任务调度与运维 | 概览级 |
| 元数据资源接口 | `元数据资源接口.md` | api/metadata/default.py（非 resources/resources.py） | API与工具库→API资源子专家 | 中等 |

### 8.2 使用指南

- **Batch 0（T0-专题总览）**：参考"元数据管理模块.md"获取模块整体架构上下文
- **专家 1（元数据核心模型）**：参考"元数据模型设计.md"+"结果表模型.md"+"实体关系服务.md"
- **专家 2（存储与数据链路）**：参考"数据链路操作服务.md"（注意：Wiki 描述的是 APM 层操作服务，metadata 侧为模型定义，需区分）
- **专家 3（空间与自定义上报）**：参考"记录规则模型.md"+"空间Redis服务.md"
- **专家 4（任务调度与运维）**：参考"元数据任务调度.md"+"元数据管理命令.md"
- **专家 5（API与工具库）**：参考"元数据服务层.md"+"元数据资源接口.md"（注意：Wiki 引用的是 `api/metadata/default.py`，非 `metadata/resources/resources.py`，两者为不同层）

### 8.3 Wiki 覆盖空白（expert-team 需补充）

以下超大文件在 Wiki 中仅有概览级描述或无独立文档，expert-team 创建时需重点深入：

| 文件 | 大小 | Wiki 现状 | 需补充内容 |
|------|------|----------|-----------|
| `models/storage.py` | 335 KB（342,724 B） | 仅在模型设计总览中提及 | 存储引擎配置模型详解、InfluxDB/ES/Kafka/VM 配置管理逻辑 |
| `resources/resources.py` | 162 KB（166,360 B） | Wiki 引用的是 `api/metadata/default.py`（不同文件） | Resource 层完整 API 定义、路由映射、权限控制 |
| `models/constants.py` | 140 KB（142,925 B） | 仅在配置章节提及 | 按功能域分组的常量结构化索引 |
| `models/custom_report/time_series.py` | 120 KB（122,945 B） | 无独立文档 | 时序自定义上报全链路：模型→校验→存储→查询 |
| `models/space/space_table_id_redis.py` | 101 KB（103,227 B） | 有 Redis 服务文档但未覆盖模型层细节 | Space-table_id 映射机制、Redis 缓存策略、一致性保障 |

---

> **当前状态**：Batch 0~5 全部完成，专题共 119 份文档（6 专家 + 8 子专家 + 专题层 4 份）。
> 后续如需扩展，优先补 T1 尚未覆盖的载体（如 `CONSUL_TRANSFER_PATH` 下的 Transfer 服务注册路径约定），并与专家 2 的 C1 交叉核对后再落笔。
