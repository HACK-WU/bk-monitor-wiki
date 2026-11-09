---
groupPath: 错误库/节点管理对接
relation: plugin_search 的 plugin_status 空字段影响面与误判点
exportedAt: "2026-11-03T07:07:50.141Z"
---
【错误库｜plugin_search 的 plugin_status 为空数组】

## 现象

节点管理 2.0 `plugin_search`（`api/plugin/search/`）对主机返回的 `plugin_status` 是**存在且为空数组 `[]`**——不是仅 `version` 子字段缺失，也**不是整个键缺失**。主机级字段（`status`、`inner_ip`、`inner_ipv6`、`bk_cloud_id`、`setup_path`、`total`、`version`（GSE Agent 版）等）仍然正常有值。

**确认时间**：2026-11-03。原始返回证据：`review/debug-report-2026-10-26-uptime-check-version-check.md` 第 158 行（其余 20 个字段齐备、`total=1` 正常，唯独 `plugin_status: []`）。

## 最重要的一条：没有任何一处会抛异常

因为是「键存在 + 空数组」，`plugin["plugin_status"]` 取到 `[]` 而非 `KeyError`。**12 处消费点全部是静默降级或行为改变，无一处抛出异常。** 由此推论：CI、类型检查、单元测试、静态扫描都不会报警，必须靠构造数据场景才能发现失效。

（若上游某天改为「不返回该键」，则 A2 `toolkit.py:548`、B1 `uptime_check/views.py:330/348`、D2 `bklog/host.py:1313` 三处会抛 `KeyError`——这是潜在风险，非当前事实。）

## 影响面（判定标准：是否消费 plugin_status，共 12 处）

不看「是否读 version」，只看「是否消费 `plugin_status`」：11 处读 version，1 处（D1）只读 name。读 status 的是 4 处（B2/C2/F1/F2）。

按后果分档：

- **行为改变（写操作失效）**：D1 `bk_collector.py:2263` 全部主机判「未安装 bk-collector」致批量停止变空操作，对外报错原因错误
- **行为改变（误报未安装）**：B2 `config_delivery.py:519` 空数组被译成 `collector_installed=False` + `not_installed`（注意：不是留空，而是明确显示「未安装」）
- **行为改变（功能全拦）**：A2 `toolkit.py:548` 主机全进 `invalid_host`，进程采集完全无法下发
- **行为改变（反复重装）**：A3/A4 `auto_deploy_proxy.py` 当前版本视为空，每次判需重装，永久循环下发
- **行为改变（看板变色）**：C2 `bklog/tasks.py:189` 所有主机巡检 success→warning
- **静默降级（放行+warning）**：A1 `task_manager.py:78/216` 落 UNKNOWN 放行
- **静默降级（留空+日志噪音）**：B1 `uptime_check/views.py:330` 版本列留空，每台主机一条 warning
- **静默降级（留空、无 warning）**：C1 `admin/uptime_check.py:410`
- **静默降级（留空）**：D2 `bklog/host.py:1313` 两列为 None
- **静默降级（投影空）**：F1 `bkm_cli/nodeman.py:282`、F2 `platform_source.py:527` 对外投影为 `[]`
- **不受影响**：E1 `job/__init__.py:157`、E2 `uptime_check/collector.py:620`——只读主机级 `setup_path`

## 易犯的判断错误

1. **「字段为空」不等于「键缺失」**。若误判为键缺失，就会得出「直接下标会抛 KeyError」的错误结论（v2 报告犯过此错，把 A2/B1/D2 归为抛异常）。写文档或评估风险时必须先确认线上原始返回。
2. **按「读不读 version」划范围会漏**。D1 只读 `plugin_status[].name` 判存在性，不读 version，但数组为空时同样失效，且后果是写操作静默失效（批量停止假装成功）。
3. **别把 F2 当成原样透传**。`bklog/apps/log_admin_resource/handlers/platform_source.py:527` 的 `_project_host_plugin_status` 是 `_pick(plugin, "name", "status", "version", "host_id")` 逐字段白名单投影，下游 `bklog/collector_evidence.py:166` 会二次消费并传导到日志巡检证据。
4. **F1 比 F2 更防御，不要写反**。F1（`bkm_cli/nodeman.py:292`）有 `isinstance(plugin_statuses, list)` 守卫；F2（`platform_source.py:536`）只有 `host.get("plugin_status", [])`，能兜键缺失但兜不住非列表类型。
5. **`include_plugin_status` 不是字段消费**。它只是日志侧 API 的查询开关（`log_databus/serializers.py:670`、`log_search/default.py:639`），`kernel_api/resource/log_collection_status.py:236` 已传 `False` 走不查旁路。另外 `k8s.py:195` 的同名方法只处理容器配置，从不查插件。
6. **`setup_path` 不受影响**。它在 `list[]` 主机对象上与 `plugin_status` 同级。C2 同函数里两者都用，但 `setup_path` 硬门槛先执行且能通过，所以 C2 落 warning 而非 failed。

## 空数组的语义：是「无法判定」，不是「未安装」

按 debug 报告 216-239 行：`plugin_status` 是「节点管理为该主机创建过哪些插件实例」的登记列表，某些安装方式的机器从未产生 `plugin_instance` 记录，空数组是它的稳定状态而进程可能正常跑着。因此正确解读是「不知道」，不是「没有」。

这直接影响迁移：V2 适配层不能把空数组翻译成「无记录」，必须保留「未知」态；B2 现在把未知译成 `not_installed` 本身就是缺陷语义，直接迁会固化。

## 迁移方向

唯一对等接口是 V3 `POST api/v3/process/list`（进程粒度）。字段映射、generation 取代规则、封装现状见同 scope `专题记忆/节点管理对接` → `NodeMan V3 Process 查询替代 plugin_search 字段映射与封装现状`。

两处不宜按现有语义迁移：D2（同文件 V3 分支注释已明确否定「拿进程粒度当采集项状态」这一口径）、B2（先把未知/未安装三态化再迁）。

## 关联文档

- 使用面盘点（v3 口径）：`review/plugin-status-usage-report.md`
- 迁移方案（v3）：`review/plugin-status-migration-plan.md`
- 原始排查：`review/plugin-search-usage-audit-20261029.md`
- 早期单点故障复盘：`review/debug-report-2026-10-26-uptime-check-version-check.md`（拨测版本校验因 `plugin_status: []` 误报「版本过低」）