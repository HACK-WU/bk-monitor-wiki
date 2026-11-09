---
groupPath: 专题记忆/权限中心
relation: V4 申请 envelope 的 type_name 契约与兜底口径
exportedAt: "2026-10-27T11:51:19.575Z"
---
# IAM V4 权限申请 envelope 的 type_name 契约

V4 路径的权限申请数据由 `V4ApplicationBuilder.get_apply_data` 手写 envelope，不走 V3 SDK 的 `gen_perms_apply_data`，因此 V3 自动补齐的展示字段必须在 V4 侧手工补。

## 契约

- 外层节点 `related_resource_types[]` 与内层 `instances[][]` **两层都必须带 `type_name`**，前端两处消费位置（`resource.typeName` 与 `resource.type_name`）都要能读到
- 缺失后果：权限弹窗渲染成 `undefined：<实例名>`，不是报错而是静默降级为错误文案
- 取值来源：`schema.resource_types[rt].name`，是 `gettext_lazy` 代理（`__proxy__` / `Promise`，**不是 str 子类**）

## 必须 str() 的原因

`str()` 的真实作用是**按当前请求语言锁定求值结果**，让外层与内层复用同一份、payload 内只保留纯 str。**不是**为避免 JSON 序列化失败——实测 `json.dumps` 与 DRF `JSONEncoder` 都能直接序列化 `__proxy__`。

## 兜底口径（与 V3 对齐）

```python
rt_def = p.schema.resource_types.get(rt)
type_name = str(rt_def.name) if rt_def else p.codec.encode_resource_type(rt)
```

- 同仓 `permission.py` 的 V3 envelope 用 `try/except` + `rt_def.name if rt_def else rt_id` 兜底，两处对「schema 可能不含该资源类型」的假设必须一致
- 不加兜底的后果链：`resource_types[rt]` 抛 `KeyError` → `get_apply_data` 整体抛出 → `permission.py` 的 `except Exception` 对非 V3 模式仅 warning 后 `return {}, ""` → 前端 `authority_list` 为空，弹窗**无任何申请条目**（比原本的 undefined 更严重）
- 兜底值选 `codec.encode_resource_type(rt)` 而非裸 `rt`：与外层 `id` 字段同一表达式，降级后 `type_name` 与 `id` 展示值一致
- `schema.resource_types` 是 `mappingproxy`（**非 dict**），但支持 `.get()`，可安全用于兜底

## 尚未对齐项

V3 envelope 外层还带 `system_name`（`iam/utils.py` 的 `gen_perms_apply_data`），V4 只有 `system`，对齐并不完整。当前前端该字段零消费（仅存在于两处被注释的样板），属死字段，改注释或补齐二者择一。

## 测试要点

- 不要硬编码 `"空间"`——`type_name` 随请求语言变化（`zh-hans` → `空间`，`en` → `Space`），应取 `str(provider.schema.resource_types["space"].name)` 作为期望值
- 断 `type(x) is str` 可排除懒代理残留
- `en` 分支断言依赖 `locale/en/LC_MESSAGES/django.mo` 与 `.po` 同步，`.mo` 是 git 跟踪的二进制产物，`.po` 更新未重编译时 gettext 回落 msgid 原文，断言会静默失效
- 兜底路径测试：把 `provider.schema` 替换为 `SimpleNamespace(actions=..., resource_types={})` 即可模拟 schema 未注册该类型
