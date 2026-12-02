---
groupPath: 专题记忆/前端专题
relation: 平台配置下发-BK_SHARED_RES_URL与base.js品牌注入
exportedAt: "2026-11-30T11:15:48.186Z"
---
【专题记忆｜前端专题】BK_SHARED_RES_URL 与平台品牌配置下发

- 用途：制品库 bkrepo 中蓝鲸共享配置目录地址（形如 http://<bkrepo>/generic/blueking/bk-config）。各 SaaS 用该地址拉取同名 base.js，取统一品牌配置：站点名 name/nameEn、品牌名 brandName/brandNameEn、brandImg、favicon、页脚 footerInfo/footerCopyright、helperLink。
- 链路（monitor）：bkmonitor/config/default.py:1905 读 env（BK_SHARED_RES_URL，回落 BKPAAS_SHARED_RES_URL）→ packages/common/context_processors.py:189 以大写键下发页面 context → 前端 assignWindowField 统一转小写 → webpack/src/monitor-pc/store/modules/platform-config.ts:75 取 window.bk_shared_res_url，拼 `${url}/bk_monitorv3/base.js` → @blueking/platform-config 的 getPlatformConfig(url, initialConfig) 走 JSONP（回调 __platCfgCallback__，带 &_t 时间戳防缓存）→ setShortcutIcon / setDocumentTitle 落地。
- 合并优先级：包内置默认 < 调用方 initialConfig < 远端 base.js。
- 边界：只影响品牌与外观文案，不影响查询/告警/采集等功能；地址为空或拉取失败仅 console.warn 后降级为内置默认值，页面不报错，故空值表现为“品牌没生效”而非故障。
- 易混：日志平台用同名变量但走另一条注入路（bklog/web/webpack.config.js:87 写死大写 window.BK_SHARED_RES_URL，store/modules/platform-config.ts:64 大写读取）；与 BKREPO_ENDPOINT_URL（制品库根地址，无 /{app_code} 后缀）不可互填，否则 404。