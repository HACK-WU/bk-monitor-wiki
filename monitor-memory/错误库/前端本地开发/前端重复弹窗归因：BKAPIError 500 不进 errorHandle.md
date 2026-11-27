---
groupPath: 错误库/前端本地开发
relation: 前端重复弹窗归因：BKAPIError 500 不进 errorHandle
exportedAt: "2026-11-19T07:36:35.858Z"
---
# 前端重复弹窗归因：BKAPIError 500 不进 errorHandle

> 来源：社区版故障分析页 bk_incident 报错（缺陷 1010158081166346045）复核，2026-11-19。

## 结论

后端 `BKAPIError`（code 3301001）**不会触发 `axios.ts` 的 `errorHandle` 弹窗**，因为它的 HTTP status 是 500。

## 链路事实

- `BKAPIError` 未覆盖 `status_code`，继承 `Error` 基类的 `500`：`core/errors/__init__.py:43`
- web 端 `custom_exception_handler` 按 `exc.status_code` 原样返回：`core/drf_resource/exceptions.py:71`
- 前端 `errorHandle` 的 `switch` 只覆盖 `502 / 400 / 401 / 404 / 403 / 499`，**500 落到 `default: break`，不弹**：`webpack/src/monitor-api/axios/axios.ts:72-131`

## 为什么单请求不会弹两次

任何单一状态码下都只能弹一次：

| 状态码 | 第一层 errorHandle | 第二层 base.ts catch |
|---|---|---|
| 500 | 不弹（default break） | 弹（err.code 为 3301001，不在 noMessageCode） |
| 404 / 502 | 弹 | 跳过（reject 出 `ERR_BAD_REQUEST` / `ERR_BAD_RESPONSE`，已被 `...axiosError` 收进 `noMessageCode`） |
| 200 + body result:false | 不弹 | 弹 |

`noMessageCode` 见 `webpack/src/monitor-api/base.ts:85`，值为 `[3308005, 3314003, 3314004, ...axiosError]`，**不含 3301001**。

## 排查启示

看到「同一个 trace_id 弹两次」的说法时，先确认弹窗是否真的来自这两层。更常见的成因是**多个接口各失败一次**：一次页面渲染可能并发/串行发多个请求，每个失败各弹一条。判定方法：抓 Network 看失败请求条数与 method，并比较两条通知的 `trace_id` 是否相同。

## 相关

- 案例：社区版故障分析页，列表接口因 `fetch_enabled_spaces` 吞异常返回 `[]` 而成功，页面渲染空状态后挂载 `DataAccess`，其 `onMounted` 依次发 `list_configs`（POST）与 `fetch_global_variables`（GET），两者各弹一条
- 报告：`.debug/community-incident-bk-assistant-20261117/debug-report.md`
