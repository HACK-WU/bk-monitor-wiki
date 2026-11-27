---
groupPath: 错误库/文档
relation: evidence
exportedAt: "2026-11-19T09:54:34.444Z"
---
# 证据台账：社区版故障分析页 bk_incident 报错 + BK 助手文案

- 案例：community-incident-bk-assistant-20261117
- 分支：master（未提交改动，静态取证）
- 环境：社区版（PLATFORM=community / window.platform.ce=true），未接入 bk_incident（incident-manager）
- 状态：仅定位，未修复

## E-01 现象原文（用户描述 / 缺陷单 1010158081166346045）

1) 顶部两次弹出错误通知：
   `【3301001】请求系统 bk_incident 错误：BKAPIError，code 3301001，overview 为"请求系统 'bk_incident' 错误"，
   detail 包含 API_NOT_FOUND 1640401 "API not found [method="GET"]"，trace_id 5510b81b1760b827e9d4811b77d84081`
2) 空状态：`蓝鲸(#1) 空间未开启故障分析功能`，副文案 `请参考下表接入数据，如有疑问请联系 BK 助手`，带「一键开启」按钮。

## E-02 报错栈定位（静态分析）

- `BKAPIError.code = 3301001` ← `core/errors/api.py:26`
- `BKAPIError.status_code = 500` ← `core/errors/__init__.py:43`（继承自 `Error` 基类，未在 `api.py` 覆盖）
- 由 `APIResource.perform_request` 在 body 业务失败时抛出：`core/drf_resource/contrib/api.py:329`
  → `raise BKAPIError(system_name=self.module_name, url=self.action, result=result_json)`
- `IncidentBaseResource.base_url`（`api/bk_incident/default.py:41-45`）：
  - `settings.BK_INCIDENT_APIGW_URL` 为空 → `{BK_COMPONENT_API_URL}/api/incident-manager/prod/`
  - 社区版未部署 incident-manager → 组件网关返回 `1640401 API not found [method="GET"]`
- `API not found` 属 HTTP 200 + body.result=false 分支（组件网关行为），故走 body 检查分支抛 BKAPIError。

## E-03 重复弹窗的来源（静态分析，2026-11-19 订正）

原判断「同一请求被两层各弹一次」**已被排除**：

- `BKAPIError.status_code = 500`（`core/errors/__init__.py:43`），web 端 `custom_exception_handler` 按 `exc.status_code` 返回 500（`core/drf_resource/exceptions.py:71`）
- `axios.ts` 的 `errorHandle` 只覆盖 502 / 400 / 401 / 404 / 403 / 499，500 落到 `default: break`，**第一层不弹**
- 若为 404 / 502：`errorHandle` 弹一次后 reject 出 `ERR_BAD_REQUEST` / `ERR_BAD_RESPONSE`，这两个值已被 `...axiosError` 收进 `noMessageCode`（`base.ts:85`），第二层跳过
- 结论：任何单一状态码下都无法产生两次弹窗

**当前最可能的成因：两个请求各失败一次**

1. 列表请求 `IncidentListResource` 的 `handler.search()` 走 ES 不依赖 bk_incident，`fetch_enabled_spaces` 又吞异常返回 `[]`（`resources.py:582`）→ 列表请求返回 200 + 空 `enabled_spaces`
2. 页面渲染 `DataAccess` 空状态，其 `onMounted` 触发 `loadTableData`，依次发 `fetchConfigList`（POST）与 `fetchGlobalVariables`（GET）（`data-access/index.tsx:320-341`）
3. 两者都打向未部署的 incident-manager，各抛 `BKAPIError`、各弹一条；用户贴的 `[method="GET"]` 只是其中一条

**定案判据**：线上 Network 看失败请求条数 / method / status，以及两条通知的 `trace_id` 是否相同。若不同则证实候选 B；若相同需另找弹窗来源。标 [待验证]

## E-04 空状态判定链路（静态分析，行号 2026-11-19 复核）

- `alarm-center.tsx:191-194`
  `connectedBizIds = intersection(bizIds, enabledSpaces)`；`unconnectedBizIds = difference(bizIds, enabledSpaces)`
- `enabled_spaces` 来自 `incidentList`（`services/incident-services.ts:386` `getFilterTableList`）→ 后端 `IncidentListResource.perform_request`
  `resources.py:604` → `fetch_enabled_spaces()`（`resources.py:542-582`）
- `fetch_enabled_spaces` 内部调用 `GetConfigResource().request(**params)` → 同样是 `api.bk_incident.get_config`
  → 同样失败 → `except Exception: logger.exception(...); return []`（`resources.py:580-582`）
- `enabled_spaces` 兜底为 `[]` → `unconnectedBizIds = bizIds` → `connectedBizIds.length === 0`
  → `showDataAccessDirect === true`（`alarm-center.tsx:233-242`）→ 渲染 `DataAccess` → `DataAccessEmpty`

结论：**空状态本身是既有降级设计**（后端有 try/except 兜底为 []），不是异常态；真正异常是「降级后仍弹接口错误」。

## E-05 BK 助手文案来源（静态分析）

- `components/data-access-empty/index.tsx:188-200`
  `i18n-t keypath='请参考下表接入数据，如有疑问请联系 {link}'`，`link` 槽恒渲染 `<span class='bk-assistant-link'>{t('BK 助手')}</span>`
- `wxCsLink` prop（`index.tsx:71-74`）默认 `''`；`openExternalLink('')` 直接 return（`index.tsx:98-99`）
  → 社区版点击「BK 助手」无任何反应
- `wx_cs_link` 后端来源：`bk_data_robot_link_list_search(settings.BK_DATA_ROBOT_LINK_LIST, "icon-kefu")`
  （`resources.py:605`、`incident/utils.py:49-53`）
- `BK_DATA_ROBOT_LINK_LIST` 默认只有一项 `icon_name: "icon-bangzhuzhongxin"`（`config/default.py:1107-1115`）
  → 默认环境下 `wx_cs_link` 恒为 `""`
- 即：文案入口与链接可用性**完全解耦**，组件不判断 link 是否为空，恒显示「BK 助手」

结论：这是**组件缺省渲染缺陷**，非社区版专用逻辑缺失。企业版未配 `icon-kefu` 时同样会出现不可点击的「BK 助手」。

## E-06 前端无能力门禁（静态分析）

- `ENABLE_AIOPS_INCIDENT`（`context_processors.py:270-280`，依 `IS_ACCESS_BK_DATA` + `AIOPS_INCIDENT_BIZ_WHITE_LIST`）
  - 后端只写进 context，前端 `webpack/src` 全量 grep **零命中** → 未消费
- `window.platform.ce`（`monitor-pc/shims.d.ts:184-188`）已有类型声明，但 `webpack/src` 中对 `platform.ce` **零命中**
  → 社区版判定能力存在但未被故障分析链路使用
- `alarmTypeMap`（`typings/constants.ts:92-110`）无任何平台过滤 → 社区版照常显示「故障」Tab
- `ENABLE_BK_INCIDENT_PLUGIN`（`config/default.py:1420`，默认 false）只作用于 `fta_web/handlers.py:51` 的**动作插件注册**
  → 与故障列表/空状态链路完全无关

## E-07 系统既有版本差异写法（参照）

- `config/default.py:1305-1307`：`if PLATFORM == "community" and not os.getenv("BK_DOCS_URL_PREFIX"): BK_DOCS_SITE_URL = DOC_HOST`
  → 项目已有「社区版走不同文档地址」的先例，说明社区版差异应在配置/后端收口，而非前端散判。
- 注意两个常量来源不同：`Platform` 类读 `settings.BKAPP_DEPLOY_PLATFORM`，而这里的 `PLATFORM` 来自 `constants`（`config/default.py:38` 导入）。社区版下值相同，但不是同一机制，改配置时勿混用。

## 待补证据

1. 线上 Network：列出所有失败的 `bk_incident` 请求，各自的 URL / method / HTTP status。这是区分候选 A（同请求双层弹窗，已排除）/ 候选 B（两请求各弹一次）的关键证据。
2. 两条错误通知的 `trace_id` 是否相同。不同则证实候选 B；相同需另找第二条弹窗来源。
3. 社区版实际 `BK_INCIDENT_APIGW_URL` / `BK_COMPONENT_API_URL` 取值。
4. 社区版实际 `BK_DATA_ROBOT_LINK_LIST`。
5. 组件网关对 `/api/incident-manager/prod/` 的响应形态：HTTP 404 / 502，还是 HTTP 200 + body `result:false`。这决定 `APIResource` 走 HTTPError 分支还是 body 检查分支，进而影响 `BKAPIError` 最终 status。
