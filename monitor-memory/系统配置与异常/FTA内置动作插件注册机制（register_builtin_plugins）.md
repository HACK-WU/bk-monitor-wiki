# FTA 内置动作插件注册机制（register_builtin_plugins）

## 结论

内置动作插件不硬编码，以 `support-files/fta/action_plugin_initial.json` 为唯一初始配置源。`fta_web.handlers.register_builtin_plugins` 在每次 `manage.py migrate` 结束时由 `post_migrate` 触发，按 `id` 对 `ActionPlugin` 表 `update_or_create(id=..., is_builtin=True, defaults=plugin)`，幂等覆盖。改完 JSON 跑一次 migrate 或 `migrate_action_plugin` 即可让存量环境同步。

## 关键位置

- `packages/fta_web/handlers.py:27`：注册入口
- `packages/fta_web/apps.py:42`：`MIGRATE_ACTION_PLUGIN_ENABLED=enabled`（默认）时挂 `post_migrate`
- `support-files/fta/action_plugin_initial.json`：插件配置数组，id 映射 1 notice、2 webhook、3 job、4 sops、5 itsm、6 sops_common、7 itsmv4、110 bk_incident
- `bkmonitor/management/commands/migrate_action_plugin.py`：手工触发
- 同一信号还挂 `register_builtin_action_configs`（读 `action_config_initial.json`）、`register_global_event_plugin`、`rollover_es_indices`、`migrate_legacy_issues`

## action_plugin_initial.json 的作用

每个元素是一个内置插件的完整配置：`id`（匹配键）、`plugin_key`（代码按它路由处理器，如 bk_incident → `alarm_backends/service/fta_action/bk_incident/processor.py`）、`description` / `has_child`、`config_schema`（template 候选接口与字段映射、plugin_url 跳转站点、detail 任务参数、content_template[_with_url] 流转文案，`$查看任务详情$` 替换成链接）、`backend_config`（执行节点：function、resource_class + resource_module、render_inputs、inputs、outputs、next_function、need_insert_log + log_template）。

最脆的耦合点是 `outputs` 的 jmespath 映射：取不到值返回 None 但 key 保留，字段名写错不报错，只会安静落 `url: None` 到 `ActionInstance.outputs`，流到流转记录后被前端 `window.open(null)` 打开 `/null` 白屏。改 outputs 前必须核对 `api/<模块>/default.py` 里 Resource 的返回契约。

## 自动注册流程

```mermaid
flowchart TD
    A[FtaWebConfig.ready] --> C{MIGRATE_ACTION_PLUGIN_ENABLED=enabled?}
    C -- 否 --> Z[不挂信号 改JSON不生效]
    C -- 是 --> D[post_migrate.connect] --> E[执行 migrate]
    E --> F{ActionPlugin.count() 成功?}
    F -- 抛异常 --> H[首部署表未就绪 return]
    F -- 成功 --> I[读 JSON 逐条遍历]
    I --> K{plugin_key 门控}
    K -- itsm且ESB关闭或多租户 --> I
    K -- bk_incident且ENABLE_BK_INCIDENT_PLUGIN为假 --> I
    K -- 通过 --> L[update_or_create by id] --> M[打印 register/update 日志] --> I
```

新增内置插件只需往 JSON 追加一条并重新 migrate；是否启用由 plugin_key 硬编码门控 + settings 决定，不配在 JSON 里。

## 门控

- `MIGRATE_ACTION_PLUGIN_ENABLED` 默认 `enabled`；显式设 `disabled` 则信号不挂，改 JSON 后 migrate 也不同步，所有内置插件都停旧配置
- itsm 在 `ESB_DISABLED` 或 `ENABLE_MULTI_TENANT_MODE` 为真时跳过
- bk_incident 受 `ENABLE_BK_INCIDENT_PLUGIN` 门控，默认 `false`（`config/default.py:1424`）
- 首部署 `origin_objects.count()` 抛异常直接 return，不中断迁移

## 发版生效范围（分环境）

同一修复在两类改动上生效方式不同：

- `get_content` 的 `or default_url` 兜底在 Python 代码里（`bkmonitor/models/fta/action.py:759`），随新镜像部署立即生效，无额外运维动作。
- outputs 改在 `action_plugin_initial.json`（约 928 行）。JSON 只是初始源，运行时读 `ActionPlugin` 表，必须经 post_migrate 或手工 `migrate_action_plugin` 写回表才生效。只换镜像不跑 migrate 的环境仍按旧 `response.task_url` 取值，落库依旧 `url: None`。

| 环境 | 自动同步 | 发布方式 | 额外运维成本 |
|---|---|---|---|
| bkop | 开 | 带 migrate 的标准发布 | 无 |
| bk2game | 关 | 常规发布 | 需手工刷新 ActionPlugin |
| sg-crosgame | 关 | 常规发布 | 需手工刷新 ActionPlugin |

关自动同步的环境有两条纯后端路径：手工跑 `manage.py migrate_action_plugin`；或临时把 `MIGRATE_ACTION_PLUGIN_ENABLED` 设回 enabled 跑一次 migrate（该开关同时影响 action_config、global_event_plugin 等注册，不是单插件粒度）。

确认生效的方法：查 `ActionPlugin` 表 id=110 的 `backend_config`，看 create_task 节点 outputs 是否为 `response.url`；仍是 `response.task_url` 说明未同步。该表只影响之后新建的 ActionInstance，历史流转记录里的 `url: None` 不会自愈。

## 关键边界

- 只覆盖 `ActionPlugin` 表；处理套餐初始配置走 `action_config_initial.json`
- `ActionInstance.action_plugin` 是创建时快照，不追溯历史（先例：`bk_incident/processor.py` 的 `get_request_inputs` 补 source；`get_content` 对 url 做 `or default_url` 降级）
- 改存量插件字段的迁移规范写法见 `bkmonitor/migrations/0207_bk_incident_source_mapping.py`：`_base_manager.using(alias)` + `select_for_update()` + `deepcopy` + 只 update 目标列

## 关联事故

告警详情流转记录链到 `/null` 白屏：bk_incident 的 create_task outputs 误写 `response.task_url`（契约实为 `data.url`），已改 `response.url`；`get_content` 改 `kwargs.get("url") or default_url`，覆盖 None/空串。发版时注意区分环境：bkop 自动同步，bk2game 与 sg-crosgame 需手工刷新 ActionPlugin。
