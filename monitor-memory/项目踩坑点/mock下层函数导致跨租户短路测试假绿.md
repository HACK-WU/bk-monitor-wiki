---
groupPath: 项目踩坑点
relation: mock下层函数导致跨租户短路测试假绿
exportedAt: "2026-11-18T11:47:44.310Z"
---
# mock 下层函数导致跨租户短路测试假绿

## 结论
预取函数 `prefetch_receiver_display_mappings` 的「上游故障后跳过剩余租户」逻辑，若测试把下层 `batch_get_user_display_names` 整个 mock 掉，会**假绿**，真实路径下该短路从未生效。

## 根因
`batch_get_user_display_names` 内部自带 try/except 并 `break`，**异常在上层函数内部就被吞掉**，不会冒泡。外层预取函数再写 `except ... if _is_upstream_unavailable_error(error)` 永远进不去。测试 mock 下层函数时直接 `raise`，反而绕过了「异常被吞」这一真实路径，于是断言通过而生产不生效。

## 正确做法
1. **mock 要打在会抛异常的那一层**：测试 mock `core.drf_resource.api.bk_login.batch_query_user_display_info`，让真实的下层函数去吞异常，才能验证上层是否真能感知。
2. **吞异常的函数要提供状态出参**：给 `batch_get_user_display_names` 加 `upstream_state: dict[str, bool] | None` 可选出参，捕获上游不可用时写 `upstream_state["unavailable"] = True`，调用方据此跳过后续调用。返回值契约不变，对既有 4 个调用方零影响。
3. **必须做变异验证**：移除状态写入后重跑，断言应失败；否则无法证明测试锁住了行为。

## 同类信号（见到即警惕）
- 被测函数返回 dict 且「失败时返回原值映射」→ 失败与成功在返回值上不可区分，必须额外通道传递状态。
- 断言只检查返回值内容、不检查调用次数 → 短路/缓存/批量优化类改动全部测不出。

## 证据
2026-11-18 实测：mock 下层函数时三个租户全发起请求（短路失效）；改 mock API 层后仅第一个租户发起（生效）；移除状态写入后测试立即 FAILED。
