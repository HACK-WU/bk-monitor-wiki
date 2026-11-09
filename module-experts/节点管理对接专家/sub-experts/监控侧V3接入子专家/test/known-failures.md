# 已知单元测试失败：监控侧 V3 接入子专家

**切面**：监控侧（bk-monitor-base 能力层 + bkmonitor 门面与原生资源）

> 截至 2026-11-04，**未观察到用例级失败**。
> SaaS 层实测通过：`tests/api/node_man` 26 passed、`test_collection_capabilities.py` 31 passed。
> 下表为「无法执行」的环境阻塞，不计入失败清单。

### bk-monitor-base/src/bk_monitor_base/tests/infras/test_nodeman_coexistence.py

- **执行方式**：`cd /root/bk-monitor/bk-monitor-base && uv sync --all-groups --all-extras && uv run pytest src/bk_monitor_base/tests/infras/test_nodeman_coexistence.py -q`
- **失败时间**：2026-11-04
- **失败原因**：缺独立 settings 与可写 MySQL 测试库（`No module named 'settings'`；借监控 settings 时 `(1071, 'Specified key was too long')`）
- **修复尝试**：`-p no:django`（缺 fixture）、`uv run --offline`（无缓存）
- **影响**：开关切换相关回归无法本地验证（`--collect-only` 可收集 44 条，说明是环境而非用例问题）
- **来源**：expert-team 创建时的测试实跑

### bk-monitor-base/src/bk_monitor_base/tests/infras/test_nodeman_v3_capabilities.py

- **执行方式**：同目录命令，替换文件名
- **失败时间**：2026-11-04
- **失败原因**：同上（环境阻塞）
- **修复尝试**：同上
- **影响**：V3 能力层用例无法本地验证
- **来源**：expert-team 创建时的测试实跑
