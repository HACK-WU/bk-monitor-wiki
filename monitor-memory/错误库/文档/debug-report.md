---
groupPath: 错误库/文档
relation: debug-report
exportedAt: "2026-11-19T09:54:34.444Z"
---

# Debug 报告：社区版故障分析页 bk_incident 报错 + 提示语出现「BK 助手」

- 缺陷：TAPD `1010158081166346045`，项目「蓝鲸监控」（`10158081`），报告人 `v_wypgwu`
- 环境：社区版（`BKAPP_DEPLOY_PLATFORM=community`）
- 结论：**两个独立缺陷，根因不同、修复点不同，不应合并处理**
- 状态：仅定位，未修改任何代码

---

## 一、现象

| 项 | 内容 |
|---|---|
| 复现路径 | 社区版 → 监控平台 → 告警中心 → 切换到「故障」Tab |
| 实际结果 1 | 顶部弹出两条错误通知：`【3301001】请求系统 bk_incident 错误：BKAPIError`，`detail` 含 `API_NOT_FOUND 1640401 API not found [method="GET"]`，`trace_id 5510b81b1760b827e9d4811b77d84081` |
| 实际结果 2 | 空状态显示 `蓝鲸(#1) 空间未开启故障分析功能`，副文案 `请参考下表接入数据，如有疑问请联系 BK 助手`，并带「一键开启」按钮 |
| 期望结果 1 | 社区版不出现 bk_incident API 未找到的报错，页面正常展示；若该能力仅企业版具备，应做兼容并给出合适提示 |
| 期望结果 2 | 社区版提示语中去除「BK 助手」，改为适用于社区版的说明或入口 |

### 1.1 为什么判断这是两个缺陷

报错与文案在视觉上同时出现，容易被当成同一条链路，但证据显示二者互不依赖：

- 报错来自**前端主动发起的 bk_incident 请求**，后端 `FetchGlobalVariablesResource` 无任何异常捕获，异常直接穿透到前端弹窗。最先失败的具体是哪一个接口见 2.3，但无论是一个还是多个，都属于「缺少能力门禁」这一根因。
- 空状态是**后端既有降级设计**的产物，`fetch_enabled_spaces` 捕获全部异常返回 `[]`，前端据此判定"全部空间未开启"。
- 即使后端把所有 bk_incident 接口都做成功降级、报错消失，"BK 助手"仍会照常渲染（见 3.1）。

---

## 二、缺陷 1：缺少「故障分析是否可用」的能力门禁

### 2.1 报错源头：社区版未部署 incident-manager

`api/bk_incident/default.py:41-45`：

```python
class IncidentBaseResource(APIResource, metaclass=abc.ABCMeta):
    module_name = "bk_incident"

    @property
    def base_url(self):
        if settings.BK_INCIDENT_APIGW_URL:
            return settings.BK_INCIDENT_APIGW_URL
        return f"{settings.BK_COMPONENT_API_URL}/api/incident-manager/prod/"
```

`BK_INCIDENT_APIGW_URL` 未配置时，所有请求回落到组件网关的 `/api/incident-manager/prod/`。社区版没有 incident-manager 这个 SaaS，组件网关对未注册的 API 返回 `1640401 API not found`。

### 2.2 报错 detail 指向 `fetch_global_variables`

报错 detail 里的 `[method="GET"]` 是定位单条提示来源的关键约束，但它只能确定**至少有一条**提示来自 GET 接口，不能据此排除其他接口也失败（见 2.3 候选 B）：

| 接口 | 前端定义 | 方法 | 是否匹配该条报错 |
|---|---|---|---|
| `fetchGlobalVariables` | `monitor-api/modules/incident.js:33` `rest/v2/incident/fetch_global_variables/` | GET | 匹配 |
| `incidentList` | `monitor-api/modules/incident.js:6` `rest/v2/incident/incident_list/` | POST | 不匹配该条，但不排除其自身失败 |
| `fetchConfigList` | `monitor-api/modules/incident.js:32` `rest/v2/incident/get_config/` | POST | 不匹配该条，但不排除其自身失败 |

另注意 `fetchConfigList` 的后端资源是 `GetConfigResource`，action 为 `/incident/incident_config/list_configs/`、method 为 POST（`api/bk_incident/default.py:555-557`），与报错中的 `[method="GET"]` 不符，所以这条提示不是它发出的。

对应后端资源 `api/bk_incident/default.py:583-585`：

```python
class FetchGlobalVariablesResource(IncidentBaseResource):
    action = "/incident/incident_config/fetch_global_variables/"
    method = "GET"
```

**该资源没有任何 `try/except`**，通过 `packages/monitor_web/incident/resources.py:1993-1995` 直接透传：

```python
class FetchGlobalVariablesResource(Resource):
    def perform_request(self, validated_request_data):
        return api.bk_incident.fetch_global_variables(validated_request_data)
```

异常在 `core/drf_resource/contrib/api.py` 的 `APIResource.perform_request` 中，因 `result_json` 业务失败被抛成 `BKAPIError`（`core/errors/api.py`，code 3301001）。

### 2.3 两条提示的成因：候选解释与反证

现象是顶部出现两条 `3301001` 通知。存在两种候选解释，静态分析只能排除其中一种，定案需线上取证（见第六节）。

**候选 A（已排除）：同一请求被前端两层错误处理各弹一次。**

单看弹窗代码，两层确实都存在、且 `noMessageCode` 不含 3301001，看似会各弹一次。但结合后端状态码后这条链路走不通：

`BKAPIError` 的 `status_code = 500`（`core/errors/__init__.py:43`），web 端 `custom_exception_handler` 按 `exc.status_code` 原样返回（`core/drf_resource/exceptions.py:71`），所以前端收到的是 HTTP 500。而 `errorHandle` 的 `switch` 只覆盖 502 / 400 / 401 / 404 / 403 / 499，500 直接落到 `default: break`，**第一层根本不弹**。

其余状态码同样只能弹一次：若为 404 或 502，`errorHandle` 弹第一次，随后 reject 出去的 `err.code` 是 `ERR_BAD_REQUEST` / `ERR_BAD_RESPONSE`，这两个值已被 `...axiosError` 收进 `noMessageCode`（`base.ts:85`），第二层被跳过。也就是说任何单一状态码下都无法产生两次弹窗。

第一层，`monitor-api/axios/axios.ts:72-131`：

```ts
switch (response.status) {
  case 502:
    if (config.needMessage) bkMessage(resMessage);
    break;
  case 400:
    if (response.data.code && !noMessageCode.includes(response.data.code)) {
      if (config.needMessage) bkMessage(resMessage);
    }
    break;
  case 404:
    if (config.needMessage) bkMessage(resMessage);
    break;
```

第二层，`monitor-api/base.ts:235-242`（POST 分支，GET 分支同构在 `:180-187`）：

```ts
.catch((err: ApiError) => {
  const message = makeMessage(err.error_details || err.message, traceparent, config.needTraceId);
  if (message && config.needMessage && err.code && !noMessageCode.includes(err.code)) {
    bkMessage(message);
  }
  return Promise.reject(axiosError.includes(String(err?.code)) ? '' : err);
});
```

`noMessageCode` 定义在 `base.ts:85` 为 `[3308005, 3314003, 3314004, ...axiosError]`，**不包含 3301001**，因此若走到这一步，第二层不会拦截。

注意 `base.ts` 中 GET 分支在 `:171` 显式写了 `needMessage: false` 后又展开 `...config`，而 `defaultConfig.needMessage` 默认是 `true`（`base.ts:75`），最终 `needMessage` 为 `true`。

**候选 B（当前最可能）：两个请求各失败一次，各弹一条。**

这条链路自洽，且与现象吻合：

1. 故障列表请求 `IncidentListResource` 的 `handler.search()` 走 ES，不依赖 bk_incident；`fetch_enabled_spaces` 又吞掉异常返回 `[]`（见 2.4）。所以列表请求本身返回 200，只是带一个空的 `enabled_spaces`。
2. 页面因 `enabled_spaces = []` 渲染 `DataAccess` 空状态（见 2.4），该组件 `onMounted` 触发 `loadTableData`，依次发 `fetchConfigList`（POST）与 `fetchGlobalVariables`（GET）（`data-access/index.tsx:320-341`）。
3. 这两个请求都打向未部署的 incident-manager，各自抛 `BKAPIError` 并被 `base.ts` 弹一条。用户贴出的 `[method="GET"]` 只是其中一条的 detail，另一条对应 `list_configs`（POST）。

两者都走 `base.ts` 单层，符合"500 不进 `errorHandle`"的代码事实，也解释了为何两条提示的 detail 可能不同（一条 GET、一条 POST）。

**定案判据**：抓线上 Network，确认失败的 `bk_incident` 请求是几条、各自的 HTTP status 与 method；同时确认两条通知的 `trace_id` 是否相同。若为两个不同 trace_id，候选 B 成立；若确为同一 trace_id 且能复现两条，则需重新审视 `errorHandle` 之外的其他弹窗来源（如 `$bkMessage` 的其他调用点）。

### 2.4 空状态是既有降级设计，不是异常态

`packages/monitor_web/incident/resources.py:542-582` `fetch_enabled_spaces`：

```python
@classmethod
def fetch_enabled_spaces(cls, bk_biz_ids):
    """分页查询当前用户授权范围内已开启故障分析的空间。"""
    try:
        query_biz_ids = cls.get_authorized_query_biz_ids(bk_biz_ids)
        if not query_biz_ids:
            return []
        ...
    except Exception:
        logger.exception("fetch enabled incident spaces failed")
        return []
```
异常被吞掉后返回 `[]`。前端 `alarm-center.tsx:233-242`：

```ts
const showDataAccessDirect = computed(
  () =>
    alarmStore.alarmType === AlarmType.INCIDENT &&
    !!alarmStore.bizIds?.length &&
    hasLoaded.value &&
    !isVirtualBiz.value &&
    connectedBizIds.value.length === 0 &&
    unconnectedBizIds.value.length > 0 &&
    !!unconnectedSpaceList.value
);
```

`enabledSpaces = []` 导致 `connectedBizIds = []`、`unconnectedBizIds = 全部 bizIds`，条件成立，渲染 `DataAccess` 空状态。

**结论：空状态本身符合设计预期**（未接入就该提示接入），真正的问题是"降级路径仍在发请求并把错误抛给用户"。

### 2.5 现有开关都不在这条链路上

| 开关 | 定义 | 是否作用于故障列表链路 |
|---|---|---|
| `ENABLE_AIOPS_INCIDENT` | `packages/common/context_processors.py:270-280`，依 `IS_ACCESS_BK_DATA` + `AIOPS_INCIDENT_BIZ_WHITE_LIST` | 否。只写进 context，`webpack/src` 全量 grep **零命中**，前端从未消费 |
| `ENABLE_BK_INCIDENT_PLUGIN` | `config/default.py:1420`，默认 `false` | 否。仅作用于 `packages/fta_web/handlers.py:51` 的**动作插件注册** |
| `enable_aiops_incident` | `resources.py:639-641`，`IncidentOverviewResource` 内计算 | 否。只在 overview 接口返回，故障列表不走 overview |

`ENABLE_AIOPS_INCIDENT` 的计算逻辑（`context_processors.py:270-280`）：

```python
context["ENABLE_AIOPS_INCIDENT"] = "false"
context["BK_INCIDENT_SAAS_HOST"] = settings.BK_INCIDENT_SAAS_HOST
try:
    if settings.IS_ACCESS_BK_DATA and (
        not settings.AIOPS_INCIDENT_BIZ_WHITE_LIST
        or {-1, safe_int(context["BK_BIZ_ID"])} & set(settings.AIOPS_INCIDENT_BIZ_WHITE_LIST)
    ):
        context["ENABLE_AIOPS_INCIDENT"] = "true"
```

即便 `IS_ACCESS_BK_DATA` 为真，它也**无法表达"社区版没有这个 SaaS"**，因为该判断只看白名单，不看平台版本。

### 2.6 社区版判定能力已存在但未被使用

后端 `context_processors.py:35-46`：

```python
class Platform:
    te = settings.BKAPP_DEPLOY_PLATFORM == "ieod"
    ee = settings.BKAPP_DEPLOY_PLATFORM == "enterprise"
    ce = settings.BKAPP_DEPLOY_PLATFORM == "community"

    @classmethod
    def to_dict(cls) -> dict[str, str]:
        return {"te": cls.te, "ee": cls.ee, "ce": cls.ce}
```

前端 `monitor-pc/shims.d.ts:184-188` 已有类型声明：

```ts
platform: {
  ce: boolean; // 社区版
  ee: boolean; // 企业版
  te: boolean; // 内部版
};
```

但 `webpack/src` 中对 `platform.ce` **零命中**，故障分析链路从未使用这个现成能力。

项目内已有社区版差异化的先例，`config/default.py:1305-1307`：

```python
if PLATFORM == "community" and not os.getenv("BK_DOCS_URL_PREFIX"):
    BK_DOCS_SITE_URL = DOC_HOST
```

说明这类差异按既有惯例应在**配置/后端收口**，而不是前端散点判断。

需注意 `Platform` 类与这段先例用的是两个不同来源：`Platform` 读 `settings.BKAPP_DEPLOY_PLATFORM`（环境变量 `BKAPP_DEPLOY_PLATFORM`），而 `PLATFORM` 来自 `constants` 模块（`config/default.py:38` 导入）。两者在社区版下值相同，但并非同一机制，改配置时不要混用。实现建议见 4.1。

---

## 三、缺陷 2：「BK 助手」是空链接仍渲染入口

### 3.1 文案入口恒定渲染，与链接是否可用完全解耦

`trace/components/data-access-empty/index.tsx:186-208`：

```tsx
<div class='empty-desc'>
  <i18n-t
    keypath={props.isDarkTheme ? darkDescKeypath : '请参考下表接入数据，如有疑问请联系 {link}'}
    tag='span'
  >
    {{
      link: () => (
        <span
          class='bk-assistant-link'
          onClick={() => openExternalLink(props.wxCsLink)}
        >
          {t('BK 助手')}
        </span>
      ),
      ...
    }}
  </i18n-t>
</div>
```

`link` 插槽**没有任何条件判断**，恒渲染「BK 助手」。

而点击处理 `index.tsx:97-100`：
```ts
/** 打开外部链接（链接为空时不跳转） */
const openExternalLink = (url?: string) => {
  if (!url) return;
  window.open(url, '_blank');
};
```

链接为空时直接 return，即**这个入口在空链接下完全点不动**。

### 3.2 `wxCsLink` 在默认部署下恒为空

`wxCsLink` 上游是 `wx_cs_link`，来自 `resources.py:605`：

```python
result["wx_cs_link"] = bk_data_robot_link_list_search(settings.BK_DATA_ROBOT_LINK_LIST, "icon-kefu")
```

`incident/utils.py:49-53`：

```python
def bk_data_robot_link_list_search(data, search_key):
    for item in data:
        if item["icon_name"] == search_key:
            return item["link"]

    return ""
```

`config/default.py:1107-1116` 默认值只有一项，且 `icon_name` 不是 `icon-kefu`：

```python
BK_DATA_ROBOT_LINK_LIST = os.getenv(
    "BK_DATA_ROBOT_LINK_LIST",
    [
        {
            "link": "https://bk.tencent.com/docs/document/7.0/248/40001",
            "name": "产品白皮书",
            "icon_name": "icon-bangzhuzhongxin",
        }
    ],
)
```

**默认部署下 `wx_cs_link` 恒为 `""`**。

### 3.3 这不是社区版专属问题

由于判断依据是「`wxCsLink` 是否为空」而非「是否社区版」，**企业版只要没配 `icon-kefu`，同样会出现不可点击的「BK 助手」**。社区版只是因为没有配这个链接而必然暴露。

因此修复应用「链接可用性」判据，而不是加平台判断；否则企业版遗留问题不会一并解决。

---

## 四、修复建议（未实施，待确认）

### 4.1 缺陷 1

按项目已有的社区版收口惯例，建议后端加一道能力判定，让"未部署"成为一种正常的、可预期的返回值：

在 `IncidentBaseResource` 前置能力判断：`BK_INCIDENT_APIGW_URL` 为空且 `PLATFORM == "community"` 时，直接返回"未部署"的空结果，不发请求。或在 `ENABLE_AIOPS_INCIDENT` 的判定中补一条 `platform.ce` 短路。

前端配套两处：

`alarmTypeMap`（`trace/pages/alarm-center/typings/constants.ts:92`，消费于 `components/alarm-center-header.tsx:148`）加平台过滤，社区版隐藏「故障」Tab；`fetchGlobalVariables` 调用加 `needMessage: false`，避免降级路径把错误抛给用户。

注意 `FetchGlobalVariablesResource` 目前**没有异常兜底**，若采用后端短路方案，应在此处补 `try/except` 返回空变量表，而不是依赖前端吞错。

### 4.2 缺陷 2

`data-access-empty/index.tsx` 改为按 `wxCsLink` 是否为空决定是否渲染入口：

有链接时渲染「BK 助手」，无链接时退化为「请联系管理员」。

需改的 keypath 共三处，不是两处：`darkDescKeypath` 两个分支（`index.tsx:127-131`）之外，light 主题用的是硬编码字符串 `'请参考下表接入数据，如有疑问请联系 {link}'`（`index.tsx:188`），只改 dark 会残留 light 主题的「BK 助手」。

组件侧已有 `productDocLink` 的正确范式可参照：`index.tsx:126` 的 `const hasProductDoc = !!props.productDocLink?.trim();` 与 `index.tsx:201-215` 的条件渲染 `doc` 插槽，就是"空则不渲染"的现成写法。

---

## 五、证据清单

| 编号 | 内容 | 位置 |
|---|---|---|
| E-01 | 组件恒定渲染「BK 助手」插槽 | `webpack/src/trace/components/data-access-empty/index.tsx:186-208` |
| E-02 | 空链接时 `openExternalLink` 直接 return | 同上 `:97-100` |
| E-03 | 平台版本判定 `Platform.ce` | `packages/common/context_processors.py:35-46` |
| E-04 | `ENABLE_AIOPS_INCIDENT` 只写 context | 同上 `:270-280` |
| E-05 | `BK_INCIDENT_APIGW_URL` 回落组件网关 | `api/bk_incident/default.py:41-45` |
| E-06 | `FetchGlobalVariablesResource` 无兜底 | `packages/monitor_web/incident/resources.py:1993-1995` |
| E-07 | `fetch_enabled_spaces` 吞异常返回 `[]` | 同上 `:542-582` |
| E-08 | `wx_cs_link` 取值函数无匹配返回空串 | `packages/monitor_web/incident/utils.py:49-53` |
| E-09 | `BK_DATA_ROBOT_LINK_LIST` 默认无 `icon-kefu` | `config/default.py:1107-1116` |
| E-10 | axios 第一层弹窗，仅覆盖 502/400/401/404/403/499 | `webpack/src/monitor-api/axios/axios.ts:72-131` |
| E-11 | base.ts 第二层弹窗，`noMessageCode` 不含 3301001 | `webpack/src/monitor-api/base.ts:85, 180-187, 235-242` |
| E-12 | 前端 `platform.ce` 类型声明 | `webpack/src/monitor-pc/shims.d.ts:184-188` |
| E-13 | 社区版差异化先例 | `config/default.py:1305-1307` |
| E-14 | 空状态触发条件 | `webpack/src/trace/pages/alarm-center/alarm-center.tsx:233-242` |
| E-15 | GET 接口方法匹配 `[method="GET"]` | `webpack/src/monitor-api/modules/incident.js:33` |
| E-16 | `BKAPIError.status_code = 500`，不进 `errorHandle` 任何 case | `core/errors/__init__.py:43`、`core/drf_resource/exceptions.py:71` |
| E-17 | `DataAccess` 挂载即依次请求 `list_configs` 与 `fetch_global_variables` | `webpack/src/trace/components/data-access/index.tsx:320-341` |
| E-18 | 列表接口走 ES，bk_incident 失败只影响 `enabled_spaces` | `packages/monitor_web/incident/resources.py:604` |

---

## 六、待补证据

以下五项需线上环境确认，当前为静态推断：

1. 抓 Network，列出所有失败的 `bk_incident` 请求：各自的 URL、method、HTTP status。这是区分候选 A / B 的关键证据。
2. 两条错误通知的 `trace_id` 是否相同。若不同则证实"两个请求各弹一条"；若相同需另找第二条弹窗来源。
3. 社区版实际 `BK_INCIDENT_APIGW_URL` 与 `BK_COMPONENT_API_URL` 取值，确认回落路径成立。
4. 社区版实际 `BK_DATA_ROBOT_LINK_LIST`，确认确实没有 `icon-kefu` 项。
5. 组件网关对 `/api/incident-manager/prod/` 的实际响应形态：是 HTTP 404 / 502，还是 HTTP 200 + body `result:false`。这决定 `APIResource` 走 HTTPError 分支还是 body 检查分支，进而影响 `BKAPIError` 的最终 status。

---

## 七、结论

缺陷 1 是**能力门禁缺失**：社区版没有 incident-manager，但前端仍按企业版逻辑发起请求，后端也无降级，导致 `BKAPIError`（3301001）穿透到前端弹窗。项目已有 `Platform.ce` 与 `BKAPP_DEPLOY_PLATFORM` 这套现成机制，只是故障分析链路从未接入。

出现两条提示这一细节，静态分析已排除"同一请求被两层各弹一次"（`BKAPIError` 返 500，不进 `errorHandle` 任何 case），当前最可能是**两个 bk_incident 请求各失败一次**：列表接口因吞异常而成功返回空 `enabled_spaces`，页面据此渲染空状态并挂载 `DataAccess`，其 `onMounted` 再发 `list_configs` 与 `fetch_global_variables`，两者各弹一条。定案需线上 Network 取证（见第六节）。无论哪种成因，都不影响"缺少能力门禁"这个根因判断。

缺陷 2 是**组件缺省渲染缺陷**：`DataAccessEmpty` 把「文案入口」与「链接可用性」解耦，空链接仍渲染可点击样式。默认配置不含 `icon-kefu`，因此该入口在默认部署下恒不可点击，企业版同样受影响。

两者独立，建议分别修复、分别回归。
