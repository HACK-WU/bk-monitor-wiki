---
groupPath: 项目踩坑点
relation: 后端预渲染文案绕过展示名转换链路显示用户UID
exportedAt: "2026-11-17T07:17:08.625Z"
---
告警状态详情弹窗「执行状态」悬浮提示显示用户 UID（如 `<USER_ID>`）而非展示名（如 `<USER_NAME>`），而同弹窗「负责人」列显示正常。不是数据问题，是后端预渲染文案绕过了展示名转换链路。

**通用判据**：本条是「标识嵌在描述文本里」的具体案例。通用规则见 `团队约定/人员字段展示名转换的前后端分工判据`——纯用户字段（assignee/operator/user 等独立 key）由前端转；描述文本中嵌入标识（content.text/status_tips 等）由后端转。

## 场景一：失败原因文案（assignee）

- 现象：告警列表 → 打开告警 → 告警状态详情 → 处理套餐节点执行失败，tooltip 文案为「以当前告警负责人[<USER_ID>]执行创建任务时, 接口返回...」
- 根因：`alarm_backends/service/fta_action/common/processor.py` 的 run_node_task 在 (APIPermissionDeniedError, BKAPIError, CustomException) 分支直接 `",".join(self.action.assignee)` 拼进 message（修复前约 148 行）。assignee 存的是用户唯一标识，多租户下即 bk_username
- 为何前端救不回来：该文案是后端拼好的自由文本，前端 tooltip 以纯文本渲染（allowHtml: false），无二次转换可能；转换必须在后端生成文案那一刻完成
- 对照证据（证明值本身可转换）：同弹窗「负责人」列渲染 operator 字段，而 utils 中 `operator=operator or action_instance.assignee`，与 assignee 同源；该列走前端 `<bk-user-display-name>` 组件转换所以正常 —— 同一个数组，一处转了、一处没转，缺的只是转换步骤
- 项目内正确写法参照：`monitor_web/collecting/backend_resources.py:141-146`、`fta_web/action/frontend_resources.py:613`
- 修复（2026-10-27 已实施，未提交）：新增 `get_assignee_display_names()` 逐项转换，单项异常 warning 后回退原值；文案改用该方法。关键约束：只改文案，`self.action.assignee` 本体不动 —— 它同时是 ES operator 字段、通知对象和 ITSM APPROVER 数据源
- 遗留：ex_data.message 在执行时生成后落库，历史记录不追溯修正，仅新失败生效
- 回归测试：`test_action_assignee_display.py`（12 用例，纯 mock）
- 本机测试环境坑：跑该目录会看到约 170 个 ERROR，全部是 MySQL `1071 Specified key is too long` 建表失败，与代码无关

## 场景二：通知成功文案（notice_receiver，2026-11-17 已实施）

- 现象：处理记录「具体信息」列显示「发送邮件告警通知给 `<USER_ID>` 成功」
- 链路：`content_template` 经 Jinja2 渲染写入 ES 的 `content.text`，模板 `发送{{notice_way_display}}告警通知给{{notice_receiver}}{{status_display}}`
- 修复位置：`bkmonitor/models/fta/action.py` 的 `get_content`，新增 `get_notice_receiver_display` / `_convert_receiver` / `_need_convert_receiver` / `_batch_convert_receivers`
- **关键决策：只新增 `notice_receiver_display` 变量，不替换 `notice_receiver` 的渲染值**。替换看似能让存量模板立即生效，但实测会破坏自定义模板：列表变字符串后 `{{x|join(',')}}` 输出「张,三,,,李,四」、`{% for r in x %}` 按字符迭代。且 notice_receiver 是审计事实，替换丢失可追溯性
- 存量模板由 `fta_web.handlers.register_builtin_plugins` 在 `post_migrate` 按 `action_plugin_initial.json` 覆盖更新，不需要运行时替换变量。前置条件：注册受 `MIGRATE_ACTION_PLUGIN_ENABLED` 控制（`packages/fta_web/apps.py:42`，未设置时默认 `enabled`）；若环境显式设成 `disabled`，存量 `config_schema` 不会被覆盖，内置模板仍停在 `{{notice_receiver}}`，修复对存量插件不生效
- **渠道判断用白名单**：只有 `NoticeChannel.WX_BOT` / `BK_CHAT` 的接收人是 chatid 需跳过，其余一律转换。曾写成「MAPPING.get(way) != USER 就跳过」，会把 `rtx`（NoticeWay.ALIASES 中映射到 qy_weixin 的历史别名，MAPPING 无此键）和 `__none__` 哨兵值误判成会话渠道而漏转
- **多接收人走批量**：`len(receivers) > 1` 用 `api.bk_login.batch_query_user_display_info`（每个 chunk 100），单个仍走 `get_user_display_name`。原因：语音串行通知会把整个用户组并进一个子任务，50 人就是 50 次请求（实测），批量后 1 次。代价是批量接口整体异常时整批回退原值（有 warning 日志）
- 测试：`test_notice_receiver_display.py` 26 用例（含内置模板文件守卫 `TestBuiltinNoticeTemplate`，直接读 `action_plugin_initial.json` 断言用了新变量；手写模板常量只能证明「用新变量能渲染对」，不能防模板文件回退）。已变异验证四轮：移除批量分支 → 3 个用例失败；移除白名单判断 → 未知渠道用例失败；移除别名归一化 → 全绿（证明别名归一化只是防御性处理，真正生效的是白名单）；把 JSON 模板改回 `{{notice_receiver}}` → 守卫用例立即失败
- 边界：`ENABLE_MULTI_TENANT_MODE=false` 时 `get_user_display_name` 恒等返回（本环境实测 `get_user_display_name('45pkuh8is23y9q7f')` 原样返回），单租户环境修复不产生可见变化
- 历史数据：`content.text` 是执行时落库快照，不追溯