---
groupPath: 专题记忆/元数据管理
relation: 元数据两棵树并存口径（活跃树 vs 冻结树）
exportedAt: "2026-11-26T08:33:11.601Z"
---
# 元数据两棵树并存口径（活跃树 vs 冻结树）

结论：bk-monitor 里有**两套 metadata Django app**，运行时只加载 `bkmonitor/metadata`（活跃树），`bk-monitor-base/src/bk_monitor_base/metadata`（冻结树，label = `old_metadata`）不生效。读旧文档/旧记忆看到 `bk-monitor-base/.../metadata/data/init_resulttable.json`、`0002_initial_data.py` 时，多数属冻结树。

## 证据
- `bkmonitor/settings.py` 约 120-128 行：`globals()["INSTALLED_APPS"] = tuple(app for app in ... if app != "bk_monitor_base.metadata")`，注释「暂时排除 metadata app」
- `bk-monitor-base/src/bk_monitor_base/metadata/apps.py`：`name = "bk_monitor_base.metadata"`，`label = "old_metadata"`，取模型全走 `apps.get_model("old_metadata", X)`
- `bkmonitor/metadata/apps.py`：`name = "metadata"`，取模型走 `apps.get_model("metadata", X)`

## 活跃树实测（运行时生效）
- 迁移 **405** 个 py；读种子的只有 5 个：`0002_create_initial_metadata`(238 行) / `0008_import_field_descriptions` / `0014_add_heartbeat_monitor_data` / `0029_create_kafka_storage_for_init_rt`(68 行) / `0048_update_field_description`，其余 400 个属存量演进
- 主种子入口 `migrations/0002_create_initial_metadata.py`（不叫 `0002_initial_data.py`），读 `settings.BASE_DIR + "metadata/data/init_data.json"`
- `data/init_data.json` **2198 行 / 54,310 B**：`cluster_list` 2 + `datasource_list` 12 + `result_table_list` 35；末尾 `ALTER TABLE metadata_datasource AUTO_INCREMENT = 1200000`
- `data/description_unit.json` 259 条 / 2,686 行 / 101,773 B；`description_append.json` 5,155 B；`heartbeat_data.json` 3,481 B；`bkci_data.json` 7,554 B（management command 消费）；`metadata_resulttablefield.txt` 4,986 B（无 py 引用）
- K8s：`data/k8s_metrics/` **27 个 YAML**（含 gpu.yaml、pod_memory.yaml，apiserver.yaml 86 指标）；`data/k8s_events.json` 8,209 B / 26 条；加载入口 `bkmonitor/bkmonitor/utils/k8s_metric.py`（53 行，`os.getcwd()` 定位，全局缓存 K8S_METRICS）；`metadata/utils/` 下 15 个 py **不含** k8s_metric.py
- 规模：`resources` 11 py、`service` 16 py、`models/bcs` 4 文件

## 冻结树实测（不生效）
- 迁移 6 个 py（`__init__.py` + 0001~0005），`0001_initial.py` 1,977 行 / 117,352 B
- 种子入口 `migrations/0002_initial_data.py` 7,445 B，读 **6** 个独立 JSON：`init_label` / `init_cluster_info` / `init_datasource` / `init_resulttable` / `init_storage` / `init_ts_or_event_group`（注意是 6 个，不是 7 个；`k8s_events.json` 不在此迁移内，它由运行时 utils/k8s_metric.py 读）
- 数据文件：`init_resulttable.json` 213,836 B（52 表）、`init_datasource.json` 11,508 B（28 条）、`init_label.json` 4,372 B（22 条：rt 16 / source 3 / type 3）、`init_storage.json` 753 B（36 表）、`init_ts_or_event_group.json` 2,312 B（9 时序组 + 1 事件组）
- `data/init_data.json` 6,835 行 / 180,955 B（52+3+28）：**全仓无任何 py 引用**，历史残留
- `k8s_metrics/` **25 个 YAML**；`description_unit.json` 100,853 B；`k8s_events.json` 6,233 B / 26 条——均与活跃树同名不同内容（旧快照）

## 坑
- 两棵树的 `migration_util.add_*` **全部无条件 `objects.create()`，无 `exists()` 判断**（实测两文件 exists 计数均为 0），幂等由调用点负责，如 `0029` 第 52 行 `if KafkaStorage.objects.filter(table_id=table_id).exists(): continue`
- `0008_import_field_descriptions.py` 用 `result_table_id.index("_")` **只替换第一个下划线**：`system_cpu_summary` → `system.cpu_summary`。实测 description_unit.json 259 条全为下划线格式，多下划线 distinct 仅 3 个，转换均正确；但形如 `custom_report_aggate.base` 的表其 seed 键会被错转成 `custom.report_aggate.base` 并落 `DoesNotExist` 静默跳过
- 同名文件（`metadata/utils/*`、`k8s_metric.py`、`init_data.json`）两树各一份，文件名 grep 会双命中，必须按路径区分
- 相关文档已整体订正：`bk-monitor-wiki/module-experts/元数据管理专题/`（agent.md 新增三张对照表，C0/C1/implementation 01-05 全部拆活跃/冻结双口径）