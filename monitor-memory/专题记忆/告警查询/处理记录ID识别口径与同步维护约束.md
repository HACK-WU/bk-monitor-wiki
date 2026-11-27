---
groupPath: 专题记忆/告警查询
relation: 处理记录ID识别口径与同步维护约束
exportedAt: "2026-11-13T01:59:54.046Z"
---
【专题记忆｜告警查询：处理记录ID识别口径与同步维护约束】
- 资产路径：无（以源码与单测为准）
- 一句话职责：界定 detect_action_id_query 的识别范围，并约束它与 _process_action_id 白名单必须一致。
- 核心能力：识别两处——query_string 正则匹配字段名 action_id 或中文显示名 处理记录ID 后接冒号与裸纯数字（\d+，resources.py:1691），字段名前缀用负向 lookbehind 限定；conditions 中 key == action_id（:1700）。冒号两侧可有空格，引号值不识别，多值 set 去重，conditions.value 支持 list 或标量并统一 str。detect_result 只装 action_id 集合，不含 alert_id。
- 高频坑：① regex 与 _process_action_id 白名单（handlers/alert.py:395-400，含 action_id、_() 翻译值、字面 处理记录ID）必须同步，否则扩了时间窗但未改写 query，ES 把字面字段当未知字段导致 0 命中；两处注释互相引用（resources.py:1681、handlers/alert.py:385）。② en locale 下翻译值返回含空格的 'Handling Record ID'，luqum 解析成 SearchField('ID', ...)，英文显示名查询永远失效，FIXME @ handlers/alert.py:388 需独立 PR；只加白名单会造成「看似支持实际无效」的死代码，不可取。③ 负向 lookbehind 用于避开 parent_action_id / alert_action_id 等含子串字段；两路径并存时 resources.py:1747 重绑局部 action_alert_map，context 仍是 :1744 的 query 路径结果。
- 关键代码位置：resources.py:1663-1715、handlers/alert.py:193/323/381-410；单测 packages/fta_web/tests/alert/test_resources.py:439-616（DetectActionIdQuery 10 例、ProcessActionId 4 例，类注释记 TAPD #1010158081134388517 企微跳转发英文字段名导致长生命周期告警查不到）。
- 数据落地：无
- 检索触发词：处理记录ID 正则、Handling Record ID 失效、action_id 白名单同步、负向 lookbehind、query_string 改写 0 命中。
- 详细资产：无