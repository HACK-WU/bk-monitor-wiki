# 已知单元测试失败：日志侧 V3 采集子专家

**切面**：日志侧（bklog nodeman_v3 全套 + BKNodeV3Api + 定时收敛任务）

> 截至 2026-11-04，**未观察到用例级失败**——未进入用例执行阶段（缺日志侧独立依赖），不是「跑过且全绿」。
> 下表为环境阻塞记录，不计入失败清单；复跑后若出现真实失败，按同格式追加。

### bklog/apps/tests/log_databus/test_nodeman_v3_contract.py

- **执行方式**：`cd /root/bk-monitor/bklog && sh scripts/unit_test.sh apps/tests/log_databus/test_nodeman_v3_contract.py`
- **失败时间**：2026-11-04
- **失败原因**：`No module named 'pipeline'`（`bamboo-pipeline==4.0.0` 未安装）；`manage.py test` 另需 `APP_TOKEN` 等环境变量
- **修复尝试**：直接 pytest、`manage.py test` 两条入口均卡在同处；补依赖需联网，未获授权
- **影响**：契约/状态/目标三类用例（约 170KB 测试代码）无法本地验证
- **来源**：expert-team 创建时的测试实跑

### bklog/apps/tests/log_databus/test_nodeman_v3_status.py

- **执行方式**：同上，替换文件名
- **失败时间**：2026-11-04
- **失败原因**：同上（环境阻塞）
- **修复尝试**：同上
- **影响**：状态聚合与工作流解析用例无法本地验证
- **来源**：expert-team 创建时的测试实跑
