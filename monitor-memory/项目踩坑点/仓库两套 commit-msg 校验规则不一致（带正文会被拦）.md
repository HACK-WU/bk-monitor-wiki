---
groupPath: 项目踩坑点
relation: 仓库两套 commit-msg 校验规则不一致（带正文会被拦）
exportedAt: "2026-10-27T11:51:19.575Z"
---
# 仓库两套 commit-msg 校验规则冲突

bk-monitor 仓库存在两个提交信息校验入口，规则**不一致**，本地是否拦截取决于哪个钩子实际生效。

## 两套规则

| 入口 | 规则 | 允许正文 |
|---|---|---|
| `.git/hooks/commit-msg` → `bkmonitor/webpack/webpack/verify-commit.js` | 只校验首行，前缀白名单 + `.{1,50}`，`Merge branch` 放行 | ✅ 允许 |
| `.pre-commit-config.yaml` 的 `check_commit_message.py` | `^(\w+)(\(\S+\))?!?:\s*([^\n\r]+)$`，**强制 `$` 结尾且禁换行** | ❌ 会报错退出 1 |

当前 `.git/hooks/commit-msg` 里没有 `pre-commit install` 注入痕迹，所以实际生效的是 `verify-commit.js`，**带正文的提交信息可以正常提交**。

## 触发场景

若哪天执行了 `pre-commit install --hook-type commit-msg`，钩子被 pre-commit 接管，带正文的提交信息会被 `check_commit_message.py` 拦下。此时要么把标题压成单行，要么调整该脚本的正则。

## 常用前缀

新格式（推荐）：`feat|fix|docs|style|refactor|perf|test|chore`，可加 `revert: ` 前缀，scope 为括号内任意字符串无白名单。
旧格式仍兼容：`feature|bugfix|minor|optimization|sprintfix|merge`。

## 分支命名

仓库习惯 `{type}/{slug}/#{TAPD_ID}`，如 `fix/iam-my-perm-url-v4/#1010158081165634274`；基线分支 `upstream/master`。
