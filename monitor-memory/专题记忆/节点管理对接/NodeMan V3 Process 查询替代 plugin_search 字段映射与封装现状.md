---
groupPath: 专题记忆/节点管理对接
relation: NodeMan V3 Process 查询替代 plugin_search 字段映射与封装现状
exportedAt: "2026-11-03T07:08:32.068Z"
---
【专题记忆｜节点管理对接】

## 前提事实：plugin_status 是存在且为空数组（2026-11-03 核实）

节点管理 2.0 `plugin_search` 对主机返回的 `plugin_status` 是**存在且为空数组 `[]`**——不是仅 `version` 缺失，也不是键缺失。主机级字段（`status`、`inner_ip`、`inner_ipv6`、`bk_cloud_id`、`setup_path`、`total`）仍有值；`list[].version` 是 GSE Agent 版本，不是插件版本。

**关键推论**：因为键存在，`plugin["plugin_status"]` 取到 `[]` 而非 `KeyError`，**没有任何一处会抛异常**，全部是静默降级或行为改变。CI/类型检查/单测均不报警，只能靠构造数据场景发现失效。

受影响面按「是否消费 `plugin_status`」计，不是按「是否读 version」：**12 处**（11 处读 version，1 处 D1 只读 name；读 status 的 4 处为 B2/C2/F1/F2）。只读主机级 `setup_path` 的 E1、E2 不受影响。

## 结论：plugin_search 的 3.0 对等接口是 `api/v3/process/list`

NodeMan 2.0 `plugin_search` 返回的 `plugin_status[]` 是「主机内嵌插件数组」，3.0 对应能力落在**进程粒度**，唯一对等接口是 `POST api/v3/process/list`。

契约权威来源：`ai-docs/saas-backend-datalink/bk-monitor/docs/产品能力/节点管理对接/NodeMan-V3查询接口字段契约.md` 第 7.2 节（Process），领域模型见同文档第 3 节 `#### Process`。**ai-docs 只读，禁止写入。**

## 字段映射（不能按字段直译，结构全变）

| 2.0 `plugin_search` | 3.0 `process/list` | 说明 |
|---|---|---|
| `list` | `items` | 顶层容器也改名 |
| `plugin_status[].name` | `plugin_name` | 提升为顶层字段，可直接下推为查询条件 |
| `plugin_status[].version` | `process_info.version` | 11 处读版本的位置都依赖 |
| `plugin_status[].status` | `process_info.status` | |
| `setup_path`（主机级） | `process_identity.setup_path` | 见下方纠错 |
| `bk_host_id` | `bk_host_id` | 同名 |
| `inner_ip`/`inner_ipv6`/`bk_cloud_id` | **无对等字段** | 见下方「Process 不返回主机 IP」 |

`Process` 完整结构：主键归属（`tenant_id/bk_host_id/bk_biz_id/plugin_name/plugin_pkg_name/plugin_group/generation`）+ `platform{os_type,cpu_arch}` + `process_info{pid,version,agent_id,auto_start,status}` + `process_identity{name,setup_path,pid_path,config_path,log_path,user}` + `process_controller{start_cmd,stop_cmd,restart_cmd,reload_cmd,kill_cmd,version_cmd,health_cmd}` + `process_resource` + `process_monitor_policy`。

## Process 不返回主机 IP（迁移最大隐性成本）

Process 只有 `bk_host_id` 等归属字段，**没有** `inner_ip`、`inner_ipv6`、`bk_cloud_id`。F1 的 `HOST_PLUGIN_FIELDS` 15 项（`nodeman.py:85-101`）中这三项需额外 join。凡是需 IP 拼 `ip|cloud_id` 键或拼展示的，必须额外查一次 `api/v3/topo/host/list`（monitor 侧 `ListHostsResource`、底座侧 `ListHosts`）。V3 主机侧字段名是 `bk_networkarea_id`、`bk_host_innerip_list[]`、`bk_host_innerip_v6_list[]`，与 V2 的 `bk_cloud_id`、`inner_ip` 不同名。

## generation 取代规则：本次迁移唯一的语义真空

V2 的 `plugin_status` 有权威语义「`source_type=default` 且 `is_latest=true` 的主机当前进程版本」。V3 Process 既无 `is_latest` 也无 `source_type`，同插件同主机可多代并存，取哪代必须调用方自己定义。不先定死，各处会各写一套（2.0 时代已存在 A1 取 max、B1/C1/D2 取 `[0]` 的分歧）。推荐规则：运行态代优先（`process_info.status`），同类取 `generation` 最大；无运行态代时取 generation 最大的一代用于「已安装未运行」展示。

注意 `max(version)` 与 generation 定代语义不同：版本号高不等于当前生效，迁移后不应再用 max 兜底。

**易错点：不要误引底座实现**。底座 `infras/nodeman_control/v3.py:256-281` 里的 `node_generation` 是**主机侧平台分组维度**（按 generation + os_type + arch 分组查发布包），是主机 Agent 代次；Process 的 `generation` 是插件实例代次。同名但不同物，直接照搬会错。

**D1 例外**：D1 只判插件存不存在，不适用取代规则。若套用「运行态优先」，会把「装了但停了」判成未安装，导致批量停止永远停不掉。能力层需把 `versions()` 与 `present()` 分成两个方法，`present()` 语义是「存在任一 generation」。另外 D1 从「空数组=未知」变为「明确进程记录」实际是一次**修复**而非平滑迁移，PR 描述需显式说明，避免被当成行为回归。

## 12 处消费点按迁移难度分三档

- **第 1 档 纯插件维度（5 处）**：A1 `task_manager.py`、A3/A4 `auto_deploy_proxy.py`（语义等价双副本，必须成对改）、C1 `admin/uptime_check.py`、D1 `data_migrate/bk_collector.py`
- **第 2 档 需 join 主机信息（3-4 处）**：A2 `toolkit.py`（要 IP 填 invalid_host）、B1 `uptime_check/views.py`（要 bk_host_id + ip|cloud_id 双键）、C2 `bklog/tasks.py`（同函数还要 setup_path 硬门槛 + os_type）、D2 `bklog/host.py`（**不迁**）
- **第 3 档 对外契约（2 处）**：F1 `bkm_cli/platform_catalog/nodeman.py`、F2 `bklog/platform_source.py`。两者是**同一个对外 operation id `search_host_plugin_status` 的两处独立实现**，必须同批改否则同名能力结构不一致。F2 易被误判成「原样透传」，实际是 `_pick(plugin, name/status/version/host_id)` 的逐字段白名单投影；但 F2 只有 `host.get(..., [])`，**缺 F1 那种 `isinstance(..., list)` 守卫**，所以 F1 更防御。下游 `bklog/collector_evidence.py:166` 通过 `_platform_probe` 二次消费，会传导到日志巡检证据。

## 两处不宜按现有语义迁移

- **D2**：`bklog/apps/log_databus/handlers/collector/host.py:1367-1372` 同文件 V3 分支注释已明确否定——「V3 下不查 plugin_search：那是进程粒度的插件状态，同机多采集项共用一个 bkunifylogbeat 进程，拿它当采集项状态正是 BKL-4 明确要消除的口径错误」。放迁会把错误口径固化，应随 V3 切 `CollectorStatusReader`。
- **B2**：`kernel_api/rpc/functions/admin/config_delivery.py:532-537` 把空数组翻译成 `collector_installed=False` + `not_installed`，把「不知道」写成「没有」。前置缺陷，应先三态化（installed/not_installed/unknown）再迁。

## 改造三层：封装 → 统一适配层 → 逐处替换

1. **补封装**：monitor 侧 `bkmonitor/api/node_man_v3/default.py` 与底座侧 `bk-monitor-base/.../nodeman/v3.py` 均无 `process/list`，需补 `ListProcessesResource` / `ListProcesses`（monitor 侧 APIResource 子类按类名去 Resource 后缀自动实例化，无需手动注册）
2. **统一适配层**：`PluginVersions.versions()` + `PluginPresence.present()` 两个契约，取代规则/IP join/分页只定义一次；V2 实现必须保留「未知」态，不能把空数组译成「无记录」
3. **逐处替换**：A1 的 `_check_beat_version` 签名从「接收 `plugin_status` 数组」收窄为「接收单版本串」

分页两条硬约束（源自 bklog `status.py` 实盘经验）：`limit` 必须落在 `(0,500]` 且必填，传错不报错而是静默忽略、`offset` 恒为 0 导致永远停在第一页；`total` 受顶层 `only_count` 控制，不能当翻页边界，终止条件用「本页条数不足 limit」。

## 纠错：报告曾误判 setup_path 无等价物

排查报告第 10 节第 2 条称「`setup_path` 3.0 侧无现成等价物」，**该判断不成立**：契约已明确位于 `process_identity.setup_path`。E1/E2/C2 可直接按此迁移。但契约另有约束：Process 返回路径与控制命令，**不适合作为默认的低权限取证投影**，F1/F2 投影白名单需重做。

**顺带收益**：C2 的 setup_path 可同时从 `process/list` 响应的 `process_identity.setup_path` 取，不必额外查主机接口。

## 配套接口职责不能混用

- `api/v3/plugin/list`：查插件定义，只返回 `name/group/pkg_name/visible_biz_ids`，**没有主机维度运行版本**
- `api/v3/package/release/plugin/list`：查已发布插件包，用于把 `latest` 解析成具体版本号
- `api/v3/process/list`：主机上的真实进程实例，`version` 在这里

## 现有封装可参照

只有 bklog 侧已落地：`bklog/apps/api/modules/bk_node_v3.py` 的 `list_processes`、`bklog/apps/log_databus/nodeman_v3/status.py` 的 `fetch_process_status()`（含 `iter_paged` 分页与「结果重复即报错」的完整性校验）。

## 三处协议差异

1. **协议格式全变**：code/data 协议，请求 `page: {offset, limit}` + `exact_include_conditions`，响应 `data.items`，错误看 `code != 0`
2. **查询方向反转**：从「主机+数组遍历找 `name`」变为「`plugin_name` 下推直接取进程」
3. **多出 generation 维度**：既是新增复杂度，也是统一取版本口径的机会

## Process 过滤字段

exact：`bk_host_id`、`bk_biz_id`、`plugin_group`、`generation`、`platform_os`、`platform_arch`、`status`、`agent_id`、`version`、`plugin_name`、`plugin_pkg_name`；fuzzy：`name`（对应插件名）、`plugin_pkg_name`。

## 使用面背景

2.0 `plugin_search` 全仓共 14 处生产调用 + 4 处封装，前端 0 处直连。12 处消费 `plugin_status`：A1/A2/A3/A4/B1/B2/C1/C2/D2/F1/F2 读 version，D1 只读 name。E1/E2 只读主机级 `setup_path`。另注意 `include_plugin_status` 是日志侧 API 查询开关（不是字段消费），`log_collection_status.py` 已传 False 走不查旁路；`k8s.py` 的同名方法只处理容器配置不查插件。

## 验收要点

12 处无一处抛异常，所以 CI 全绿不代表功能正常。至少构造四个场景：`items` 空（A1 落 `UNKNOWN` 放行、A2 全主机进 `invalid_host`、A3/A4 不误判重装、D1 仍能正确识别已安装主机）、目标插件无进程记录（B1 留空+warning、C1 留空无 warning、C2 落 warning 而非 failed、B2 落 unknown 而非 not_installed）、同主机同插件两个 generation 且运行态在旧代（`max(version)` 与 generation 定代会得出不同结果）、D1 专项（插件存在但 status 非 RUNNING 时 `present()` 必须返回 True）。

最易回归的点：构造「插件装着但 `plugin_status` 为空」的主机（某些安装方式天然如此），验证判定为「未知」而非「未安装」。