# 节点管理对接专家

**一句话职责**：把节点管理（NodeMan）的 V2 与 V3 两套后端收敛成稳定的业务能力，并按开关与灰度策略控制切换节奏。

**负责的模块**：

| 侧 | 路径 | 一句话职责 |
|---|---|---|
| 监控侧 | `bk-monitor-base/src/bk_monitor_base/infras/nodeman_control/` | 能力契约 + V2/V3 双实现 + 版本选择门面 |
| 监控侧 | `bk-monitor-base/src/bk_monitor_base/infras/nodeman_runtime.py` | 开关判定与网关地址推导 |
| 监控侧 | `bk-monitor-base/src/bk_monitor_base/infras/third_party_api/nodeman/` | V2 客户端与 V3 客户端（两套互不继承） |
| 监控侧 | `bkmonitor/api/node_man/`、`bkmonitor/api/node_man_v3/` | V2 / V3 原生 DRF 资源 |
| 监控侧 | `bkmonitor/bkmonitor/utils/nodeman.py`、`nodeman_v2.py` | 业务唯一门面（租户/空间 ID 转换） |
| 日志侧 | `bklog/apps/log_databus/nodeman_v3/` | 采集项期望态、部署策略、工作流、状态收敛 |
| 日志侧 | `bklog/apps/api/modules/bk_node_v3.py` | 20 个 V3 端点的 DataAPI 封装 |

**何时找这个专家**：
- 要查/改主机、Proxy、Agent 状态的取数逻辑（IP 选择器、主机列表、APM 上报地址）
- 要部署或升级监控官方采集器插件（`bkmonitorbeat` / `bk-collector`）
- 排查「V3 开关开了没生效」「某些主机还是走 V2」「采集项归属不对」
- 做 `plugin_search` → `process/list` 的迁移与字段对齐
- 日志采集下发/状态展示异常，怀疑 V3 部署策略或工作流问题

**契约层就绪**：`C0 + C1 + C2 + C4 + C5` 就绪（子专家各自 `C0 + C1`）

**包含的资产**：
- `agent.md`、`C0-使用总览.md`、`C1-能力契约.md`、`C2-使用流程.md`、`C4-数据流向与消费.md`、`C5-关键决策.md`
- `implementation/01-架构.md`

**子专家**：
- `sub-experts/监控侧V3接入子专家/` —— 能力契约双实现、原生 V2/V3 资源、监控门面、开关判定（实现层 01/02/05/06/07）
- `sub-experts/日志侧V3采集子专家/` —— 采集项期望态、部署策略、工作流、状态收敛、灰度准入（实现层 01/02/03/04/05/06/07）

**测试状态**：
- 监控侧 SaaS 层 ✅ 可跑（`tests/api/node_man` 26 passed、`test_collection_capabilities.py` 31 passed）
- 监控侧 base 层 ❌ 本机无法运行（缺独立 settings 与 MySQL 测试库，`--collect-only` 可收集 44 条）
- 日志侧 ❌ 本机无法运行（缺 `bamboo-pipeline` 等独立依赖，需单独 venv）
- 详见各子专家 `implementation/06-测试.md`；暂无 `test/known-failures.md`（未观察到用例级失败）

**项目记忆**：ki `scope: "monitor-memory"` → `专题记忆/节点管理对接`、`接口信息/节点管理对接`、`数据流/节点管理对接`、`关联关系/节点管理对接`、`决策记录/节点管理对接`

**出处**：生成日期 2026-11-04 ｜ 资产基线 git commit：未提交（工作区）
