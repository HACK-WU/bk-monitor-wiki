Issue 列表接口 show_aggs=True 时返回的 aggs（priority / status / assignee / is_regression 四组桶）只统计"当前列表行"，即未被合并的独立 Issue 与主 Issue；被并入的 active member 既不计入 aggs，也不计入 total。

- 符号: `IssueQueryHandler.search_raw` / `add_aggs` / `handle_aggs`
- 位置: `bkmonitor/packages/fta_web/issue/handlers/issue.py`
- 符号: `IssueMergeResolver.get_active_member_ids`
- 位置: `bkmonitor/bkmonitor/issue_merge/resolver.py`
- 接口: `fta/issue/issue/search/`（IssueSearchResource，show_aggs 默认 true）

口径成立的原因：
- get_search_object() 末尾对 active member 执行 exclude("terms", _id=exclude_ids)，发生在 add_aggs 之前，且与 hits / total 共用同一个 query
- exclude 在 elasticsearch-dsl 中写入 bool.must_not，属 query 级过滤而非 post_filter，因此聚合与命中集合同步裁剪
- add_aggs 挂在 add_pagination 之后，聚合覆盖全量匹配集，不受分页影响
- handle_aggs 每个 agg 顶层 count 直接取 search_result.hits.total.value，与列表 total 同源，因此"agg 顶层计数 == 列表总条数"是结构性保证
- issue/top_n（检索栏维度候选值与计数）与导出复用同一个 get_search_object，口径与列表一致

合并 / 拆分对 aggs 的影响：
- 合并：总数减少 N（N 为本次并入、且在当前筛选下本来命中的成员数），成员的 priority / status / assignee / is_regression 计数同步消失；主 Issue 自身 ES 文档的 status / priority 不变，桶归属不变
- 拆分：总数增加，新增行落入 pending_review；因为 bulk_reset_for_split 同时把成员重置为 PENDING_REVIEW 并清空 assignee，状态桶与"未分配"桶会立即变化
- 关系行 status 从 active 改为 split 后，该 member 不再被 must_not 排除

四个容易误读的口径：
- hydrate_aggregations 的"聚合"与 show_aggs 的"聚合"不是一回事：前者把成员 alert_count / first_alert_time / last_alert_time / impact_scope 并入主 Issue 行的展示值，后者是 ES 桶计数。列表一行的告警数包含成员告警，但状态桶里的一票只代表一条主 Issue
- 状态冲突：主 Issue 已解决 / 已归档但仍有活跃 member 时 merge_status.status_conflict 会提示，但 member 的活跃状态不进 status 桶，用户会觉得"未解决 N"小于实际活跃问题数
- 无业务范围时不排除 member：get_biz_filter_ids() 在 bk_biz_ids 为空时返回 None，排除逻辑整体跳过；前端"我有告警的空间"哨兵 -2 会被归一化为空数组，此时列表是"我负责的 Issue"，而合并冻结不清空 assignee，member 会以 merge_status.role=member 出现并计入 total 与 aggs（前端只在 role=main 时渲染合并徽标，不隐藏 member 行）
- SQL 故障 fail-open：get_active_member_ids 异常返回空列表，排除失效，aggs 与列表仍一致但退化为按物理 Issue 计数，同一问题可能被数两次

调用方差异：
- 列表数据接口固定 show_aggs=false（webpack/src/trace/pages/alarm-center/services/issues-services.ts 的 getFilterTableList）
- 真正的 aggs 来自快捷筛选接口 page_size=0 + show_aggs=true（同文件 getQuickFilterList），两者除分页排序外参数同源

证据状态：
- 以上结论基于 master 分支的代码静态阅读，未做运行时验证
- elasticsearch-dsl==7.4.1 的 exclude 转 bool.must_not 语义按该库稳定行为与仓库同类断言推断（packages/fta_web/tests/alert/test_biz_condition.py 的 _contains_must_not_terms），本机未安装该包，未直接核验其源码