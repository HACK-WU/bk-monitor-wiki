---
groupPath: 专题记忆/节点管理对接
relation: NodeMan V3 API 网关鉴权头格式（X-Bkapi-Authorization）
exportedAt: "2026-11-04T06:40:54.377Z"
---
【节点管理 V3 API 网关鉴权】
- 结论：调用节点管理 V3（NodeMan v3）API 网关接口时，身份认证走请求头 X-Bkapi-Authorization，值为 JSON 字符串，必含 bk_app_code、bk_app_secret、bk_username 三个字段。
- 格式示例（占位符，禁止填真实值）：
  X-Bkapi-Authorization: {"bk_app_code":"bk_nodemgr","bk_app_secret":"<APP_SECRET>","bk_username":"<USERNAME>"}
- 配套头：Content-Type: application/json；多租户额外带 X-Bk-Tenant-Id（非多租户固定 default）。
- 身份语义：bk_username 决定 IAM 鉴权主体，网关按该用户校验业务权限；bk_ticket 或 access_token 可替代用户名承载用户态身份。
- 文档边界：ki scope nodemgr 只覆盖 /api/v3 业务契约（输入参数、响应结构、所需 IAM action），不含网关鉴权、应用授权、限流章节，调通必须自备上述请求头。
- 仓库落地：请求头组装见 bk-monitor-base/src/bk_monitor_base/infras/third_party_api/api_client.py:180-198；三要素注入见 bkmonitor/api/node_man/default.py:183-190。
- 安全底线：bk_app_secret 与真实 bk_username 一律走环境变量或密管，代码与文档只写占位符。
- 检索触发词：网关鉴权、X-Bkapi-Authorization、应用凭证、租户头、节点管理调用。