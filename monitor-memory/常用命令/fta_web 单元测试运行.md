---
groupPath: 常用命令
relation: fta_web 单元测试运行
exportedAt: "2026-11-23T12:17:22.324Z"
---
运行 fta_web（web 层）单元测试必须覆盖 Django 角色为 web，否则模型定义阶段即报错全挂。

- 符号: `cd bkmonitor && DJANGO_CONF_MODULE=conf.web.development.community .venv/bin/pytest packages/fta_web/tests/issue -q`
- 位置: `bkmonitor/pyproject.toml`（pytest env 默认值）+ `bkmonitor/config/role/web.py`（web 角色 INSTALLED_APPS）

## 原因
- pyproject.toml 的 pytest 默认 env 是 worker 角色（`DJANGO_CONF_MODULE=conf.worker.development.community`），worker 的 INSTALLED_APPS **不含 fta_web/monitor_web** → import `fta_web.models.alert` 定义模型时 Django 报 "doesn't declare an explicit app_label / not in INSTALLED_APPS"，整个测试文件全 F（含改动前就存在的用例）
- 默认 `testpaths` 只含 worker 可跑目录（alarm_backends/tests、data_source/tests、metadata/tests），fta_web 测试需显式指定路径
- settings.py 只用 DJANGO_CONF_MODULE 解析出 ROLE，再 import `config.role.{ROLE}`，所以覆盖为 `conf.web.development.community` 即可切换 web 角色（无需 config/web 目录）

## 注意
- 项目 venv 在 `bkmonitor/.venv`（Django 4.2.27）；pyenv 全局 python 的 Django 版本更老，跑 pyproject 的 filterwarnings 会报 RemovedInDjango51Warning 解析错误，须用 .venv 的 pytest
- kernel_api 侧测试（如 kernel_api/tests/test_issue_v4.py）在纯 web/api 角色环境仍无法 import（import 链 transitively 引入 alarm_backends.service.scheduler 的 worker-only 配置），相关用例按文件内既有 skip 约定标记 skip
- 已知无关失败：packages/fta_web/tests/issue/test_issue_trend_contract.py 因 commit 76ad63a988（story 136920675）改掉 use-alarm-table.ts 写法而失败，属既有问题

## 环境阻塞：测试库建表失败（2026-11-23 实测，全库级）
- 现象：任何 `pytest` 用例（含 SimpleTestCase 不触库的）在建测试库阶段即 ERROR，报 `django.db.utils.OperationalError: (1071, 'Specified key was too long; max key length is 3072 bytes')`
- 触发位置：迁移/建表 `ALTER TABLE apm_web_apmmetaconfig ...`（`level_key varchar(512)` 及 `(config_level, level_key, config_key)` 唯一索引）在 utf8mb4 下超 3072 字节
- 性质：**环境/DB 配置问题，非代码问题**。既有 `packages/monitor_web/tests/datalink/test_resources.py` 同样 5 errors，可作对照证据
- `--no-migrations`、`--reuse-db` 均无效（`--no-migrations` 仍走建表，`--reuse-db` 因库从未建成也无库可复用）
- 绕过：把逻辑验证改成**不依赖 pytest-django 建库的独立脚本**：设全 `DJANGO_CONF_MODULE` / `USE_DYNAMIC_SETTINGS=0` / `BKAPP_DEPLOY_PLATFORM` 等 env → `django.setup()` → 用 `unittest.mock` 打桩 Resource 的 `init_data` / `get_metrics_json` 与 `api.*`，直接调 `perform_request` 断言；用 `SimpleTestCase` 写的正式用例保留在仓库供有可用测试库的环境运行
- 脚本自身两个坑：① 子进程捕获输出需显式 `PYTHONIOENCODING=utf-8` 并 `stdout.decode('utf-8')`，否则中文断言串在不同环境下被判为未捕获；② 断言不能依赖 `set` 遍历顺序（多表场景下 set 顺序不定，弱断言会让变异存活），应改为统计「哪些表被实际查询过」