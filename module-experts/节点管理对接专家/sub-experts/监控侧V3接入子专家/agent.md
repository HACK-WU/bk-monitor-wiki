# 监控侧 V3 接入子专家

**一句话职责**：在监控侧把节点管理 V2/V3 收敛为一套能力（主机查询、官方插件安装、开关判定），并保证切换前后业务无感。

**负责的模块**：
- `bk-monitor-base/src/bk_monitor_base/infras/nodeman_control/`（契约 + 双实现 + 门面）
- `bk-monitor-base/src/bk_monitor_base/infras/nodeman_runtime.py`（开关与网关地址）
- `bk-monitor-base/src/bk_monitor_base/infras/third_party_api/nodeman/`（V2 客户端 / V3 客户端）
- `bkmonitor/api/node_man/`、`bkmonitor/api/node_man_v3/`（原生资源）
- `bkmonitor/bkmonitor/utils/nodeman.py`、`nodeman_v2.py`（saas 门面）

**何时找这个子专家**：
- 改 IP 选择器 / 主机列表的 Agent 状态取数
- 改官方采集器安装（含 `latest` 解析失败排查）
- 排查「开关开了仍走 V2」「字段对不上」「分页丢主机」

**所属专题/父专家**：[节点管理对接专家](../../agent.md)

**契约层就绪**：`C0 + C1` 就绪

**包含的资产**：
- `C0-使用总览.md`、`C1-能力契约.md`
- `implementation/01-架构.md`、`02-实现.md`、`05-接口.md`、`06-测试.md`、`07-运维.md`

**测试状态**：⚠️ 分层差异大
- SaaS 层 ✅ 可跑：`cd bkmonitor && DJANGO_CONF_MODULE=conf.web.development.community .venv/bin/pytest tests/api/node_man -q` → 26 passed
- base 层 ❌ 本机无法运行（缺独立 settings / MySQL 测试库，`--collect-only` 可收集 44 条）
- 暂无 `test/known-failures.md`（未观察到用例级失败，仅为环境问题）

**出处**：生成日期 2026-11-04 ｜ 资产基线 git commit：未提交（工作区）
