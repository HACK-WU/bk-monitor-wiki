# 已知单元测试失败：数据采集专家

> 本文件记录「数据采集专家」对应测试套件（`packages/monitor_web/tests/collecting/`）的已知失败项，按规范格式组织：`## 全模块（环境级）` → `### 目录（整目录，环境阻塞）` → 条目字段。

## 全模块（环境级）

### packages/monitor_web/tests/collecting（整目录，环境阻塞）

- **执行方式**：`cd bkmonitor && DJANGO_CONF_MODULE=conf.web.development.community .venv/bin/pytest packages/monitor_web/tests/collecting -q`；任意收集均在建测试库阶段失败。
- **失败时间**：2026-11-24（本机实测）。
- **失败原因**：建测试库阶段报 `(1071, 'Specified key was too long; max key length is 3072 bytes')`，触发点为 `apm_web_apmmetaconfig` 表的 `level_key varchar(512)` 及三列唯一索引（键长超 MySQL 上限）。
- **修复尝试**：`--no-migrations` 与 `--reuse-db` 均无效；属环境/DB 配置问题而非代码问题，既有 `test_resources.py` 同样 5 errors 可对照。
- **影响**：本机无法通过 pytest 运行本测试目录的任意用例（含纯离线用例）；需改 DB/模型配置，或对离线用例用独立脚本直调被测函数绕过建库阶段。
- **来源**：[AGENTS.md「常用命令」](/root/bk-monitor/AGENTS.md)；测试目录 [tests/collecting](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/)。

### 纯离线用例（不受 1071 阻塞影响的逻辑资产）

以下用例不依赖真实数据库与外部服务，仅通过本地替身 / mock 断言；在 pytest 建库阶段可跑通后即可离线验证（当前仅被 1071 环境阻塞，非逻辑失败）：

- [test_collection_capabilities.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_collection_capabilities.py)：19 例，覆盖统计聚合/租户隔离/批次部分失败/安装器选择/状态与缓存，全 mock `api.node_man` 与 `requests`。
- [test_detail_isolation.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_detail_isolation.py)：11 例，mocker 化目标解析与拓扑，不触 DB。
- [test_node_man_installer.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_node_man_installer.py)：1 例，monkeypatch 下游接口。
- [test_tencent_cloud_configmap.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_tencent_cloud_configmap.py)：28 例，YAML 校验/去重/越权/注册，弱依赖 settings、无 DB。
- [test_tencent_cloud_projection.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_tencent_cloud_projection.py)：11 例，投影/凭证回环/兼容转换，全 mock。
- [test_tencent_cloud_runtime.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_tencent_cloud_runtime.py)：16 例，本地动态客户端替身。
- [test_qcloud_lifecycle.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_qcloud_lifecycle.py)：9 例离线；另 1 例 `test_competing_edits_commit_one_version` 使用 `@pytest.mark.django_db(transaction=True, databases=["default", "monitor_api"])`，属 DB 依赖用例，不在离线清单内。

> 依赖 DB / 静态数据的用例（非离线）：[test_collecting.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_collecting.py)（`TestCase` + 静态 `test_file/test.json`）、上述 [test_qcloud_lifecycle.py](/root/bk-monitor/bkmonitor/packages/monitor_web/tests/collecting/test_qcloud_lifecycle.py) 的竞争编辑用例。
