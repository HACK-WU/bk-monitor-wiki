# 探针台账 — Issue 列表勾选 / 合并后重载

- 对象：Issue 列表页（告警中心 → Issues），勾选交互 + 合并成功后重载链路
- 目录：`.perf/issue-list-merge-split-20261207/probes/`
- 环境：本机 Node v22.19.0 + Chromium 1208（Playwright headless）；依赖版本对齐仓库实际安装：vue 3.5.30 / tdesign-vue-next 1.18.6 / echarts 5.6.0 / vue-echarts 7.0.3
- 数据：全部为现场合成的趋势点（seed 由行号取模），无任何线上数据、无真实业务标识
- 边界：不做压测、不连生产、不改产品代码；插桩仅存在于探针页面内
- 复跑：`p1`/`p2`/`p5` 直接 `node`；`p3`/`p4` 需先用 esbuild 打包 `app.js → bundle.js`（命令见各目录 `run-*.mjs` 同级注释，产物未入库）

| P-ID | 假设 | 形态 | 唯一变量 | 命令 | 预期判据 | 实测结果 | 结论 | 清理 |
|---|---|---|---|---|---|---|---|---|
| P-1 | 70 个迷你趋势图 `setOption(notMerge:true)` 整图重建是重渲染主要成本 | P3 局部 benchmark（Node + echarts SSR，option 形状与 `mini-bar-chart` 等价） | 是否执行 setOption | `node probes/p1-echarts-setoption.mjs` | 重建耗时远大于空转，且随数据点数增长 | 24 点 101.02ms / 48 点 118.33ms / 168 点 190.29ms；空转基线 5.17ms | 支持 | 脚本保留，无插桩 |
| P-2 | 成本集中在 setOption，不在 option 构建；数据签名守卫可把成本降到近零 | P3 局部 benchmark，同脚本内 A/B/C 对照 | 是否跳过 setOption（数据未变） | `node probes/p2-rebuild-vs-guard.mjs` | 守卫分支 ≪ 重建分支 | 24 点：重建 88.07ms、只构建 0.22ms、守卫 0.36ms；168 点：178.02 / 1.01 / 2.29ms | 支持 | 同上 |
| P-3 | 在表格结构里，勾选一次的同步 JS 主要由图表重建贡献 | P3 浏览器内复刻（纯 table 70 行 × 11 列） | 有无签名守卫 / 图表是否参与重渲染 | 打包 `p3/app.js` 后 `node probes/p3/run-p3b.mjs` | 守卫后降幅 > 50%，并接近「图表不参与」对照 | 24 点：现状 69.3ms / 守卫 3.8ms / 图表不参与 0.2ms；168 点：159.5 / 5.8 / 0.2ms | 支持 | 无 |
| P-4 | 换真实 tdesign `PrimaryTable` + 真实 echarts 实例后结论不变 | P3 浏览器内复刻（真实组件、真实实例、真实列定义形状） | 有无签名守卫 / 趋势点数 | 打包 `p4/app.js` 后 `node probes/p4/run-p4.mjs` | 现状明显高于守卫，守卫接近纯行渲染下界 | 24 点：现状 72.7ms → 守卫 17.0ms；168 点：87.8ms → 18.3ms；每次勾选固定 1540 次 cell 渲染、140 次趋势单元渲染 | 支持（主证据） | 无 |
| P-5 | 只改 `updateOptions`（notMerge:false）就能省掉整图重建 | P3 局部 benchmark，同脚本 A/B | setOption 的 notMerge 取值 | `node probes/p5-notmerge-vs-merge.mjs` | notMerge:false 应明显更快 | 24 点：true 77.98ms / false 73.84ms；168 点：149.97 / 150.63ms；空转 3.37 / 4.45ms | **证伪**：必须避免调用 setOption，改 updateOptions 无效 | 无 |
| P-6 | 「行渲染」本身已是主要成本 | P4 同页面，稳定 `rowClassName`（字符串常量替代函数） | rowClassName 形态 | `node probes/p4/run-p4.mjs`（mode F） | 若 cell 渲染减半能带来明显耗时下降则成立 | cell 渲染 1540 → 770 次/点击，耗时 17.1ms（对比守卫模式 17.0ms） | **证伪**：行渲染不是主因，不值得为它改表格结构 | 无 |
| P-7 | 「图表彻底不参与重渲染」还能再省多少 | P4 同页面，切非受控选中（去掉 selectedRowKeys） | 选中态是否受控 | 同上（mode D/E） | — | **未收敛**：切非受控后表格 tbody 渲染为空（rows=0），取不到有效样本 | 未收敛，未采信 | 分支保留在 `p4/app.js` |
| P-8 | 日志逐批回填会反向触发趋势图重建（重载后半段的持续卡顿） | P3 浏览器内复刻：写 10 行 `log_content` / `log_content_loaded` 后统计 cell / trend 渲染次数 | 是否写入行内字段 | `node probes/p4/check-h8b.mjs` | delta > 0 才成立 | cell delta = 0、trend delta = 0，行文本也未刷新 | **证伪**，不写入结论 | 无 |
| P-9 | `watch(ref<Array>)` 默认是否深监听（决定回填是否被误判为「data 变了」） | P3 Node 脚本，赋值数组 vs 写嵌套字段分别计数 | 写入层级 | `node probes/p9-watch-semantics.mjs` | 嵌套写入不应触发 | 赋值触发 1 次；嵌套写入后仍 1 次 | 默认非 deep，仅顶层数组被替换才触发 | 无 |

## 结论外推边界

- 全部在「复刻页面」测得，不是线上页面。真实页面还叠加 tippy / ellipsis 事件委托、骨架动画、`highlightedRowIds`、固定列等，绝对毫秒不能直接搬到生产。
- 依据探针升级规则：P-1～P-4 支持的是**机理**（重渲染 → 每个迷你图整图重建），可标 🟡 静态可证 + 探针支持；生产实测耗时仍需按报告第七章补打点。
- P-5、P-6 为证伪结论，P-7 为未收敛结论，均按要求保留记录，不用于任何收益计算。

`_probe_import.py` / `core.4190611` 等仓库根目录既有文件与本轮无关，未触碰。
