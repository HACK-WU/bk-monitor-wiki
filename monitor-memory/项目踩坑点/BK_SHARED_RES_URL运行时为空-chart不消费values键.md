---
groupPath: 项目踩坑点
relation: BK_SHARED_RES_URL运行时为空-chart不消费values键
exportedAt: "2026-11-30T11:18:32.712Z"
---
# BK_SHARED_RES_URL 运行时为空：values 键层级不匹配 + 模板注释污染标量

- 现象：`helm get values bk-monitor | yq .monitor | grep -i sha` 能看到 `bkSharedResUrl: https://bkrepo.../bk-config`，但 `kubectl get pod ... | grep BK_SHARED_RES_URL` 只看到 `- name: BK_SHARED_RES_URL`（无 value），前端 `window.bk_shared_res_url` 为空。
- 【重要前提】分支判据：本地工作树 `/root/bk-monitor/helm-charts` HEAD 在 `iam-v4-20260917-deploy-tenant` 分支（Chart version `3.8.0-alpha.8`），该分支模板**不 emit** 该键；线上镜像 `3.12.0-beta.180` 对应 `origin/bk-monitor/3.12.x`（Chart version `3.12.0-beta.187`），该分支**确实 emit**。排查此类问题必须先 `git show <branch>:path` 核对分支，不能拿旧工作树直接断言。
- 根因 D1（键层级不匹配，主因）：3.12.x `charts/monitor/templates/_helpers.tpl:371-372` 写的是 `- name: BK_SHARED_RES_URL` / `value: {{ .Values.config.bkSharedResUrl }}`，子 chart 视角下 `.Values` 即伞图 `monitor:` 段 → 实际读 `monitor.config.bkSharedResUrl`；而伞图 `bk-monitor/values.yaml` 的 `monitor:` 段**根本没有** `bkSharedResUrl` 键（顶层只有 alarm/api/bkLogConfig/config/enabled/extraEnvVarsCM/health/image/saas/serviceMonitor），只有子 chart 默认 `charts/monitor/values.yaml:127` 定义了空串。运维写在 `.monitor.bkSharedResUrl`（顶层）→ 模板永远读到空。
- 根因 D2（模板注释吞值，潜在阻断）：`_helpers.tpl:373` 的 `{{- end -}}` 会把后续空白含换行一并 trim，于是第 375 行 YAML 注释 `# 加密配置` 被吸到上一行，渲染成 `value: http://bkrepo.../bk-config# 加密配置`。YAML 中 `#` 前无空格不构成注释，`# 加密配置` 成为标量内容。实测 python yaml 解析该 env 得 `{'name': 'BK_SHARED_RES_URL', 'value': 'https://bkrepo.example.com/generic/system.blueking/bk-config# 加密配置'}`。即便 D1 修好，值仍会带上后缀导致 404。
- 根因 D3（后端 fallback 被短路）：`bkmonitor/config/default.py:1905` 为 `os.environ.get("BK_SHARED_RES_URL", os.environ.get("BKPAAS_SHARED_RES_URL", ""))`，K8s 对只写 name 的 EnvVar 注入空串而非不设置，故内层 fallback 永不触发。
- 前端表现：`webpack/src/monitor-pc/store/modules/platform-config.ts:75` 判空后走 `getPlatformConfig(initialConfig)` 降级到内置品牌（监控平台/蓝鲸智云），属「品牌与全局配置未生效」，不是功能故障。

```mermaid
flowchart LR
  A[values 顶层 monitor.bkSharedResUrl 有值] -->|模板读 monitor.config.bkSharedResUrl| B[渲染得 name + 空 value]
  B -->|k8s 注入空串| C[settings.BK_SHARED_RES_URL = 空]
  C -->|toLowerCase 下发| D[window.bk_shared_res_url 空]
  D --> E[platform-config 降级内置品牌]
```

- 修复（按优先级）：① 部署侧把值从 `.monitor.bkSharedResUrl` 改写到 `.monitor.config.bkSharedResUrl`（伞图 values 或 `--set`）；② 修 D2：把 `_helpers.tpl:373` 的 `{{- end -}}` 改成 `{{- end }}`，避免注释被吸入标量；③ 后端 `default.py:1905` 改为 `or` 链，兼容空串。
- 验证手法（可复现）：`git archive origin/bk-monitor/3.12.x bk-monitor | tar -x -C /tmp/hm312`，补齐 common/grafana 子 chart 后 `helm template ... -f values.yaml -s charts/monitor/templates/deployments/web.yaml`，再用 python yaml 解析确认 env 实际取值。用 `monitor.config.bkSharedResUrl` 时取到被污染的带后缀值；用顶层键时取到 None。
- 语义区分：`bkSharedResUrl` 是全局配置 base（前端拼 `/{app_code}/base.js`），`BKREPO_ENDPOINT_URL` 是制品库根地址，二者不可互填。
- 同族对照：bk-console / bkiam-saas / bkpaas3(webfe,apiserver) / bk-apigateway / bk-log-search 在 3.12.x 均定义了 `bkSharedResUrl` 并各自 emit，且各自 values 里默认值与读取层级自洽；bk-monitor 的缺口在于伞图未透传。
- 台账：`.debug/bk-shared-res-url-empty-20261130/`（含 pod env 脱敏取证）。