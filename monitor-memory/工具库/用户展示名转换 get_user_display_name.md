---
groupPath: 工具库
relation: 用户展示名转换 get_user_display_name
exportedAt: "2026-10-27T09:41:23.420Z"
---
`get_user_display_name(username)` 把用户唯一标识转为可读展示名，定义在 `bkmonitor/bkmonitor/utils/user.py`。

行为契约：
- 单租户模式（`settings.ENABLE_MULTI_TENANT_MODE=False`）直接返回入参原值，不做任何转换 —— 调用方不能假设一定拿到展示名
- 多租户模式调 `api.bk_login.batch_query_user_display_info(bk_usernames=[username])`，取返回首项的 display_name；接口抛 BKAPIError 时静默降级返回原值（不抛异常）
- web 角色下若查询对象恰是当前请求用户，优先用 `request.user.display_name`，避免多一次查询

验证时的坑（2026-10-27 实测）：
- 在 manage.py shell 直接调 `api.bk_login.batch_query_user_display_info(bk_usernames=["<USER_ID>"])` 返回 `[]`，伴随 warning `cannot get tenant_id from request or local, bk-user /api/v3/open/tenant/users/-/display_info/`。原因是 shell 无请求上下文，租户退化为 system（DEFAULT_TENANT_ID），用户属于其他租户时自然查不到 —— 空结果不能推断该标识不是用户名
- 租户注入链路：`core/drf_resource/contrib/api.py` 的 `_get_tenant_id()` 先取 `self.bk_tenant_id`，再取 `get_request_tenant_id(peaceful=True)`，都没有则退化 system
- worker/celery 链路租户来自 `local.bk_tenant_id`（action 执行前由 `action_tasks.py` 的 `set_local_tenant_id` 设置，finally 还原防污染线程），所以生产环境转换能正常工作
- bk-user 现有接口只支持按 bk_username / login_name 查，没有任何接口支持按 bk_uid 反查用户

关联：`项目踩坑点/get_request_tenant_id 在标准请求中不安全`