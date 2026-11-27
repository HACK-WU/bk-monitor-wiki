---
groupPath: 数据流/采集配置
relation: 腾讯云ConfigMap-Secret
exportedAt: "2026-11-25T03:01:51.632Z"
---
【数据流｜腾讯云 ConfigMap/Secret】
- 实体类型：外部资源（腾讯云 K8s 集群 ConfigMap/Secret）
- 结构：冻结渲染的 ConfigMap 清单 + Secret；凭据永不写入 YAML，SHA256 去重
- 生产方：TencentCloudInstaller（select_for_update 行锁 + 版本校验 + reconcile 对账）@ bkmonitor/packages/monitor_web/collecting/deploy/qcloud_lifecycle.py、tencent_cloud.py
- 主要消费方：腾讯云集群执行侧（部署腾讯云指标采集 exporter 配置与密钥）
- 业务用途：为腾讯云指标采集部署 exporter 配置；生命周期动作互斥、并发版本一致性敏感
- 详细流向：见 .module-experts/数据采集专家/C4-数据流向与消费.md