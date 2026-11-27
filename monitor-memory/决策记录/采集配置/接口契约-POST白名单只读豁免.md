---
groupPath: 决策记录/采集配置
relation: 接口契约-POST白名单只读豁免
exportedAt: "2026-11-25T03:02:35.742Z"
---
【决策记录｜POST白名单只读豁免】
- 分类：接口契约
- 动机：避坑：config_list / graph_point 等语义为查询的 POST 接口若按写权限鉴权，会让只读用户无法浏览而需提权 → 优化：让等价于读的 POST 豁免到只读权限
- 决策：CollectingConfigViewSet.query_post_actions 白名单（config_list / graph_point / target_status_topo / get_collect_dashboard_config），get_permissions 对安全方法（GET）与命中白名单的 POST 一律授权 [VIEW_COLLECTION]，其余 POST 授权 [MANAGE_COLLECTION]
- 背景约束：读接口统一走 VIEW_COLLECTION、写接口统一走 MANAGE_COLLECTION 的 IAM 口径
- 被否决方案：把只读 POST 全部改成 GET：否决理由 既有前端已用 POST，且查询参数体量大时 GET 长度受限
- 重新评估触发条件：白名单出现无对应路由的悬空项（现 graph_point / get_collect_dashboard_config 无本视图路由）——声明与实际不一致时建议收敛
- 关联代码：query_post_actions / get_permissions @ bkmonitor/packages/monitor_web/collecting/views.py
- 证据来源：views.py 的 query_post_actions 列表与 get_permissions 分派逻辑（明写 SAFE_METHODS / 白名单分支）