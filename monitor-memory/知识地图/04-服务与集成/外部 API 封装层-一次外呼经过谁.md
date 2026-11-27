---
groupPath: 知识地图/04-服务与集成
relation: 外部 API 封装层-一次外呼经过谁
exportedAt: "2026-11-26T10:15:45.417Z"
---
# 外部 API 封装层：一次外呼经过谁

> architecture · 生成于 2026-11-26 · 基线 master@825a43b6dc

所有对外系统的调用都收在 api/ 下，一个外部系统一个子目录，一个接口一个 Resource 子类。业务代码只认全局 resource / api 门面，怎么发、怎么认证、失败怎么包全部下沉到 APIResource 基类，所以排错时先确认走的是哪个子类。

![外部 API 封装层：一次外呼经过谁](./images/external_api.svg)

## 怎么读这张图

- **门面是懒加载代理**：drf_resource 导出的 adapter/api/resource 是自动发现代理，调用 resource.cc.xxx 才真正实例化对应子类，改配置不需要改调用方。
- **认证分层在基类**：APIResource 统一组装 bk_app_code/bk_app_secret/bk_username；需要令牌的系统（如 TAPD）自己覆写 get_headers 走 contextvar。
- **错误格式各系统不同**：V3 网关没有 result=False，靠 response.code != 0 判错；V2 兼容格式靠 result 字段。判错口径写错就会把失败当成功。
- **缓存与穿透分开**：只读元数据用 CacheResource 走本地/Redis 缓存，写操作与实时状态必须走 APIResource 直连，不要混用。

## 对应代码

> 生成时的代码快照，不代表仓库当前 HEAD。

### `bkmonitor/packages/monitor_web/collecting/resources/backend.py:1041-1060` · caller

业务侧典型调用形态：Resource.perform_request 内部经门面调下游

```python
    def perform_request(self, data):
        collect_config = None
        if data.get("id"):
            try:
                collect_config = CollectConfigMeta.objects.get(
                    bk_tenant_id=get_request_tenant_id(), bk_biz_id=data["bk_biz_id"], id=data["id"]
                )
            except CollectConfigMeta.DoesNotExist:
                raise CollectConfigNotExist({"msg": data["id"]})
        if tencent_cloud.uses_configmap_request(data, collect_config):
            config, result = tencent_cloud.save_configmap(data, collect_config, self.get_collector_plugin)
            return self.after_save(config, config.plugin, result)
        if collect_config is not None:
            prepare_edit_params(collect_config, data["params"])

        try:
            collector_plugin = self.get_collector_plugin(data)
        except CollectorPluginMeta.DoesNotExist:
            raise PluginIDNotExist
```

### `bkmonitor/core/drf_resource/__init__.py:36-46` · facade

门面导出清单：adapter / api / resource / Resource / APIResource 等

```python
__all__ = [
    "Resource",
    "FaultTolerantResource",
    "CacheResource",
    "APIResource",
    "adapter",
    "api",
    "resource",
    "generate_entrypoint_type_stubs",
]
```

### `bkmonitor/core/drf_resource/base.py:81-120` · base · Resource

Resource 基类：序列化器装配与调用入口

```python
class Resource(six.with_metaclass(abc.ABCMeta, object)):
    RequestSerializer = None
    ResponseSerializer = None

    # 提供一个serializers模块，在实例化某个Resource时，在该模块内自动查找符合命名
    # 规则的serializers，并进行自动配置
    serializers_module = None

    # 数据是否为对象的列表
    many_request_data = False
    many_response_data = False

    # 支持记录请求参数(settings开启：ENABLE_RESOURCE_DATA_COLLECT后，
    # 记录所有`support_data_collect`为True的resource请求)
    support_data_collect = True

    def __init__(self, context=None):
        self.RequestSerializer, self.ResponseSerializer = self._search_serializer_class()

        self.context = context
        self._task_manager = None

    def __call__(self, *args, **kwargs):
        # thread safe
        tmp_resource = self.__class__()
        from core.drf_resource.models import ResourceData

        return ResourceData.objects.request(tmp_resource, args, kwargs)

    @property
    def request_serializer(self):
        """
        :rtype: serializers.Serializer
        """
        if not hasattr(self, "_request_serializer"):
            msg = "You must call `.validate_request_data()` before accessing `.request_serializer`."
            raise AssertionError(msg)
        return self._request_serializer

    @property
```

### `bkmonitor/api/node_man/default.py:27-52` · kernel · NodeManAPIGWResource

一个真实 Resource 子类：超时、base_url 分支、模块名与审计用户注入

```python
class NodeManAPIGWResource(APIResource, metaclass=abc.ABCMeta):
    # 设置超时时间为 300s
    TIMEOUT = 300

    base_url_statement = None

    @property
    def base_url(self):
        if settings.BKNODEMAN_API_BASE_URL:
            return settings.BKNODEMAN_API_BASE_URL

        if self.use_apigw:
            return f"{settings.BK_COMPONENT_API_URL}/api/bk-nodeman/prod/"
        else:
            return f"{settings.BK_COMPONENT_API_URL}/api/c/compapi/v2/nodeman/"

    @property
    def use_apigw(self):
        return settings.ESB_DISABLED or settings.BKNODEMAN_API_BASE_URL or settings.ENABLE_MULTI_TENANT_MODE

    # 模块名
    module_name = "node_man"

    @property
    def label(self):
        return self.__doc__
```

### `bkmonitor/api/cmdb/default.py:304-320` · res_cmdb · GetHostByTopoNode

CMDB 缓存型 Resource：拓扑节点批量查主机

```python
class GetHostByTopoNode(CacheResource):
    """
    根据拓扑节点批量查询主机
    """

    class RequestSerializer(HostRequestSerializer):
        class TopoNode(serializers.Serializer):
            bk_obj_id = serializers.CharField(label="模型ID", required=True)
            bk_inst_ids = serializers.ListField(label="实例ID列表", child=serializers.IntegerField(), default=dict)

        bk_biz_id = serializers.IntegerField(label="业务ID")
        topo_nodes = serializers.DictField(label="拓扑节点", child=serializers.ListField(), required=False)

    def perform_request(self, params):
        mem_cache.clear()
        hosts = get_host_dict_by_biz(params["bk_biz_id"], params["fields"])
```

### `bkmonitor/api/metadata/default.py:246-271` · res_meta · GetResultTableResource

元数据 Resource：worker 角色可直接走本地资源，避免绕网关

```python
class GetResultTableResource(MetaDataAPIGWResource):
    """
    获取监控结果表具体信息
    """

    action = "/app/metadata/get_result_table/"
    method = "GET"

    class RequestSerializer(serializers.Serializer):
        table_id = serializers.CharField(required=True)


class GetResultTableStorageResource(MetaDataAPIGWResource):
    """
    获取监控结果表具体信息
    """

    action = "/app/metadata/get_result_table_storage/"
    method = "GET"

    def perform_request(self, validated_request_data):
        if settings.ROLE == "worker":
            from metadata.resources.resources import GetResultTableStorageResult

            return self._request_local_resource(GetResultTableStorageResult, validated_request_data)
        return super().perform_request(validated_request_data)
```

### `bkmonitor/api/unify_query/default.py:77-130` · res_uq · UnifyQueryAPIResource

统一查询 Resource：空间/租户解析后拼请求路径

```python
class UnifyQueryAPIResource(Resource):
    """
    统一查询模块
    """

    method = ""
    path = ""
    v1beta3_path = ""

    def perform_request(self, params):
        request = get_request(peaceful=True)
        if request and hasattr(request, "user"):
            username = request.user.username
        else:
            username = ""

        bk_biz_id = None
        space_uid = ""
        if "space_uid" in params:
            space_uid = params["space_uid"]
        elif params.get("bk_biz_ids"):
            bk_biz_id = params.pop("bk_biz_ids")[0]
            space_uid = bk_biz_id_to_space_uid(bk_biz_id)
        elif request and request.biz_id:
            bk_biz_id = request.biz_id
            space_uid = bk_biz_id_to_space_uid(bk_biz_id)

        space = None
        is_global = False
        if space_uid:
            space = SpaceApi.get_space_detail(space_uid=space_uid)
            is_global = space.is_global if space else is_global
            if bk_biz_id is None and space:
                bk_biz_id = space.bk_biz_id

        # 设置租户ID
        bk_tenant_id = None
        if params.get("bk_tenant_id"):
            bk_tenant_id = params["bk_tenant_id"]
        elif space_uid:
            try:
                bk_tenant_id = space_uid_to_bk_tenant_id(space_uid)
            except ValueError:
                pass

        # 如果租户ID不存在，则使用请求的租户ID
        if not bk_tenant_id:
            bk_tenant_id = get_request_tenant_id(peaceful=True)

        request_path = resolve_relation_query_path(
            self.path,
            self.v1beta3_path,
            bk_biz_id,
        )
```

### `bkmonitor/api/tapd/default.py:23-60` · res_tapd · TapdAPIResource

TAPD Resource：覆写 get_headers，支持 access_token 与 app 凭据两种鉴权

```python
class TapdAPIResource(APIResource):
    base_url = settings.TAPD_API_BASE_URL
    # 模块名
    module_name = "tapd"
    INSERT_BK_USERNAME_TO_REQUEST_DATA = False
    IS_STANDARD_FORMAT = False

    def get_headers(self):
        access_token = tapd_access_token.get()
        if access_token:
            return {"Authorization": f"Bearer {access_token}"}

        credentials = f"{settings.TAPD_APP_ID}:{settings.TAPD_APP_SECRET}"
        encoded_str = base64.b64encode(credentials.encode("utf-8")).decode("utf-8")
        return {"Authorization": f"Basic {encoded_str}"}

    def perform_request(self, validated_request_data):
        # access_token 非实际请求参数，仅用于认证 header，弹出避免污染 querystring/body
        access_token = validated_request_data.pop("access_token", "")
        token = tapd_access_token.set(access_token)
        try:
            return super().perform_request(validated_request_data)
        finally:
            tapd_access_token.reset(token)

    def render_response_data(self, validated_request_data, response_data):
        status = response_data.get("status") if isinstance(response_data, dict) else None
        if str(status) != "1":
            error_data = {
                "code": status,
                "message": response_data.get("info", "") if isinstance(response_data, dict) else response_data,
                "data": response_data.get("data") if isinstance(response_data, dict) else response_data,
            }
            self.report_api_failure_metric(error_code=status, exception_type=BKAPIError.__name__)
            raise BKAPIError(system_name=self.module_name, url=self.action, result=error_data)

        return response_data.get("data")
```

## 参考文档

- bk-monitor-wiki/module-experts/外部API集成专题/T0-专题总览.md
- bk-monitor-wiki/module-experts/kernel_api网关专家/C0-使用总览.md
