---
groupPath: 项目踩坑点
relation: APIResource把ReadTimeout转成BKAPIError导致超时判定失效
exportedAt: "2026-11-18T09:39:34.699Z"
---
# APIResource 把 ReadTimeout 转成 BKAPIError，导致基于异常类型/英文关键词的超时判定失效

## 现象

业务层写了「网络超时则中止后续分块，避免叠加等待」的逻辑并配上单测，看似正确；真实超时时却不生效，后续分块各自再等满一次超时。

## 根因

`core/drf_resource/contrib/api.py:267-271` 捕获 `requests.exceptions.ReadTimeout` 后，**不原样抛出**，而是转换成 `BKAPIError`：

```python
raise BKAPIError(system_name=self.module_name, url=self.action, result=_("接口返回结果超时"))
```

`BKAPIError.__str__` 返回 `self.message`，最终文本形如：

```
请求系统'bk-user'错误，返回消息: {'message': '接口返回结果超时'}，请求URL: /api/v3/open/tenant/users/-/display_info/
```

因此两类判定同时失效：
- `isinstance(err, requests.exceptions.Timeout)` → 假（已是 BKAPIError）
- `"timeout" in str(err).lower()` → 假（文本是中文「超时」）

实测（`bkmonitor/utils/user.py:_is_upstream_unavailable_error` 补中文前）：

```
框架转换后的 BKAPIError 文本: ...返回消息: {'message': '接口返回结果超时'}...
是否判定为上游不可用: False        <- 应 True
原生 ReadTimeout: True  原生 ConnectTimeout: True
```

## 修复口径

判定函数在英文关键词之外补中文「超时」命中（`bkmonitor/utils/user.py`）。注意只补 `"超时"` 即可覆盖框架文案，但必须同时保留英文关键词与原生异常类型判定——并非所有调用路径都经 `APIResource` 转换。

## 边界与反例

- 不能只按「文本含超时」放宽到任意异常：普通业务错误（如 `bad param`）若被误判为上游不可用，会**提前中止**后续分块，造成本可成功的数据也拿不到。补判定后须加反向断言（业务错误 → False）。
- 单测若用 `ReadTimeout` 构造桩，掩盖了框架转换这一层，永远测不出该缺陷。正确做法是用 `BKAPIError(result="接口返回结果超时")` 构造桩。
- 同类转换也发生在 `ConnectionError` 等路径，凡「按异常类型分支」的逻辑都要确认是否被框架包了一层。

## 关联代码

- 转换点：`core/drf_resource/contrib/api.py:267-271`
- 修复点：`bkmonitor/utils/user.py` 的 `_is_upstream_unavailable_error`
- 受影响调用：`batch_get_user_display_names`、`get_wxwork_mention_names` 的分块中止
- 用例：`alarm_backends/tests/utils/test_user.py`
