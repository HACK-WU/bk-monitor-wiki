---
groupPath: 数据流/采集配置
relation: CollectConfigMeta
exportedAt: "2026-11-25T03:01:51.632Z"
---
【数据流｜CollectConfigMeta】
- 实体类型：表（MySQL，monitor_web.models.collecting.CollectConfigMeta）
- 结构：采集配置元数据，关键字段 bk_biz_id/collect_type/plugin_id/target_object_type/target_node_type/last_operation/operation_result/cache_data/deployment_config
- 生产方：save/clone/toggle/upgrade/rollback/delete @ bkmonitor/packages/monitor_web/collecting/resources/backend.py
- 主要消费方：采集配置列表页（config_list）、详情页（config_detail/frontend_config_detail）、状态查询（status）、部署差异（deployment_diff）、告警策略联动
- 业务用途：记录采集配置身份、采集方式、目标类型与状态机字段（config_status/task_status/need_upgrade/allow_rollback 由其字段组合推导）
- 详细流向：见 .module-experts/数据采集专家/C4-数据流向与消费.md