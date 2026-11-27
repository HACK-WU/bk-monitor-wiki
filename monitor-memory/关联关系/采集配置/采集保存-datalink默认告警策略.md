---
groupPath: 关联关系/采集配置
relation: 采集保存-datalink默认告警策略
exportedAt: "2026-11-25T03:07:55.745Z"
---
[强关联] 采集配置保存/更新 与 datalink 默认告警策略装载器
强度：必改——改 DatalinkDefaultAlarmStrategyLoader 的构造入参（collect_config / user_id）或 run() 行为（自动建默认告警策略的规则、幂等判断），采集保存链路必须连带改；改采集保存时的默认策略自动创建时机，datalink 装载器不用管
原因：采集配置保存/更新成功后，后端会调用 datalink 的 DatalinkDefaultAlarmStrategyLoader(...).run() 为新建采集自动创建默认告警策略（如进程/端口等内置策略）。这是采集与告警链路的后端契约点，非前端接口层面

采集端（调用方）：
- resources/backend.py:51-52 from monitor_web.strategies.loader.datalink_loader import DatalinkDefaultAlarmStrategyLoader
- resources/backend.py:674 loader = DatalinkDefaultAlarmStrategyLoader(collect_config=..., user_id=username)（保存链路）；:1103 DatalinkDefaultAlarmStrategyLoader(collect_config=..., user_id=get_global_user()).run()（升级/回滚后补建），:1105 失败仅 logger.error 不阻断

被依赖端：
- monitor_web/strategies/loader/datalink_loader.py（DatalinkDefaultAlarmStrategyLoader）