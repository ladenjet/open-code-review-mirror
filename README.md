# open-code-review Gitee 镜像同步

把 GitHub 上游 [`alibaba/open-code-review`](https://github.com/alibaba/open-code-review) 自动镜像到
Gitee [`jetzhu_596/open-code-review`](https://gitee.com/jetzhu_596/open-code-review)。

- 同步内容：全部分支（refs/heads）、全部标签（refs/tags）、全部提交
- 上游删除的分支/标签会在 Gitee 上同步删除（`push --prune`）
- 运行位置：GitHub 公开仓库 [`ladenjet/open-code-review-mirror`](https://github.com/ladenjet/open-code-review-mirror) 的 Actions
- 频率：每 30 分钟一次（`mirror.yml`），也可在 Actions 页手动 `Run workflow`
- 每次同步后会对比上游与 Gitee 的 heads/tags，不一致则任务失败

## 已配置项

| 项目 | 值 |
| --- | --- |
| GitHub 仓库 | `ladenjet/open-code-review-mirror`（public） |
| GitHub Secret | `GITEE_TOKEN`：Gitee 私人令牌，用于推送 |
| Gitee 目标仓库 | `jetzhu_596/open-code-review` |

GitHub 公开仓库的 Actions 不消耗私有仓库额度。

## 为什么用 Gitee 私人令牌而不是部署公钥

Gitee 的「部署公钥」只支持 pull/fetch，推送会报 `DeployKey does not support push code`。
推送必须用 Gitee 私人令牌（个人设置 → 私人令牌，勾选 `projects`）。该令牌是账号级的，能访问你名下所有仓库。

## 令牌轮换

1. Gitee「设置 → 私人令牌」生成新令牌（勾 `projects`），旧的先别删
2. 更新 GitHub 仓库 Secret `GITEE_TOKEN`
3. 手动跑一次 workflow，确认成功后再删除旧令牌

## 日常验证

```bash
# 上游与镜像的 main 应一致
git ls-remote https://github.com/alibaba/open-code-review.git refs/heads/main
git ls-remote https://gitee.com/jetzhu_596/open-code-review.git refs/heads/main

# 分支数、标签数应一致
git ls-remote --heads https://github.com/alibaba/open-code-review.git | wc -l
git ls-remote --heads https://gitee.com/jetzhu_596/open-code-review.git | wc -l
git ls-remote --tags https://github.com/alibaba/open-code-review.git | wc -l
git ls-remote --tags https://gitee.com/jetzhu_596/open-code-review.git | wc -l
```

## 注意

- Gitee 仓库是**只读镜像**，不要直接在上面提交，下次同步会被覆盖。
- GitHub 会在仓库连续 60 天无提交时自动停用定时工作流；`keepalive.yml` 每月产生一次提交来避免这个问题。
- 定时任务不实时，GitHub 高峰期可能延迟几分钟；需要立刻同步就手动 `Run workflow`。
- 每次运行完整克隆上游（约 62 MB），耗时通常几分钟内。
- 同步是单向 GitHub → Gitee；不要期待 Gitee 的改动回流。
