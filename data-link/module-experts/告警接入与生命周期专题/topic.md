---
name: topic-linkd
type: topic
module_root: pkg/linkd
updatedAt: 2026-12-08
baseline_commit: 8eb457ea803c4ccb65a353702a8c5df65b951737
维护者: expert-team / expert-lookup
---

# 告警接入与生命周期专题（linkd）

## 一句话职责

把异构告警来源消息标准化为统一领域事件，并按 fingerprint 驱动告警（Alert）的创建、合并、屏蔽、准入、恢复与关闭，同时向 KAC 兼容存储与处置入口输出。

## 专题范围

模块根：`pkg/linkd`（636 个实现文件、约 11 万行 Go，Go 1.26.10）。

功能域划分：

- 领域与接入清洗域：`internal/domain`、`internal/cleaner`、`internal/config`、`internal/eventsource`、`internal/dynamicconfig`、`internal/runtimeconfig`、`internal/consume`
- 生命周期与合并域：`internal/lifecycle`、`internal/merge`、`internal/activeindex`、`internal/alertqueue`
- 事件丰富域：`internal/enrich`、`internal/onemodel`、`internal/cmdb`、`internal/jsonpath`、`internal/textregexp`
- 控制面与策略域：`internal/controlplane`、`internal/policy`、`internal/taskdispatch`、`internal/taskgroup`、`internal/kaccompat`、`internal/shieldcheck`、`internal/suppressioncheck`、`internal/suppressioncleanup`、`internal/ingestpreview`、`internal/eventgen`
- 存储与可观测域：`internal/store`、`internal/telemetry`、`internal/logging`、`internal/blueking`、`internal/processingerror`、`internal/cli`、`cmd/`

## 何时找这个专题

- 告警"不上报 / 报告警 / 重复告警 / 不恢复 / 不关闭"的链路定位
- 需要弄清 Event 与 Alert 的字段不变量、状态机、幂等与 CAS 语义
- 新增或调整某个告警来源（EventSource / Cleaner）的清洗与指纹规则
- 丰富（Enrich）结果不符合预期，或需要接入新 Processor / 数据源
- 屏蔽、合并、处置准入的判定不符合预期
- KAC 兼容索引写入、动作投递、策略同步与重试问题
- 存储选型（ES / MySQL）、活跃告警索引、Mailbox 与 Signal 机制排查

## 专家清单

| 专家 | 一句话职责 | 覆盖功能子域 | 状态 |
|---|---|---|---|
| 领域模型与接入清洗专家 | Event 领域对象、身份生成、来源配置发布与消息清洗入队 | domain / cleaner / config / eventsource / dynamicconfig / runtimeconfig / consume | 已建 |
| 生命周期与合并专家 | fingerprint 维度的 Alert 生命周期裁决、合并窗口与活跃索引 | lifecycle / merge / activeindex / alertqueue | 已建 |
| 事件丰富专家 | Event Enrich 链路、内置场景处理器与外部只读数据源 | enrich / onemodel / cmdb / jsonpath / textregexp | 已建 |
| 控制面与策略专家 | 管理 API、任务调度、屏蔽复查、策略运行时与 KAC 兼容输出 | controlplane / policy / taskdispatch / taskgroup / kaccompat / shieldcheck / suppressioncheck / suppressioncleanup / ingestpreview / eventgen | 已建（批次 0 父专家 + 批次 1「管理与发布」+ 批次 2「策略运行时」+ 批次 3「出口与兼容」） |
| 存储与可观测专家 | Repository 端口与三套后端、指标追踪、日志、CLI 入口 | store / memory / mysql / elasticsearch / assembly / storetest / telemetry / logging / blueking / processingerror / cli / cmd | 已建（批次 4） |

## 专题就绪

T0 就绪。T1（跨专家契约）暂不产出，理由：linkd 的对外契约由配置（`configs/linkd.yaml`）与 HTTP API 承载，已分别落在「控制面与策略专家」的 C1 与各专家的 C6，无需额外汇总层。

## 出处

生成日期 2026-12-02，资产基线 commit `8eb457ea803c4ccb65a353702a8c5df65b951737`。