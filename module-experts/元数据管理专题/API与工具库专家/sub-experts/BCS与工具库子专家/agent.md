# BCS与工具库子专家

> **父专家**: API与工具库专家
> **专题**: 元数据管理专题
> **创建时间**: 2026-07-28
> **最后更新**: 2026-11-26

---

## 一、子专家名片

| 属性 | 值 |
|------|-----|
| 名称 | BCS与工具库子专家 |
| 职责 | 覆盖 metadata 模块的 Utils 工具库（`metadata/utils/` 共 15 个平铺模块）和 BCS 模型（`metadata/models/bcs/` 共 5 个 py，含 `__init__.py`），负责工具函数封装、BCS 集群模型与 K8S 资源管理 |
| 目录 | `.module-experts/元数据管理专题/API与工具库专家/sub-experts/BCS与工具库子专家/` |

## 二、覆盖文件清单

### 2.1 Utils 工具库（`metadata/utils/`，15 个平铺模块，无子目录）

| 文件 | 大小 | 行数 | 核心内容 |
|------|------|------|---------|
| `__init__.py` | 0.7 KB | 10 | 包导出 |
| `basic.py` | 4.4 KB | 113 | 基础工具函数 |
| `bcs.py` | 9.4 KB | 218 | `get_bcs_dataids()` / `change_cluster_router()` / `get_bcs_space_by_biz()` |
| `bkbase.py` | 8.1 KB | 193 | 计算平台（bkbase）集成 |
| `consul_tools.py` | 5.4 KB | 135 | `HashConsul`（MD5 比对后写入） |
| `data_link.py` | 4.6 KB | 117 | 数据链路工具 |
| `db.py` | 4.8 KB | 154 | 数据库工具 |
| `default_cluster.py` | 0.7 KB | 20 | 默认集群获取 |
| `env.py` | 1.5 KB | 41 | 环境变量 |
| `es_tools.py` | 5.1 KB | 134 | ES 客户端 |
| `go_time.py` | 0.8 KB | 13 | Go 时间格式常量 |
| `gse.py` | 6.5 KB | 151 | GSE 集成 |
| `hash_util.py` | 2.7 KB | 98 | `object_md5()` 对象哈希 |
| `influxdb_tools.py` | 4.4 KB | 127 | InfluxDB 工具 |
| `redis_tools.py` | 4.9 KB | 164 | `RedisTools` 封装（Hash/Set/PubSub） |

本专题用到但**不在** `metadata/utils/` 下的工具（原文误列在此）真实位置：

| 工具 | 真实位置 |
|------|---------|
| `share_lock` | `alarm_backends/core/lock/service_lock.py:110` |
| `hashring` | `alarm_backends/management/hashring.py` |
| `BKConsul` | `bkmonitor/utils/consul.py` |
| `TenantIdField` | `bkmonitor/utils/serializers.py:170` |
| `tenant` 转换函数 | `bkmonitor/utils/tenant.py` |
| `cipher` | `bkmonitor/utils/cipher.py` |
| `time_tools` / `time_format` | `bkmonitor/utils/time_tools.py` / `time_format.py` |
| `k8s_metric` / `kubernetes` | `bkmonitor/utils/k8s_metric.py` / `kubernetes.py` |
| `bk_collector_config` | `bkmonitor/utils/bk_collector_config.py` |

> 不存在于活跃树、原文误列：`utils/lock.py`、`utils/tools.py`、`utils/space.py`、`utils/api_request.py`、`utils/es_curator.py`、`utils/dataflow_auth.py`、`utils/version.py`。

### 2.2 BCS 模型（`metadata/models/bcs/`）

| 文件 | 大小 | 行数 | 核心内容 |
|------|------|------|---------|
| `__init__.py` | 1.0 KB | — | 导出 BCSClusterInfo, ServiceMonitorInfo, PodMonitorInfo, ReplaceConfig, LogCollectorInfo, BcsFederalClusterInfo |
| `cluster.py` | **31 KB** | 684 | BCSClusterInfo — K8S 集群信息（核心模型） |
| `resource.py` | 23 KB | 563 | BCSResource 抽象基类 → ServiceMonitorInfo, PodMonitorInfo, LogCollectorInfo |
| `replace.py` | 6.5 KB | 189 | ReplaceConfig — 替换配置 |
| `utils.py` | 3.7 KB | 106 | `is_missing_custom_resource_definition`, `is_equal_dict`, `is_equal_config`, `ensure_data_id_resource` |

## 三、与其他子专家的关系

| 关系 | 对象 | 描述 |
|------|------|------|
| **上游依赖** | 专家1（元数据核心模型） | BCS 模型依赖 DataSource、ResultTable、TimeSeriesGroup、EventGroup |
| **同级** | API资源子专家 | Resource 层通过 utils/ 工具函数和 BCS 模型完成业务逻辑 |
| **契约边界** | utils/ 工具函数归本子专家 | 函数签名与实现细节均归本子专家 |

## 四、关键约束

- `models/bcs/cluster.py`（31 KB / 684 行）是 BCS 核心模型，聚焦 `BCSClusterInfo.init_resource()` 和 DataID 创建流程
- `metadata/utils/bcs.py`（9.4 KB / 218 行）是 BCS 元数据工具，聚焦 `get_bcs_dataids()` / `change_cluster_router()` / `get_bcs_space_by_biz()`
- `BcsKubeClient` 不在 `metadata/utils/bcs.py`，而在 `bkmonitor/utils/bcs.py:36`（k8s 客户端构造与请求超时）
- `metadata/utils/` 仅 15 个平铺模块，无子目录；工具函数设计原则：无状态、单一职责、低耦合、可测试
- `HashConsul` 的 MD5 比对机制是减少 Consul 写入压力的关键设计
