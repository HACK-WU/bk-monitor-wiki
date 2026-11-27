---
groupPath: 项目踩坑点
relation: 前端读取后端context字段必须用小写key
exportedAt: "2026-11-19T10:17:08.280Z"
---
【踩坑｜前端读后端 context 字段必须用小写 key】
- 现象：给前端下发了 `IS_INCIDENT_DEPLOYED`，前端按大写读 `window.IS_INCIDENT_DEPLOYED` 拿不到值（undefined），判断永远走默认分支。
- 根因：`assignWindowField(data, isLowerCase = true)` @ bkmonitor/webpack/src/monitor-common/utils/assign-window.ts 默认把 key 转小写再挂到 window。后端 context 的 key 是大写，前端读到的必须是小写。
- 正确写法：后端 `context["IS_INCIDENT_DEPLOYED"] = 'true'|'false'` → 前端 `window.is_incident_deployed`。
- 既有惯例可对照：后端 `BK_INCIDENT_SAAS_HOST` → 前端 `window.bk_incident_saas_host`（data-access/index.tsx:293、trace/shim.d.ts:54）；`PLATFORM` → `window.platform`。
- context 下发路径：`get_basic_context` @ bkmonitor/packages/common/context_processors.py，经 `EnhancedContextResource` @ bkmonitor/packages/monitor_web/commons/context/resources.py 返回；前端 monitor-pc/index.ts:108 与 trace/index.ts:66 都调 `assignWindowField(data)`。
- 注意区分「后端 key 名」与「前端 window 属性名」：写文档时必须同时标注两者，否则前端照着写会取不到值。
- 验证方式：在浏览器控制台 `Object.keys(window).filter(k => k.includes('incident'))` 确认实际字段名。
- 证据：2026-11-19 社区版故障分析兼容，前端报告的字段名写成大写被纠正。