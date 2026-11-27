---
groupPath: 数据流/采集配置
relation: DeploymentConfigVersion
exportedAt: "2026-11-25T03:01:51.632Z"
---
【数据流｜DeploymentConfigVersion】
- 实体类型：表（MySQL，monitor_web.models.collecting.DeploymentConfigVersion）
- 结构：部署版本快照，关键字段 parent_id（版本链）/config_version/params（对称加密）/target_nodes/remote_collecting_host/task_ids/subscription_id
- 生产方：install/upgrade/rollback/add_del（每次部署新建一条）@ bkmonitor/packages/monitor_web/collecting/deploy/ 各安装器
- 主要消费方：回滚链（last_version 沿 parent_id 反查）、版本差异（show_diff）、状态查询与实例归属
- 业务用途：每次部署快照 + parent_id 链，支撑回滚到上一版本与差异下发（哪些节点增删改）
- 详细流向：见 .module-experts/数据采集专家/C4-数据流向与消费.md