---
groupPath: 关联关系/节点管理对接
relation: 节点管理对接-CMDB
exportedAt: "2026-11-04T07:27:00.157Z"
---
【强关联：节点管理对接 与 CMDB】
- 强度：必改——改云区域/业务 ID 的取数口径会同时影响 Proxy 查询、主机详情与采集下发
- 原因：V3 用 bk_networkarea_id 表达云区域、用 bk_biz_id 表达业务归属；monitor 门面还要把空间 ID 转成 CMDB 业务 ID
- 源端：bk-monitor-base/infras/nodeman_control/v3.py 的 V3HostQueries._proxy（bk_networkarea_id 映射为 bk_cloud_id，刻意不使用 networkunit_id）
- 目标端：bkmonitor/bkmonitor/utils/nodeman.py 的 HostQueryService（空间 ID 转 CMDB 业务 ID、租户回退）
- 排查要点：云区域 ID 对不上时先看是 networkarea 还是 networkunit