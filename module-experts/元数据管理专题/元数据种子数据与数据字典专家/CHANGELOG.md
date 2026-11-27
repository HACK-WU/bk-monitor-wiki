# CHANGELOG

> **专家**: 元数据种子数据与数据字典专家
> **专题**: 元数据管理专题

---

## [2026-11-26] 第二轮事实订正：活跃树口径落到契约层与模型层

### 背景
上一轮已在 agent.md 与 C1 顶部建立「两套树」总纲，但契约层 `C0` 与实现层 `04-模型` 的正文仍按冻结树六文件展开，且部分体积数字与实测不符。本轮逐条对照源码核实后订正。

### 修正
- `C0-使用总览.md`：新增「冻结树 ↔ 活跃树等价速查」表（resulttable 52→35、datasource 28→12、cluster 3→2 无 ES、label 22→17、storage 36→35、ts_or_event_group 9+1→无预置）；§1.1 改以 `init_data.json` 的 `datasource_list` 为准并说明 `data_id` 是 config 常量名、标签来自 `0028` 回填；§1.2 说明活跃树无 `bk_data_id`/`data_label`/`label` 键、`field_list` 只有 `is_dimension`、35 表全走 influxdb；§1.3 说明 `tag` 是迁移推导而非种子字段；§1.6 标签来源改为 `0025`（17 条）+`0028`；§1.7 集群来源改为 `cluster_list`（2 条，写库时 domain/port 清零），Kafka 存储由 `0029` 补建；§1.8 时序组/事件组改为运行时与零散迁移创建；§1.9 BKCI 指标组由 8 组补为实测 9 组（补 `env`）
- `C1-能力契约.md`：§1.4 / §1.5 / §1.6 / §1.7 各补「活跃树等价」说明，避免只读冻结树结论
- `implementation/04-模型.md`：开头把两套树警告升级为带等价映射表的章节，并补数字口径提示；§1 补 datasource 键名映射；§2 补 resulttable 三处键差异；§3 补 tag 推导规则；§4 补活跃树 17 条 Label 的实际分布；§6 重测 27 个 YAML 体积并补齐缺失的 `gpu.yaml` / `pod_memory.yaml` 两行（原表 25 行与标题「27 个」自相矛盾）；§8 补 `env` 指标组与消费方；§9 补 `0029` 全量补建 Kafka 存储；§10 补活跃树 2 条集群；§11 补活跃树无预置分组及实际创建点
- `implementation/03-数据流转.md`：修复 §6.2 Mermaid 序列图中一行缺失缩进导致的渲染断裂；§6.2 图表来源改指活跃树 `bkmonitor/utils/k8s_metric.py`；§6.1 标题标注为冻结树链路
- 元数据核心模型专家：`result_table.py` 体积实测 162 KB（165,916 B / 3801 行），原文 139 KB 系与 `constants.py` 串值，已在父专家 `agent.md` 两处、结果表管理子专家 `agent.md` 一处、专题 `INDEX.md` 一处订正

### 实测依据
- 活跃树 `data/`：`init_data.json` 2198 行 / 54,310 B（35 + 2 + 12）、`description_unit.json` 2686 行 / 101,773 B（259 条）、`description_append.json` 177 行 / 5,155 B、`heartbeat_data.json` 3,481 B、`k8s_events.json` 391 行 / 8,209 B（26 条）、`bkci_data.json` 231 行 / 7,554 B（9 组）、`k8s_metrics/` 27 个 YAML
- 冻结树 `data/`：`init_data.json` 6835 行 / 180,955 B（52 + 3 + 28）、`init_datasource.json` 491 行 / 11,508 B（28 条）、`init_resulttable.json` 8541 行 / 213,836 B（52 条）、`init_label.json` 199 行 / 4,372 B（22 条）、`init_storage.json` 39 行 / 753 B（36 表）、`init_ts_or_event_group.json` 84 行 / 2,312 B（9 + 1）、`description_unit.json` 2686 行 / 100,853 B、`k8s_events.json` 6,233 B、`k8s_metrics/` 25 个 YAML
- 迁移：`0002_create_initial_metadata.py` 238 行只读 `init_data.json`；`0025` 17 条 `Lable.objects.create`；`0028` 全表 update + 1100000/1100001/1100002 改 `bk_event`；`0029` 遍历 `result_table_list` 补 Kafka 存储并 skip 已存在项；`0008` / `0048` 用 `"./metadata/data/..."` 相对路径读 JSON
- 活跃树 `metadata/` 下无 `constants/` 包（仅 `models/constants.py`，139.6 KiB / 3950 行），`k8s_metric.py` 位于 `bkmonitor/bkmonitor/utils/`（53 行）

---

## [2026-11-26] 事实订正：区分活跃树 / 冻结树

### 背景
复核发现本专家多处文档把冻结树（`bk-monitor-base/src/bk_monitor_base/metadata/`，app label = `old_metadata`）的数据文件与迁移入口，当成运行时生效的那一份来写。实际上 `bkmonitor/settings.py` 约 121-128 行以 `if app != "bk_monitor_base.metadata"` 把它从 `INSTALLED_APPS` 剔除，运行时生效的是活跃树 `bkmonitor/metadata/`（app label = `metadata`）。

### 修正
- `agent.md`：新增 2.1 活跃树 / 2.2 冻结树 / 2.3 双侧同名文件对照三张表，体积全部换成实测值；标注 `metadata/utils/` 15 个 py 中**不含** `k8s_metric.py`（该文件在 `bkmonitor/bkmonitor/utils/`）
- `C0-使用总览.md`：1.5 节 K8s YAML 数量按活跃树订正为 **27**（冻结树 25，少 `gpu.yaml`、`pod_memory.yaml`）
- `C1-能力契约.md`：顶部新增「两套 metadata 树并存」总纲；新增 §2.8 `init_data()` 活跃树契约与补充迁移分工（0008/0014/0025/0028/0029/0048）
- `implementation/01-架构.md`：引用表条目按「活跃树（生效）/ 冻结树（不生效）」重新标注；目录结构、迁移链路、加载流程全部拆成两段
- `implementation/02-实现.md`：章节头加冻结树提示；追加 §8.1-B「活跃树真实加载路径」
- `implementation/03-数据流转.md`：追加 §2.4「活跃树真实流转」；K8s 指标遍历口径改为 27 个 YAML
- `implementation/04-模型.md`：§6 K8s YAML 口径 27/25
- `implementation/05-接口.md`：§一 加两棵树提示；§2.1 数据源行标注 27/25
- `implementation/02-实现.md` §6 设计维度订正：`result_table_id` 转换只替换**第一个**下划线（`index("_")`），不是「假设只有一个下划线」；实测 `description_unit.json` 259 条全为下划线格式、多下划线 distinct 取值仅 3 个，转换均正确

### 关键实测值
- 活跃树：405 个迁移 / 27 个 K8s YAML / `init_data.json` 2198 行 54310 B（与 `wc -l` 一致，末行无换行时 python 逐行迭代得 2199 行）/ `resources` 11 py / `service` 16 py / `utils` 15 py / `models/bcs` 4 文件
- 冻结树：6 个迁移 / 25 个 K8s YAML / `0001_initial.py` 117352 B / `0002_initial_data.py` 7445 B / `init_data.json` 180955 B / `init_resulttable.json` 213836 B（52 条）/ `init_datasource.json` 11508 B（28 条）/ `init_label.json` 4372 B（22 条）/ `init_storage.json` 753 B（36 表）/ `init_ts_or_event_group.json` 2312 B（9 时序组 + 1 事件组）

---

## [2026-07-29] 初始创建

### 新增
- 创建专家目录 `.module-experts/元数据管理专题/元数据种子数据与数据字典专家/`
- 创建 `agent.md` — 专家名片，含覆盖文件清单、无子专家声明、与其他专家关系、使用指南
- 创建 `C0-使用总览.md` — 契约层黑盒使用文档：能力清单（数据源注册/结果表注册/字段定义/指标描述与单位/K8s指标事件/标签分类/存储路由/时序组事件组/BKCI数据）、能力边界、已知问题与常见坑
- 创建 `C1-能力契约.md` — 契约层 API 契约：11 个种子数据文件的结构契约（JSON schema 级描述）、8 个加载函数的契约、UnifyQuery 对接契约、依赖关系
- 创建 `implementation/01-架构.md` — 实现层架构：种子数据目录结构、三层映射架构、加载机制架构（Migration vs 运行时）、UnifyQuery 对接架构、2 个 Mermaid 架构图
- 创建 `implementation/02-实现.md` — 实现层实现细节：5 个加载函数实现、result_table_id 格式转换、K8s 全局缓存机制、关键代码路径
- 创建 `implementation/03-数据流转.md` — 实现层数据流转：JSON→Model→DB→UnifyQuery 全链路、2 个 Mermaid 序列图
- 创建 `implementation/04-模型.md` — 实现层数据模型：12 种种子数据文件的数据结构详解、tag 角色分类、label 三级分类体系、K8s YAML 结构
- 创建 `implementation/05-接口.md` — 实现层接口：7 个 Migration 加载函数接口、2 个 K8s 加载函数接口、3 个调用方关系
- 创建 `CHANGELOG.md` — 本文件

### 覆盖范围
- 种子数据文件：`init_datasource.json`, `init_resulttable.json`, `init_data.json`, `description_unit.json`, `init_label.json`, `init_storage.json`, `init_cluster_info.json`, `init_ts_or_event_group.json`, `k8s_metrics/*.yaml` (25个), `k8s_events.json`, `bkci_data.json`, `metadata_resulttablefield.txt`
  - 2026-11-26 补注：上述 25 个 YAML 属冻结树；活跃树同名目录为 27 个，且不含 `init_datasource.json`、`init_resulttable.json`、`init_label.json`、`init_storage.json`、`init_ts_or_event_group.json`（这些在活跃树里合入 `init_data.json` 或改为迁移硬编码）
- 加载机制：`0002_initial_data.py`, `0002_create_initial_metadata.py`, `0008_import_field_descriptions.py`, `k8s_metric.py` (2份)
- 消费方：`resources/resources.py`, `cmdb.py`, `metric_list_cache.py`, `check_k8s_metrics.py`
