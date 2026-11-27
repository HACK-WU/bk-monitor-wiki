---
groupPath: 错误库/文档
relation: frontend-fix-report
exportedAt: "2026-11-19T09:54:34.444Z"
---
# 故障分析页在社区版的两个前端问题：修复说明

- 对应需求/缺陷：TAPD `1010158081166346045`（项目「蓝鲸监控」）
- 仓库：`bk-monitor`，目录 `bkmonitor/webpack`
- 状态：**未改动任何代码**，本文只说明问题与改法
- 适用对象：只拿到本文件的前端同学，无需其它背景材料

问题背景（一句话）：社区版没有部署故障分析（incident-manager）服务。因此在社区版打开告警中心时，会出现两处与前端相关的异常表现。本文只讲前端要改的部分，不涉及后端接口本身。

---

## 零、先看这里

三件待处理的事，按「能否马上开工」排序：

| 顺序 | 现象 | 改哪里 | 是否依赖后端 | 建议 |
|---|---|---|---|---|
| 1 | 空状态里出现「BK 助手」，但点了没反应 | `data-access-empty/index.tsx` + 语言包 | 不依赖 | 可立即单独提 PR |
| 2 | 页面一打开顶部连弹两次 `3301001` 报错 | `data-access/index.tsx` | 不依赖 | 可立即提，但建议和第 3 项一起验收 |
| 3 | 空状态里有「一键开启」按钮，点了必然失败 | `data-access/index.tsx` | 有一项前提待确认 | 先确认 §3.4 再动手 |

第 1 项改动面最小、结论最确定，且不依赖任何后端改动，建议作为第一个 PR 提交。第 2 项只是把报错提示关掉，若第 3 项没做，按钮仍会诱导用户点到注定失败的操作，所以两项最好同一批验收。

---

## 一、「BK 助手」文案在链接为空时仍然展示

### 1.1 现象

社区版空状态默认文案是「请参考下表接入数据，如有疑问请联系 **BK 助手**」。这个「BK 助手」是可点击样式（`.bk-assistant-link`），但点击没有任何反应。

### 1.2 根因

[trace/components/data-access-empty/index.tsx:192-199](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L192-L199) 的 `link` 插槽**没有任何条件判断**，恒定渲染该入口：

```tsx
link: () => (
  <span
    class='bk-assistant-link'
    onClick={() => openExternalLink(props.wxCsLink)}
  >
    {t('BK 助手')}
  </span>
),
```

而点击处理 [index.tsx:97-100](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L97-L100) 对空链接直接返回：

```ts
const openExternalLink = (url?: string) => {
  if (!url) return;
  window.open(url, '_blank');
};
```

`wxCsLink` 这个 prop 的默认值就是空字符串（[index.tsx:71-75](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L71-L75)）。它的上游是接口字段 `wx_cs_link`，默认部署下取不到值，所以这个入口从来点不动。

也就是说：**不是社区版特有的逻辑缺失，而是「链接为空时仍然渲染了一个可点击入口」**。企业版只要没配对应的链接配置，表现一模一样。

### 1.3 数据从哪来（前端侧确认即可，无需改）

- [use-alarm-table.ts:99](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/composables/use-alarm-table.ts#L99)：`wxCsLink.value = res.wx_cs_link ?? ''`
- [alarm-center.tsx:1394](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/alarm-center.tsx#L1394)、[alarm-center.tsx:1676](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/alarm-center.tsx#L1676) 两处传给 `DataAccess`
- [data-access/index.tsx:359](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L359) 再传给 `DataAccessEmpty`
- 另有独立来源：[failure-topo.tsx:287](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/failure/failure-topo/failure-topo.tsx#L287)，取自 `incidentDetailData.wx_cs_link`

三个入口最终都走同一个 `DataAccessEmpty`，所以**只在组件内部改渲染条件即可，不必动任何调用方**。

### 1.4 改法

在组件里加一个布尔值，与同文件已有的 `hasProductDoc`（[index.tsx:126](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L126)）保持同一写法：

```tsx
const hasWxCsLink = !!props.wxCsLink?.trim();
```

然后两种分支处理：

- `hasWxCsLink === true`：维持现状，渲染 `link` 插槽。
- `hasWxCsLink === false`：**文案里必须去掉 `{link}` 占位符**，否则 `i18n-t` 会把未提供的插槽渲染成空，出现「如有疑问请联系 」这样的断句。同时不渲染 `link`。

### 1.5 涉及三条文案，分散在两个语言文件（易漏）

当前代码里用到三条 keypath，注意暗色与浅色走的是不同字符串：

| 位置 | keypath | 定义在 |
|---|---|---|
| [index.tsx:188](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L188)（浅色分支，硬编码字符串） | `请参考下表接入数据，如有疑问请联系 {link}` | [lang/message.ts:326](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/lang/message.ts#L326) |
| [index.tsx:129](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L129)（暗色、无白皮书） | `参考下表接入数据，如有疑问请联系 {link}` | [lang/content.ts:525](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/lang/content.ts#L525) |
| [index.tsx:128](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L128)（暗色、有白皮书） | `参考下表接入数据，如有疑问请联系 {link} {doc}` | [lang/content.ts:527](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/lang/content.ts#L527) |

两个容易踩的点：

- 第 1 条在 [index.tsx:188](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L188) 是**直接写的字符串**，不走 `darkDescKeypath` 变量。只改 `darkDescKeypath` 会漏掉浅色主题，界面上仍然有「BK 助手」。
- 三条 keypath 分布在 `message.ts` 和 `content.ts` 两个文件里，不要只往其中一个加。

### 1.6 无链接时的新文案

语言包是「中文当 key、英文当 value」，文件里形如：

```
'参考下表接入数据，如有疑问请联系 {link}': 'Refer to the following table for data access, ...'
```

编译时 `mergeI18nJson`（[monitor-pc/i18n/common.ts:109](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/i18n/common.ts#L109)）会把所有 lang 文件合并，中文侧取 key、英文侧取 value，因此**只需在这两个文件里按同样格式补条目**，不需要改多语言目录结构。

建议新增三条（与现有三条一一对应，仅把 `{link}` 换成固定措辞）：

```
'请参考下表接入数据，如有疑问请联系管理员': 'Please refer to the following table to access data. If you have any questions, please contact the administrator'
'参考下表接入数据，如有疑问请联系管理员': 'Refer to the following table for data access. If you have any questions, please contact the administrator'
'参考下表接入数据，如有疑问请联系管理员 {doc}': 'Refer to the following table for data access. If you have any questions, please contact the administrator {doc}'
```

如果产品希望措辞不同（例如「请联系平台管理员」），替换文字即可，键结构保持一致。

**注意**：已有键 `'{0} 空间未开启故障分析功能，请联系管理员开启'`（[message.ts:316 附近](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/lang/message.ts#L316)）带空间数量前缀，句式不匹配，不要复用。

### 1.7 为什么用「链接是否为空」判断，而不是判断平台

链接为空是「入口不可用」的直接事实；平台只是相关性。若按平台判断，企业版没配链接时这个点不动的入口依然会留着。所以这一项**不需要任何平台判断**，纯组件层解决。

### 1.8 验收

- 链接为空的环境：不再出现「BK 助手」字样，文案完整无断句。
- 链接有值的环境：入口正常显示、可点击、新窗口打开正确地址。
- 浅色空状态、暗色拓扑空状态，两种主题都要看。
- 「产品白皮书」入口在 `productDocLink` 为空时仍正确隐藏（[index.tsx:200-210](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L200-L210) 已有逻辑，勿改坏）。

---

## 二、页面加载时连弹两次 `3301001` 报错

### 2.1 现象

在社区版打开告警中心/故障分析页，顶部出现两条错误通知，内容形如「请求系统 `bk_incident` 错误」，`code 3301001`，detail 含 `API_NOT_FOUND 1640401`。

### 2.2 根因

空状态组件挂载时会拉两次数据，这两个请求在社区版必然失败：

- [data-access/index.tsx:339](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L339)：`onMounted` 触发 `loadTableData()`
- [data-access/index.tsx:246](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L246) `loadStatusData` → [index.tsx:254](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L254) 调 `fetchConfigList`
- [data-access/index.tsx:268](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L268) `loadLinkMap` → [index.tsx:270](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L270) 调 `fetchGlobalVariables`

两个函数都写了 `try/catch`，但**只 `console.error`，拦不住请求层弹出的提示**——弹窗发生在请求封装内部，比组件的 `catch` 更早。

### 2.3 改法

给这两个请求加 `needMessage: false`。请求工厂的第二个参数就是配置对象，支持该字段：

```ts
// loadLinkMap
const res = await fetchGlobalVariables(
  { bk_biz_id: selectedSpace.value },
  { needMessage: false }
);

// loadStatusData
const res = await fetchConfigList(
  {
    config_type: 'data_source',
    scope_type: 'bkcc',
    bk_biz_id: selectedSpace.value,
  },
  { needMessage: false }
);
```

仓库里已有同样用法可参考：`use-issues-ai-analysis.ts:173`、`panel-log/index.tsx:218`。

要点：`needMessage: false` 只关闭提示，**请求照常发出、失败照常 reject**，组件里现有的 `console.error` 与后续降级逻辑都不受影响。

### 2.4 一个既有写法需要注意

请求封装里 GET 分支先写了 `needMessage: false`，随后又 `...config` 展开，而 `defaultConfig.needMessage` 默认是 `true`，所以**不传时最终仍是 true**。显式传 `{ needMessage: false }` 会正常覆盖，这一点可以直接用。

### 2.5 局限

这一项只是把提示藏起来。如果 §3 的按钮没处理，用户仍然会看到一个点下去必然失败的「一键开启」。所以两项建议一起验收。

---

## 三、社区版空状态仍展示「一键开启」按钮

### 3.1 现象

社区版空状态下方有「一键开启」按钮。点击后要么提示操作失败，要么按钮消失但功能并未开启。

### 3.2 为什么这一项必须前端改

`handleConfirm`（[data-access-empty/index.tsx:102-124](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L102-L124)）的逻辑是「调接口 → 判断 `res.errors` 为空则视为成功 → `emit('enabled')`」。后端只是一个透传层，所以如果只在后端短路：

- 返回 `{"errors": []}` → 前端判成功 → 按钮消失但功能其实没开，形成**假成功**。
- 返回 `{}` → `res.errors` 为 `undefined`，`res.errors.length` 抛 `TypeError` → 走 `catch` → 弹「操作失败」，形成**假失败**。

两种都是坏结果。正确做法是社区版**不显示这个按钮**。

### 3.3 按钮的显示链路

- [data-access-empty/index.tsx:216](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L216)：`props.showEnableButton && <Button>`，该 prop 默认 `false`（[index.tsx:64-68](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access-empty/index.tsx#L64-L68)）
- [data-access/index.tsx:94-97](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L94-L97)：`DataAccess` 的 `showEnableButton`，**默认 `true`**
- [data-access/index.tsx:131-140](/root/bk-monitor/bkmonitor/webpack/src/trace/components/data-access/index.tsx#L131-L140)：`shouldShowEnableButton` 计算值，逻辑是「外部 false 则 false；有 `enabledBizIds` 则看当前空间是否在其中；否则 true」
- 调用方：[alarm-center.tsx:1391-1396](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/alarm-center.tsx#L1391-L1396) 主空态**未传** `showEnableButton`，吃默认 `true`；[alarm-center.tsx:1667-1676](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/alarm-center.tsx#L1667-L1676) 侧边栏传了 `enabledBizIds` 但也没传 `showEnableButton`；[failure-topo.tsx:286](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/failure/failure-topo/failure-topo.tsx#L286) 显式传了

改动建议放在 `DataAccess` 的 `shouldShowEnableButton` 里补一道短路，这样三个入口一致生效，不用逐个改调用方：

```ts
const shouldShowEnableButton = computed(() => {
  if (!props.showEnableButton) return false;
  // 社区版没有故障分析能力，不展示开启入口
  if (window.platform?.ce) return false;
  if (props.enabledBizIds.length) {
    return !props.enabledBizIds.includes(selectedSpace.value);
  }
  return true;
});
```

### 3.4 平台判断依据（后端已提供能力标识）

后端已在 context 中下发 `IS_INCIDENT_DEPLOYED`，**前端直接用这个字段判断，不需要 `window.platform`**。

原因：`window.platform` 的赋值只在 trace 子应用入口的 standalone 分支（`!window.__POWERED_BY_BK_WEWEB__`）里发生，微前端方式加载时走另一分支，既不请求 enhanced context 也不把字段挂到 window。`webpack/src/trace` 目录下目前对 `window.platform` 是零引用，说明 trace 还没有依赖这个字段的先例。用它做判断存在拿不到值的风险。

后端判据（`api/bk_incident/default.py` 的 `IncidentBaseResource.is_deployed`）：

- 显式配置了 `BK_INCIDENT_APIGW_URL` → 视为已部署。
- 否则只有非社区版才会回落到内置网关，社区版视为未部署。

前端用法：

```ts
const incidentDeployed = window.IS_INCIDENT_DEPLOYED !== false;  // 缺省按已部署处理，避免误伤企业版
```

注意该字段是字符串形式的 `"true"` / `"false"`（与 `ENABLE_AIOPS_INCIDENT` 等既有字段保持一致），判断时不要直接用 `if (window.IS_INCIDENT_DEPLOYED)`，否则字符串 `"false"` 会被判为真。

按钮短路：

```ts
const shouldShowEnableButton = computed(() => {
  if (!props.showEnableButton) return false;
  if (!incidentDeployed) return false;   // 当前环境不提供该能力
  if (props.enabledBizIds.length) {
    return !props.enabledBizIds.includes(selectedSpace.value);
  }
  return true;
});
```

### 3.5 如果不使用能力标识

若前端暂不接入该字段，也可以直接复用后端行为：`fetch_global_variables` 与 `get_config` 在未部署时已返回空结构（`{}` 与空分页对象），不再报错；`create_list_config` 会返回明确的错误码 `3301003`（故障分析服务未部署）。此时前端至少应保证按钮点击失败时有可读提示，而不是弹通用错误。

但**仍建议接入能力标识**：只靠接口失败来推断能力，会把网络抖动、临时 5xx 一并判成「无能力」，表现不稳定。

---

## 四、可选：社区版隐藏「故障」Tab

这一项属于体验优化，**不是本次缺陷的必要修复项**，是否做需产品确认。

改动点在 [typings/constants.ts:92-111](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/typings/constants.ts#L92-L111) 的 `alarmTypeMap`，消费方仅一处：[alarm-center-header.tsx:148](/root/bk-monitor/bkmonitor/webpack/src/trace/pages/alarm-center/components/alarm-center-header.tsx#L148)。

建议不要直接改 `alarmTypeMap`（它是静态常量，可能被当作「全集」使用），而是在 header 内加一个只影响渲染的 computed：

```ts
const visibleAlarmTypeMap = computed(() =>
  alarmTypeMap.filter(item => !(item.value === AlarmTypeEnum.INCIDENT && !incidentDeployed))
);
```

`incidentDeployed` 的取值方式见 §3.4。

**必须知道的风险**：隐藏 Tab 挡不住直达。`alarmType` 会从 URL 恢复，`?alarmType=INCIDENT` 能直接把页面切到故障模式；`/incident/detail/:id` 还有独立路由。`pages/failure` 下 38 个文件、179 处依赖故障分析接口，也不适合逐个加判断。因此这一项只能改善主路径体验，无法彻底拦住社区版的报错，真正的收口还是 §3.5 的后端能力标识。

---

## 五、改动清单

| 文件 | 改动 | 依赖后端 |
|---|---|---|
| `trace/components/data-access-empty/index.tsx` | 新增 `hasWxCsLink`；`link` 插槽条件渲染；三条 keypath 按有无链接分支 | 否 |
| `monitor-pc/lang/message.ts` | 新增无链接文案键（浅色那条） | 否 |
| `monitor-pc/lang/content.ts` | 新增无链接文案键（暗色两条，含 `{doc}` 变体） | 否 |
| `trace/components/data-access/index.tsx` | `fetchConfigList` / `fetchGlobalVariables` 加 `{ needMessage: false }` | 否 |
| `trace/components/data-access/index.tsx` | `shouldShowEnableButton` 补能力短路（读 `window.IS_INCIDENT_DEPLOYED`） | 否（后端已提供） |
| `trace/pages/alarm-center/components/alarm-center-header.tsx` | 可选：过滤「故障」Tab | 否（后端已提供） |

不需要改：`alarm-center.tsx`、`use-alarm-table.ts`、`failure-topo.tsx`。这三个文件已正确透传 `wxCsLink` 与 `enabledBizIds`，问题出在组件内部的渲染条件与请求配置。

---

## 六、验收清单

- [ ] 链接为空：空状态无「BK 助手」字样，文案完整无断句
- [ ] 链接为空：暗色拓扑空状态同样无「BK 助手」
- [ ] 链接有值：BK 助手可点击、跳转地址正确
- [ ] `productDocLink` 有值/无值两种情况，「产品白皮书」入口显隐正确
- [ ] 页面首次加载：不再弹 `3301001`，控制台仍有 `console.error`
- [ ] 切换空间、切换 Tab：不重复弹错，无残留状态
- [ ] 社区版：空状态无「一键开启」按钮
- [ ] 企业版正常场景：按钮、表格、空状态逻辑均不回归
- [ ] 浅色 / 暗色两套主题各走一遍

有条件建议补一个组件单测：`DataAccessEmpty` 在 `wxCsLink` 为空时不渲染 `.bk-assistant-link`，非空时渲染。当前 `data-access-empty/` 目录下只有 `index.tsx` 和 `index.scss`，没有测试文件。

---

## 七、需要确认的信息

1. 无链接时的文案措辞，是「请联系管理员」还是产品另有说法。
2. 是否要求社区版隐藏「故障」Tab，以及能否接受「直达链接仍会报错」这一残留。

---

## 八、后端已完成的部分（供了解，无需前端改动）

后端已落地以下能力，前端可直接使用：

- `window.IS_INCIDENT_DEPLOYED`：字符串 `"true"` / `"false"`，表示当前环境是否部署故障分析服务。社区版为 `"false"`。
- `fetch_global_variables` 在未部署时返回 `{}`，`get_config` 返回空分页结构，两者都不再报错。
- `create_list_config` 在未部署时返回错误码 `3301003`（故障分析服务未部署），而非上游的 `1640401 API not found`。

因此前端接入 `IS_INCIDENT_DEPLOYED` 后，「一键开启」按钮的显隐判断不再需要等待任何后端联调。
