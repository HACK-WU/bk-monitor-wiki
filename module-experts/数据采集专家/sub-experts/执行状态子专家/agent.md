# 执行状态子专家

**一句话职责**：负责采集配置「部署执行之后」的观测面——采集状态查询（主机 / 实例 / 拓扑）、任务就绪与版本校验、遗留订阅清理、关联策略反查、腾讯云 ConfigMap 静态校验与 SNMP Trap 插件落库。

**负责的模块**

| 层 | 路径 |
|---|---|
| 资源层（状态） | `bkmonitor/packages/monitor_web/collecting/resources/status.py` |
| 资源层（工具） | `bkmonitor/packages/monitor_web/collecting/resources/toolkit.py` |
| 资源层（腾讯云校验） | `bkmonitor/packages/monitor_web/collecting/resources/tencent_cloud.py` |
| 资源层（SNMP Trap） | `bkmonitor/packages/monitor_web/collecting/resources/snmp_trap.py` |
| 静态校验（顶层） | `bkmonitor/packages/monitor_web/collecting/tencent_cloud.py` |
| 装配与鉴权 | `bkmonitor/packages/monitor_web/collecting/views.py` |

> 部署动作本身（下发 / 重试 / 终止链路实现）属「采集下发子专家」；配置的增删改与表单定义属「配置管理子专家」。本子专家只描述状态的读与外围工具能力。

**何时找这个子专家**

- 排查「页面显示的状态和实际不符」：状态从哪来、`diff` 参数语义、`NODATA` 何时置位。
- 接「任务就绪判断 / 插件版本校验」相关需求或缺陷。
- 处理「遗留订阅（legacy subscription）」清理、停止态配置的形容词校验。
- 前端要接入腾讯云 ConfigMap 校验或 SNMP Trap 插件保存，需要契约口径。
- 想知道某个 Resource 到底有没有对外路由、有没有前端调用方。

**所属专题 / 父专家**：[数据采集专家](../../agent.md)

**契约层就绪**：C0 + C1 就绪

**包含的资产**

| 文件 | 定位 |
|---|---|
| `C0-使用总览.md` | 能力清单、使用边界、真实代码坑（含 7 条点名问题） |
| `C1-能力契约.md` | 17 个公开 Resource 的入参 / 返回 / 异常 / 约束 / 真实调用示例 |
| `implementation/01-架构.md` | 实现层：状态数据来源、工具型 Resource 分类、严格校验、边界与结论 |

**覆盖的 Resource 清单（17 个）**

- 状态域（`status.py`）：`CollectTargetStatusResource`、`CollectRunningStatusResource`、`CollectInstanceStatusResource`、`CollectTargetStatusTopoResource`、`UpdateConfigInstanceCountResource`
- 工具域（`toolkit.py`）：`ListLegacySubscription`、`CleanLegacySubscription`、`ListLegacyStrategy`、`ListRelatedStrategy`、`IsTaskReady`、`EncryptPasswordResource`、`DecryptPasswordResource`、`CheckAdjectiveCollect`、`FetchCollectConfigStat`、`CheckPluginVersionResource`
- 校验域（`tencent_cloud.py`）：`ValidateTencentCloudConfigmapResource`
- 插件域（`snmp_trap.py`）：`GetTrapCollectorPluginResource`

**测试状态**：现有测试对状态域与腾讯云校验有部分覆盖（`tests/collecting/`），工具域多为间接覆盖；`UpdateConfigInstanceCountResource` 仅测试直接调用，无生产调用方。

**出处**：生成日期 2026-11-24；资产基线 commit `5d7beee77e`。
