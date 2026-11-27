---
groupPath: 决策记录/采集配置
relation: 安全合规-密码脱敏只在params层且回填不暴露明文
exportedAt: "2026-11-25T03:02:35.742Z"
---
【决策记录｜密码脱敏只在 params 层且回填不暴露明文】
- 分类：安全合规
- 动机：避坑：凭据类字段明文随详情接口返回会泄露到前端与日志；提交时不回填会导致首次不改密码丢明文 → 降本：统一在参数层做「存储态↔提交态」转换，业务与安装器层不感知明文
- 决策：params.py 提供 stored_detail（读取脱敏：password/encrypt 字段替换为占位布尔）与 update_password_inplace（提交回填：None（plugin 模式）或 bool（collector 模式）视为未变更 → 用部署配置实际值/默认值回填）；腾讯云 ConfigMap 静态校验层明确不得调用云 API 或修改部署状态、拒绝接收凭据
- 背景约束：前端编辑需能「不改密码提交」但不能触达明文；下游（节点管理/BCS）需真实凭据
- 被否决方案：全程明文序列化：否决理由 泄露面大；前端本地解密还原：否决理由 密钥会暴露到前端，违背最小授权
- 重新评估触发条件：插件 config_json 的密码字段 mode（collector/plugin）语义象限变化时，需同步 update_password_inplace 的未变更判据与默认值兜底
- 关联代码：stored_detail / update_password_inplace @ bkmonitor/packages/monitor_web/collecting/params.py
- 证据来源：params.py 注释（明写 mode 为 plugin 时获取到 None、mode 为 collector 时传入值为 bool、这两种情况要替换为实际值默认值兜底）；tencent_cloud.py 文件头（明写不得调用云 API 或修改部署状态）