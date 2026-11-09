# 日志侧 V3 采集子专家

**一句话职责**：日志平台采集项在节点管理 V3 上的准入、期望态下发、绑定收敛与状态回读。

**负责的模块**：
- `bklog/apps/log_databus/nodeman_v3/`（client / mode / installer / reconciler / status / versions / policy / targets / scopes / audit / agent_status / compat / config_files / models / constants / exceptions）
- `bklog/apps/api/modules/bk_node_v3.py`（20 个 V3 端点封装）
- `bklog/apps/log_databus/tasks/nodeman_v3.py`（定时收敛任务）
- 迁移：`0050_nodeman_v3_control_plane` / `0051_nodeman_v3_target_snapshot` / `0052_nodeman_v3_parent_workflow`

**何时找这个子专家**：
- 日志采集下发失败、工作流卡住、状态页与实机不一致
- 判断某采集项为什么走 V3 / 为什么不走 V3（灰度、粘性、场景限制）
- 改采集项期望态构造、目标范围、子配置模板
- 查 V3 已封装了哪些端点、brief 版与非 brief 版差异

**所属专题/父专家**：[节点管理对接专家](../../agent.md)

**契约层就绪**：`C0 + C1` 就绪

**包含的资产**：
- `C0-使用总览.md`、`C1-能力契约.md`
- `implementation/01-架构.md`、`02-实现.md`、`03-数据流转.md`、`04-模型.md`、`05-接口.md`、`06-测试.md`、`07-运维.md`

**测试状态**：❌ 本机无法运行
- 尝试命令：`cd bklog && ../bkmonitor/.venv/bin/python -m pytest apps/tests/log_databus/test_nodeman_v3_contract.py -q`
- 失败原因：缺独立依赖（`No module named 'pipeline'`），补齐需联网安装
- 已有测试资产：`test_nodeman_v3_contract.py`（60KB）、`test_nodeman_v3_status.py`（57KB）、`test_nodeman_v3_scenarios.py`、`test_nodeman_v3_targets.py`、`test_nodeman_v3_config_files.py`
- 暂无 `test/known-failures.md`（未进入用例执行阶段）

**出处**：生成日期 2026-11-04 ｜ 资产基线 git commit：未提交（工作区）
