# API资源子专家

> **父专家**: API与工具库专家
> **专题**: 元数据管理专题
> **创建时间**: 2026-07-28
> **最后更新**: 2026-11-26

---

## 一、子专家名片

| 属性 | 值 |
|------|-----|
| 名称 | API资源子专家 |
| 职责 | 覆盖 metadata 模块的 Resource 层（`metadata/resources/`，11 个文件）和 Service 层（`metadata/service/`，15 个文件），负责 API 接口定义、请求处理流程、服务层接口契约 |
| 目录 | `.module-experts/元数据管理专题/API与工具库专家/sub-experts/API资源子专家/` |

## 二、覆盖文件清单

> ⚠️ `metadata/resources/` 下**没有 `base.py`**；`Resource` 抽象基类来自 `from core.drf_resource import Resource`（实现在 `bkmonitor/core/drf_resource/base.py`）。

### 2.1 Resource 层

| 文件 | 大小 | 核心内容 |
|------|------|---------|
| `resources/__init__.py` | 0.3 KB | 10 条 `from .<模块> import *` 聚合导出 |
| `resources/resources.py` | **162.5 KB**（3671 行） | 核心 Resource：数据源 CRUD、结果表 CRUD、字段管理、BCS 集成等 |
| `resources/cluster.py` | 21.1 KB | 集群管理：注册/查询/修改/删除 |
| `resources/bkdata_link.py` | 85.7 KB | 计算平台数据链路 Resource |
| `resources/datalink_operation.py` | 18.3 KB | 数据链路操作 Resource |
| `resources/entity_relation.py` | 21.5 KB | 实体关系声明式 API |
| `resources/log_datalink.py` | 28.3 KB | 日志数据链路 Resource |
| `resources/log_clustering.py` | 21.8 KB | 日志聚类 Resource |
| `resources/resource_storage.py` | 1.7 KB | 业务场景存储引用的内部批量查询接口 |
| `resources/space.py` | 20.2 KB | 空间管理 Resource |
| `resources/vm.py` | 21.3 KB | VM 存储 Resource |

### 2.2 Service 层

| 文件 | 大小 | 行数 | 核心内容 |
|------|------|------|---------|
| `service/__init__.py` | 0 B | 0 | 空 |
| `service/data_source.py` | 7.0 KB | 169 | 数据源启停与结果表元信息 |
| `service/storage_details.py` | 17.9 KB | 439 | 存储详情（集群/结果表存储态） |
| `service/sync_metadata.py` | 12.8 KB | 298 | 元数据同步（CMDB 拓扑/数据源） |
| `service/space_redis.py` | 8.7 KB | 226 | 空间类型与 Redis 键 |
| `service/cluster_status.py` | 14.6 KB | 373 | 集群状态探测与汇总 |
| `service/clustering_kafka.py` | 2.9 KB | 65 | 聚类 Kafka 主题 |
| `service/es_storage.py` | 22.6 KB | 595 | ES 存储引擎操作 |
| `service/doris_job.py` | 8.2 KB | 194 | Doris 作业 |
| `service/doris_job_config.py` | 6.4 KB | 135 | Doris 作业配置 |
| `service/federation_data_link.py` | 21.6 KB | 520 | 联邦数据链路 |
| `service/influxdb_instance.py` | 2.2 KB | 55 | InfluxDB 实例 |
| `service/resource_storage.py` | 34.9 KB | 756 | 业务/结果表存储映射批量查询 |
| `service/result_table_storage_status.py` | 45.1 KB | 1193 | 结果表存储状态（含 BCS 等） |
| `service/vm_short_link.py` | 27.2 KB | 682 | VM 短链路 |
| `service/vm_storage.py` | 11.9 KB | 285 | VM 存储引擎操作 |

## 三、与其他子专家的关系

| 关系 | 对象 | 描述 |
|------|------|------|
| **上游依赖** | 专家1（元数据核心模型） | Resource 通过 Service 读写 DataSource、ResultTable |
| | 专家2（存储与数据链路） | Resource 通过 Service 配置存储引擎 |
| | 专家3（空间与自定义上报） | Resource 通过 Service 管理空间 |
| **同级** | BCS与工具库子专家 | 本子专家使用 utils/ 工具函数和 BCS 模型 |
| **契约边界** | service/ 接口契约归本子专家 | 实现细节归对应功能域子专家 |

## 四、关键约束

- `resources/resources.py`（162.5 KB / 3671 行）是 `metadata/resources/` 目录下最大的单文件，聚焦核心 Resource 类而非全文
- `service/` 的接口契约归本子专家，实现细节归对应功能域子专家
- `metadata/resources/` 下**没有 `base.py`**；`Resource` 抽象基类来自 `from core.drf_resource import Resource`，实现在 `bkmonitor/core/drf_resource/base.py`，统一负责序列化校验、OpenTelemetry span 与异常透传（不转换为 `BkApiError`）
