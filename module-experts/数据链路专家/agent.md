# 数据链路专家

## 基本信息

| 属性 | 值 |
|------|-----|
| 专家名称 | 数据链路专家 |
| 模块路径 | `bkmonitor/packages/monitor_web/datalink` + `bkmonitor/packages/monitor_web/strategies/loader/datalink_loader.py` + `strategies/default_settings/datalink/v1.py` |
| 创建日期 | 2026-11-23 |
| 源文件数 | 7（5 模块文件 + loader + v1.py），另 3 测试文件 |
| 暴露接口 | 6 条 HTTP（5 查询 + 1 通知组写入），统一 `rest/v2/datalink_status/<endpoint>/` |
| 契约层就绪 | `C0 + C1 + C2 + C4 + C5` 就绪（含 5 条有证据决策 + 2 条 `[推测]` 标注） |
| 贯穿原则 | **趋势图（VM 时序）与采样表（Kafka 队列尾）两条数据通路彼此独立**——「采样有数据但趋势图空」不必然矛盾，排查需分别验证 |

## 三层资产

### 契约层（黑盒使用）

| 文档 | 说明 | 何时阅读 |
|------|------|----------|
| [C0-使用总览](C0-使用总览.md) | 能力清单、使用边界、已知坑、快速导航 | 第一次使用本专家时 |
| [C1-能力契约](C1-能力契约.md) | 6 条 HTTP 接口 + 装载器/分派组类方法契约，含参数行为语义、返回、异常、代码示例 | 需要调用具体接口/方法时 |
| [C2-使用流程](C2-使用流程.md) | 4 条高频业务路径（链路状态页查询 / 通知组更新 / 装载默认策略 / 删除清理） | 理解端到端流程时 |
| [C4-数据流向与消费](C4-数据流向与消费.md) | 两类在途/已落库数据 + 分派规则实体的去向与消费方 | 理解调用业务后果时 |
| [C5-关键决策](C5-关键决策.md) | 5 条关键决策：多租户 gather_up 表命名 / 分批并发钳制 / `or vector(0)` / 单表存储判定 / 全零保底 | 改适配逻辑或评估边界时 |

### 实现层（白盒导航）

| 文档 | 说明 | 何时阅读 |
|------|------|----------|
| [01-架构](implementation/01-架构.md) | 模块职责边界、四文件分层、依赖与被依赖方、8 条设计约束 | 理解模块设计时 |
| [02-实现](implementation/02-实现.md) | 核心流程、设计模式（模板方法/工厂/枚举驱动/策略装载）、关键技术债 | 深入实现细节时 |
| [03-数据流转](implementation/03-数据流转.md) | 六条数据通路（A-F）完整生命周期、三阶段状态机、多租户适配 | 追踪数据流向时 |
| [05-接口](implementation/05-接口.md) | 6 条入口逐条契约、URL 推导、完整鉴权链、错误码表 | 对接接口时 |
| [06-测试](implementation/06-测试.md) | 测试文件位置、mock 方式、可执行性（⚠️ 依赖外部环境）、覆盖缺口 | 补测试 / 排查失败时 |

### 源代码（最终确认）

| 文件 | 职责 |
|------|------|
| `monitor_web/datalink/views.py` | `CollectConfigActionPermission` 权限类 + `DatalinkStatusViewSet` 6 条路由 |
| `monitor_web/datalink/resources.py` | 6 个 Resource 实现 + BaseStatusResource 模板基类 + QueryBizByBkBase 工具类（746 行，最核心） |
| `monitor_web/datalink/storage.py` | 存储检查器工厂（VM / InfluxDB / ES）+ Storager 基类 |
| `monitor_web/datalink/urls.py` | ResourceRouter 注册 |
| `monitor_web/datalink/__init__.py` | license 头 |
| `monitor_web/strategies/loader/datalink_loader.py` | DatalinkDefaultAlarmStrategyLoader + RuleGroupManager（强依赖纳入） |
| `monitor_web/strategies/default_settings/datalink/v1.py` | GatherType/DatalinkStrategy/DataLinkStage 枚举、默认策略定义、多租户常量 |

## 使用提示

- **找接口契约 / 参数差异**：直接看 [C1-能力契约](C1-能力契约.md)——6 条接口全部覆盖
- **修趋势图 / 采样表问题**：先读 [03-数据流转](implementation/03-数据流转.md) 理解两通路独立，再看 [02-实现](implementation/02-实现.md) 技术债（D1/D2/D3/D7 缺陷位置）
- **改默认策略装载**：看 [C2-使用流程](C2-使用流程.md) 业务目标 3/4 + [C5-关键决策](C5-关键决策.md) 决策 1（多租户适配）
- **权限立项**：`collect_config_id` 缺参/无效一律 403；写接口提权 `MANAGE_COLLECTION`
- **⚠️ 重要坑**：6 个 Resource 的序列化器拼写为 `RequestSerilizer`（错误），入参校验实际不生效，调用方需自行保证参数完整（详见 C1 顶部「契约注意事项」）
