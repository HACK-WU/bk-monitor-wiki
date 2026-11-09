---
groupPath: 项目踩坑点
relation: 后端预渲染文案绕过展示名转换链路显示用户UID
exportedAt: "2026-10-27T09:41:23.419Z"
---
告警状态详情弹窗「执行状态」悬浮提示显示用户 UID（如 `<USER_ID>`）而非展示名（如 `<USER_NAME>`），而同弹窗「负责人」列显示正常。不是数据问题，是后端预渲染文案绕过了展示名转换链路。

- 现象：告警列表 → 打开告警 → 告警状态详情 → 处理套餐节点执行失败，tooltip 文案为「以当前告警负责人[<USER_ID>]执行创建任务时, 接口返回...」
- 根因：`alarm_backends/service/fta_action/common/processor.py` 的 run_node_task 在 (APIPermissionDeniedError, BKAPIError, CustomException) 分支直接 `",".join(self.action.assignee)` 拼进 message（修复前约 148 行）。assignee 存的是用户唯一标识，多租户下即 bk_username
- 为何前端救不回来：该文案是后端拼好的自由文本，前端 tooltip 以纯文本渲染（allowHtml: false），无二次转换可能；转换必须在后端生成文案那一刻完成
- 对照证据（证明值本身可转换）：同弹窗「负责人」列渲染 operator 字段，而 utils 中 `operator=operator or action_instance.assignee`，与 assignee 同源；该列走前端 `<bk-user-display-name>` 组件转换所以正常 —— 同一个数组，一处转了、一处没转，缺的只是转换步骤
- 项目内正确写法参照：`monitor_web/collecting/backend_resources.py:141-146`（creator 存原值进 assignee，另取 display_name 写日志文案）、`fta_web/action/frontend_resources.py:613`（`[get_user_display_name(x) for x in appointees]` 转完再 join）
- 修复（2026-10-27 已实施，未提交）：新增 `get_assignee_display_names()` 逐项转换，单项异常 warning 后回退原值（不能因转换失败丢掉失败结果落库）；文案改用该方法。关键约束：只改文案，`self.action.assignee` 本体不动 —— 它同时是 ES operator 字段、通知对象和 ITSM APPROVER 数据源，改写会连带搞坏这些链路
- 遗留：ex_data.message 在执行时生成后落库，历史记录不追溯修正，仅新失败生效。同类未处理点：`alarm_backends/service/fta_action/__init__.py` 约 527 行审批不通过文案、约 462 行 ITSM APPROVER 字段（后者是传给审批系统的数据字段而非展示文案，需先确认业务语义再决定是否转换）
- 回归测试：`alarm_backends/tests/service/fta_action/test_action_assignee_display.py`（12 用例，纯 mock 不依赖 DB）。已做变异验证：回退成原写法后 2 个关键用例立即失败
- 本机测试环境坑：跑该目录会看到约 170 个 ERROR，全部是 MySQL `1071 Specified key is too long` 建表失败，与代码无关；已用基线对比确认（回退改动前后错误数完全一致）