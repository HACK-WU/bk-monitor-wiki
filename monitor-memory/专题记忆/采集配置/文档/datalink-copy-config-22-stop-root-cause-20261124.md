---
groupPath: 专题记忆/采集配置/文档
relation: datalink-copy-config-22-stop-root-cause-20261124
exportedAt: "2026-11-24T07:15:25.082Z"
---
# 复制配置导致原配置停采：根因分析与修复方向

> 关联事件：#2「采集详情链路状态页采样表有数据但趋势图空白」
> 关联缺陷：TAPD `1010158081166344854`
> 结论定稿：2026-11-24
> 性质：根因定位报告（方案阶段，未修改任何产品代码）
> 前置文档：[链路状态页代码走查](datalink-link-status-code-walkthrough-20261123.md)、[趋势图无数据取证](datalink-trend-no-data-debug-20261117.md)

---

## 0. 结论先行

用户诉求是「复制配置后不应影响原配置的数据采集，趋势图照样显示数据」。

**该诉求成立，且既有事件 #2 的修复计划方向相反。** 既有计划里的 D1（采样表按 `bk_collect_config_id` 过滤）只是让采样表与趋势图「一致地空」，让页面不再展示他人数据，但完全没有恢复 22 的采集——用户会看到「双空」而不是「有数据」。

真正的原因不在监控侧的「复制」动作，而在**下发侧配置身份碰撞**：同机同插件同模板的第二份配置（26）下发后，主机上唯一的那份 `monitor_process.conf` 被 26 的 taskid 覆盖，22 从此不再被主机采集，但它的订阅记录仍在、列表仍显示正常，因此表现为「配置正常但没数据」。

---

## 1. 现象主体澄清（重要，此前多轮方向写反）

| 配置 | 角色 | 数据状态 |
|---|---|---|
| **22** | 原配置（被复制方） | **2026-11-12 10:29 后停写**，此后无新数据 |
| **26** | 22 的副本（复制产物） | 自 11-13 起接管采集，活跃至今 |

**查不出数据的是 22（原配置），不是 26。** 26 一直有数据。此前把现象主体写成「26 空白」属方向写反，本报告以此表为准。

22 与 26 共用同一张结果表 `1_bkm_ts_1578232_utx2k1sp4o3g`，18 个 metric 名 100% 重叠。

---

## 2. 「采样表有数据、趋势图全 0」的成因：两条通路本就独立

| | 趋势图 `TransferCountSeriesResource` | 采样表 `TransferLatestMsgResource` |
|---|---|---|
| 数据源 | `graph_unify_query` → unify-query → VictoriaMetrics | `api.metadata.kafka_tail(table_id, size)` |
| 过滤条件 | 按时间窗 + `bk_collect_config_id` label | 取 Kafka 队列末尾 N 条，**不看时间、不看配置** |
| 22 的表现 | 22 自 11-12 停写 → 默认窗口 now-1h / now-6h 内必然为空 | 读到的是共表活跃配置 26 的消息 → 有数据 |

**结论：采样表「有数据」是假象（显示的是 26 的消息），趋势图「全 0」是 22 真的没数据。** 两者互不矛盾，只是口径不同。

由此可直接判断：D1（给采样表加 `bk_collect_config_id` 过滤）是**必要但不足**的——它消除假象，不恢复采集。

---

## 3. clone 代码本身不碰原配置（已证实）

`CloneCollectConfigResource.perform_request`（`backend.py:679-745`）只做三件事：

- 新建 DeploymentConfig（`id=None`、`target_nodes=[]`、`subscription_id=0`）
- 新建 CollectConfig（`cache_data={}`、`last_operation=CREATE`、`operation_result=SUCCESS`）
- 返回副本 id

**完全没有触碰原配置的订阅、目标节点与参数。** 因此「复制这个动作直接让 22 停采」在监控侧代码上不成立，机制在下发侧。

---

## 4. 根因：下发侧配置身份碰撞

### 4.1 监控侧：Process 类下发是硬编码单模板

- `ProcessPluginManager.get_deploy_steps_params`（`plugin/manager/process.py:232`）
  → `self._get_bkprocessbeat_deploy_step("monitor_process.conf", {"context": collector_params})`
- `_get_bkprocessbeat_deploy_step`（`plugin/manager/base.py:518`）
  → step id 固定 `"bkmonitorbeat"`、`plugin_name="bkmonitorbeat"`、`config_templates=[{name: "monitor_process.conf"}]`

即**所有 Process 采集配置下发时用的是同一个 step id + 同一个模板名**，配置身份只在一处区分：

- `config_params["collector"]["taskid"] = str(self.collect_config.pk)`
- `labels.bk_collect_config_id`

### 4.2 节点管理侧：ProcessConfig 唯一键不含 config_id

节点管理文档原文（`NodeMan-V2-V3建模对比` / `V3部署策略升级评估` / `V3全量部署对接评估` E2）：

> ProcessConfig 唯一键只有 `name + process_name + host_id`。两个采集配置在同一主机复用同一插件和模板名时，会落到同一记录身份。「第二次下发可能覆盖前一记录；状态无法准确回写到原采集配置」。「direct API 的 `config_name[]` 还必须匹配 release 中已有的 `ConfigTemplates[].name`，监控侧不能仅通过生成唯一文件名规避碰撞」。

### 4.3 合成结论

同机同插件同模板的第二份配置（26）下发后 → 落到与 22 相同的 ProcessConfig 记录身份 → 主机上的进程采集配置被覆盖成 26 的 taskid → 数据从此只带 `bk_collect_config_id=26`。

**该推断同时解释了全部观测**：26 是 22 的 copy、22 于 copy 后停写、26 无缝接管、两者共表且 metric 名 100% 重叠、22 的 `last_operation` 仍是 CREATE 无 STOP 记录。

---

## 5. 机制时序图

![复制配置后原配置停采的机制](https://assets.with.tencent.com/knot/a74497db-e2ec-4ae9-ba37-faeec925b86b/image.png)

图示要点：clone 只清空副本的 `target_nodes` / `subscription_id`，原配置 22 不受影响；真正的问题发生在下发 26 时——「step id=bkmonitorbeat + 模板名=monitor_process.conf」的组合，在节点管理 `ProcessConfig` 唯一键（`name + process_name + host_id`，不含 config_id）下与 22 落到同一记录身份，主机唯一那份 `monitor_process.conf` 被 26 的 taskid 覆盖，此后数据只带 `bk_collect_config_id=26`。22 订阅记录仍在、列表仍显示正常，但已无新数据。

同图的文本源码版（便于后续修改）：

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant DB as 监控DB
    participant NM as 节点管理
    participant H as 主机 bkmonitorbeat

    U->>DB: 复制配置22得到26
    DB->>DB: 只新建副本 清空 target_nodes 与 subscription_id
    Note over DB: 原配置22不受影响
    U->>DB: 下发26
    DB->>NM: step id=bkmonitorbeat 模板名=monitor_process.conf taskid=26
    NM->>NM: ProcessConfig 唯一键 name+process_name+host_id 不含 config_id
    NM->>H: 期望文件 monitor_process.conf 被 26 覆盖
    Note over H: 主机上只有一份 monitor_process.conf taskid=26
    H->>H: 采集数据只带 bk_collect_config_id=26
    Note over DB,H: 22 从此无新数据 但订阅记录仍在 列表仍显示正常
```

---

## 6. 线上实测证据（2026-11-24）

用只读探针直接调用线上资源与 VictoriaMetrics 交叉验证，三组结论：

**P1 按表数 series —— 过滤生效**
cfg22 = gather_up 1 / perf 455（16 指标）/ port 32；cfg26 = 1 / 517 / 35。三表条数完全不同，说明 `result_table_id` 过滤真实生效。

**P2 负对照 —— 干净**
cfg1 × port = 0、cfg26 × 不存在的表 = 0。

**P3 直调 `TransferCountSeriesResource.perform_request` —— 决定性证据**

| 配置 | now-1h | now-6h | now-16d | now-30d |
|---|---|---|---|---|
| 26 | 60（非零） | 6 | 192 | 192 |
| 22 | 0 | 0 | 21 | 21 |

→ **26 有数据、22 无近期数据**，与「22 停采、26 接管」完全一致。22 的 21 个非零点集中在 11-11~11-12 的历史峰值。

**由此可排除的两个错误猜想**：

- 「port 表稀疏导致空图」不成立。port 表真实指标是 `alive_value`（端口探活），**每分钟上报**，now-1h 内 60 个点全非零，并不稀疏。
- 「D3（`get_metrics_json()[-1:]` 只取最后一张表）导致空白」不成立。D3 的代码事实仍成立——线上确实只查最后一张表，Process 类留下 port、丢掉 perf——但后果只是**数据量低估**（少算 perf 的 16 个进程指标），不会让图变空。

---

## 7. 修复方向（三层，从根治到兜底）

**方向 A（根治，跨团队）**
节点管理为配置实例引入稳定 `config_instance_id`，把「模板名」与「配置实例名/输出名」分离，ProcessConfig 唯一约束包含实例身份。这是 ai-docs 已列的 NodeMan E2 完成标准，V3 目前「尚未确认满足」，判为部署 P0。**监控侧无法单方修复。**

**方向 B（监控侧规避，需契约支持）**
让每份 Process 采集配置的输出文件 / 配置名唯一化（如 `monitor_process_{config_id}.conf`）并落到 conf.d。但 ai-docs 明确「不能仅通过生成唯一文件名规避碰撞」（V3 下 `config_name` 必须匹配 release 模板名），需先确认 V2 是否同样受限。

**方向 C（产品兜底，最快）**
clone 时校验「同机同插件同模板已存在生效配置」并给出显式提示，引导改 `process_name` / `match_pattern` 以避免身份重叠；同时给原配置补「已被同模板新配置接管」的状态提示。这是与代码改造解耦、可独立交付的部分。

---

## 8. 对既有修复计划的重新定位

| 项 | 新定位 |
|---|---|
| D1 采样表按 `bk_collect_config_id` 过滤 | **仍然正确但性质变了**：价值是「消除采样表显示他人数据的假象」，让页面诚实地空，不是「修好趋势图」。不能单独上线，否则用户看到「双空」更困惑，必须与方向 C 的提示文案同批交付 |
| 「同机多份采集配置并存」 | 独立的产品 / 架构需求，应单独立项，不能挤在 D1 里当 bug 修 |
| D2 `or vector(0)` / D3 `[-1:]` / D5、D6 默认窗口 | 同一主题下的**显示层**问题，与「采集存活」无关 |

---

## 9. 待验证（关键，不能用推断代替证据）

1. 主机上 `/usr/local/gse/plugins/etc/bkmonitorbeat/monitor_process.conf`（或实际输出路径）**只有一份，且其中 `taskid` 当前是 26 而非 22** —— 最直接的铁证。
2. 节点管理侧该主机的 **ProcessConfig 记录条数**：若只有 1 条，碰撞成立；若有 2 条，则不成立，需另找 22 停止原因。
3. **V2 与 V3 差异**：本环境 `ENABLE_NODEMAN_V3=False` 走 V2。V2 理论上每个 CollectConfig 一份 Subscription，隔离性优于 V3；本文碰撞机制描写源自 V3，V2 下是否同样碰撞尚未确认。
4. 22 的 `last_operation` 仍为 CREATE 无 STOP 记录，停止动作可能在节点管理侧不回写。
5. 26 的 port 表 `now-16d` 仅 192 个非零小时（若 11-13 起连续活跃应约 264），疑似存在约 3 天空档，首点时间待查。

---

## 10. 短期止血

- **只想看 22 的历史数据**：把图表时间窗放宽到 `now-30d` / `now-16d`，可查到 22 在 11-11~11-12 的历史峰值（实测 21 个非零小时）。
- **想让 22 恢复采集**：重新下发 22 会把 26 顶掉——这正是根本矛盾的体现：**同机同插件同模板只能有一份生效，二者不可兼得**。要真正解决必须走方向 A 或 B。
