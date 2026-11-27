---
groupPath: 关联关系/采集配置
relation: K8s采集-BCS动态资源
exportedAt: "2026-11-25T03:07:55.745Z"
---
[强关联] K8s 采集通道 与 BCS 平台 API
强度：必改——改 BCS Gateway 配置（BCS_API_GATEWAY_SCHEMA / HOST / PORT / TOKEN、BCS_CLUSTER_BK_ENV_LABEL）或 BCS 动态资源 CRD 结构，K8sInstaller 必须连带改；改 K8sInstaller 的 delete-then-create 幂等策略，BCS 侧不用管
原因：K8s 类采集不走节点管理，而是用 kubernetes python client（dynamic）直连 BCS API 网关，以 CRD 动态资源方式下发/删除采集配置；配置合法性依赖 settings 中的 BCS 网关地址与 Token，资源身份依赖集群 bk_env 标签

采集端：
- deploy/k8s.py:21-22 from kubernetes import client as k8s_client, dynamic as k8s_dynamic
- deploy/k8s.py:156 f"{settings.BCS_API_GATEWAY_SCHEMA}://{settings.BCS_API_GATEWAY_HOST}:{settings.BCS_API_GATEWAY_PORT}"；:161 api_key={"authorization": settings.BCS_API_GATEWAY_TOKEN}；:365 bk_env = settings.BCS_CLUSTER_BK_ENV_LABEL
- deploy/k8s.py:32 from monitor_web.models.collecting import DeploymentConfigVersion；:33 from monitor_web.models.plugin import PluginVersionHistory

被依赖端：
- BCS API 网关（集群 CRD 动态资源接口）
- Django settings（BCS_API_GATEWAY_* / BCS_CLUSTER_BK_ENV_LABEL）