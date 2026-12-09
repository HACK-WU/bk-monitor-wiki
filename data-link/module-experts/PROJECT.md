---
name: PROJECT
type: project-overview
updatedAt: 2026-12-02
维护者: expert-team / expert-lookup
---

# bkmonitor-datalink 项目全局

> 本文件描述 `bkmonitor-datalink`（蓝鲸可观测数据链路，Go 多模块 monorepo）。
> 与 Python 主工程 `/root/bk-monitor` 的资产（`.module-experts/PROJECT.md` 旧位置、`module-experts/数据链路专家`）完全隔离，
> 两边不共享结论。资产基线 commit：`8eb457ea803c4ccb65a353702a8c5df65b951737`。

## 1. 项目基本信息

- **业务领域**：蓝鲸可观测平台（BlueKing Monitor）的数据链路层，负责异构遥测数据的采集、清洗、转换、路由、存储与统一查询，并承载告警接入与告警生命周期处理。
- **项目用途**：为上层监控/日志/APM 产品提供通用统一的数据采集、转换和存查能力。链路中各模块通过配置发布与消息队列解耦，兼容各领域的社区标准协议（Prometheus / OpenTelemetry / Jaeger / SkyWalking / Kafka / InfluxDB 等），使模块可按需插拔。

## 2. 技术栈

- 后端：Go。各模块 `go.mod` 声明的 Go 版本不一致，最低 1.21（`influxdb-proxy`）、最高 1.26.10（`linkd`）；主流为 1.23.x / 1.24.x。
- 前端：无（本仓库不含前端代码）。
- 中间件/存储：
  - 存储：Elasticsearch（事件、告警、KAC 兼容索引）、MySQL（告警事实与控制面进度、部分模块元数据）、InfluxDB（时序数据，经 `influxdb-proxy` 访问）、Redis（Mailbox / Signal / 租约 / 抑制计数 / Recent Alert 缓存）。
  - 消息队列：Kafka（上游原始事件、模块间数据流）。
  - 配置与元数据服务：Consul、OneModel、CMDB（经 APIGW / 蓝鲸 API 网关）。
- 构建与交付：根 `Makefile` 按 `MODULE` 变量驱动各子模块 `pkg/<module>/Makefile`；每模块自带 `Dockerfile`（部分模块多份，如 `bk-log-sidecar` 提供 ltsc2019/ltsc2022 变体、`linkd` 提供 `Dockerfile.eventgen`）；`linkd`/`bk-log-sidecar` 等模块带 Helm chart 或 `ecosystem.config.cjs`（PM2）。

## 3. 架构形态

- **前后端**：纯后端仓库，无前端。
- **部署形态**：多进程/多服务独立部署为主，同一模块可 all-in-one 单进程运行。典型可独立扩缩容组合是 Cleaner、Lifecycle、控制面（API / Leader / Manager），见 `pkg/linkd` 的进程角色。
- **代码组织**：单一 Git 仓库下多个独立 Go module（`pkg/<module>/go.mod`），模块间以 HTTP 契约、Kafka 消息、共享 `libgse` / `utils` SDK 耦合，而非 Go `replace` 直接依赖（`collector` 例外，显式 require `libgse`、`operator`、`utils`）。

```mermaid
graph TB
    subgraph Agents["采集侧（部署在节点 / K8s 集群）"]
        Beat["bkmonitorbeat<br/>主机采集器"]
        Operator["bkmonitor-operator<br/>K8s 采集调度"]
        LogSidecar["bk-log-sidecar<br/>容器日志采集 Sidecar"]
        KSM["bkm-ksm-exporter<br/>K8s 指标导出"]
    end

    subgraph Ingest["接入侧"]
        Collector["collector<br/>APM/OTel 遥测接入"]
        Transfer["transfer<br/>数据清洗转发"]
        Ingester["ingester<br/>第三方事件接入"]
    end

    subgraph Alert["告警链路"]
        Linkd["linkd<br/>告警接入与生命周期"]
        Alarmd["alarmd<br/>告警检测与执行"]
    end

    subgraph Query["存查侧"]
        UQ["unify-query<br/>统一查询"]
        Proxy["influxdb-proxy<br/>InfluxDB 高可用"]
        Worker["bk-monitor-worker<br/>任务管理"]
    end

    SDKM["libgse / utils<br/>底层 SDK"]

    Beat --> SDKM
    LogSidecar --> SDKM
    Collector --> SDKM
    SDKM --> Transfer
    Ingester --> Transfer
    Transfer --> UQ
    Linkd --> Alarmd
    Alarmd --> Linkd
    UQ --> Proxy
    Worker --> UQ
```

图表来源：`pkg/*` 目录结构与各模块 `README.md`、`pkg/linkd/docs/design/architecture.md`。

## 4. 核心功能

- 主机与容器遥测采集：`bkmonitorbeat` 采指标/日志关键字/异常事件，`bk-log-sidecar` 在 K8s 容器侧采集日志，`bkm-ksm-exporter` 补齐 K8s HPA / Pod 状态指标。
- K8s 采集任务编排：`bkmonitor-operator` 监听 dataid / podMonitor / serviceMonitor / probe 等 CRD，生成采集任务并下发到各节点。
- 遥测数据接入与清洗：`collector` 接收自定义时序/事件及 OTel/Jaeger/SkyWalking 数据后清洗转发至 GSE 管道；`transfer` 负责收集、清洗、入库；`ingester` 接收并拉取第三方事件推入后端队列。
- 告警接入与生命周期：`linkd` 把异构来源消息标准化为 `domain.Event`，按 fingerprint 驱动 `Alert` / `AlertLog` 与 KAC 兼容输出。
- 告警检测与执行：`alarmd` 承担告警检测、策略评估、抑制/屏蔽、动作执行与恢复闭环。
- 统一查询：`unify-query` 作为可观测数据统一查询入口，支持 PromQL 语法跨存储引擎查询；`influxdb-proxy` 提供 InfluxDB 层高可用。
- 任务管理：`bk-monitor-worker` 承载定时/异步/常驻任务。
- 底层 SDK：`libgse` 封装 GSE 管道通信，`utils` 提供日志、主机标识、注册、路由等 Go 公共能力。

## 5. 核心服务清单（本仓库内）

| 服务/模块名 | 一句话职责 | 代码位置 | 测试可执行性 |
|---|---|---|---|
| linkd | 独立 Go 告警接入与生命周期处理（Cleaner → Lifecycle → Control Plane） | `pkg/linkd` | ❌ 无法运行（本机无 Go 工具链） |
| alarmd | 告警检测、策略评估、抑制屏蔽与动作执行 | `pkg/alarmd` | ❌ 无法运行（本机无 Go 工具链） |
| alarmd-cli | alarmd 配套命令行客户端 | `pkg/alarmd-cli` | ❌ 无法运行（本机无 Go 工具链） |
| unify-query | 可观测数据统一查询入口（PromQL 跨存储引擎） | `pkg/unify-query` | ❌ 无法运行（本机无 Go 工具链） |
| transfer | 采集数据收集、清洗与入库转发 | `pkg/transfer` | ❌ 无法运行（本机无 Go 工具链） |
| collector | APM 与开源遥测（Prometheus/OTel/Jaeger/SkyWalking）接入清洗转发 | `pkg/collector` | ❌ 无法运行（本机无 Go 工具链） |
| ingester | 第三方故障自愈事件源接入与拉取 | `pkg/ingester` | ❌ 无法运行（本机无 Go 工具链） |
| influxdb-proxy | 基于 OSS InfluxDB 的高可用代理 | `pkg/influxdb-proxy` | ❌ 无法运行（本机无 Go 工具链） |
| bk-monitor-worker | 定时/异步/常驻任务管理 | `pkg/bk-monitor-worker` | ❌ 无法运行（本机无 Go 工具链） |
| operator | K8s 容器监控采集任务调度器 | `pkg/operator` | ❌ 无法运行（本机无 Go 工具链） |
| bkmonitorbeat | 主机指标与事件采集器 | `pkg/bkmonitorbeat` | ❌ 无法运行（本机无 Go 工具链） |
| bk-log-sidecar | K8s 容器日志采集 Sidecar | `pkg/bk-log-sidecar` | ❌ 无法运行（本机无 Go 工具链） |
| bkm-ksm-exporter | 基于 profile 的 K8s 补充指标导出（hpa / pod-terminating） | `pkg/bkm-ksm-exporter` | ❌ 无法运行（本机无 Go 工具链） |
| sliwebhook | 接收 Prometheus 告警推送并聚合成指标 | `pkg/sliwebhook` | ❌ 无法运行（本机无 Go 工具链） |
| libgse | GSE 管道通信封装 SDK | `pkg/libgse` | ❌ 无法运行（本机无 Go 工具链） |
| utils | 蓝鲸监控 Go 公共工具包（日志/主机标识/注册/路由等） | `pkg/utils` | ❌ 无法运行（本机无 Go 工具链） |

> 测试可执行性统一标注「❌ 无法运行」的原因：本机 `go` 命令不存在（`command -v go` 无输出，`/usr/local/go/bin` 不存在），无法编译或运行任何 Go 测试。
> 因此各专家包跳过 `06-测试.md` 的深挖与 `test/known-failures.md`，仅在对应文档标注跳过原因与静态结论。
>
> 另注：`pkg/operator` 的部署名与 README 中的 `bkmonitor-operator` 指同一模块；根 `README.md` 中列出的 `pkg/kits` 实际不存在，对应的公共 SDK 为 `pkg/utils`（README 该处已过期）。

## 6. 配套服务关系（独立部署的配套服务）

| 服务A | 关系 | 服务B | 说明 |
|---|---|---|---|
| bkmonitorbeat / bk-log-sidecar / collector | 依赖 | libgse | 采集器经 libgse 与 GSE Agent（domain socket）通信上报 |
| operator | 依赖 | GSE 管道 | 监听 CRD 生成采集任务下发各节点，数据经 GSE 管道上报 |
| ingester | 被依赖 | transfer / 后端队列 | ingester 拉取/接收第三方事件后推送后端队列 |
| transfer | 依赖 | unify-query、存储后端 | 清洗后写入 InfluxDB / ES 等存储供查询 |
| linkd | 协作（契约耦合） | alarmd | 两者 Go 代码零 import 交叉；alarmd 通过 `linkdmanage`、`linkdoutput` 包按 HTTP / 标准事件契约调用 linkd，linkd 通过 `kaccompat` 维护 KAC 兼容索引 |
| linkd | 依赖 | Kafka / Redis / ES / MySQL | 上游原始事件来自 Kafka；Mailbox、Signal、租约、Recent Alert 缓存依赖 Redis；事件与告警事实落 ES 或 MySQL |
| alarmd | 依赖 | OneModel / CMDB / 蓝鲸 APIGW | 策略与维度元数据来自 OneModel，主机与应用信息来自 CMDB |
| unify-query | 依赖 | influxdb-proxy | 时序查询经 influxdb-proxy 访问 InfluxDB |
| bk-monitor-worker | 依赖 | unify-query / 元数据服务 | 任务执行需读取元数据与查询能力 |
| 所有模块 | 依赖 | 蓝鲸配置平台 / 配置发布 | 采集配置、dataid 等由配置管理侧发布，模块侧只消费 |

## 7. 运行环境（解释器/执行方式）

| 场景 | 推荐方式 | 说明 |
|---|---|---|
| Go 构建（单模块） | `make MODULE=<module> build` 或 `cd pkg/<module> && make build` | 根 `Makefile` 的 `MODULES` 变量覆盖：bkmonitorbeat collector operator transfer unify-query influxdb-proxy ingester offline-data-archive bk-monitor-worker sliwebhook bkm-ksm-exporter alarmd；`linkd` 与 `utils` 未列入，需在模块目录内单独构建 |
| Go 单测 | `cd pkg/<module> && make test`（根入口 `make MODULE=<module> test`） | 本机无 Go 工具链，当前环境无法执行 |
| 代码检查 | `cd pkg/<module> && make lint` / `make verify` / `make fmt-check` | lint 依赖 `.golangci.yml`（仓库根） |
| linkd 本地运行 | `linkd run cleaner` / `linkd run lifecycle` / `linkd run control-plane`，或 all-in-one | 配置文件见 `pkg/linkd/configs/linkd.yaml`，顶层键：logging / telemetry / cleaner / storage / lifecycle / control_plane / event_sources / resources |
| linkd 事件生成 | `linkd-eventgen`（`pkg/linkd/cmd/linkd-eventgen`） | 用于本地造数与端到端验证 |
| 提交前检查 | `pre-commit run -a`（`make pre-commit`） | 需要 `addlicense`、`goimports-reviser` |
| 文档资料 | `bk-monitor-wiki/data-link/` | 122 篇 md，覆盖 operator、bk-log-sidecar、libgse、ingester、unify-query、bk-monitor-worker、influxdb-proxy、transfer、bkmonitorbeat、collector 共 10 个模块；其中 86 篇带 `[待审核]` 标记，且不含 alarmd / linkd。可作线索，具体符号与阈值须回源码核对 |
| 代码索引 | `.fe-index/`（当前不存在） | 仓库尚无代码索引产物，专家包落盘后可补建 |

## 8. 架构图（服务级）

```mermaid
graph LR
    subgraph 数据接入
        A1[bkmonitorbeat] --> A2[libgse]
        A3[bk-log-sidecar] --> A2
        A4[operator] --> A2
        A5[collector] --> A2
        A6[bkm-ksm-exporter]
    end
    A2 --> B1[GSE Agent]
    B1 --> B2[transfer]
    B3[ingester] --> B2
    B2 --> C1[(InfluxDB)]
    B2 --> C2[(Elasticsearch)]
    B2 --> C3[(Kafka)]
    C3 --> D1[linkd]
    D1 --> D2[alarmd]
    D2 --> D1
    C1 --> E1[influxdb-proxy] --> E2[unify-query]
    C2 --> E2
    D2 --> E2
    F1[bk-monitor-worker] --> E2
    G1[sliwebhook]
```

图表来源：`pkg/*/README.md`、`pkg/linkd/docs/design/architecture.md`、`pkg/alarmd/linkdmanage` 与 `pkg/alarmd/linkdoutput` 包职责。

## 9. 数据流向图（服务级）

```mermaid
flowchart LR
    S1[主机 / 容器 / 应用] --> I1[bkmonitorbeat · bk-log-sidecar · operator · collector]
    S2[第三方系统事件] --> I2[ingester]
    I1 --> P1[GSE 管道 / libgse]
    I2 --> P2[(Kafka 后端队列)]
    P1 --> T1[transfer 清洗转换]
    P2 --> T1
    T1 --> ST1[(InfluxDB 时序)]
    T1 --> ST2[(Elasticsearch 日志/事件)]
    ST1 --> Q1[influxdb-proxy → unify-query]
    ST2 --> Q1
    T1 --> K1[(Kafka 原始事件)]
    K1 --> L1[linkd Cleaner: 标准化为 Event]
    L1 --> L2[(Event 存储 ES/MySQL)]
    L1 --> R1[(Redis Mailbox/Signal)]
    R1 --> L3[linkd Lifecycle: Enrich + 裁决 + CAS]
    L3 --> L4[(Alert / AlertLog)]
    L3 --> K2[(KAC 兼容索引/动作通知)]
    L4 --> A1[alarmd 检测与执行]
    A1 --> Q1
    A1 --> K2
    Q1 --> U1[前端 / 上层产品]
```

图表来源：`pkg/linkd/docs/design/architecture.md`、`pkg/linkd/docs/design/define.md`、各模块 `README.md` 与包职责。