---
groupPath: 专题记忆/采集配置
relation: V3数据链路transfer启动机制与metadata任务队列分配
exportedAt: "2026-11-26T09:30:41.218Z"
---
## 结论

### ① 数据搬运不在 metadata 的 celery 任务里（控制面 vs 数据面）
- metadata 的 celery 任务只做控制面：元数据登记与配置编排。例：access_to_bk_data_task 调 BkDataStorage.check_and_access_bkdata()，其内部远程调用 api.bkdata.access_deploy_plan（storage.py:5684）、get_databus_cleans（5697）、databus_cleans（5754）、stop_databus_cleans（5763）、update_databus_cleans（5771）、start_databus_cleans（5783）、get_latest_deploy_data_flow（5847）；create_es_storage_index 只建 ES 索引；bulk_check_and_delete_ds_consul_config 只删 consul key；create_system_proc_datalink_for_bkcc 只登记 datalink 资源。全部是远程配置编排，没有任何一处消费数据。
- V4 的实际 ETL 与写 VM 由计算平台 DataBus 完成，metadata 侧仅 api.bkdata.apply_data_link 远程下发配置（data_source.py:393、452）。
- V3 的实际搬运由独立二进制 transfer 完成（源码不在本仓库），metadata 只写 consul：DataSource.refresh_consul_config() PUT 到 {CONSUL_PATH}/v1/{transfer_cluster_id}/data_id/{data_id}（data_source.py:1230-1255）。
- 判定一（配置口径）：can_refresh_consul_and_gse()（data_source.py:919-923）仅当 `is_enable and created_from == bkgse` 返回 True → V4(bkdata) 数据源完全跳过 consul 下发；DataSource.datalink_version（data_source.py:174-178）同样只看 created_from（bkdata→V4）。两者都只代表「打算走哪条」，不代表实际已建成。
- 判定二（全局开关）：ENABLE_V2_VM_DATA_LINK（config/default.py:1818，默认 true）只控制「是否允许启用 V4 建链」，消费点在 data_source.py:700、tasks.py:646/977、space/utils.py:859、result_table.py:668；全局开关决定能不能走 V4，单条数据源实际走哪条仍由 created_from 决定。
- 判定三（建成事实）：AccessVMRecord（vm/record.py:24）中 bk_base_data_id 为必填字段、bk_base_data_name 默认空串，故「是否真正建成 V4 链路」应以该表是否存在对应记录判定，不能靠 bk_base_data_name 是否有值判定。口径应「配置看 created_from、建链看 AccessVMRecord」两条对齐使用。
- 旁证：TRANSFER_STORAGE_LIST = [ESStorage, InfluxDBStorage, KafkaStorage]（data_source.py:79），get_transfer_storage_conf（:205-221）只下发这三类存储，白名单内没有 VM 类型 → V3 的 transfer 不写 VM。

### ② V3 链路（transfer）三层启动
- 进程层：supervisor `[program:transfer]` → `__BK_HOME__/bkmonitorv3/transfer/transfer run -c transfer.yaml --max-cpus 0.9 --max-files 0.6`（numprocs=1、priority=520、autostart+autorestart）。
- 进程内：main → transferCmd.Run → config.IntoContext → define.NewScheduler(ctx, "scheduler.type")（默认 consul）→ scheduler.Start()（pipeline 管理 + consul watcher + CMDB 缓存）→ Wait()。pipeline 按 data_id 动态建，无需重启。
- 数据面：GSE → Kafka `0bkmonitor_{data_id}0` → transfer（consumer_group_prefix=bkmonitorv3_transfer）→ ETL → shipper(ES/InfluxDB/Kafka)。transfer.yaml 里 consul.data_id_path 指 metadata 目录、service_tag=transfer、cluster=default。

### ③ metadata 是 Django app，不是工作负载
- config/role/ 只有 api/web/worker，无 metadata 角色。
- Celery 任务按 task 逐个绑队列：多数 `celery_metadata_task_worker`（tasks.py 25、datalink.py 4、bkbase.py 2、bcs.py 1）；manage_es_storage(tasks.py:310) 与 tasks.py:376 走 `celery_long_task_cron`；refresh_dataid_resource(bcs.py:362) 走 `celery_cron`。
- K8s 实证：pod bk-monitor-alarm-metadata-task-worker 的 command 仅 `-Q celery_metadata_task_worker`，DJANGO_CONF_MODULE=conf.worker.production.community；env ENABLE_V2_VM_DATA_LINK=true、ENABLE_INFLUXDB_STORAGE=false、ENABLE_NODEMAN_V3=true → 该环境存储走 VM。
- 判定路径：task 的 queue 声明 → 哪个 Deployment 的 -Q 含该队列。
