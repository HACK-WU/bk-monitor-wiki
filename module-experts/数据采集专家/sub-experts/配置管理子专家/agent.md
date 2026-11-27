# 配置管理子专家

> 父专家：[数据采集专家](../../agent.md)
> 本子专家路径：`数据采集专家/sub-experts/配置管理子专家/`
> 创建日期：2026-11-24
> 资产基线 commit：`5d7beee77e`
> 一句话职责：覆盖采集配置的 CRUD、克隆、改名、启停、升级、回滚、目标解析与参数脱敏的契约与实现。

## 模块范围

本子专家聚焦采集配置「配置本身」的生命周期管理，源码范围为：

| 文件 | 说明 |
|------|------|
| `monitor_web/collecting/resources/backend.py` | 核心资源：列表/详情/改名/启停/删除/克隆/保存/升级/回滚/指标/日志/重试/终止/执行/批量/表查询 |
| `monitor_web/collecting/resources/frontend.py` | 面向前端的详情/目标/变量/部署差异资源 |
| `monitor_web/collecting/params.py` | 参数脱敏（stored_detail）与密码回填（update_password_inplace） |
| `monitor_web/collecting/constant.py` | 状态/操作类型/结果/任务状态常量与复合/简单操作分组 |

## 覆盖的 Resource 清单

backend.py（18 个）：

- `CollectConfigListResource`（config_list）
- `CollectConfigDetailResource`（config_detail）
- `RenameCollectConfigResource`（rename）
- `ToggleCollectConfigStatusResource`（toggle）
- `DeleteCollectConfigResource`（delete）
- `CloneCollectConfigResource`（clone）
- `SaveCollectConfigResource`（save）
- `UpgradeCollectPluginResource`（upgrade）
- `RollbackDeploymentConfigResource`（rollback）
- `GetMetricsResource`（metrics）
- `GetCollectLogDetailResource`（get_collect_log_detail）
- `RetryTargetNodesResource`（retry）
- `RevokeTargetNodesResource`（revoke）
- `RunCollectConfigResource`（run）
- `BatchRevokeTargetNodesResource`（batch_revoke）
- `BatchRetryConfigResource`（batch_retry）
- `BatchRetryResource`（batch_retry_detailed）
- `CollectConfigInfoResource`（无独立路由，供 kernel api 调用）

frontend.py（4 个）：

- `FrontendCollectConfigDetailResource`（frontend_config_detail）
- `FrontendCollectConfigTargetInfoResource`（frontend_target_info）
- `DeploymentConfigDiffResource`（deployment_diff）
- `GetCollectVariablesResource`（get_collect_variables）

## 契约层就绪状态

| 资产 | 状态 |
|------|------|
| [C0-使用总览.md](./C0-使用总览.md) | 就绪 |
| [C1-能力契约.md](./C1-能力契约.md) | 就绪（覆盖 22 个公开 Resource） |
| [implementation/01-架构.md](./implementation/01-架构.md) | 就绪 |

## 边界

- 不覆盖采集下发与安装器多态（`deploy/`、`resources/status.py`）——见兄弟子专家「采集下发子专家」。
- 不覆盖状态轮询、实例状态、运行预览、状态拓扑树——见兄弟子专家「执行状态子专家」。
- 不覆盖腾讯云 ConfigMap 静态校验（`tencent_cloud.py`）、遗留订阅清理（`toolkit.py`）。

## 相邻子专家

| 子专家 | 一句话职责 |
|--------|-----------|
| [执行状态子专家](../执行状态子专家/agent.md) | 目标状态、实例状态、运行预览、状态拓扑树与状态轮询 |
| [采集下发子专家](../采集下发子专家/agent.md) | 安装器多态（节点管理 / K8s / 腾讯云）与配置下发、升级、回滚通道 |
