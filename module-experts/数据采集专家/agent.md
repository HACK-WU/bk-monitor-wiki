# 数据采集专家

## 基本信息

| 属性 | 值 |
|------|-----|
| 专家名称 | 数据采集专家 |
| 模块路径 | `bkmonitor/packages/monitor_web/collecting/` |
| 创建日期 | 2026-11-24 |
| 源文件数 | 14（views/urls/params/constant/lock/utils/tencent_cloud + resources/×6 + deploy/×5）|
| 暴露接口 | 34 条 HTTP（`rest/v2/collecting_config/<endpoint>/`），统一 VIEW/MANAGE 鉴权 |
| 契约层就绪 | `C0 + C1 + C2 + C4 + C5` 就绪（8 条有证据决策 + 1 条 `[推测]` 标注）|
| 贯穿原则 | **采集配置从「创建 → 下发 → 观测 → 启停 → 升级/回滚 → 删除」由安装器多态收敛通道差异**；`CollectConfigMeta.config_status/task_status` 由字段组合推导；密码只在 `params.py` 层脱敏与回填 |

## 三层资产

### 契约层（黑盒使用）

| 文档 | 说明 | 何时阅读 |
|------|------|----------|
| [C0-使用总览](C0-使用总览.md) | 系统级能力清单（按子域归纳）、能力边界、已知坑、子专家导航 | 第一次使用本专家时 |
| [C1-能力契约](C1-能力契约.md) | 系统级类/方法契约：视图鉴权、安装器工厂/抽象、模型状态推导、密码脱敏回填 | 需要调用系统级入口时 |
| [C2-使用流程](C2-使用流程.md) | 5 条高频业务路径（全生命周期 / ConfigMap 预览 / 遗留清理 / Python 批量统计 / 密码安全边界） | 理解端到端流程时 |
| [C4-数据流向与消费](C4-数据流向与消费.md) | 持久化模型 + 下游通道请求的数据去向与消费方 | 理解调用业务后果时 |
| [C5-关键决策](C5-关键决策.md) | 8 条关键决策：安装器多态 / 密码脱敏 / 版本链 / POST 白名单 / 进程身份碰撞 / 行锁范围 / MD5 幂等 / 批量分批 | 改适配逻辑或评估边界时 |

### 实现层（白盒导航）

| 文档 | 说明 | 何时阅读 |
|------|------|----------|
| [01-架构](implementation/01-架构.md) | 模块职责边界、五层分层（路由鉴权/业务资源/安装器多态/目标通道/模型工具）、12 条设计约束 | 理解模块设计时 |
| [02-实现](implementation/02-实现.md) | 核心流程拆解（保存/启停/克隆/重试/回滚/升级/日志/状态）、设计模式（模板方法/工厂/枚举/参数处理/锁）、16 条技术债 | 深入实现细节与排查时 |
| [03-数据流转](implementation/03-数据流转.md) | 配置生命流 / 下发流 / 状态回流流 / 数据侧流四段衔接；生命周期状态机；关键变换节点 | 追踪数据流向时 |
| [04-模型](implementation/04-模型.md) | `CollectConfigMeta` / `DeploymentConfigVersion` 字段口径、版本链、约束与索引、外部模型关系 | 理解持久化模型时 |
| [05-接口](implementation/05-接口.md) | 34 条路由总表、六个子域分组详解、鉴权链、错误码与异常、调用方 | 对接 / 排查接口时 |
| [06-测试](implementation/06-测试.md) | 97 用例、覆盖矩阵、8 条缺口 | 补测试 / 排查失败时 |
| [07-运维](implementation/07-运维.md) | 配置开关表、8 条故障排查手册（遗留订阅清理 / 状态修复 / 游离配置） | 线上排查时 |

### 子专家

| 子专家 | 职责 | 覆盖功能子域 | 契约层 |
|--------|------|-------------|--------|
| [配置管理子专家](sub-experts/配置管理子专家/agent.md) | 采集配置的 CRUD、克隆、改名、启停、升级、回滚入口编排，目标解析与参数脱敏，面向前端展示 | `resources/backend.py`（配置类）+ `frontend.py`（配置类） | C0 + C1 |
| [采集下发子专家](sub-experts/采集下发子专家/agent.md) | 安装器多态分派，三通道下发生命周期动作（节点管理 V2 / K8s-BCS / 腾讯云 ConfigMap），目标渲染与腾讯云静态校验 | `deploy/` 全部 + 顶层 `tencent_cloud.py` | C0 + C1 |
| [执行状态子专家](sub-experts/执行状态子专家/agent.md) | 目标 / 实例 / 运行 / 拓扑状态查询，任务就绪与插件版本前置校验，遗留订阅与策略清理，腾讯云 ConfigMap 校验入口 | `resources/status.py` + `toolkit.py` + `snmp_trap.py` + `resources/tencent_cloud.py` | C0 + C1 |

**子专家链路**：三条子域边界清晰——「配置管理」生配置、「采集下发」落主机、「执行状态」看运行；父专家 C0 的已知坑涵盖跨子域陷阱（如 clone 不触碰原配置、进程类身份碰撞、多租户隔离缺口）。

### 源代码（最终确认）

| 文件 | 职责 |
|------|------|
| `monitor_web/collecting/views.py` | 装配式路由视图 + IAM 鉴权（34 条 ResourceRoute） |
| `monitor_web/collecting/urls.py` | ResourceRouter 注册 |
| `monitor_web/collecting/params.py` | 密码脱敏与回填（stored_detail / update_password_inplace） |
| `monitor_web/collecting/constant.py` | 状态/操作/结果枚举（Status/CollectStatus/OperationType/OperationResult/TaskStatus） |
| `monitor_web/collecting/lock.py` | CacheLock 缓存锁（已定义未接入） |
| `monitor_web/collecting/utils.py` | chunks 数组分块 |
| `monitor_web/collecting/tencent_cloud.py` | 腾讯云 ConfigMap 纯静态解析/校验（不触云 API） |
| `monitor_web/collecting/resources/backend.py` | 核心配置生命周期资源（1307 行，最核心） |
| `monitor_web/collecting/resources/frontend.py` | 前端展示资源（详情/目标/拓扑/差异/变量） |
| `monitor_web/collecting/resources/status.py` | 状态查询与拓扑树 |
| `monitor_web/collecting/resources/toolkit.py` | 遗留清理 / 任务就绪 / 策略关联工具 |
| `monitor_web/collecting/resources/snmp_trap.py` | SNMP Trap 虚拟插件获取 |
| `monitor_web/collecting/resources/tencent_cloud.py` | 腾讯云 ConfigMap 校验 / 保存 / 详情 / 克隆 |
| `monitor_web/collecting/deploy/base.py` | BaseInstaller 抽象基类 + CollectionStatistics |
| `monitor_web/collecting/deploy/__init__.py` | 安装器工厂 + 统计聚合 |
| `monitor_web/collecting/deploy/node_man.py` | 节点管理 V2 通道实现（1141 行） |
| `monitor_web/collecting/deploy/k8s.py` | K8s/BCS 通道实现（669 行） |
| `monitor_web/collecting/deploy/qcloud_lifecycle.py` | 腾讯云 ConfigMap 生命周期（行锁 + 多态） |
| `monitor_web/collecting/deploy/tencent_cloud.py` | 腾讯云 Deployment 资源渲染与 Apply 策略 |
| `monitor_web/models/collecting.py` | CollectConfigMeta / DeploymentConfigVersion 模型 |

## 使用提示

- **找接口契约 / 参数差异**：先看 [C1-能力契约](C1-能力契约.md)（系统级），再看对应子专家 C1（子域级）
- **理解采集链路 / 排查数据不落 / 状态不对**：先读 [03-数据流转](implementation/03-数据流转.md)（四段流 + 状态机），再看 [02-实现](implementation/02-实现.md) 技术债
- **改下发逻辑 / 加通道**：看「采集下发子专家」- [01-架构](sub-experts/采集下发子专家/implementation/01-架构.md) + [C5-关键决策](C5-关键决策.md) 决策 1（多态抽象）
- **权限立项**：`VIEW_COLLECTION` 读、`MANAGE_COLLECTION` 写；`config_list` / `target_status_topo` 的 POST 按只读豁免
- **⚠️ 重要坑**：`clone` 不触碰原配置订阅；进程类配置同机身份碰撞；多租户隔离开关未全铺（`rename`/`toggle`/`delete` 等未带 `bk_tenant_id`）；`is_task_ready` / `status` 遇远端报错会静默降级（就绪/空列表）
