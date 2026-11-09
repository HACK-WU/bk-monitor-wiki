# 模块专家包索引
> 由 expert-team 自动维护

## 项目全局（共享资产）
- 资产：PROJECT.md（项目信息/技术栈/架构形态/核心功能/核心服务清单/配套服务关系/架构图/数据流向图/运行环境）
- 说明：所有专家共享的项目全局上下文，创建/使用专家前建议先读
- 维护：expert-team 首次创建/发现全局信息时更新；expert-lookup 使用中发现变化时受限更新

## UnifyQuery查询专家（职责摘要见 agent.md）
- 模块根：bkmonitor/bkmonitor/data_source/unify_query/
- 生成日期：2026-07-27  git commit：host-view-api-split
- 匹配关键词：UnifyQuery, 统一查询, use_unify_query, 灰度切换, 黑名单, query_data, query_log, query_dimensions, instant, not_time_align, 时间对齐, 两层聚合, without_time, 关键决策, 为什么这么定
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C5-关键决策（2026-08-31 补建，13 条）
- 实现层：implementation/01-架构, 02-实现, 03-数据流转, 05-接口
- 子专家：无

## 数据源查询构造专家（职责摘要见 agent.md）
- 功能域：load_data_source 工厂、组合映射（2026-08-31 核对为 16 个，含 2026-08 新增 RUM 两项）、路径决策、查询描述构造
- 生成日期：2026-07-27  git commit：host-view-api-split
- 匹配关键词：load_data_source, 数据源工厂, 数据源组合, DataSourceLabel, DataTypeLabel, 路径决策, 灰度, 黑名单, switch_unify_query, BkRumDataSource, cmdb层级表, query_string, 关键决策, 为什么这么定
- 契约层：C0-使用总览, C1-能力契约, C5-关键决策（2026-08-31 补建，10 条）
- 实现层：implementation/01-架构, 02-实现
- ⚠️ 资产过期：C0 速查矩阵与 C1 映射表仍记 14 组合、C1 §3.2 仍写「白名单判定」，均已在 C0 顶部标注，使用时以源码为准
- 子专家：无

## 场景视图专家（职责摘要见 agent.md）
- 模块根：bkmonitor/packages/monitor_web/scene_view/
- 重建日期：2026-07-27  git commit：ca831622
- 匹配关键词：场景视图, 视图配置, 内置视图, 主机进程列表, GetHostProcessListResource, memRss, memUsage, 进程指标, mem_usage_pct, PageListResource, 主机拓扑详情, 分屏, 关键决策, 为什么这么定, 被否决方案
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C5-关键决策（2026-08-31 补建，11 条）
- 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型
- 子专家：无
- 专用技能：skills/add-builtin-scene-view/

## 性能场景专家（职责摘要见 agent.md）
- 模块根：bkmonitor/packages/monitor_web/performance/
- 重建日期：2026-07-27  git commit：916585db
- 增量更新：2026-09-22（PR #12574 主机列表按页加载与全量接替，PR head `33b11cbe9e`）
- 匹配关键词：主机性能, 主机列表, 主机详情, 拓扑节点, 进程状态, 主机指标, HostPerformanceResource, SearchHostMetricResource, memUsage, mem_usage, psc_mem_usage, cpu_usage, disk_in_use, 内存使用率, push_host_target, 缺失值, 按页加载, 页级加载, 分页, page_size, 全量接替, GetHostPage, GetHostIdentities, SearchHostMetricStatsResource, SearchHostMetricStatsViewSet, host_metric_stats, search_host_metric_stats, 卡片统计, 身份歧义, has_duplicate_ip, 79.995, 原始拓扑, module_links_from_raw, 分享范围校验, HOST_LIST_ACTIONS, 关键决策, 为什么这么定
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C5-关键决策（2026-08-31 补建 11 条 + 2026-09-22 增量 7 条 = 18 条）
- 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型
- 子专家：无
- 专用技能：skills/add-host-performance-field/
- ✅ 已修正过期条目：「SearchHostInfoViewSet 权限缺失」为 2026-08-12 commit 24f090ed5e 前的状态，C0/C1/01/02 均已更新为「7 个 ViewSet 全部继承 PermissionMixin」
- ⚠️ 源码可见性：PR #12574 合入 master 的提交为 `fc1695a`（2026-09-21），**本机 checkout 尚未包含**（本地 HEAD `d350091733`）；页级/统计相关行号按 PR head `33b11cbe9e` 标注，使用前需 `git fetch upstream refs/pull/12574/head`

## 告警查询专家（职责摘要见 agent.md）
- 模块根：bkmonitor/packages/fta_web/alert/
- 重建日期：2026-07-27  git commit：310f13e
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C5-关键决策（2026-08-31 补建，12 条；暂无 C3）
- 实现层：implementation/01-架构, 02-实现, 03-数据流转, 05-接口, 06-测试
- 子专家：无
- 专用技能：skills/query-alert/
- 匹配关键词：告警查询, SearchAlertResource, AlertQueryHandler, query_string, conditions, 全字段检索, 业务可见性, bk_biz_ids=-1, partial, 完整性标识, track_total_hits, assign_tags, 值翻译, TopN, 关键决策, 为什么这么定
- ⚠️ 跨专家共用：`add_biz_condition` / `AlertQueryHandler` 被告警、故障、处理记录、Issue 四域共用，改动回归面覆盖四域；模块级权限语义见 Issue 专家 C5 决策 10

## Issue 专家（职责摘要见 agent.md）
- 模块根：bkmonitor/packages/fta_web/issue/（父专家）+ 4 个子专家
- 生成日期：2026-07-31
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策（2026-08-31 补建，14 条，全部有证据）
- 实现层：implementation/01-架构, 02-实现
- 匹配关键词：Issue, 告警聚合, 状态机, TAPD, LLM标题, IssueAggregationProcessor, IssueDocument, sync_issue_alert_stats, 合并, 拆分, fingerprint, 指纹, 高基数, 业务可见性, resolved_time, 关键决策, 为什么这么定
- 证据特色：有配套设计文档（bk-monitor-wiki/wiki/告警系统设计/Issue功能/），含「关键设计决策」表
- 子专家：
  - **Issue API 子专家**（sub-experts/issue-api/）：RESTful接口/权限/序列化/批量操作（2026-08-31 merge_sources 契约补记：PR12234 新增返回字段 via_issue_id 上一跳主溯源）
  - **Issue 查询子专家**（sub-experts/issue-query/）：ES查询构建/时间分片/排序
  - **Issue 状态聚合子专家**（sub-experts/issue-state-aggregation/）：状态机/聚合引擎/周期任务/LLM标题
  - **TAPD 集成子专家**（sub-experts/tapd-integration/）：关联管理/OAuth授权/解绑重绑

## 告警屏蔽专家（职责摘要见 agent.md）
- 模块根：bkmonitor/packages/monitor_web/shield/ + bkmonitor/alarm_backends/service/converge/shield/
- 生成日期：2026-07-28（测试文档补充：2026-08-03）
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C5-关键决策（2026-08-31 补建，11 条）
- 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型, 05-接口, 06-测试
- 测试：test/known-failures.md
- 匹配关键词：告警屏蔽, 屏蔽, scope, strategy, alert, dimension, ShieldObj, AddShieldResource, ShieldCacheManager, 快捷屏蔽, QuickShield, dimension_conditions, 屏蔽通知, HostShielder, ShieldDetectManager, PromQL屏蔽, metric_id, fail-safe, 通知幂等, 关键决策, 为什么这么定, app/shield/add, ShieldViewSet, verify_user_permission, notice_config, method枚举
- 子专家：无

## kernel_api 网关专家（职责摘要见 agent.md）
- 模块根：bkmonitor/kernel_api/
- 生成日期：2026-08-06  git commit：未提交（工作区）
- 匹配关键词：kernel_api, API网关, ResourceViewSet, ResourceRouter, JWT鉴权, API Token, MCP认证, apigw, KernelRPCRegistry, RPC函数, ApiRenderer, 字段映射, 内部Resource复用, 批发场景, v2/v3/v4 API, app/shield/add, ShieldViewSet, compapi, 屏蔽接口
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费
- 实现层：implementation/01-架构, 02-实现, 05-接口, 06-测试, 07-运维
- 测试状态：⚠️ 依赖外部环境（kernel_api/tests/ 7 文件 + rpc/tests/ 22 文件）；test/known-failures.md（暂无实测已知失败）
- 子专家：
  - **认证与安全子专家**（sub-experts/认证与安全子专家/）：JWT/API Token/MCP 认证、用户自动创建，匹配关键词：认证, JWT, Token, MCP, 中间件, apigw, 授权, 用户
  - **RPC 函数注册子专家**（sub-experts/rpc函数注册子专家/）：KernelRPCRegistry 函数注册、bkm-cli op 白名单、租户推断，匹配关键词：RPC, KernelRPCRegistry, bkm-cli, op, 租户推断, admin巡检, 只读命令
  - **内部 Resource 复用子专家**（sub-experts/内部resource复用子专家/）：批发场景内部 Resource、operation 运营指标，匹配关键词：Resource复用, 批发场景, MCP告警, 日志检索, 日志提取, 运营指标, OperationMetric
  - **v4 API 视图子专家**（sub-experts/v4视图子专家/）：对外 v4 API 视图集与独立 Resource，匹配关键词：v4视图, ViewSet, endpoint, 告警事件中心, Issue, 策略, 屏蔽

## 外部 API 集成专题（专题）
- 模块根：bkmonitor/api/
- 生成日期：2026-08-07  git commit：未提交（工作区）
- 匹配关键词：外部API, APIResource, 第三方系统, ESB, cmdb, bkdata, kubernetes, tapd, node_man, gse, metadata, unify_query, base_url, get_headers, render_response_data, Basic Auth, Bearer Token, 蓝鲸网关
- 专题层：T0-专题总览（T1 暂无）
- 专家清单：
  - **基础平台与网关专家**（蓝鲸 PaaS 基础：用户/租户/插件/权限/网关公钥/文档）
    - 匹配关键词：bk_login, bk_paas, bk_plugin, iam, bk_apigateway, CommonBaseResource, 租户, 用户, apigw公钥, 插件凭证
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 06-测试
  - **CMDB 与容器资源专家**（CMDB/kubernetes/bcs 系列/node_man 资源与容器数据源）
    - 匹配关键词：cmdb, kubernetes, bcs, bcs_cluster_manager, bcs_storage, node_man, 主机, 拓扑, K8s, 容器, batch_request, CacheResource
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 06-测试
  - **数据平台专家**（bkdata/metadata/unify_query/log_search/aiops_sdk 数据链路）
    - 匹配关键词：bkdata, metadata, unify_query, log_search, aiops_sdk, 结果表, 数据源, 统一查询, 日志检索, AIOps, token鉴权
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 06-测试
  - **协作与流程专家**（tapd/issue/itsm/cmsi/sops/job/devops/bkchat/bk_incident）
    - 匹配关键词：tapd, issue, itsm, cmsi, sops, job, devops, bkchat, bk_incident, 通知, 审批, 流水线, 缺陷
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 06-测试
  - **监控生态专家**（monitor/grafana/apm_api/rum_api/aidev/bmw）
    - 匹配关键词：monitor, grafana, apm_api, rum_api, aidev, bmw, 仪表盘, APM, RUM, LLM, 常驻任务
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 06-测试

## 前端专题（专题）
- 模块根：bkmonitor/webpack/
- 生成日期：2026-10-13（告警分派专家 2026-10-14 增补）  git commit：ff89f63ff4（资产基线，创建/全量更新时刷新）
- 匹配关键词：前端, webpack, monitor-pc, 前端专题, 前端架构, 微前端, bk-weweb, 采集, 采集配置, 数据采集, 采集目标, 采集下发, 跨业务采集, collect-config, collector-config, 四步向导, 采集详情, 插件管理, 告警分派, alarm-dispatch, 组件库, 路由注册, 接口层
- 专题层：T0-专题总览（T1 暂无）
- 专家清单：
  - **采集专家**（数据采集配置全生命周期前端：列表 / 四步新建 / 详情 / 增删目标 / 启停升级 / 可视化 / 执行详情）
    - 匹配关键词：采集配置, 数据采集, collect-config, collector-config, collecting_config, TableStore, DetailRequest, is_task_ready, 轮询, 跨业务只读, 采集下发, 采集详情, 增删目标, 启停, 可视化, 执行详情, 骨架屏, 权限 v-authority, 关键决策, 为什么这么定
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策（5 条：3 条有证据 + 2 条推测）
    - 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型, 05-接口, 06-测试
    - 测试状态：⚠️ 部分可跑（tests/ 采集 3 文件 28 用例；collector-cross-business 11 用例受 vue-router 链接漂移影响，见 test/known-failures.md）
    - 子专家：无
  - **插件管理专家**（指标插件全生命周期前端：列表 / 三步新建调试发布向导 / 详情 / 指标维度设置 / 导入导出）
    - 匹配关键词：插件管理, plugin-manager, 指标插件, 插件新建, 插件调试, 插件发布, 插件升级, 指标维度, setmetric, collector_plugin, 插件导入导出, 公共插件, 采集插件, 插件列表, 跨业务, 关联配置, related_conf_count, listCollectorPlugin
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策（4 条：1 条有证据 + 3 条推测）
    - 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型, 05-接口, 06-测试
    - 测试状态：❌ 该模块无测试（tests/ 无 plugin-manager 专测，已逐一核实；无 known-failures.md）
    - 子专家：无
  - **告警分派专家**（告警分派功能域前端：规则组列表 / 分派规则配置 / 条件编辑器 / 效果调试三态 / CSV 导入导出）
    - 匹配关键词：告警分派, alarm-dispatch, 分派规则, 规则组, 优先级, 匹配规则, 分派动作, 告警组, 通知升级, ITSM流程套餐, 效果调试, match_debug, 条件编辑器, assign, 规则导入导出, manage_rule_v2
    - 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策（10 条：7 条有证据 + 3 条推测）
    - 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型, 05-接口, 06-测试
    - 测试状态：❌ 该模块无测试（tests/ 10 组直接关键词全 0 命中，宽口径逐一核验；无 known-failures.md）
    - 子专家：无

## 节点管理对接专家（职责摘要见 agent.md）
- 模块根：bk-monitor-base/src/bk_monitor_base/infras/nodeman_control/ + bk-monitor-base/src/bk_monitor_base/infras/third_party_api/nodeman/ + bkmonitor/api/node_man_v3/ + bkmonitor/bkmonitor/utils/nodeman.py + bklog/apps/log_databus/nodeman_v3/
- 生成日期：2026-11-04  git commit：未提交（工作区）（资产基线，创建/全量更新时刷新）
- 匹配关键词：节点管理, NodeMan, nodeman_v3, ENABLE_NODEMAN_V3, 版本开关, 灰度, Proxy, Agent状态, 插件安装, plugin_search, process/list, 版本解析, 部署策略, 粘性绑定, bk-nodemgr
- 契约层：C0-使用总览, C1-能力契约, C2-使用流程, C4-数据流向与消费, C5-关键决策（10 条）
- 实现层：implementation/01-架构
- 测试状态：⚠️ 分层差异：监控侧 SaaS 层 ✅ 可跑（tests/api/node_man 26 passed、test_collection_capabilities 31 passed）；监控侧 base 层 ❌ 无法运行（缺独立 settings/MySQL 测试库）；日志侧 ❌ 无法运行（缺 bamboo-pipeline 等依赖）
- 子专家：
  - **监控侧V3接入子专家**（sub-experts/监控侧V3接入子专家/）：能力契约双实现、V2/V3 原生资源、监控门面、开关判定
    - 匹配关键词：HostQueries, OfficialPlugins, V3HostQueries, V3OfficialPlugins, NodeManV3Resource, list_hosts, plugin/install, latest, 官方插件安装, Proxy查询, Agent状态, 字段映射, 分页500
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 05-接口, 06-测试, 07-运维
  - **日志侧V3采集子专家**（sub-experts/日志侧V3采集子专家/）：采集项期望态、部署策略、工作流、状态收敛、灰度准入
    - 匹配关键词：BKNodeV3Api, NodeManV3Binding, NodeManV3Operation, FeatureToggle, should_use_nodeman_v3, CollectorStatusReader, reconcile, 部署策略, workflow, 粘性绑定, 采集项状态
    - 契约层：C0-使用总览, C1-能力契约
    - 实现层：implementation/01-架构, 02-实现, 03-数据流转, 04-模型, 05-接口, 06-测试, 07-运维
