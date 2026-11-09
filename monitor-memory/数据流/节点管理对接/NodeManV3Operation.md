---
groupPath: 数据流/节点管理对接
relation: NodeManV3Operation
exportedAt: "2026-11-04T07:27:00.157Z"
---
【NodeManV3Operation 操作记录】
- 来源：每次期望态收敛或子配置清理动作创建一条
- 去向：log_databus 库操作表，UUID 主键
- 消费方：采集项状态页、出站审计对账、重试入口
- 业务用途：表达「一次下发」的结果（成功 / 失败 / 部分失败 / 结果未知），并作为跨系统审计关联键
- 关键语义：operation_id 会传给节点管理用于对账；submitting / definite_failed / unknown 属预留状态，不代表完整两阶段提交