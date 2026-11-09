---
groupPath: 数据流/节点管理对接
relation: NodeManV3Binding
exportedAt: "2026-11-04T07:27:00.156Z"
---
【NodeManV3Binding 绑定数据】
- 来源：日志侧收敛成功后在 reconciler 写入（CollectorPolicyReconciler / CollectorPluginReconciler）
- 去向：log_databus 库绑定表，唯一键 resource_type + bk_tenant_id + bk_biz_id + resource_key
- 消费方：采集项归属判定（should_use_nodeman_v3 / resolve_nodeman_v3_collector_ids）、采集项状态页、定时收敛任务
- 业务用途：记录采集项/业务与节点管理 V3 部署策略的绑定关系，并保存期望态指纹、目标范围快照、子配置模板名快照，使重复保存不触发全量下发、状态对账无需重算
- 关键语义：绑定存在即粘性——灰度关闭只停止新准入，已有绑定继续由 V3 管理；安装策略不属于任何采集项，collector_config_id 为不适用值