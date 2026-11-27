---
groupPath: 错误库/故障分析
relation: 租户环境未更新BkFara导致API not found（1640401）
exportedAt: "2026-11-20T04:23:44.110Z"
---
【报错根因线索｜租户环境未更新 BkFara 导致 API not found（1640401）】

- 关键信息（用户排查提供，2026-11-20）：租户环境下 bk-incident（故障分析）应更新 BkFara；报错环境未更新，被认为即 1640401 API not found 的主要原因。
- 地址口径：对应 API 地址应从 /api/incident-manager/prod 换成 /api/bk-fara/prod。
- 现象对照：TAPD 1010158081166346045 报障环境（BKAPP_DEPLOY_PLATFORM=community、BK_INCIDENT_APIGW_URL 空）报 1640401；另一环境同为社区版且未配网关，却不报错、一键开启正常。
- 代码现状（未改）：base_url 回落仍为 api/incident-manager/prod（bkmonitor/api/bk_incident/default.py:44）；全仓 grep「bk-fara」0 命中；仓库内相近字样：_api_name="bkfara"（bkmonitor/api/bk_incident/client.py:44）、apigw 定义 bk_app_code=bk_fara（bkmonitor/support-files/apigw/definition.yaml）。
- 待验证：① 报错环境 BkFara 实际版本与网关注册路由；② 新地址字样 bk-fara 与仓库内 bkfara / bk_fara 的差异需与实际网关路由核对；③ 改新地址与 BK_INCIDENT_APIGW_URL 配置、is_deployed 判据（stash 未提交）的相互影响。
- 关联：项目踩坑点/用自写注释当证据论证部署形态，把可选包说成不存在；决策记录/节点管理对接/兼容处理-故障分析接口社区版能力门禁；专题记忆/告警链路/前端如何判断故障分析功能是否开启。