---
groupPath: 数据流/告警查询
relation: 处理记录ID到告警ID映射
exportedAt: "2026-11-13T01:59:54.045Z"
---
【数据流｜处理记录ID到告警ID映射】
- 实体类型：数据结构 action_alert_map（action_id → alert_id 列表）+ 两侧存储 ES 文档 bkfta_action、MySQL 表 action_instance。
- 结构：action_id 为 10 位秒级时间戳加 DB 主键；ES 侧 ActionInstanceDocument.alert_id = Keyword(multi=True)（bkmonitor/documents/action.py:35）；DB 侧 ActionInstance.alerts = JsonField 数组（bkmonitor/models/fta/action.py:301）；alert_id 前 10 位同样是秒级时间戳。
- 生产方：get_alert_ids_by_action_id @ packages/fta_web/alert/handlers/alert.py:95；先 ActionInstanceDocument.mget(action_ids)，mget 用 compile_search 按 ID 前 10 位把索引窗口收窄为 [ts, ts] 再 terms 过滤 id；返回数不足时把剩余 ID 截掉前 10 位当 DB 主键回退 ActionInstance.objects.filter(id__in=...)，用 create_time 时间戳加 id 重组 action_id；任一异常则 map 置空。最终 set(chain.from_iterable(map.values())) 展平去重，一个处理记录可对应多个告警。
- 主要消费方：adjust_time_range_for_action_id（resources.py:1718）把 map 写入 request_data['context']['action_alert_map']（query_string 路径）或直接把 conditions 的 value 换成 alert_id 列表（缺失填 0）；_process_action_id（handlers/alert.py:401）从 context 取 map 改写 luqum AST；parse_condition_item（:1106）兜底现查；时间窗取 alert_id 前 10 位的 min/max 前后各扩 3600 秒，与请求原时间范围取并集。
- 业务用途：把前端「处理记录ID」精确查询翻译成告警ID集合，同时用告警ID内嵌时间戳扩展 ES 索引选择范围。