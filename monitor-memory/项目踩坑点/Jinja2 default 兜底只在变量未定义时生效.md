---
groupPath: 项目踩坑点
relation: Jinja2 default 兜底只在变量未定义时生效
exportedAt: "2026-11-18T12:52:22.493Z"
---
# Jinja2 `default` 兜底只在变量未定义时生效

## 结论

Jinja2 的 `{{ x | default(y) }}` **只在 `x` 未定义（undefined）时**返回 `y`。
若 `x` 已定义但值为空串 `""` 或 `None`，`default` 不生效，直接渲染空值或 `None`。
连空值一起兜底要写 `{{ x | default(y, true) }}`（第二参 true 表示同时把 falsy 视为未定义）。

## 实测（本地 Jinja2Renderer）

模板 `发送邮件告警通知给{{ notice_receiver_display | default(notice_receiver) }}成功`：

| 上下文 | `default(x)` | `default(x, true)` |
|---|---|---|
| `x` 缺键 | `给admin成功` | `给admin成功` |
| `x = ""` | `给成功` | `给admin成功` |
| `x = None` | `给None成功` | `给admin成功` |
| `x = "管理员"` | `给管理员成功` | `给管理员成功` |

## 关键：本项目通知模板**不要**改成 `default(..., true)`

2026-11-18 在 PR#13324 上试过改成 `default(notice_receiver, true)`，实测后**撤回**，原因：

1. **目标场景业务不可达**。`get_notice_receiver_display` 只在接收人展开后为空时返回 `""`；
   只要有一个有效用户，上游展示名即使为空也会被 `return display_name if ... else receiver` 兜回原标识。
   实测「正常用户 + 上游返回空展示名」→ 返回 `admin`，不会返回空串。
2. **改后反而更差**。接收人全为脏值时，旧写法渲染「给」后接状态词（接收人段留空），
   新写法会把脏值原样渲进去：
   - `['', None]`：旧「给成功」→ 新「给['', None]成功」
   - `','`：旧「给成功」→ 新「给,成功」
3. **接收人为空另有模板兜底**。主任务接收人为空时 `is_empty_notice` 为真，
   `get_content` 会切到 `content_template_without_assignee`，不会渲染主模板。

结论：该模板保持 `default(notice_receiver)` 即可，不要为了「防御空串」而加 `true`。
真要在脏数据上改善文案，得在上层校验接收人有效性，而不是改模板兜底。

## 模板留在原写法的另一层理由

`default(notice_receiver)` 是为了兼容滚动升级/回滚期间由**旧 worker** 渲染新模板的场景
（旧上下文只提供 `notice_receiver`，没有 `notice_receiver_display`）——这是缺键场景，
现有写法已完全覆盖，无需 `true`。