# INDEX — 元数据管理专题 全量文件索引

> **专题路径**: `.module-experts/元数据管理专题/`
> **生成时间**: 2026-07-29（Batch 0~3）；2026-12-02 增量刷新（Batch 4 专家 6 + Batch 5 T1）
> **状态**: ✅ 全部批次完成（Batch 0~5）
> **总文档数**: 119 份
> **契约快照基线**: commit `26208b53c3`（2026-12-01）

---

## 一、专题层（4 份）

| 文件 | 说明 |
|------|------|
| [topic.md](topic.md) | 专题名片：范围、专家列表、批次信息 |
| [T0-专题总览.md](T0-专题总览.md) | 跨专家架构图、依赖边界、constants.py 索引、数据流全景 |
| [T1-跨专家契约.md](T1-跨专家契约.md) | 跨专家数据格式契约（C1~C14）：Consul / Redis / ES Mapping / DataLink Spec 与变更影响矩阵 |
| [PLAN.md](PLAN.md) | 分批创建计划、模块评估、产出统计、Wiki 参考索引 |

---

## 二、专家 1：元数据核心模型（24 份）

**路径**: `元数据核心模型专家/`
**覆盖**: `data_source.py`(67KB), `result_table.py`(162KB), `common.py`, `entity_relation.py`

### 2.1 专家层（8 份）

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](元数据核心模型专家/agent.md) | 4.81 KB | 专家名片 |
| [C0-使用总览.md](元数据核心模型专家/C0-使用总览.md) | 6.27 KB | 黑盒使用文档 |
| [C1-能力契约.md](元数据核心模型专家/C1-能力契约.md) | 13.07 KB | API 契约 |
| [implementation/01-架构.md](元数据核心模型专家/implementation/01-架构.md) | 8.19 KB | 模型层架构 |
| [implementation/02-实现.md](元数据核心模型专家/implementation/02-实现.md) | 7.53 KB | 核心实现 |
| [implementation/03-数据流转.md](元数据核心模型专家/implementation/03-数据流转.md) | 6.59 KB | 数据流转 |
| [implementation/04-模型.md](元数据核心模型专家/implementation/04-模型.md) | 8.98 KB | 数据模型 |
| [implementation/05-接口.md](元数据核心模型专家/implementation/05-接口.md) | 9.89 KB | 接口说明 |

### 2.2 数据源管理子专家（8 份）

**路径**: `元数据核心模型专家/sub-experts/数据源管理子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](元数据核心模型专家/sub-experts/数据源管理子专家/agent.md) | 4.04 KB | 子专家名片 |
| [C0-使用总览.md](元数据核心模型专家/sub-experts/数据源管理子专家/C0-使用总览.md) | 5.54 KB | 使用总览 |
| [C1-能力契约.md](元数据核心模型专家/sub-experts/数据源管理子专家/C1-能力契约.md) | 10.74 KB | 能力契约 |
| [implementation/01-架构.md](元数据核心模型专家/sub-experts/数据源管理子专家/implementation/01-架构.md) | 5.94 KB | 架构 |
| [implementation/02-实现.md](元数据核心模型专家/sub-experts/数据源管理子专家/implementation/02-实现.md) | 15.10 KB | 核心实现 |
| [implementation/03-数据流转.md](元数据核心模型专家/sub-experts/数据源管理子专家/implementation/03-数据流转.md) | 9.10 KB | 数据流转 |
| [implementation/04-模型.md](元数据核心模型专家/sub-experts/数据源管理子专家/implementation/04-模型.md) | 7.69 KB | 数据模型 |
| [implementation/05-接口.md](元数据核心模型专家/sub-experts/数据源管理子专家/implementation/05-接口.md) | 7.08 KB | 接口说明 |

### 2.3 结果表管理子专家（8 份）

**路径**: `元数据核心模型专家/sub-experts/结果表管理子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](元数据核心模型专家/sub-experts/结果表管理子专家/agent.md) | 4.21 KB | 子专家名片 |
| [C0-使用总览.md](元数据核心模型专家/sub-experts/结果表管理子专家/C0-使用总览.md) | 6.63 KB | 使用总览 |
| [C1-能力契约.md](元数据核心模型专家/sub-experts/结果表管理子专家/C1-能力契约.md) | 9.12 KB | 能力契约 |
| [implementation/01-架构.md](元数据核心模型专家/sub-experts/结果表管理子专家/implementation/01-架构.md) | 6.70 KB | 架构 |
| [implementation/02-实现.md](元数据核心模型专家/sub-experts/结果表管理子专家/implementation/02-实现.md) | 16.13 KB | 核心实现 |
| [implementation/03-数据流转.md](元数据核心模型专家/sub-experts/结果表管理子专家/implementation/03-数据流转.md) | 7.74 KB | 数据流转 |
| [implementation/04-模型.md](元数据核心模型专家/sub-experts/结果表管理子专家/implementation/04-模型.md) | 6.75 KB | 数据模型 |
| [implementation/05-接口.md](元数据核心模型专家/sub-experts/结果表管理子专家/implementation/05-接口.md) | 6.23 KB | 接口说明 |

---

## 三、专家 2：存储与数据链路（24 份）

**路径**: `存储与数据链路专家/`
**覆盖**: `storage.py`(335KB / 342,724 B), `data_link/`(11 py), `es_snapshot.py`(55KB / 56,179 B), `influxdb_cluster.py`(35KB / 35,404 B), `vm/`(8 py)

### 3.1 专家层（8 份）

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](存储与数据链路专家/agent.md) | 3.48 KB | 专家名片 |
| [C0-使用总览.md](存储与数据链路专家/C0-使用总览.md) | 5.50 KB | 黑盒使用文档 |
| [C1-能力契约.md](存储与数据链路专家/C1-能力契约.md) | 9.26 KB | API 契约 |
| [implementation/01-架构.md](存储与数据链路专家/implementation/01-架构.md) | 8.55 KB | 存储引擎架构 |
| [implementation/02-实现.md](存储与数据链路专家/implementation/02-实现.md) | 7.57 KB | 核心实现 |
| [implementation/03-数据流转.md](存储与数据链路专家/implementation/03-数据流转.md) | 6.05 KB | 数据流转 |
| [implementation/04-模型.md](存储与数据链路专家/implementation/04-模型.md) | 13.53 KB | 数据模型 |
| [implementation/05-接口.md](存储与数据链路专家/implementation/05-接口.md) | 11.62 KB | 接口说明 |

### 3.2 存储引擎子专家（8 份）

**路径**: `存储与数据链路专家/sub-experts/存储引擎子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](存储与数据链路专家/sub-experts/存储引擎子专家/agent.md) | 1.46 KB | 子专家名片 |
| [C0-使用总览.md](存储与数据链路专家/sub-experts/存储引擎子专家/C0-使用总览.md) | 2.43 KB | 使用总览 |
| [C1-能力契约.md](存储与数据链路专家/sub-experts/存储引擎子专家/C1-能力契约.md) | 4.76 KB | 能力契约 |
| [implementation/01-架构.md](存储与数据链路专家/sub-experts/存储引擎子专家/implementation/01-架构.md) | 4.67 KB | 架构 |
| [implementation/02-实现.md](存储与数据链路专家/sub-experts/存储引擎子专家/implementation/02-实现.md) | 3.86 KB | 核心实现 |
| [implementation/03-数据流转.md](存储与数据链路专家/sub-experts/存储引擎子专家/implementation/03-数据流转.md) | 2.82 KB | 数据流转 |
| [implementation/04-模型.md](存储与数据链路专家/sub-experts/存储引擎子专家/implementation/04-模型.md) | 8.20 KB | 数据模型 |
| [implementation/05-接口.md](存储与数据链路专家/sub-experts/存储引擎子专家/implementation/05-接口.md) | 5.92 KB | 接口说明 |

### 3.3 数据链路子专家（8 份）

**路径**: `存储与数据链路专家/sub-experts/数据链路子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](存储与数据链路专家/sub-experts/数据链路子专家/agent.md) | 1.99 KB | 子专家名片 |
| [C0-使用总览.md](存储与数据链路专家/sub-experts/数据链路子专家/C0-使用总览.md) | 2.92 KB | 使用总览 |
| [C1-能力契约.md](存储与数据链路专家/sub-experts/数据链路子专家/C1-能力契约.md) | 3.77 KB | 能力契约 |
| [implementation/01-架构.md](存储与数据链路专家/sub-experts/数据链路子专家/implementation/01-架构.md) | 2.81 KB | 架构 |
| [implementation/02-实现.md](存储与数据链路专家/sub-experts/数据链路子专家/implementation/02-实现.md) | 4.77 KB | 核心实现 |
| [implementation/03-数据流转.md](存储与数据链路专家/sub-experts/数据链路子专家/implementation/03-数据流转.md) | 3.49 KB | 数据流转 |
| [implementation/04-模型.md](存储与数据链路专家/sub-experts/数据链路子专家/implementation/04-模型.md) | 6.05 KB | 数据模型 |
| [implementation/05-接口.md](存储与数据链路专家/sub-experts/数据链路子专家/implementation/05-接口.md) | 5.15 KB | 接口说明 |

---

## 四、专家 3：空间与自定义上报（25 份）

**路径**: `空间与自定义上报专家/`
**覆盖**: `space/`(9 py), `custom_report/`(6 py), `record_rule/`(5 py，含 `v4/` 子包 11 py)

### 4.1 专家层（9 份）

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](空间与自定义上报专家/agent.md) | 2.09 KB | 专家名片 |
| [C0-使用总览.md](空间与自定义上报专家/C0-使用总览.md) | 4.37 KB | 黑盒使用文档 |
| [C1-能力契约.md](空间与自定义上报专家/C1-能力契约.md) | 11.99 KB | API 契约 |
| [CHANGELOG.md](空间与自定义上报专家/CHANGELOG.md) | 3.36 KB | 变更日志 |
| [implementation/01-架构.md](空间与自定义上报专家/implementation/01-架构.md) | 8.11 KB | 空间与上报架构 |
| [implementation/02-实现.md](空间与自定义上报专家/implementation/02-实现.md) | 9.06 KB | 核心实现 |
| [implementation/03-数据流转.md](空间与自定义上报专家/implementation/03-数据流转.md) | 8.16 KB | 数据流转 |
| [implementation/04-模型.md](空间与自定义上报专家/implementation/04-模型.md) | 8.65 KB | 数据模型 |
| [implementation/05-接口.md](空间与自定义上报专家/implementation/05-接口.md) | 11.66 KB | 接口说明 |

### 4.2 空间管理子专家（8 份）

**路径**: `空间与自定义上报专家/sub-experts/空间管理子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](空间与自定义上报专家/sub-experts/空间管理子专家/agent.md) | 2.28 KB | 子专家名片 |
| [C0-使用总览.md](空间与自定义上报专家/sub-experts/空间管理子专家/C0-使用总览.md) | 4.46 KB | 使用总览 |
| [C1-能力契约.md](空间与自定义上报专家/sub-experts/空间管理子专家/C1-能力契约.md) | 14.07 KB | 能力契约 |
| [implementation/01-架构.md](空间与自定义上报专家/sub-experts/空间管理子专家/implementation/01-架构.md) | 8.87 KB | 架构 |
| [implementation/02-实现.md](空间与自定义上报专家/sub-experts/空间管理子专家/implementation/02-实现.md) | 9.58 KB | 核心实现 |
| [implementation/03-数据流转.md](空间与自定义上报专家/sub-experts/空间管理子专家/implementation/03-数据流转.md) | 8.29 KB | 数据流转 |
| [implementation/04-模型.md](空间与自定义上报专家/sub-experts/空间管理子专家/implementation/04-模型.md) | 8.34 KB | 数据模型 |
| [implementation/05-接口.md](空间与自定义上报专家/sub-experts/空间管理子专家/implementation/05-接口.md) | 9.02 KB | 接口说明 |

### 4.3 自定义上报子专家（8 份）

**路径**: `空间与自定义上报专家/sub-experts/自定义上报子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](空间与自定义上报专家/sub-experts/自定义上报子专家/agent.md) | 2.29 KB | 子专家名片 |
| [C0-使用总览.md](空间与自定义上报专家/sub-experts/自定义上报子专家/C0-使用总览.md) | 5.23 KB | 使用总览 |
| [C1-能力契约.md](空间与自定义上报专家/sub-experts/自定义上报子专家/C1-能力契约.md) | 11.86 KB | 能力契约 |
| [implementation/01-架构.md](空间与自定义上报专家/sub-experts/自定义上报子专家/implementation/01-架构.md) | 8.30 KB | 架构 |
| [implementation/02-实现.md](空间与自定义上报专家/sub-experts/自定义上报子专家/implementation/02-实现.md) | 9.83 KB | 核心实现 |
| [implementation/03-数据流转.md](空间与自定义上报专家/sub-experts/自定义上报子专家/implementation/03-数据流转.md) | 8.07 KB | 数据流转 |
| [implementation/04-模型.md](空间与自定义上报专家/sub-experts/自定义上报子专家/implementation/04-模型.md) | 8.59 KB | 数据模型 |
| [implementation/05-接口.md](空间与自定义上报专家/sub-experts/自定义上报子专家/implementation/05-接口.md) | 8.83 KB | 接口说明 |

---

## 五、专家 4：任务调度与运维（8 份）

**路径**: `任务调度与运维专家/`
**覆盖**: `task/`(20 py), `management/commands/`(66), `tools/`, `data/`, `migrations/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](任务调度与运维专家/agent.md) | 8.53 KB | 专家名片 |
| [C0-使用总览.md](任务调度与运维专家/C0-使用总览.md) | 15.36 KB | 黑盒使用文档 |
| [C1-能力契约.md](任务调度与运维专家/C1-能力契约.md) | 13.46 KB | 能力契约 |
| [implementation/01-架构.md](任务调度与运维专家/implementation/01-架构.md) | 11.96 KB | 任务调度架构 |
| [implementation/02-实现.md](任务调度与运维专家/implementation/02-实现.md) | 15.89 KB | 核心实现 |
| [implementation/03-数据流转.md](任务调度与运维专家/implementation/03-数据流转.md) | 9.73 KB | 数据流转 |
| [implementation/04-模型.md](任务调度与运维专家/implementation/04-模型.md) | 13.66 KB | 数据模型 |
| [implementation/05-接口.md](任务调度与运维专家/implementation/05-接口.md) | 14.97 KB | 接口说明 |

---

## 六、专家 5：API与工具库（24 份）

**路径**: `API与工具库专家/`
**覆盖**: `resources/`(11 py), `service/`(16 py), `utils/`(15 py), `models/bcs/`

### 6.1 专家层（8 份）

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](API与工具库专家/agent.md) | 8.69 KB | 专家名片 |
| [C0-使用总览.md](API与工具库专家/C0-使用总览.md) | 9.71 KB | 黑盒使用文档 |
| [C1-能力契约.md](API与工具库专家/C1-能力契约.md) | 15.82 KB | API 契约 |
| [implementation/01-架构.md](API与工具库专家/implementation/01-架构.md) | 11.93 KB | API与工具架构 |
| [implementation/02-实现.md](API与工具库专家/implementation/02-实现.md) | 11.04 KB | 核心实现 |
| [implementation/03-数据流转.md](API与工具库专家/implementation/03-数据流转.md) | 7.43 KB | 数据流转 |
| [implementation/04-模型.md](API与工具库专家/implementation/04-模型.md) | 9.64 KB | 数据模型 |
| [implementation/05-接口.md](API与工具库专家/implementation/05-接口.md) | 16.13 KB | 接口说明 |

### 6.2 API资源子专家（8 份）

**路径**: `API与工具库专家/sub-experts/API资源子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](API与工具库专家/sub-experts/API资源子专家/agent.md) | 4.06 KB | 子专家名片 |
| [C0-使用总览.md](API与工具库专家/sub-experts/API资源子专家/C0-使用总览.md) | 3.33 KB | 使用总览 |
| [C1-能力契约.md](API与工具库专家/sub-experts/API资源子专家/C1-能力契约.md) | 7.30 KB | 能力契约 |
| [implementation/01-架构.md](API与工具库专家/sub-experts/API资源子专家/implementation/01-架构.md) | 12.46 KB | 架构 |
| [implementation/02-实现.md](API与工具库专家/sub-experts/API资源子专家/implementation/02-实现.md) | 8.95 KB | 核心实现 |
| [implementation/03-数据流转.md](API与工具库专家/sub-experts/API资源子专家/implementation/03-数据流转.md) | 6.80 KB | 数据流转 |
| [implementation/04-模型.md](API与工具库专家/sub-experts/API资源子专家/implementation/04-模型.md) | 7.34 KB | 数据模型 |
| [implementation/05-接口.md](API与工具库专家/sub-experts/API资源子专家/implementation/05-接口.md) | 8.77 KB | 接口说明 |

### 6.3 BCS与工具库子专家（8 份）

**路径**: `API与工具库专家/sub-experts/BCS与工具库子专家/`

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](API与工具库专家/sub-experts/BCS与工具库子专家/agent.md) | 4.28 KB | 子专家名片 |
| [C0-使用总览.md](API与工具库专家/sub-experts/BCS与工具库子专家/C0-使用总览.md) | 8.85 KB | 使用总览 |
| [C1-能力契约.md](API与工具库专家/sub-experts/BCS与工具库子专家/C1-能力契约.md) | 13.46 KB | 能力契约 |
| [implementation/01-架构.md](API与工具库专家/sub-experts/BCS与工具库子专家/implementation/01-架构.md) | 10.19 KB | 架构 |
| [implementation/02-实现.md](API与工具库专家/sub-experts/BCS与工具库子专家/implementation/02-实现.md) | 13.04 KB | 核心实现 |
| [implementation/03-数据流转.md](API与工具库专家/sub-experts/BCS与工具库子专家/implementation/03-数据流转.md) | 6.80 KB | 数据流转 |
| [implementation/04-模型.md](API与工具库专家/sub-experts/BCS与工具库子专家/implementation/04-模型.md) | 7.66 KB | 数据模型 |
| [implementation/05-接口.md](API与工具库专家/sub-experts/BCS与工具库子专家/implementation/05-接口.md) | 13.30 KB | 接口说明 |

---

## 七、专家 6：元数据种子数据与数据字典（9 份）

**路径**: `元数据种子数据与数据字典专家/`
**覆盖**: 活跃树 `bkmonitor/metadata/data/` 7 个种子文件（JSON/TXT）+ `k8s_metrics/` 27 YAML + 加载机制（Migration + 运行时）；冻结树 `old_metadata` 同结构但不生效

| 文件 | 大小 | 说明 |
|------|------|------|
| [agent.md](元数据种子数据与数据字典专家/agent.md) | 7.60 KB | 专家名片 |
| [C0-使用总览.md](元数据种子数据与数据字典专家/C0-使用总览.md) | 11.39 KB | 黑盒使用文档 |
| [C1-能力契约.md](元数据种子数据与数据字典专家/C1-能力契约.md) | 23.60 KB | 种子数据文件结构契约 + 加载函数契约 + UnifyQuery 对接契约 |
| [implementation/01-架构.md](元数据种子数据与数据字典专家/implementation/01-架构.md) | 13.84 KB | 种子数据架构：三层映射、加载机制 |
| [implementation/02-实现.md](元数据种子数据与数据字典专家/implementation/02-实现.md) | 18.19 KB | 加载函数实现、格式转换、缓存机制 |
| [implementation/03-数据流转.md](元数据种子数据与数据字典专家/implementation/03-数据流转.md) | 16.08 KB | JSON→Model→DB→UnifyQuery 全链路 |
| [implementation/04-模型.md](元数据种子数据与数据字典专家/implementation/04-模型.md) | 26.40 KB | 12 种文件结构详解、tag 角色、label 体系 |
| [implementation/05-接口.md](元数据种子数据与数据字典专家/implementation/05-接口.md) | 12.05 KB | 加载函数接口签名、K8s 接口、调用关系 |
| [CHANGELOG.md](元数据种子数据与数据字典专家/CHANGELOG.md) | 8.55 KB | 变更日志 |

---

## 八、按文档类型分类

| 类型 | 数量 | 说明 |
|------|------|------|
| 专题层 | 4 | topic.md + T0-专题总览 + T1-跨专家契约 + PLAN.md |
| 索引 | 1 | INDEX.md（本文件） |
| agent.md | 14 | 6 专家 + 8 子专家 |
| C0-使用总览 | 14 | 6 专家 + 8 子专家 |
| C1-能力契约 | 14 | 6 专家 + 8 子专家 |
| implementation/01-架构 | 14 | 6 专家 + 8 子专家 |
| implementation/02-实现 | 14 | 6 专家 + 8 子专家 |
| implementation/03-数据流转 | 14 | 6 专家 + 8 子专家 |
| implementation/04-模型 | 14 | 6 专家 + 8 子专家 |
| implementation/05-接口 | 14 | 6 专家 + 8 子专家 |
| CHANGELOG | 2 | 空间与自定义上报专家 + 种子数据专家 |

---

## 九、快速查询指南

### 按源码文件查文档

| 源码文件 | 对应专家/子专家 |
|---------|---------------|
| `models/data_source.py` | 元数据核心模型 → 数据源管理子专家 |
| `models/result_table.py` | 元数据核心模型 → 结果表管理子专家 |
| `models/entity_relation.py` | 元数据核心模型（专家层，跨模块标注） |
| `models/constants.py` | T0-专题总览（结构化索引，不归属单一专家） |
| `models/storage.py` | 存储与数据链路 → 存储引擎子专家 |
| `models/data_link/` | 存储与数据链路 → 数据链路子专家 |
| `models/es_snapshot.py` | 存储与数据链路 → 存储引擎子专家 |
| `models/influxdb_cluster.py` | 存储与数据链路 → 存储引擎子专家 |
| `models/vm/` | 存储与数据链路 → 存储引擎子专家 |
| `models/space/` | 空间与自定义上报 → 空间管理子专家 |
| `models/custom_report/` | 空间与自定义上报 → 自定义上报子专家 |
| `models/record_rule/` | 空间与自定义上报 → 自定义上报子专家 |
| `task/` | 任务调度与运维 |
| `management/commands/` | 任务调度与运维 |
| `resources/` | API与工具库 → API资源子专家 |
| `service/` | API与工具库（契约层）+ 各功能域子专家（实现层） |
| `utils/` | API与工具库 → BCS与工具库子专家 |
| `models/bcs/` | API与工具库 → BCS与工具库子专家 |
| `data/` 种子数据文件 | 元数据种子数据与数据字典专家（活跃树 `bkmonitor/metadata/data/`） |
| `migrations/0002_create_initial_metadata.py` | 元数据种子数据与数据字典专家（活跃树种子入口，238 行） |
| `bkmonitor/bkmonitor/utils/k8s_metric.py` | 元数据种子数据与数据字典专家（活跃树 K8s 指标加载） |
| `bkmonitor-base/.../metadata/migrations/0002_initial_data.py` | 元数据种子数据与数据字典专家（冻结树 `old_metadata`，当前不加载） |
| `bkmonitor-base/.../metadata/utils/k8s_metric.py` | 元数据种子数据与数据字典专家（冻结树版本，当前不加载） |

### 按问题域查文档

| 问题域 | 入口文档 |
|--------|---------|
| 整体架构 | [T0-专题总览.md](T0-专题总览.md) |
| 数据源怎么创建/管理 | [数据源管理子专家/C0-使用总览.md](元数据核心模型专家/sub-experts/数据源管理子专家/C0-使用总览.md) |
| 结果表怎么配置 | [结果表管理子专家/C0-使用总览.md](元数据核心模型专家/sub-experts/结果表管理子专家/C0-使用总览.md) |
| 存储引擎怎么选型 | [存储引擎子专家/C0-使用总览.md](存储与数据链路专家/sub-experts/存储引擎子专家/C0-使用总览.md) |
| 数据链路怎么编排 | [数据链路子专家/C0-使用总览.md](存储与数据链路专家/sub-experts/数据链路子专家/C0-使用总览.md) |
| 空间隔离怎么实现 | [空间管理子专家/C0-使用总览.md](空间与自定义上报专家/sub-experts/空间管理子专家/C0-使用总览.md) |
| 自定义上报怎么接入 | [自定义上报子专家/C0-使用总览.md](空间与自定义上报专家/sub-experts/自定义上报子专家/C0-使用总览.md) |
| 后台任务怎么调度 | [任务调度与运维专家/C0-使用总览.md](任务调度与运维专家/C0-使用总览.md) |
| API 接口怎么调用 | [API资源子专家/C0-使用总览.md](API与工具库专家/sub-experts/API资源子专家/C0-使用总览.md) |
| 工具函数有哪些 | [BCS与工具库子专家/C0-使用总览.md](API与工具库专家/sub-experts/BCS与工具库子专家/C0-使用总览.md) |
| 内置指标/数据源从哪来 | [元数据种子数据与数据字典专家/C0-使用总览.md](元数据种子数据与数据字典专家/C0-使用总览.md) |
| table/field/unit 映射关系 | [元数据种子数据与数据字典专家/C0-使用总览.md](元数据种子数据与数据字典专家/C0-使用总览.md) |

---

## 十、批次完成状态

| 批次 | 内容 | 文档数 | 状态 |
|------|------|--------|------|
| Batch 0 | 专题架构（topic + T0 + PLAN） | 3 | ✅ 已完成 |
| Batch 1 | 专家 1+2+3（含子专家） | 73 | ✅ 已完成 |
| Batch 2 | 专家 4+5（含子专家） | 32 | ✅ 已完成 |
| Batch 3 | INDEX.md 汇总 | 1 | ✅ 已完成 |
| Batch 4 | 专家 6：种子数据与数据字典 | 9 | ✅ 已完成 |
| Batch 5 | 专题层：T1-跨专家契约（数据格式补充） | 1 | ✅ 已完成 |

**总计**: 119 份文档，6 个专家 + 8 个子专家，覆盖率 100%。

---

> **维护说明**: 新增/修改/删除专家或子专家文档后，需同步更新本 INDEX.md 及 [T0-专题总览.md](T0-专题总览.md)。
