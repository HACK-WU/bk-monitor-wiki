# 策略列表 get_target_detail 拓扑目标全量IP下推超时

## 现象
策略列表（10 个策略，拓扑类目标）调 `rest/v2/strategies/get_target_detail/` RT 约 39s：CMDB 拉主机正常，随后 Agent 状态查询把**全业务主机 IP 全量编进 `system.cpu_summary` 的 target 条件**，UQ 空等 30s 后 `context deadline exceeded`。

## 原根因链路（修复前，HEAD 2026-12-08）
1. `GetTargetDetailWithCache.get_target_detail` 组 `params` 不带 `with_agent_status` → `GetHostInstanceByNodeResource` 序列化器默认 True。
2. `get_instance_count(with_agent_status=True)` 分支 `host_list = api.cmdb.get_host_by_topo_node(整业务)`，未按目标模块裁剪。
3. `resource.cc.get_agent_status(...)` 未传 `push_host_target` → 默认 True，`_build_host_target_filter` 把整业务 IP 编成 `targets[].bk_target_ip`。
4. 模板类目标同构：`GetNodesByTemplate` / `GetTemplateResource(with_count=True)` 也默认 True。

## 修复（已合入 master）
commit `797237953c`，#13730「监控目标详情解析跳过无效Agent状态查询与全量主机条件下推」，2026-12-09 12:09 合入；本地已 pull 至 `3c229bd900`（2026-12-09 17:11）。

做法（代码落点，均为当前 master 现状）：
- `strategies/resources/v2.py` → `GetTargetDetailWithCache.get_target_detail`：模板类目标与拓扑类目标分支都显式 `params["with_agent_status"] = False`；静态 IP 目标（`host_ip` / `host_target_ip`）保持原单机 Agent 查询不变。`GetTargetDetail.batch_get_node_target_details` 同传 False。
- `commons/cc/resources/backend_resources.py` → `GetHostInstanceByNodeResource.get_instance_count`：`with_agent_status=True` 时先按 `need_search_module_ids` 裁剪 `target_hosts`，再按 `MAX_PUSH_HOST_TARGET_COUNT = 500` 动态决定 `push_host_target`（小集合下推保留精确过滤，大集合关闭线性下推），并统一 `check_nodeman=False`（异常计数只判 `!= ON`，NodeMan 细分查询无意义）。`GetServiceInstanceByNodeResource.get_instance_count` 覆写同步接入。
- 同一类：`with_agent_status=False` 分支在模块数 > `MAX_PAGED_MODULE_COUNT = 500` 或首页 `total > MAX_PAGED_HOST_COUNT = 2500` 时回退复用业务主机缓存，规避 CMDB `in` 上限与串行翻页。
- `GetTemplateResource(with_count=True)` 传 `with_agent_status=False`。
- `cc/resources/cmdb.py` → `get_agent_status` 新增 `check_nodeman: bool = True`（默认保持旧语义）；汇总 UQ 记录时按传入 `hosts` 的 `bk_host_id` 集合收口白名单；`bk_target_cloud_id` 空/非整数做 try 保护。
- 仍需查 Agent 状态的通用路径改 `push_host_target=False`：`commons/cc/resources/frontend_resources.py` → `HostAgentStatusResource`、`commons/cc/utils/cmdb.py` → `CmdbUtil._load_agent_info`、`backend_resources.py` → `HostRegionISPInfoResource`（仅无地区/运营商筛选时）。

## 验证状态
- 提交自述已通过：`tests/strategies/test_get_target_detail.py`（6 passed）、`tests/collecting/test_detail_isolation.py` + `tests/performance/test_search_host_metric.py` + `tests/performance/test_process_info_scope.py`（78 passed）、`tests/test_cc.py::TestGetAgentStatus`（10 passed）、ruff。
- **未做**：本地无 Django/pytest 依赖，未复跑测试；线上大业务（万级主机）发布后 RT 实测未做——这是确认收口的最后一环。

## 行为边界（回归时注意）
- 策略列表/详情不再展示节点级 Agent 异常计数（`agent_error_count` 仍随 `with_agent_status=True` 路径返回）；拓扑/模板目标只保证节点路径、实例去重总数与服务分类。
- `CacheResource` 缓存键含原始请求参数，传 `with_agent_status=False` 与默认请求不互相污染。
- `push_host_target=False` 时 UQ 侧不过滤主机，返回主机集合完全由服务端 CMDB 解析决定；显式主机/分享场景必须保持下推（见 `决策记录/性能场景/性能取舍-全量查询跳过线性host target.md`）。
