# open-code-review Gitee 镜像同步

把 GitHub 上游 [`alibaba/open-code-review`](https://github.com/alibaba/open-code-review) 自动镜像到
Gitee [`jetzhu_596/open-code-review`](https://gitee.com/jetzhu_596/open-code-review)。

同步内容：全部分支（refs/heads）、全部标签（refs/tags）、全部提交。上游删除的分支/标签会在 Gitee 上同步删除。

执行方式：GitHub Actions 定时任务，每 30 分钟一次，也可手动触发。公开仓库的 Actions 不消耗私有仓库额度。

另外 `keepalive.yml` 每月产生一次空提交：GitHub 会在仓库连续 60 天无提交时自动停用定时工作流，这个心跳提交用于避免同步被静默停掉。

## 一次性配置

### 1. 建 GitHub 仓库

在 GitHub 新建一个**公开**仓库，例如 `open-code-review-mirror`（不要 fork 上游，不要放业务代码）。仓库里只需要本目录的 `.github/workflows/mirror.yml`。

### 2. 配置 Gitee 部署公钥（写权限）

`.secrets/gitee_deploy_key.pub` 是公钥，把它加到 Gitee：

1. 打开 https://gitee.com/jetzhu_596/open-code-review
2. 「管理」→「部署公钥管理」→「添加部署公钥」
3. 粘贴公钥内容，勾选「启用推送权限」，保存

> 部署公钥只能操作这一个仓库，比账号级私人令牌安全。

### 3. 配置 GitHub Secret

在 GitHub 仓库：`Settings` → `Secrets and variables` → `Actions` → `New repository secret`

- Name: `GITEE_DEPLOY_KEY`
- Secret: `.secrets/gitee_deploy_key` 的**完整内容**（含 `-----BEGIN OPENSSH PRIVATE KEY-----` 和结尾换行）

### 4. 推上 workflow

```bash
cd ~/open-code-review-mirror
git remote add origin git@github.com:<你的GitHub用户名>/open-code-review-mirror.git
git push -u origin main
```

也可以直接在 GitHub 网页上创建 `.github/workflows/mirror.yml` 并粘贴内容。

### 5. 启用并手动跑一次

GitHub 仓库 `Actions` 标签页 → 若提示工作流被禁用，点「I understand my workflows, go ahead and enable them」→ 选「Mirror upstream to Gitee」→ `Run workflow`。

跑完看日志最后一步：应输出类似 `同步完成：195 个 heads/tags 与上游一致`。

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

- 这个 Gitee 仓库是**只读镜像**，不要直接在上面提交代码，下次同步会被覆盖。
- 定时任务不是实时的，GitHub 的高峰期可能额外延迟几分钟；需要立刻同步就手动 `Run workflow`。
- 长期没人管的话，`keepalive.yml` 保证定时任务不被 GitHub 自动停用；如果把它删了，记得每 60 天内手动跑一次或提交一次。
- 同步用 `git push --prune`，会删除 Gitee 上上游已不存在的分支和标签。
- 仓库约 62 MB（GitHub 统计的 packed 大小），每次运行完整克隆上游，运行耗时通常在几分钟内。
- 部署私钥只用于该仓库，泄露后到 Gitee 删除该部署公钥即可失效，再按上面步骤换新密钥。
