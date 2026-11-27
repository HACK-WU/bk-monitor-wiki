# 采集下发子专家

> 父专家：[数据采集专家](../../agent.md)
> 本子专家路径：`数据采集专家/sub-experts/采集下发子专家/`
> 创建日期：2026-11-24
> 资产基线 commit：`5d7beee77e`
> 一句话职责：覆盖采集配置下发通道的安装器多态层——按采集类型分派节点管理 V2 订阅、K8s/BCS 动态资源、腾讯云 ConfigMap 生命周期三类安装器，统一「安装 / 升级 / 回滚 / 启停 / 重试 / 终止 / 状态查询」的调用契约。

## 模块范围

本子专家聚焦采集配置「下发到目标」的通道实现，源码范围为：

| 文件 | 说明 |
|------|------|
| `monitor_web/collecting/deploy/__init__.py` | 安装器工厂：按 `collect_type` 分派安装器类，聚合批量统计 |
| `monitor_web/collecting/deploy/base.py` | `BaseInstaller` 抽象基类与 `CollectionStatistics` 实例统计 |
| `monitor_web/collecting/deploy/node_man.py` | `NodeManInstaller`：节点管理 V2 订阅通道 |
| `monitor_web/collecting/deploy/k8s.py` | `K8sInstaller`：BCS/K8s 动态资源通道 |
| `monitor_web/collecting/deploy/qcloud_lifecycle.py` | `TencentCloudInstaller`：腾讯云 ConfigMap 生命周期（行锁 + 对账） |
| `monitor_web/collecting/deploy/tencent_cloud.py` | 腾讯云资源渲染与 Apply 策略（资源构造层，不落库） |
| `monitor_web/collecting/tencent_cloud.py` | 腾讯云 ConfigMap 纯静态校验层（不触云 API、不改部署状态） |

## 覆盖的安装器类清单

| 类 / 函数 | 角色 | 一句话 |
|-----------|------|--------|
| `BaseInstaller` | 抽象基类（`abc.ABC`） | 定义 13 个生命周期抽象方法与统一 `__init__` |
| `CollectionStatistics` | 统计值对象（`dataclass(frozen=True)`） | 承载 total / failed / pending / running 四元统计 |
| `NodeManInstaller` | 安装器实现（继承基类） | 通过节点管理 V2 订阅完成下发、启停、升级、回滚、状态 |
| `K8sInstaller` | 安装器实现（继承基类） | 通过 BCS 集群 K8s API 渲染并下发动态资源 |
| `TencentCloudInstaller` | 安装器实现（继承 `K8sInstaller`） | 在 K8s 通道上加行锁、归属校验与资源对账 |
| `get_collect_installer_class` | 模块级工厂 | 按采集类型返回安装器类 |
| `get_collect_installer` | 模块级工厂 | 按采集类型实例化安装器 |
| `fetch_collection_statistics` | 模块级聚合 | 按安装器分组后批量查询实例统计 |

## 契约层就绪状态

| 资产 | 状态 |
|------|------|
| [C0-使用总览.md](./C0-使用总览.md) | 就绪（能力清单 + 使用边界 + 10 条已知问题） |
| [C1-能力契约.md](./C1-能力契约.md) | 就绪（3 个模块级函数 + 5 个类 / 静态层公共方法契约） |
| [implementation/01-架构.md](./implementation/01-架构.md) | 就绪（分派逻辑 + 继承关系 + 生命周期动作映射 + 分层边界） |

## 边界

- 不覆盖采集配置本身的 CRUD、克隆、参数脱敏——见兄弟子专家「配置管理子专家」。
- 不覆盖目标解析、实例状态树、运行预览、状态轮询的编排——见兄弟子专家「执行状态子专家」。
- 不覆盖插件定义、版本打包与 `collector_json` 模板内容——属于插件管理模块。
- 不覆盖节点管理 / BCS 平台侧的接口实现与鉴权——分别属于节点管理、BCS 平台。
- 不覆盖元数据侧的 DataID / 结果表落库——属于元数据模块。

## 相邻子专家

| 子专家 | 一句话职责 |
|--------|-----------|
| [配置管理子专家](../配置管理子专家/agent.md) | 采集配置的 CRUD、克隆、改名、启停、升级、回滚、目标解析与参数脱敏 |
| [执行状态子专家](../执行状态子专家/agent.md) | 目标状态、实例状态、运行预览、状态拓扑树与状态轮询 |
