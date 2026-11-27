# 数据链路专家 / datalink — 测试已知失败清单

> 本清单基于 **静态分析** 记录（未实际运行任何测试命令，因该模块测试依赖外部环境，见下文「测试可执行性」）。
> 对象：`bkmonitor/packages/monitor_web/tests/datalink/` + `tests/strategies/loader/test_datalink_loader.py`
> 分析时间：2026-11-23

## 测试可执行性：⚠️ 依赖外部环境，未实跑

- **环境依赖**：web 角色 Django settings（`DJANGO_CONF_MODULE=conf.web.development.community`）+ 可写 MySQL 双测试库（`default` / `monitor_api`）。
  - `test_resources.py` 的 `pytest.mark.django_db`、`TestQueryBizByBkBase` 的 `databases = {"default", "monitor_api"}`，以及 `test_datalink_loader.py` 的 `pytest.mark.django_db(databases=["default", "monitor_api"])` 均要求双库可写。
- **依赖是否就绪**：本工作区未配置可写 MySQL 测试库，系统 Python 也缺 `bkcrypto` 依赖链（须使用 `bkmonitor/.venv`）。
- 故本模块测试在孤立环境**无法直接运行**，未产出「运行期实测失败」清单；以下为静态分析所示的**潜在问题 / 风险点**，供代码评审与完整环境复跑时核对。

---

## 1. pytest 全局前置：filterwarnings 引用不存在的 Warning 类

- **对象**：全部 3 个测试文件（全局级）
- **级别**：🔴 阻塞（未规避前任何 pytest 命令都无法运行）
- **现象**：`bkmonitor/pyproject.toml` 的 `[tool.pytest.ini_options] filterwarnings` 包含 `ignore::django.utils.deprecation.RemovedInDjango51Warning`，而当前环境 Django 4.2.27 无该属性，pytest 启动解析 warning filter 时 EXIT=4。
- **性质**：环境问题（pyproject 假设 Django ≥ 5.1）。
- **规避**：`--override-ini "filterwarnings="`，或将 pyproject.toml 该行改为 Django 4.2 存在的类（如 `ignore::DeprecationWarning`）。
- **证据**：`bkmonitor/pyproject.toml` `[tool.pytest.ini_options]` testpaths / filterwarnings / env 段。

---

## 2. ⚠️ 疑似过时用例：TestResource.test_collector_status 的 mock 目标与实现不一致（静态分析）

- **对象**：`test_resources.py::TestResource::test_collector_status`
- **级别**：🟡 潜在失效风险（静态判断，需完整环境复跑确认）
- **现象**：用例 patch 的是 `core.drf_resource.resource.collecting.collect_config_detail`、并断言 `result["target_info"]["target_node_type"]`；而**当前实现** `CollectingTargetStatusResource.perform_request`（resources.py:348-378）调用的是 `resource.collecting.collect_instance_status`，返回结构为 `{"config_info":..., "contents":[...]}`，并不包含 `target_info` 字段。
- **影响**：若实现确已不再调用 `collect_config_detail`，则该 patch 不命中任何真实路径，断言字段 `result["target_info"]` 在真实返回中缺失 → 用例要么找不到 key（KeyError）要么断言失败。D 系列缺陷走查（D1~D9）也表明这些业务 Resource 缺乏回归护栏。
- **性质**：测试与实现演进不同步（待核实）。
- **建议**：在完整环境复跑 `test_collector_status`；若失效，需重写为按 `collect_instance_status` 的返回结构（`contents` / `child` / `alert_histogram`）构造期望，并同步补 `TransferCountSeriesResource` / `TransferLatestMsgResource` 的回归用例。

---

## 3. 依赖真实 ORM 与 DB，无法纯 mock 隔离

- **对象**：`TestResource`（依赖 `setUp` 落库的 `self.collect_meta` / `CollectorPluginMeta` / `DeploymentConfigVersion`）、`TestQueryBizByBkBase`（整批 metadata 模型真实写库）。
- **级别**：🟢 非阻塞（完整环境下可跑，但强依赖 DB）
- **现象**：用例必须真实创建/查询 `CollectConfigMeta`、`DataSource`、`ResultTable`、`AccessVMRecord` 等模型，DB 不可用时全部失败。
- **性质**：环境依赖。

---

## 结论

- **测试可执行性未知→依赖外部环境**：本工作区未实跑；完整环境（全程检出 + 可写 MySQL 双库 + Django 4.2+ 或按 #1 规避）下预期可运行。
- **静态风险**：`test_collector_status` 疑似过时（#2），为最大隐患，建议评审阶段优先核实。
- **全局前置**：`--override-ini "filterwarnings="` + 显式环境变量 + `.venv` 是该模块任何测试可跑的前提。
