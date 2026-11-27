---
groupPath: 决策记录/采集配置
relation: 性能取舍-K8s资源用MD5差异做幂等且delete-then-create非原子
exportedAt: "2026-11-25T03:02:35.742Z"
---
【决策记录｜K8s资源用MD5差异做幂等 delete-then-create非原子】
- 分类：性能取舍
- 动机：避坑：K8s 配置内容未变时重复下发会造成无谓滚动更新 → 优化：用内容指纹去抖
- 决策：K8sInstaller._create_or_update_dynamic_resource 先 _compare_md5（json.dumps(config, sort_keys=True) 与 annotation app.kubernetes.io/config-md5 比对），无差异直接返回；有差异时先删旧再建新并写回新 MD5。TencentCloudInstaller.reconcile 用 matches_desired 字段级比对，仅在需要时 apply_resource 原地合并补丁
- 背景约束：K8s 动态资源的 apiVersion/kind 变化要求重建而非 patch；delete-then-create 非原子，删除与创建间资源短暂缺失（已记录为技术债）
- 被否决方案：始终 delete+create：否决理由 内容未变时无谓重建；始终在 bind 前比对全部字段：否决理由 字段级比对成本高于 MD5 快照
- 重新评估触发条件：出现 delete-then-create 重建导致的中间态故障（如采集断档）时，优先改用原地 apply / merge-patch
- 关联代码：_compare_md5 / _create_or_update_dynamic_resource @ bkmonitor/packages/monitor_web/collecting/deploy/k8s.py；matches_desired / apply_resource @ .../deploy/tencent_cloud.py
- 证据来源：k8s.py 的 _compare_md5（hashlib.md5(json.dumps(config, sort_keys=True))）与「删除旧的配置」注释、tencent_cloud.py 的 matches_desired / apply_resource 实现