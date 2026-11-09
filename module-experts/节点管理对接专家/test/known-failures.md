# 已知单元测试失败：节点管理对接专家

> 截至 2026-11-04，**未观察到用例级失败**。以下记录的是「当前无法执行」的环境阻塞，不计入失败清单，仅供复跑时参考。
> 两侧子专家的分项说明见 `sub-experts/*/test/known-failures.md`。

## 监控侧 base 层（环境阻塞，非用例失败）

### bk-monitor-base/src/bk_monitor_base/tests/infras/test_nodeman_coexistence.py

- **执行方式**：`cd /root/bk-monitor/bk-monitor-base && uv sync --all-groups --all-extras && uv run pytest src/bk_monitor_base/tests/infras/test_nodeman_coexistence.py -q`
- **失败时间**：2026-11-04
- **失败原因**：本机缺独立依赖与测试库（`No module named 'settings'`；借监控 settings 时建库报 `(1071, 'Specified key was too long')`）
- **修复尝试**：改用 `-p no:django`（缺 `db` fixture）、`uv run --offline`（无缓存依赖）
- **影响**：该层回归无法在本地验证，需有网环境
- **来源**：expert-team 创建时的测试实跑（06-测试.md 记录）

## 日志侧（环境阻塞，非用例失败）

### bklog/apps/tests/log_databus/test_nodeman_v3_contract.py

- **执行方式**：`cd /root/bk-monitor/bklog && sh scripts/unit_test.sh apps/tests/log_databus/test_nodeman_v3_contract.py`（该脚本自带 sqlite 内存库）
- **失败时间**：2026-11-04
- **失败原因**：当前 venv 缺日志侧独立依赖（`No module named 'pipeline'`，`bamboo-pipeline==4.0.0` 未安装）
- **修复尝试**：直接 pytest 与 `manage.py test` 两条入口均卡在同处；补齐依赖需联网安装，未获授权
- **影响**：日志侧 V3 契约测试无法在本地验证
- **来源**：expert-team 创建时的测试实跑（06-测试.md 记录）
