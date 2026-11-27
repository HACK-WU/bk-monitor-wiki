---
groupPath: 专题记忆/告警链路/文档
relation: incident-deploy-vs-enabled-inconsistency-20261120
exportedAt: "2026-11-20T01:48:36.154Z"
---
# 故障分析：前端「未开启」判断与后端 `is_deployed` 判据不一致

> 来源：社区版故障分析页 bk_incident 报错问题（TAPD 1010158081166346045）跟进过程中的疑问核实，2026-11-20。
> 状态：**仅记录，未做任何代码改动**。是否统一口径待决策。

## 一、疑问起点

后端本轮新增了 `IncidentBaseResource.is_deployed()`，在三个接口上做「未部署」短路。
需要确认：**前端判断「故障分析未开启」的逻辑，与后端这套判据是否一致？**

结论：**不一致，而且判断的根本不是同一件事。**

## 二、判据对照

| 维度 | 后端 `is_deployed()` | 前端 |
|---|---|---|
| 判断对象 | 服务是否部署（环境级，全局唯一） | 空间是否开启功能（业务级，逐空间） |
| 判据 | `BK_INCIDENT_APIGW_URL` 非空 → True；否则 `BKAPP_DEPLOY_PLATFORM != "community"` | 告警中心：`enabled_spaces` 是否含该 bizId；拓扑：`incident_topology.reason == 'feature_disabled'` |
| 粒度 | 整个部署 | 每个空间 |
| 数据来源 | Django settings 本地配置，无网络请求 | incident-manager 的 `list_configs` / `incident_results` |
| 判定为已部署/已开启后 | 允许请求发往上游 | 显示拓扑图、隐藏「一键开启」按钮 |

## 三、三个具体不一致点

### 1. 判断层级不同

`is_deployed()` 是环境级判断：这个部署里有没有 incident-manager。一旦为 False，所有调用方一律短路，与当前是哪个空间无关。

前端是业务级判断：这个空间有没有开功能。同一个部署里 A 空间开启、B 空间未开启是正常状态，前端会同时存在「已开启」和「未开启」两种空间。

因此即使服务已部署，前端仍会对未开启的空间显示接入矩阵；而服务未部署时，前端完全无从得知。

### 2. 前端完全没消费后端这个判据

后端在 `packages/common/context_processors.py:284` 下发了 `IS_INCIDENT_DEPLOYED`，注释还写明「与 `api/bk_incident.default.IncidentBaseResource.is_deployed` 判据一致」。

但前端 `webpack/src` 下对 `IS_INCIDENT_DEPLOYED` / `is_incident_deployed` / `ENABLE_AIOPS_INCIDENT` / `enable_aiops_incident` 全部 **0 命中**，`IS_INCIDENT_DEPLOYED` 只出现在 `webpack/src/trace/shim.d.ts:68` 的类型声明里，无任何读取处。

也就是说，两个判断不仅语义不同，物理上也没有连接。

### 3. 拦截只覆盖 3 个接口，且行为分两类

三处拦截集中在 `packages/monitor_web/incident/resources.py:1990-2010`：

- `GetConfigResource` → 未部署时返回空分页结构 `{"objects": [], "has_next": False, "current_page": 1, "total_pages": 0}`
- `FetchGlobalVariablesResource` → 未部署时返回 `{}`
- `CreateListConfigResource` → 未部署时抛 `IncidentNotDeployedError`（3301003）

而前端判断依赖的另外两个关键接口**没有任何部署拦截**：

- `IncidentResultsResource`（`resources.py:1734`）：拓扑页 `reason` 的来源，未拦截，请求会真的打到网关
- 列表接口所调 `fetch_enabled_spaces`（`resources.py:543`）：未拦截，整体 try/except 后 `return []`

## 四、实际后果

社区版里，页面渲染主链路上的 `incident_results` 与 `fetch_enabled_spaces` 都不在保护范围内，会真实发出请求并拿到网关的 1640401 API not found。这是「为什么报 API not found」的直接原因：被 `is_deployed()` 保护的只有那 3 个接口。

更关键的是「空」的语义被混淆：

- `GetConfigResource` 返回空结构 → 前端读 `objects` 得到空数组，理解为「没有配置」
- `fetch_enabled_spaces` 吞异常返回 `[]` → 前端理解为「所有空间都没开启」

两种语义完全不同的「空」，前端收到的东西看起来一样。前端因此会正常渲染接入矩阵、正常显示「一键开启」按钮，直到用户点下去才撞上后端 3301003。

## 五、可选方向（均未实施）

1. **前端消费 `IS_INCIDENT_DEPLOYED`**：未部署时页面级直接隐藏入口。能力位是现成的，改动最小，但需要处理路由直达（`?alarmType=INCIDENT`、`/incident/detail/:id`）。
2. **后端补齐拦截范围**：给 `IncidentResultsResource` 和 `fetch_enabled_spaces` 也加 `is_deployed()` 短路，让「未部署」与「未开启」在后端就分开表达。代价是会动到 `fetch_enabled_spaces` 现有的降级契约。
3. **两者都做**：前端不显示入口 + 后端不发请求。

## 六、关键证据位置

- `bkmonitor/api/bk_incident/default.py`：`is_deployed()` 方法体与 docstring
- `bkmonitor/packages/monitor_web/incident/resources.py:543-570`：`fetch_enabled_spaces`，含 `content.enabled is not True` 判据（:561）与降级 `return []`（:568-570）
- `bkmonitor/packages/monitor_web/incident/resources.py:1990-2010`：三处部署拦截
- `bkmonitor/packages/monitor_web/incident/resources.py:1734`：`IncidentResultsResource`，未拦截
- `bkmonitor/packages/common/context_processors.py:284`：`IS_INCIDENT_DEPLOYED` 下发
- `bkmonitor/webpack/src/trace/shim.d.ts:68`：`IS_INCIDENT_DEPLOYED` 类型声明（唯一出现处）
- `bkmonitor/webpack/src/trace/pages/alarm-center/composables/use-alarm-table.ts:98`：`enabledSpaces` 赋值
- `bkmonitor/webpack/src/trace/pages/alarm-center/alarm-center.tsx:190-194`：`connectedBizIds` / `unconnectedBizIds`
- `bkmonitor/webpack/src/trace/components/data-access/index.tsx:131`：`shouldShowEnableButton`
- `bkmonitor/webpack/src/trace/pages/failure/failure-topo/composables/use-topo-state.ts:137`、`:165-171`：`topoReason` 与 `showEnableButton`
