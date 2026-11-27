---
groupPath: 工具库
relation: ki 记忆检索 skill 入口与工具清单
exportedAt: "2026-11-25T12:31:00.746Z"
---
【工具库｜ki 记忆检索入口】
- 入口 skill：`ki-memories`（用户级 `~/.codebuddy/skills/ki-memories`），是 ki 知识库查询/写入的唯一 skill 入口；`ki-search` skill 已于 2026-11-25 前下线，目录不存在，不要再引用。
- MCP 工具名全部不变，调用方式无需调整：`ki_recall`（任务画像预取该读哪几篇）、`ki_search`（关键词取片段，支持 mode=fulltext 不消耗 embedding）、`ki_ask`（单库综合结论，需模型）、`ki_get_module_info`（已知 group+relation 读全文，批量 ≤10）、`ki_group_list`（目录树 hot/warm/cold/full）、`ki_view_list`（跨库视图）、`ki_sync_relation` / `ki_bulk_sync_relation`（写入）。
- 相关但不同职责的 skill：`task-recall`（开工预取流程）、`ki-upload`（本机成篇文档上传/挂事件）、`ki-client`（取图字节、取正文、部署图集）、`agents-md-init`（AGENTS.md 结构维护）。
- 实测口径（2026-11-25）：`ki_search(scope=monitor-memory)` 正常返回命中；`~/.codebuddy/mcp.json` 中 `ki` 走 HTTP `http://127.0.0.1:7433/mcp`，`ki111` 已 disabled。
- 检索触发词：ki-search 下线, ki-memories, 记忆入口, ki_search, ki_recall, MCP 工具清单