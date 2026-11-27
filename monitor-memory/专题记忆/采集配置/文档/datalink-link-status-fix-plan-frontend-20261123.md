---
groupPath: 专题记忆/采集配置/文档
relation: datalink-link-status-fix-plan-frontend-20261123
exportedAt: "2026-11-23T11:49:57.895Z"
---
# 链路状态页缺陷修复方案（前端分册）

> 关联缺陷：TAPD `1010158081166344854`（采集详情「链路状态」页：采样表有数据、趋势图空白）
> 配套分册：[后端修复方案](/root/bk-monitor/review/datalink-link-status-fix-plan-backend-20261123.md)
> 总纲与评审记录：[综合报告 v2](/root/bk-monitor/review/datalink-link-status-fix-plan-20261123.md)（第七章为 v1→v2 评审处置记录，本分册不重复）
> 前置文档：[根因取证](/root/bk-monitor/review/datalink-trend-no-data-debug-20261117.md)、[代码走查](/root/bk-monitor/review/datalink-link-status-code-walkthrough-20261123.md)
> 状态：**方案阶段，未修改任何产品代码**；实施需产品/研发确认
> 日期：2026-11-23（v2 内容按前后端拆分）

---

## 一、本分册范围

本分册只覆盖**前端改动**，涉及两个组件文件加一处共享常量引用：

- [link-status.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx)（页面容器，321 行）
- [link-status-chart.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx)（图表组件，282 行）

| 缺陷 | 是否在本分册 | 批次 | 需拍板 |
|---|---|---|---|
| D6 小时图快捷选项最长仅 72h | 是 | 一（建议与后端同批上线） | 否 |
| D5 默认窗口固定且极短、无引导 | 是 | 二 | 是 |
| D8 `oneDayInMilliseconds` 命名与单位不符 | 是 | 二 | 否 |
| D9「分位数图」tooltip 文案来源 | 是（确认项） | 四 | 是（确认归属） |
| D2 空态可正常渲染 | 否，前端既有能力，零改动 | - | - |
| D1 / D3 / D7b | 否，见后端分册 | - | - |

**前端不承担空态兜底改造**：D2 修复后后端返回 `series: []`，前端 [link-status-chart.tsx:264-274](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L264-L274) 的 `this.data.length ? <BaseEchart> : <EmptyStatus />` 分支已能正常渲染空态，无需改动（已实测确认该分支存在）。

---

## 二、缺陷总表（前端部分）

| 编号 | 缺陷 | 位置 | 严重度 | 状态 |
|---|---|---|---|---|
| D5 | 默认窗口固定为分钟 `now-1h` / 小时 `now-6h`，不感知数据分布且无引导 | [link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70) | 高（放大器） | 待修，需产品拍板 |
| D6 | 小时图快捷选项硬编码 4 项，最长仅 `now-72h` | [link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192) | 中 | 待修 |
| D8 | `oneDayInMilliseconds` 实为秒值（逻辑正确，命名误导） | [link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147) | 低 | 待修 |
| D9 | 「分位数图」tooltip 文案在本仓库检索不到 | 运行时/外部注入 | 低 | 待确认 |

---

## 三、D6：小时图快捷选项（批次一）

### 3.1 现状与一处重要事实

`defaultShortcuts` 在 [link-status-chart.tsx:184-192](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L184-L192) 分两支：

```typescript
get defaultShortcuts(): DateValue[] {
  if (this.type === 'minute') return shortcuts.map(item => item.value) as DateValue[];
  return [
    ['now-3h', 'now'],
    ['now-6h', 'now'],
    ['now-24h', 'now'],
    ['now-72h', 'now'],
  ];
}
```

**分钟图并不受此限制**：它直接复用全局共享常量 `shortcuts`（[time-range/utils.ts:90-150](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L90-L150)），该常量已包含 `now-5m` / `15m` / `30m` / `1h` / `3h` / `6h` / `12h` / `24h` / `2d` / **`7d` / `30d`** / 今天 / 昨天 / 前天 / 本周 等全套选项。

因此 D6 的实际缺陷是**两支不对称**：分钟图可达 30 天，小时图硬编码只到 3 天。本次案例数据位于 11 天前，用户是通过分钟图放宽到近 16 天才看到峰值的，这正说明分钟图本来就有可见数据路径。

### 3.2 与综合报告 v2 的偏差（须纠正）

综合报告 v2 第三、六章称「批次一不含 D6 则验收拿不出可见数据路径」，并把 D6 前移到批次一的理由写成「验收必需」。**该论证与代码实测不符**：分钟图已含 `now-30d`，验收时完全可以通过分钟图切到近 30 天看到配置 22 在 11-11~11-12 的数据。

修正后的定性：

- D6 是**真实的对称性缺陷**（用户想按小时粒度看 11 天前的数据时，小时图够不到），但**不是验收阻塞项**。
- D6 仍建议与后端同批上线（改动极小、收益明确），但理由应改为「保持两支快捷项一致」而非「验收必需」。

### 3.3 改法

小时图分支追加 `now-7d` 与 `now-30d`，与分钟图对齐：

```typescript
get defaultShortcuts(): DateValue[] {
  if (this.type === 'minute') return shortcuts.map(item => item.value) as DateValue[];
  return [
    ['now-3h', 'now'],
    ['now-6h', 'now'],
    ['now-24h', 'now'],
    ['now-72h', 'now'],
    ['now-7d', 'now'],
    ['now-30d', 'now'],
  ];
}
```

**禁止改动全局 `shortcuts` 常量**：它被 6 处引用（`trace/pages/host/.../history-share-manage.tsx`、`monitor-pc/pages/home/new-home/.../recent-alarm-tab.tsx`、`recent-alarm-events.tsx`、本组件、`monitor-pc/components/temporary-share/history-share-manage.tsx`、`temporary-share.tsx`），改它会波及告警中心、临时分享等多个页面。

**渲染压力**：`now-30d` @ 60 分钟粒度约 720 点，`slimit: 500`（后端 `query_params`）限制的是 series 数（本场景只有 1 条聚合序列）而非点数，无截断风险。

### 3.4 验证

1. 小时图下拉可见 `近 7 天` / `近 30 天` 两项。
2. 选 `近 30 天`：配置 22 出现 11-11~11-12 的峰值（约 30），配置 26 出现持续数据。
3. 分钟图快捷项保持原样（应仍为全局 `shortcuts` 全套，不应减少）。

---

## 四、D5：默认窗口与空态引导（批次二，需拍板）

### 4.1 现状

[link-status.tsx:63-70](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L63-L70) 把默认窗口写死：

```typescript
minuteChartConfig: ChartConfigModel = { timeRange: ['now-1h', 'now'], data: [] };
hourChartConfig:  ChartConfigModel = { timeRange: ['now-6h', 'now'], data: [] };
```

`getChartData`（[link-status.tsx:115-126](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L115-L126)）直接把该区间转成 `start_time` / `end_time` 传后端，不做任何数据分布探测。

叠加后端 D2 的 `or vector(0)`，用户看到的是贴底 0 线，**无法区分三种情况**：从未上报 / 曾上报但当前时段停止 / 正在上报但落库延迟。

### 4.2 空态组件现状（已实测）

图表空态渲染在 [link-status-chart.tsx:274](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L274) 为 `<EmptyStatus />`，**未传 `textMap`**，因此显示默认文案「查无数据」（[empty-status.tsx:43](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/empty-status/empty-status.tsx#L43) 的 `defaultTextMap.empty`）。

`EmptyStatus` 的 `textMap` 是真实 prop（[empty-status.tsx:41-42](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/empty-status/empty-status.tsx#L41-L42)），默认值 `defaultTextMap`，`type` 默认 `'empty'`。可直接定制文案。

### 4.3 改法（推荐小改）

保持默认窗口不变，改为引导性文案：

```tsx
<EmptyStatus
  type='empty'
  textMap={{ ...defaultTextMap, empty: this.$t('当前时间范围内无数据，可尝试扩大时间范围') }}
/>
```

`defaultTextMap` 需从 [empty-status.tsx](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/empty-status/empty-status.tsx) 具名导入。

**备选（不推荐）**：默认窗口放大到分钟 24h / 小时 7d。加载慢、绝大多数正常配置不需要；「自适应探测数据分布」实现成本高且行为不可预期，不建议。

### 4.4 验收标准（须写入）

若产品接受「默认窗口保持 1h/6h + 空态引导文案」，必须写入验收标准，避免后续被当作「未修复缺陷」重复提单。默认窗口放大不在本次范围。

### 4.5 产品层面的根本问题（超出纯技术修复）

配置被复制后原配置仍留在列表且链路状态页可访问，但页面**没有任何「该配置已停止采集」提示**。叠加 D1（采样表展示其他配置数据），用户无法分辨「配置已停用」与「趋势图故障」。这是本缺陷的可用性根源，需要产品决策，非前端文案能完全覆盖。

---

## 五、D7b 的前端侧（依赖后端格式变更，本分册不改代码）

### 5.1 现状链路

采样表的「采集时间」列在 [link-status.tsx:258](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status.tsx#L258) 调用 `formatWithTimezone(row.time)`。

`formatWithTimezone`（[timezone.ts:67-89](/root/bk-monitor/bkmonitor/webpack/src/monitor-common/utils/timezone.ts#L67-L89)）的实现分支：

```typescript
if (typeof date === 'string' && date.endsWith('Z')) {
  return dayjs.utc(date).tz(timezone).format(formatString);   // 走 UTC 解析
}
if (date instanceof Date) { ... }
return dayjs(!Number.isNaN(Number(date)) ? parseTimestamp(date) : date)
  .tz(timezone).format(formatString);                          // naive 串：按浏览器本地时区解析
```

后端当前输出 `"2026-11-23 02:19:26"` 这类 naive 串，走最后一条分支：`dayjs(date)` 按**浏览器本地时区**解释，再 `.tz(目标时区)` 转换，形成二次转换。

### 5.2 结论

后端改为输出 `...Z` 结尾的 ISO 8601（后端分册第五节）后，前端**走已有的 `endsWith('Z')` 分支，零改动**。两种截图时区标记不同（`+0000` vs `+0800`）的现象也会一并消除，因为输出不再依赖浏览器时区解释。

**前置**：后端 D7b 的 4 类输入形态实测未完成前，前端不做任何适配改动。若后端最终不采用 ISO 方案，则本项转前端兜底方案（单独评估）。

---

## 六、D8：变量改名（批次二）

### 6.1 现状

[link-status-chart.tsx:140-147](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/pages/collector-config/collector-detail/components/link-status-chart.tsx#L140-L147)：

```typescript
get isDifferentDay() {
  if (this.timeRange) {
    const oneDayInMilliseconds = 24 * 60 * 60;
    const [startTime, endTime] = handleTransformToTimestamp(this.timeRange);
    return endTime - startTime > oneDayInMilliseconds;
  }
  return false;
}
```

`handleTransformToTimestamp` 经 `TimeRange.unix()` 返回**秒级**时间戳（[utils.ts:54-57](/root/bk-monitor/bkmonitor/webpack/src/monitor-pc/components/time-range/utils.ts#L54-L57)），`86400` 秒 = 1 天，**逻辑正确**。

### 6.2 改法

仅改名 `oneDayInSeconds`，不加逻辑改动。**严禁**「顺手修正」为 `24 * 60 * 60 * 1000`——那会使判断永远为 false，X 轴永久显示 `HH:mm`，长区间图的日期轴失效。

---

## 七、D9：「分位数图」tooltip 文案（批次四，确认项）

已复核：在 `bkmonitor/webpack/src` 与 `bkmonitor/packages` 全量检索「分位数图」，**零命中**。仓库内仅 metrics-manager 页面有「分位数统计」相关文案，与本页无关。

结论：该文案为运行时注入或来自外部图表库，或截图归属其他页面。**需先确认截图归属**；若确认来自本页，再查运行时注入来源（图表插件、后端下发的 alias 等）。本项不影响主链路结论。

---

## 八、回归清单（前端）

1. 小时图下拉出现 `近 7 天` / `近 30 天`；分钟图快捷项不减少（D6）。
2. 后端 D2 生效后，无数据配置渲染 `EmptyStatus` 而非贴底 0 线（D2 联调）。
3. 空态文案按产品拍板结果显示引导语（D5）。
4. 采样表：配置 26 正常显示数据（D1 修复后仍应有数据，属后端行为，前端需确认无渲染回归）。
5. 采样「采集时间」列：若后端改 ISO 格式，确认显示值正确且不再随浏览器时区漂移（D7b 联调）。
6. X 轴时间格式在超过 1 天区间时显示 `MM-DD`（D8 改名后行为不变，需回归确认）。
7. 同页面其他组件（存储状态、告警分组等）不受共享常量变更影响（本方案明确不改全局 `shortcuts`）。

---

## 九、交付边界与拍板项（前端）

- 本分册为方案文档，**未修改任何产品代码**；实施需另行确认。
- **建议提交顺序**：提交 3（D6，可与后端提交 1/2 同批上线）→ 批次二（提交 5：D5+D8）→ 批次四（D9 确认）。
- **需拍板**：
  1. D5 默认窗口是否保持 `1h/6h` 不变 + 空态引导文案（建议保持并写入验收标准）；若要求放大默认窗口，需重新评估加载耗时；
  2. D5 引导文案的具体措辞（需产品确认，且不得表述为「确认无上报」）；
  3. D9 截图归属确认（是否为链路状态页）。
- **对综合报告 v2 的偏差须同步**：D6 的批次一理由应从「验收必需」改为「保持分钟图/小时图快捷项一致」，实际验收路径已由分钟图的 `now-30d` 满足（见 3.2）。
