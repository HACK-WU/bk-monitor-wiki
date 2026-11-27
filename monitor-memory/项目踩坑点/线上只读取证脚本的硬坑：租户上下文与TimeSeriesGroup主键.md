---
groupPath: 项目踩坑点
relation: 线上只读取证脚本的硬坑：租户上下文与TimeSeriesGroup主键
exportedAt: "2026-11-24T03:26:42.041Z"
---
【项目踩坑点】线上只读取证脚本（manage.py shell）的三个硬坑（2026-11-24 实测）

**坑1：shell 里调 metadata Resource 必须手动补租户上下文**
- 现象：`api.metadata.query_time_series_group(...)` 抛 `CustomException: Resource[api.metadata.default.QueryTimeSeriesGroupResource] 请求参数格式错误：(bk_tenant_id) tenant_id is required`
- 根因：`QueryTimeSeriesGroupResource.bk_tenant_id` 是 `TenantIdField`（utils/serializers.py:170），其 `run_validation` 走 `get_request_tenant_id(peaceful=True)` 取当前请求租户；`manage.py shell` 无 request，`local.bk_tenant_id` 未设置 → 空 → required 校验失败
- 解决：脚本开头 `from bkmonitor.utils.tenant import set_local_tenant_id; set_local_tenant_id("system")`（单租户 DEFAULT_TENANT_ID="system"，constants/common.py:128）
- 更稳做法：排查脚本直接绕开 API，用纯 ORM 查 `metadata.models.TimeSeriesGroup`

**坑2：TimeSeriesGroup 主键是 `time_series_group_id`，不是 `id`**
- 现象：`.values("id", ...)` 抛 `FieldError: Cannot resolve keyword 'id' into field`
- 可用字段：time_series_group_id / time_series_group_name / table_id / bk_tenant_id / bk_biz_id / bk_data_id / is_delete / is_enable / is_split_measurement / label / creator / create_time …
- 定义：metadata/models/custom_report/time_series.py:60（基类 CustomGroupBase 见 custom_report/base.py:37）

**坑3（方法论）：多段输出脚本必须每段独立 try/except**
- 本次 FieldError 未被捕获，异常直接带崩后续 C/D/E 段，只拿到 A/B 结果，白跑一轮
- 坑4（工具链）：`debug` skill 的只读静态检查会把 `set.add()` / `dict.setdefault()` 判为写方法并 BLOCK，去重/分组改用 list + `if x in arr`、`if k not in d: d[k]=[]`

检索词：manage.py shell, 租户上下文, set_local_tenant_id, get_request_tenant_id, TenantIdField, bk_tenant_id is required, TimeSeriesGroup, time_series_group_id, FieldError, 只读检查, set.add
