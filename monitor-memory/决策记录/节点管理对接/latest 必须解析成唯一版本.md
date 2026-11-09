---
groupPath: 决策记录/节点管理对接
relation: latest 必须解析成唯一版本
exportedAt: "2026-11-04T07:27:00.157Z"
---
【决策：latest 必须解析成唯一版本】
- 分类：正确性
- 决策：V3 下 version=latest 先解析为唯一具体版本；解析不出或多平台默认版本不一致直接失败，且失败时不提交安装
- 背景约束：V3 安装接口 version 必填、不接受占位符；单一版本会作用于全部目标主机
- 被否决方案：按平台各取默认版本分别提交（写操作被拆散、失败面扩大）；随便挑一个（可能降级一批主机）
- 重新评估触发条件：V3 安装接口支持按平台分别指定版本
- 证据来源：nodeman_control/v3.py 的 _default_versions docstring；bklog nodeman_v3/versions.py docstring 明写「挑错会把一批主机的采集器降级或升级」