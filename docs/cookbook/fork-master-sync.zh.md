# 实操手册：用独立的 `master-deepseek` 分支跟踪上游

[English](fork-master-sync.md) | 中文

本仓库是 `deepseek-ai/deepseek-harness` 的一个 fork。为了让 fork 自己的 `master` 可以自由承载本地开发、同时仍然跟随上游，本策略把上游的**唯一分支——`master`** 镜像到一条专用的 `master-deepseek` 分支上。

- `master` —— 你自己的开发主线，可以含有上游没有的提交。
- `master-deepseek` —— `deepseek-ai/deepseek-harness` 上游 `master` 的只读镜像。它只接收上游代码，**永不向源仓库推送**（该分支的推送目标是自己的 fork；即便误推，GitHub 也会拒绝 fork 对上游的写操作）。

上游的其它分支和全部标签都不会被拉取；克隆副本不得再引入它们。以下配置存放在各克隆的 `.git/config` 中，不随版本库分发，因此每个克隆都需要执行一次本初始化。

## 1. 收窄远端并关闭标签引入

```
git remote add upstream https://github.com/deepseek-ai/deepseek-harness.git   # if not already present
git remote set-branches upstream master
git config remote.upstream.tagOpt --no-tags
git config remote.origin.tagOpt --no-tags
git config fetch.prune true
git config fetch.pruneTags true
```

`set-branches` 会把上游 fetch refspec 改写为 `+refs/heads/master:refs/remotes/upstream/master`，此后日常 `git fetch` 不再下载上游其它分支。`tagOpt --no-tags` 让两个远端都不再自动跟随标签；`fetch.prune` 与 `fetch.pruneTags` 会清理远端已不存在的远端跟踪引用与标签。

验证：

```
git config --get-all remote.upstream.fetch   # +refs/heads/master:refs/remotes/upstream/master
git config remote.upstream.tagOpt            # --no-tags
git config remote.origin.tagOpt              # --no-tags
```

## 2. 从同步点创建 `master-deepseek`

从一个与上游 `master` 当前一致的提交切出（先 `git fetch upstream`，用 `git rev-parse upstream/master` 核对）：

```
git switch -c master-deepseek
git config branch.master-deepseek.remote upstream
git config branch.master-deepseek.merge refs/heads/master
git config branch.master-deepseek.pushRemote origin
```

三行配置有意制造"分裂人格"：

- `remote upstream` + `merge refs/heads/master` → `git pull`（与 `git status` 的跟踪显示）面向上游 `master` 同步。
- `pushRemote origin` → `git push` 只把分支送到你自己的 fork，绝不触碰 `deepseek-ai`。

验证：

```
git branch -vv                                   # master-deepseek [upstream/master]
git config branch.master-deepseek.pushRemote     # origin
```

## 3. 按需同步 `master-deepseek`

```
git switch master-deepseek
git pull                                         # fetch upstream master + fast-forward
git push                                         # backup to your fork via pushRemote
```

`git pull` 之所以能快进，是因为该分支保持干净、没有独有提交。万一它含有了上游没有的提交，把上面的拉取换成 `git fetch upstream && git rebase upstream/master`（保持线性历史）或 `git merge upstream/master`（保留合并节点）；两者都可能产生冲突，需要解决。

验证：

```
git log --oneline -1                             # newest upstream commit
git ls-remote origin refs/heads/master-deepseek  # fork copy, same hash
```

向源仓库推送在构造上就不可能：`pushRemote` 指向 `origin`，且 `deepseek-ai` 不会授予 fork 写权限作为第二道保险。

## 4. 把上游变更并入自己的 `master`

```
git switch master
git merge master-deepseek                        # or: git rebase master-deepseek
```

这是唯一会动到 `master` 的一步；冲突照常在 `master` 上解决。

## 5. 收尾与清理

不要放宽远端：上述 refspec 与 `tagOpt` 设置确保日常 fetch 不会带入 `master` 之外的任何分支与标签。当本地或 fork 上的 `master-deepseek` 副本不再需要时，按普通分支方式删除：

```
git branch -d master-deepseek                    # local, only when merged elsewhere
git push origin --delete master-deepseek         # fork copy
```
