---
groupPath: 数据流/采集配置
relation: K8s动态资源
exportedAt: "2026-11-25T03:01:51.632Z"
---
【数据流｜K8s动态资源】
- 实体类型：外部资源（BCS/K8s：Deployment/StatefulSet/ServiceMonitor/namespace/dataid）
- 结构：按 Jinja 渲染的 YAML，annotation app.kubernetes.io/config-md5 存内容指纹
- 生产方：K8sInstaller._deploy（_compare_md5 差异去抖 + delete-then-create）@ bkmonitor/packages/monitor_web/collecting/deploy/k8s.py
- 主要消费方：K8s 集群执行侧（部署采集 Pod / ServiceMonitor）
- 业务用途：为 K8s 类型采集部署采集负载；内容未变时跳过下发，有差异先删旧再建新
- 详细流向：见 .module-experts/数据采集专家/C4-数据流向与消费.md