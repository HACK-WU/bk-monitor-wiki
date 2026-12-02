---
groupPath: 专题记忆/环境与代码线映射
relation: iam-v4 环境对应 helm-charts 的 bk-monitor-3.12.x 分支
exportedAt: "2026-11-30T11:59:04.378Z"
---
# iam-v4 环境 ↔ helm-charts 的 origin/bk-monitor/3.12.x

排查 iam-v4 环境（命名空间 `blueking`，识别特征：`*.bk-tenant-iamv4.bktencent.com`）的 Helm/manifests 问题时，代码线是 `origin/bk-monitor/3.12.x`，**不是**本地工作树默认分支。

```text
iam-v4 环境
  ├─ 域名特征   *.bk-tenant-iamv4.bktencent.com
  ├─ Chart 线   origin/bk-monitor/3.12.x
  │    ├─ Chart version   3.12.0-beta.187
  │    ├─ monitor 子 chart 0.1.0
  │    └─ image tag       3.12.0-beta.1xx（现场实测 180）
  └─ 对照：本地工作树 HEAD 常在 iam-v4-20260917-deploy-tenant
       Chart version 3.8.0-alpha.8（与 master 同号），内容差异很大
```

结论：环境名里带 `iam-v4` 的分支（`iam-v4-20260917-deploy-tenant`）**不等于** iam-v4 环境跑的代码线，两条线 merge-base 是 2026-08-07 的 `cb798a903`，之后各自演进、互不为祖先。拿 `iam-v4-20260917-deploy-tenant` 当 iam-v4 环境的真源会得出错误结论（实例：BK_SHARED_RES_URL 一度被误判为「chart 根本不 emit」，实际 3.12 分支 `_helpers.tpl:371` 是 emit 的）。

## 排查前置动作（每次都要做）

1. 确认目标分支：iam-v4 环境 → `origin/bk-monitor/3.12.x`。
2. `git show origin/bk-monitor/3.12.x:<path>` 核对模板真实内容，或直接 checkout 该分支（该仓 `helm-charts` 自身是独立 git 仓库，非主仓子目录）。
3. 只在确认分支后再看行号，否则行号会整体偏移上百行。

## 分支速查

| 分支 | Chart version | 备注 |
|---|---|---|
| `origin/bk-monitor/3.12.x` | 3.12.0-beta.187 | iam-v4 等 3.12 环境 |
| `origin/iam-v4-20260917-deploy-tenant` | 3.8.0-alpha.8 | 名字含 iam-v4，但版本线在 3.8，非现场 3.12 环境 |
| `origin/master` | 3.8.0-alpha.8 | 社区线 |

识别环境版本的正路：`kubectl -n <ns> get pod <pod> -o yaml` 看 image tag，再回仓库找对应分支，而不是按分支名猜。