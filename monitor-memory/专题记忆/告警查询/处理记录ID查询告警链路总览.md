---
groupPath: 专题记忆/告警查询
relation: 处理记录ID查询告警链路总览
exportedAt: "2026-11-13T01:59:54.045Z"
---
【专题记忆｜告警查询：按处理记录ID查告警】
- 资产路径：无（暂无对应专家包，以源码为准）
- 一句话职责：告警搜索把「处理记录ID」反查为告警ID并放宽时间窗，避免长生命周期告警落在默认时间窗外查不到。
- 核心能力：SearchAlertResource.perform_request @ packages/fta_web/alert/resources.py:1637；先 deepcopy origin_request_data 供搜索历史，再 detect_action_id_query(:1664) 识别，命中则 adjust_time_range_for_action_id(:1718) 反查并改写，最后 AlertQueryHandler(**data)(:1652) 查询。
- 高频坑：regex 与 _process_action_id 白名单必须同步维护，否则扩窗未改写 query 导致 0 命中；en locale 英文显示名查询永久失效；两条路径并存时局部 action_alert_map 被重绑但 context 保留 query 路径结果。详见同组「识别口径与同步维护约束」。
- 关键代码位置：resources.py:1621-1816；handlers/alert.py:95 get_alert_ids_by_action_id、:253 QueryField(action_id→id)、:381 _process_action_id、:606 AlertQueryHandler、:1106 conditions 兜底；bkmonitor/documents/action.py:26-167。
- 数据落地：映射结果只在请求上下文与改写后的 conditions 中流转，不落库；实体流向见 数据流/告警查询。
- 检索触发词：处理记录ID查告警、action_id 反查 alert_id、告警搜索时间范围扩展、query_string 改写、conditions 改写、处理记录详情跳转告警列表。
- 详细资产：无；单测 packages/fta_web/tests/alert/test_resources.py:439-616。