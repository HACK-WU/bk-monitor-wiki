# API与工具库专家

> **专题**: 元数据管理专题
> **创建时间**: 2026-07-28
> **最后更新**: 2026-07-28
> **批次**: Batch 2

---

## 一、专家名片

| 属性 | 值 |
|------|-----|
| 名称 | API与工具库专家 |
| 职责 | 管理元数据的 API 接口（Resource 层）、服务层接口契约、通用工具函数库、BCS 容器服务集成 |
| 目录 | `.module-experts/元数据管理专题/API与工具库专家/` |

## 二、覆盖文件清单

### 2.1 Resource 层（活跃树 `bkmonitor/metadata/resources/`，11 个文件）

> ⚠️ 该目录下**没有 `base.py`**。`Resource` 抽象基类来自 `from core.drf_resource import Resource`（实现位于 `bkmonitor/core/drf_resource/base.py`，480 行）。冻结树 `bk-monitor-base/src/bk_monitor_base/metadata/resources/base.py` 里那份是 V2 快照，当前不生效。

| 文件 | 大小 | 内容 |
|------|------|------|
| `resources/__init__.py` | 0.3 KB | 10 条 `from .<模块> import *` 聚合导出 |
| `resources/resources.py` | **162.5 KB**（3671 行） | 核心 Resource 类：数据源 CRUD、结果表 CRUD、字段管理、BCS 集成等 |
| `resources/cluster.py` | 21.1 KB | 集群管理 Resource：注册/查询/修改/删除集群 |
| `resources/bkdata_link.py` | 85.7 KB | 计算平台数据链路 Resource |
| `resources/datalink_operation.py` | 18.3 KB | 数据链路操作 Resource |
| `resources/entity_relation.py` | 21.5 KB | 实体关系 Resource（声明式 API） |
| `resources/log_datalink.py` | 28.3 KB | 日志数据链路 Resource |
| `resources/log_clustering.py` | 21.8 KB | 日志聚类 Resource |
| `resources/resource_storage.py` | 1.7 KB | 业务场景存储引用的内部批量查询接口 |
| `resources/space.py` | 20.2 KB | 空间相关 Resource |
| `resources/vm.py` | 21.3 KB | VM 存储相关 Resource |

### 2.2 Service 层（活跃树 `bkmonitor/metadata/service/`，15 个文件）

| 文件 | 大小 | 内容 |
|------|------|------|
| `service/__init__.py` | 0 B | 空文件 |
| `service/data_source.py` | 7.0 KB | 数据源服务：Kafka/Transfer 集群切换、启停数据源、来源切换 |
| `service/storage_details.py` | 17.9 KB | 存储详情服务：结果表与数据源详情查询、集群详情 |
| `service/sync_metadata.py` | 12.8 KB | 元数据同步：Kafka/ES/VM 元数据同步 |
| `service/space_redis.py` | 8.7 KB | 空间 Redis 服务：空间配置缓存、ES 别名 / ES table_id / Doris 明细推送 |
| `service/cluster_status.py` | 14.6 KB | 集群状态探测（`ClusterStatusService`，线程池并发探测） |
| `service/clustering_kafka.py` | 2.9 KB | 聚类 Kafka 解析（`resolve_clustering_kafka`） |
| `service/es_storage.py` | 22.6 KB | ES 存储服务：索引运行时统计、索引设置、索引查询 |
| `service/doris_job.py` | 8.2 KB | Doris 作业编排（建表 DDL、状态回写） |
| `service/doris_job_config.py` | 6.4 KB | Doris 作业配置渲染（标识符引用、关系替换） |
| `service/federation_data_link.py` | 21.6 KB | 联邦集群数据链路（拓扑校验、路由构建） |
| `service/influxdb_instance.py` | 2.2 KB | InfluxDB 实例服务 |
| `service/resource_storage.py` | 34.9 KB | 业务场景存储引用查询（`ResourceStorageQuery`） |
| `service/result_table_storage_status.py` | 45.1 KB | 结果表存储状态探测（调度器、有界线程池、分段状态） |
| `service/vm_short_link.py` | 27.2 KB | VM 短链（data_label 归一化、结果表 option 维护） |
| `service/vm_storage.py` | 11.9 KB | VM 存储服务：InfluxDB 路由切换、VM 链路查询 |

### 2.3 Utils 工具库

活跃树 `bkmonitor/metadata/utils/` 只有 **15 个文件**（14 个模块 + `__init__.py`），其余常用工具分布在仓库其它 utils 包，原表把二者混在一起并误记为「34 个文件」，已订正如下。

**`bkmonitor/metadata/utils/`（模块自带，15 个文件）**

| 分组 | 文件 | 说明 |
|------|------|------|
| **加密/哈希** | `hash_util.py`（2.7 KB） | MD5 哈希（对象→哈希值），供 Consul 比对使用 |
| **时间** | `go_time.py`（0.8 KB） | Go 时间格式解析 |
| **Consul** | `consul_tools.py`（5.4 KB） | HashConsul（MD5 比对后写入） |
| **Redis** | `redis_tools.py`（4.9 KB） | RedisTools 封装（Hash/Set/PubSub） |
| **数据库** | `db.py`（4.8 KB） | 数据库工具（多租户连接路由） |
| **元数据工具** | `basic.py`（4.4 KB） | 基础工具函数 |
| **外部集成** | `bcs.py`（9.4 KB）、`bkbase.py`（8.1 KB）、`gse.py`（6.5 KB）、`data_link.py`（4.6 KB） | BCS 集群工具 / 计算平台 / GSE / 数据链路 |
| **存储** | `es_tools.py`（5.1 KB）、`influxdb_tools.py`（4.4 KB）、`default_cluster.py`（0.7 KB） | ES 客户端 / InfluxDB 工具 / 默认集群 |

**仓库其它 utils 包（metadata 通过 import 复用，不属本模块目录）**

| 分组 | 位置 | 说明 |
|------|------|------|
| **加密** | `bkmonitor/utils/cipher.py` | AES 加密（DataID → Token） |
| **时间** | `bkmonitor/utils/time_tools.py`、`bkmonitor/utils/time_format.py` | 时区转换/时间范围/格式化、时间格式常量 |
| **请求/上下文** | `bkmonitor/utils/request.py`、`local.py`、`user.py`、`tenant.py`、`serializers.py` | 请求获取、线程本地、用户工具、租户转换、TenantIdField |
| **数据库** | `bkmonitor/utils/db.py` | 通用数据库工具 |
| **K8S** | `bkmonitor/utils/k8s_metric.py`、`kubernetes.py` | K8S 内置指标、K8S 客户端 |
| **采集器配置** | `bkmonitor/utils/bk_collector_config.py` | 采集器配置工具 |
| **分布式锁** | `alarm_backends/core/lock/service_lock.py` | `share_lock` 装饰器（**不在** `utils/lock.py`） |
| **一致性哈希** | `alarm_backends/management/hashring.py` | 一致性哈希环（**不在** `utils/hashring.py`） |
| **Redis 客户端** | `packages/utils/redis_client.py` | RedisClient 连接管理（**不在** `metadata/utils/`） |

### 2.4 BCS 模型（5 个 py，含 `__init__.py`）

| 文件 | 大小 | 行数 | 内容 |
|------|------|------|------|
| `models/bcs/__init__.py` | 1.0 KB | 24 | 导出 BCSClusterInfo, ServiceMonitorInfo, PodMonitorInfo, ReplaceConfig, LogCollectorInfo, BcsFederalClusterInfo |
| `models/bcs/cluster.py` | 31.0 KB | 684 | BCSClusterInfo 模型：集群注册、DataID 管理、资源初始化（class 定义在第 27 行，`BcsFederalClusterInfo` 在 640 行） |
| `models/bcs/resource.py` | 22.9 KB | 563 | BCSResource 抽象基类（第 29 行）、PodMonitorInfo（461）、ServiceMonitorInfo（469）、LogCollectorInfo（477） |
| `models/bcs/replace.py` | 6.3 KB | 189 | ReplaceConfig 替换配置模型 |
| `models/bcs/utils.py` | 3.6 KB | 106 | BCS 工具函数（`ensure_data_id_resource` / `get_bcs_dataids` / `change_cluster_router` / `get_bcs_space_by_biz`） |

## 三、子专家列表

| 子专家 | 覆盖范围 | 重点文件 |
|--------|---------|---------|
| API资源子专家 | resources/ 全包 + service/ 服务层 | `resources.py`(162.5KB), `cluster.py`, `entity_relation.py`, `bkdata_link.py` |
| BCS与工具库子专家 | models/bcs/ + metadata/utils/ 全包 | `bcs/cluster.py`(31KB), `metadata/utils/`(15文件) |

## 四、与其他专家的关系

| 关系 | 对象 | 描述 |
|------|------|------|
| **上游依赖** | 专家1（元数据核心模型） | Resource 层通过 Service 层读写 DataSource、ResultTable 等模型 |
| | 专家2（存储与数据链路） | Resource 层通过 Service 层配置存储引擎、管理数据链路 |
| | 专家3（空间与自定义上报） | Resource 层通过 Service 层管理空间、自定义上报 |
| **下游被依赖** | 外部 API 网关（`api/metadata/default.py`） | 将 Resource 暴露为 HTTP 端点 |
| | 内核 API（`kernel_api/`） | 内核直连 Resource |
| **契约边界** | service/ 接口契约归本专家 | 实现细节归对应功能域子专家（如 `space_redis.py` 实现归空间管理子专家） |
| **公共依赖** | `core/drf_resource/` | Resource 框架基类（外部框架） |
| | `models/constants.py` (139KB) | 全局常量（T0 统一索引） |
| | `models/serializers.py` | ModelSerializer（公共序列化器） |

## 五、关键约束

- `resources/resources.py` (162.5 KB / 3671 行) 是 `resources/` 下最大单文件，不要全文读取，聚焦核心 Resource 类
- `metadata/resources/` 下**没有 `base.py`**；`Resource` 基类来自 `bkmonitor/core/drf_resource/base.py`（经 `from core.drf_resource import Resource` 引入）
- `metadata/utils/` 只有 15 个模块，其余工具（cipher / time_tools / request / tenant / serializers / k8s_metric / bk_collector_config）在 `bkmonitor/utils/`，锁与哈希环在 `alarm_backends/`
- BCS 模型（`models/bcs/`）仅覆盖 metadata 侧模型定义，APM 层的 BCS 操作不在本专题范围
