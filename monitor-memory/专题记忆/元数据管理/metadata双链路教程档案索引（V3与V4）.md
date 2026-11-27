---
groupPath: 专题记忆/元数据管理
relation: metadata双链路教程档案索引（V3与V4）
exportedAt: "2026-11-27T04:23:59.880Z"
---
【专题记忆｜元数据管理】metadata 双链路教程档案索引（2026-11-27 落盘，未提交）

- 档案位置：`.teach/metadata/sub-modules/datalink-v3/` 与 `.teach/metadata/sub-modules/datalink-v4/`（`.teach` 软链到 `bk-monitor-wiki/teach/`）。每篇 8 份产物：00-能力大纲 / 00-评审清单 / 01-代码wiki / 02-正确性核对 / 03-功能推演 / 04-应用场景 / 05-数据流 / 06-最终文档，`assets/intuition-overview.svg` 为直觉主图。
- 走的是 module-teach 精简路径（大模块拆分）：Phase 1/2/3/7 必做，Phase 4–6 只对核心链路补做，两篇均已补齐。
- V3 篇一句话：编号（data_id）+ 说明书（Consul KV）解耦，Transfer 照说明书搬。核对 16 条 + 2 条修正（TRANSFER_STORAGE_LIST 只表达 Transfer 的写入能力、不包含 VM；get_transfer_storage_conf 的四处 continue 与另两处 return 语义不同）。
- V4 篇一句话：声明（DataLink）→ 计算平台建设 → 本地 BkBaseResultTable 对账。核对 27 条 + 3 条修正（apply_data_link 区间订正为 3074-3274；DataLinkKind 19 / DataLinkResourceStatus 8 / DataLinkNameScene 10；版本字面量内部大写 V3 V4、对外接口小写 v3 v4）。
- 复用建议：讲「谁搬数据」边界时直接引两篇第 6 章数据流图；讲灰度开关三层组合引 V4 第 4 章设计意图与第 5 章风险表。