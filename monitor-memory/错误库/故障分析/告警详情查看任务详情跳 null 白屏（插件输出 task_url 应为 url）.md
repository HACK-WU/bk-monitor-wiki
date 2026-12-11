# 告警详情「查看任务详情」跳 null 白屏（插件输出 task_url 应为 url）

> 关联事件：#5「故障分析任务详情链接跳 /null：插件输出字段 task_url 应为 url」
> 关联 TAPD：bug_1010158081166317149【监控平台】告警详情关联链接点击404
> 结论来源：事件 #5 定位结论 + 仓库 `.debug/debug-incident-task-url-null-20261209` 案例复核（evidence.md / report.md）

## 事件摘要

告警中心 → 告警详情 → 流转记录里「成功创建分析处置平台任务【…】，点击查看任务详情」链接，点击后浏览器跳到 `https://<站点>/null` 白屏。定位为**三层叠加**：脚本插件输出映射字段名写错（根因）→ 后端 `get_content` 空值不兜底 → 前端 `window.open(null)` 被当成相对路径。修法重点在前两层：字段名改 `response.url`，`url` 取值改 `or default_url` 降级；前端判空只是显示层兜底，不能替代根因修复。

## 结论（可复用）

1. **根因**：`support-files/fta/action_plugin_initial.json` 中 `plugin_key=bk_incident` 的 `create_task` 节点 `outputs` 曾写 `response.task_url`；而 bk-incident 的 create_task 成功响应契约是 `data.{task_id, id, template_id, url}`，字段名是 `url`。jmespath 取不到 → 输出 `url` 键存在、值为 `None`。
2. **静默失败的机理**：`decode_request_outputs` 用 `jmespath.search`，取不到就赋 `None` 且**保留 key**，不抛错。所以字段名写错不会报任何异常，只会安静地把 `url: None` 落进 `ActionInstance.outputs`。
3. **后端兜底陷阱**：`kwargs.get("url", default_url)` 只在**键缺失**时兜底，键存在值为 `None` 时照旧返回 `None`。空值兜底必须写成 `kwargs.get("url") or default_url`（覆盖 `None` / 空串 / 键缺失三种情况）。
4. **前端表象**：`window.open(null)` 不报错，浏览器把参数转字符串 `"null"` 当相对 URL 解析 → `<origin>/null`，表现为静默跳空白页而非异常弹窗。
5. **测试为何全绿**：`test_bk_incident_source.py` 的 mock 也曾按 `task_url` 造数，**实现和测试同名错误**，契约差异被彻底掩盖。修 mock 才是关键守卫点。
6. **存量不追溯**：内置插件改了 JSON 后靠 `post_migrate` 的 `register_builtin_plugins` 覆盖 `ActionPlugin` 表（id=110）才生效；历史 `ActionInstance.action_plugin` 是创建时快照，已落库的 `url: null` 流转记录不会自愈。

## 证据链（代码层面自下而上）

```text
点击「查看任务详情」→ null 白屏
  ↑ 前端 openLink：window.open(null) → 字符串 "null" → 相对路径 /null
  ↑ 流转记录接口：record["url"] = content.get("url", "")，None 原样透出
  ↑ Content 组装：kwargs.get("url", default_url)，键存在值 None 不当缺失
  ↑ jmespath 取不到 → outputs["url"]=None，键保留并落 ActionInstance.outputs
  ↑ 根因：create_task outputs 误写 response.task_url（契约字段为 url）
```

## 关键代码位置

| 层 | 位置 | 说明 |
|---|---|---|
| 根因（配置文件） | `bkmonitor/support-files/fta/action_plugin_initial.json`（bk_incident 段 create_task 节点 outputs，约 L920-931） | 现为 `{"key":"url","value":"response.url"}`；同文件 L288 / L605 的 `response.task_url` 属 `sops` / `sops_common`，是标准运维既有口径，**不可连坐修改** |
| 接口契约 | `bkmonitor/api/bk_incident/default.py:200` `CreateTaskResource` | `action="/incident/incident_event/create_task/"`，POST；`base_url` 见同文件 L66-69（`BK_INCIDENT_APIGW_URL` 否则回落组件网关） |
| 输出解析 | `bkmonitor/alarm_backends/service/fta_action/common/processor.py:334-351` `decode_request_outputs` | jmespath 取不到赋 `None`，key 保留 |
| 节点执行 | 同文件 `:301-316` `run_request_action`、`:261` `update_action_outputs(outputs)` | 输出直接落 `ActionInstance.outputs` |
| 空值兜底 | `bkmonitor/bkmonitor/models/fta/action.py:664-672` 与 `:755-759` | `kwargs.update(self.outputs or {})` 让 None 进入 kwargs；`have_url` 用 truthy 判断（L672）；L759 现为 `content["url"] = kwargs.get("url") or default_url` |
| 默认地址 | `bkmonitor/config/default.py:1407` `ACTION_DETAIL_URL` | 兜底落地页 = `{BK_MONITOR_HOST}?bizId={bk_biz_id}#/event-center/action-detail/{action_id}`；前端路由存在（`webpack/src/monitor-pc/router/event/event-center.ts:185` `path: '/event-center/action-detail/:id'`） |
| 接口透出 | `bkmonitor/packages/fta_web/alert/handlers/alert_log.py:399-417` `add_record_action` | 无 `router_info` 时 `record["url"] = content.get("url", "")`，None 原样透出 |
| 前端消费 | `webpack/src/trace/pages/alarm-center/common-detail/components/alarm-view/alarm-records.tsx:414-423`、`:581-585` | 排查当时记录 `openLink` 无判空；当前代码已加 `canOpenActionUrl`（`!url || url === 'null'` 或含 `null` 即不可点），`onClick` 由 `canOpen` 控制——属显示层兜底，不等于根因已修 |
| 测试夹具 | `bkmonitor/alarm_backends/tests/service/fta_action/test_bk_incident_source.py:123-141` | `builtin_create_task_schema` 直接读真实 `action_plugin_initial.json` 的 id=110 create_task 节点；`assert_builtin_request` 的 mock 已改成 `{"task_id":42,"url":...}`，输出断言 `== {"task_id":42,"url":...}` 因此能反查字段名错 |
| sops 夹具（不改） | `bkmonitor/alarm_backends/tests/service/fta_action/test_notice_execute.py:319-322` | `{"key":"url","value":"response.task_url"}` 属标准运维口径 |
| 守卫用例写法参考 | `bkmonitor/tests/test_itsm_action_plugin_config.py:5-13` | 读初始 JSON 断言某插件 create_task 的 url 输出模板等于契约值——新增「bk_incident create_task 输出字段 == response.url」守卫可直接照抄此模式 |

## 修复与处置现状

- B-1 字段名：`response.task_url` → `response.url`，当前仓库配置已是 `response.url`。
- B-2 兜底：`action.py` 已改为 `kwargs.get("url") or default_url`，行内注释写清了「键存在值 None 不走默认值」这个坑。
- B-3 存量插件表对齐：判定不需要新增迁移——`register_builtin_plugins` 的 `update_or_create(..., defaults=plugin)` 会在 `post_migrate` 覆盖 `backend_config`；前提是目标环境 `MIGRATE_ACTION_PLUGIN_ENABLED` 未被关掉（该开关、`ENABLE_BK_INCIDENT_PLUGIN` 门控与分环境生效范围见 `系统配置与异常/FTA内置动作插件注册机制（register_builtin_plugins）`）。
- B-4 前端防护：排查结论里按「本轮只改后端」取消；`/null` 的前端判空后来已在 `canOpenActionUrl` 出现。
- B-5 夹具纠正：mock 用 `url` 已落地；**独立的契约守卫用例尚未新增**（可照 `test_itsm_action_plugin_config.py` 写一条断言 JSON 输出字段的用例）。
- 存量 `url: null` 流转记录：无回刷，前端兜底后不再跳 `/null`；如需清理需另做数据订正（插件表迁移先例见 `bkmonitor/bkmonitor/migrations/0207_bk_incident_source_mapping.py`）。

## 遗留待确认（修复前必须问 owner）

1. `create_task` 返回的 `url` 生成规则是 `{BK_INCIDENT_API_URL}/{scope_id}/flow/view/{template_id}`（见 `接口信息/故障分析/bk-incident create_task 创建故障事件任务接口`），路径段是 **template_id（流程模板视图）**，不是本次创建的任务实例。字段名修好后链接可达，但落地页可能只到流程模板；若产品要求精确到任务实例，修法应改成用返回的 `task_id` 自行拼路由，而不是透传 `url`。
2. `BK_INCIDENT_API_URL` 在 bk-monitor 仓内无定义，由分析处置平台服务端构造，需确认该地址是否是用户浏览器可直连的页面地址（而非内部网关地址）。
3. `sops` / `sops_common` 的 `response.task_url` 是否与其真实契约一致，本轮未验证，建议一并核对。

## 排查方法可复用点

- 遇到「插件/动作输出字段为空但功能没报错」，先查 `outputs` 的 jmespath 映射是否与 `api/<模块>/default.py` 里 Resource 的返回契约字段名一致；`decode_request_outputs` 的 None 语义会让错误完全静默。
- 用户侧看到「跳 null / 跳 undefined / 跳 404 空白页」，基本都是「后端返回 null → 前端直接当 URL 用」。定位顺序：前端消费点 → 接口透出点 → content 组装 → outputs 落库值 → 插件映射 → 接口契约。
- 单测夹具不要手抄字段名：优先直接读被测配置源文件（如 `test_bk_incident_source.py` 读 `action_plugin_initial.json`），否则实现和测试会同名错。

## 来源文档 / 时间

- 事件：#5（含预期效果与「本轮只定位未改码」的说明）
- 仓库案例：`.debug/debug-incident-task-url-null-20261209/evidence.md`、`.debug/debug-incident-task-url-null-20261209/report.md`
- 契约：`接口信息/故障分析/bk-incident create_task 创建故障事件任务接口`
- 机制：`系统配置与异常/FTA内置动作插件注册机制（register_builtin_plugins）`
- 整理时间：本次沉淀时（代码行号以当前工作区为准）