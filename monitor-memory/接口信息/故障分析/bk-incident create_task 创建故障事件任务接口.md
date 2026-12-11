> 来源：bk-incident 接口契约文档《创建故障事件任务 API（CreateTaskResource）》，由用户提供，落库供 bk-monitor 侧对接与排障引用。
> 关联事件：#5 故障分析任务详情链接跳 /null

# 创建故障事件任务 API（CreateTaskResource）

## 1. 接口说明

根据传入的流程模板和事件上下文，创建故障事件记录及其关联的处理任务。

接口内部会完成以下操作：

1. 解析并校验 `constants.${_event_context}` 中的事件数据。
2. 校验流程模板是否属于当前作用域。
3. 创建 `IncidentEvent` 事件记录。
4. 创建 `IncidentTask` 任务记录。
5. 回写事件与任务的关联关系。
6. 如传入 `label_ids`，为任务设置标签。
7. 返回本地任务 ID 和流程模板访问地址。

> 注意：该接口只创建本地任务和事件记录，不会启动 BKFlow 流程任务。启动任务需调用 `operate_task` 接口。

## 2. 基本信息

| 项目 | 内容 |
|---|---|
| 接口名称 | 创建故障事件任务 |
| 方法 | `POST` |
| 后端路径 | `/incident/incident_event/create_task/` |
| 网关路径 | `/{env.api_sub_path}incident/incident_event/create_task/` |
| operationId | `incident_incident_event_create_task` |
| Content-Type | `application/json` |
| 实现资源 | `CreateTaskResource` |
| 视图集 | `IncidentEventViewSet` |
| 请求序列化器 | `GenerateIncidentEventSerializer` |

## 3. 权限与租户

网关侧配置：

- `appVerifiedRequired: true`
- `resourcePermissionRequired: true`
- `userVerifiedRequired: false`

租户说明：

- SDK 不从请求头读取租户，接口会通过中间件解析的租户信息调用 BKFlow。
- 单租户模式下 `bk_tenant_id` 固定为 `system`。
- 多租户模式下优先使用登录态租户，请求未显式传入时使用默认租户。

## 4. 请求参数

### 4.1 顶层参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|---|---:|---:|---|---|
| `template_id` | int | 是 | - | 流程模板 ID，指定要实例化的 BKFlow 模板 |
| `scope_type` | string | 是 | - | 作用域类型，如 `bkcc` |
| `scope_value` | string | 是 | - | 作用域值，如业务 ID |
| `scope_id` | string | 否 | 由 `scope_type` / `scope_value` 生成 | 作用域 ID，格式通常为 `{scope_type}_{scope_value}` |
| `name` | string | 否 | 空字符串 | 任务名称，最大长度 128 |
| `constants` | object | 否 | `{}` | 流程启动参数，必须包含 `${_event_context}` |
| `creator` | string | 否 | 当前请求用户 | 任务创建人，可传空或 `null` |
| `source` | string | 否 | `settings.DEFAULT_EVENT_SOURCE` | 事件接入来源 |
| `label_ids` | array | 否 | `[]` | 标签 ID 列表 |
| `incident_task_type` | string | 否 | `incident_event` | 任务类型 |
| `bk_tenant_id` | string | 否 | 根据登录态/环境解析 | 租户 ID |

### 4.2 `source` 可选值

| 值 | 说明 |
|---|---|
| `bk_monitor` | 蓝鲸监控 |
| `bk_monitor_debug` | BKMonitor 调试 |
| `bkfara_page` | BKFara 页面 |
| `default` | 默认来源 |

### 4.3 `incident_task_type` 可选值

| 值 | 说明 |
|---|---|
| `incident` | 故障分析 |
| `incident_event` | 事件分析 |

### 4.4 `constants` 参数

`constants` 是流程启动变量对象，其中必须包含 `${_event_context}`。

除 `bk_monitor_debug`、`bkfara_page` 外，其他来源要求：

- `constants` 必须是对象类型。
- `constants["${_event_context}"]` 不能为空。
- `${_event_context}` 可以是对象，也可以是 JSON 字符串。

`${_event_context}` 会被解析、标准化并写回 `constants["${_event_context}"]`，随后用于创建事件和任务。

### 4.5 `${_event_context}` 常用字段

接口会根据 `source` 选择不同处理器进行字段补齐和标准化。常用字段如下：

| 字段 | 类型 | 说明 |
|---|---:|---|
| `event_id` | string | 事件 ID；未传时由后端生成 |
| `id` | string | 事件 ID 兼容字段 |
| `event_name` | string | 事件名称 |
| `event_time` | string | 事件时间 |
| `update_time` | string | 更新时间 |
| `first_anomaly_time` | string | 首次异常时间 |
| `latest_anomaly_time` | string | 最近异常时间 |
| `begin_time` | string | 开始时间 |
| `end_time` | string | 结束时间 |
| `severity` | string | 告警级别 |
| `status` | string | 事件状态 |
| `event_source` | string | 事件来源 |
| `strategy_id` | string | 策略 ID |
| `strategy` | object/string | 策略信息 |
| `dimensions` | array/string | 维度信息 |
| `event` | object/string | 事件原始内容 |
| `assignee` | array/string | 负责人列表 |
| `raw_message` | object/string | 原始事件消息 |
| `properties` | object/string | 事件属性 |
| `strategy_metric_conf` | object/string | 策略指标配置 |
| `extra_info` | object/string | 扩展信息 |
| `embedding` | array/string | 向量数据 |
| `cluster` | string | 分群信息 |
| `description` | string | 事件描述 |

> `properties` 和 `strategy_metric_conf` 是事件数据校验中的重要字段，建议显式传入。

接口会覆盖或补充以下事件上下文字段：

| 字段 | 覆盖/补充值 |
|---|---|
| `template_id` | 请求中的 `template_id` |
| `template_name` | 请求中的 `name` |
| `scope_id` | 请求中的 `scope_id` |
| `trigger_type` | 固定覆盖为 `api_event` |
| `event_source` | 由 `source` 对应的事件处理器标准化 |
| `created_by` | 请求中的 `creator` 或当前用户 |
| `updated_by` | 请求中的 `creator` 或当前用户 |

## 5. 请求示例

### 5.1 监控事件示例

```bash
curl -X POST 'https://{host}/{env.api_sub_path}incident/incident_event/create_task/' \
  -H 'Content-Type: application/json' \
  -d '{
    "template_id": 123,
    "scope_type": "bkcc",
    "scope_value": "1001",
    "name": "CPU 使用率过高排障",
    "source": "bk_monitor",
    "creator": "admin",
    "label_ids": [1, 2],
    "incident_task_type": "incident_event",
    "constants": {
      "${_event_context}": {
        "event_id": "bk_monitor_1001_123_20261208170000_abcd1234",
        "event_name": "CPU 使用率过高",
        "event_time": "2026-12-08 17:00:00",
        "severity": "1",
        "status": "ABNORMAL",
        "event_source": "bk_monitor",
        "strategy_id": "90001",
        "properties": {
          "bk_biz_id": 1001,
          "ip": "127.0.0.1"
        },
        "strategy_metric_conf": {},
        "extra_info": {},
        "dimensions": [],
        "event": {
          "bk_biz_id": 1001,
          "message": "CPU 使用率超过阈值"
        }
      },
      "custom_var": "value"
    }
  }'
```

### 5.2 BKFara 页面手动任务示例

`bkfara_page` 允许 `${_event_context}` 为空对象，后端会补齐事件名称、作用域和模板信息。

```json
{
  "template_id": 123,
  "scope_type": "bkcc",
  "scope_value": "1001",
  "name": "页面手动排障任务",
  "source": "bkfara_page",
  "creator": "alice",
  "constants": {
    "${_event_context}": {},
    "custom_var": "value"
  }
}
```

## 6. 响应结果

### 6.1 成功响应

```json
{
  "result": true,
  "code": 0,
  "message": "success",
  "data": {
    "task_id": 456,
    "url": "https://{host}/{scope_id}/flow/view/{template_id}",
    "id": 456,
    "template_id": 123
  }
}
```

### 6.2 返回字段说明

| 字段 | 类型 | 说明 |
|---|---:|---|
| `task_id` | int | 创建的本地故障任务 ID，即 `IncidentTask.id` |
| `id` | int | `task_id` 的兼容字段 |
| `template_id` | int | 请求中的流程模板 ID |
| `url` | string | 流程模板访问地址 |

`url` 生成规则：

```text
{BK_INCIDENT_API_URL}/{scope_id}/flow/view/{template_id}
```

## 7. 错误场景

| 场景 | 错误说明 |
|---|---|
| 缺少 `template_id` | 参数校验失败 |
| `scope_id` 显式传空 | `scope_id 不能为空` |
| `scope_id` 与 `scope_type` / `scope_value` 不一致 | `scope_id 与 scope_type/scope_value 不一致` |
| 空间不存在或未启用 | `空间(作用域)不存在` |
| `constants` 不是对象 | `constants 必须是字典类型` |
| 普通来源缺少 `${_event_context}` | `constants 中缺少必填参数 ${_event_context}` |
| 事件数据解析或校验失败 | `事件数据验证失败，缺少必需字段` |
| 模板不存在或不属于当前业务 | `校验流程模板归属失败` 或 `流程模板不存在或不属于当前业务` |
| 数据库或内部服务异常 | `生成事件任务失败` |

## 8. 行为说明

- 事件表中的 `trigger_type` 固定覆盖为 `api_event`。
- 任务触发类型按事件来源决定：
  - `event_source == bkfara_page`：`manual`
  - 其他来源：`api`
- 当 `label_ids` 非空时，会调用任务标签设置逻辑。
- 创建事件和任务时使用数据库事务，任一步骤失败会回滚。
- 接口创建完成后返回的 `task_id` 是本地任务 ID，不是 BKFlow 任务 ID。
- BKFlow 任务会在调用 `operate_task` 且任务尚未绑定 `flow_task_id` 时创建。

## 9. 关联接口

| 接口 | 方法 | 路径 | 说明 |
|---|---|---|---|
| 启动/操作任务 | `POST` | `/incident/incident_event/operate_task/` | 启动、暂停、继续、撤销、重试任务 |
| 获取任务状态 | `GET` | `/incident/incident_event/get_task_stats/` | 获取单个任务状态 |
| 批量获取任务状态 | `GET` | `/incident/incident_event/get_tasks_states/` | 批量获取任务状态 |
| 获取空间模板列表 | `GET` | `/incident/incident_event/list_space_template/` | 查询可用流程模板 |
