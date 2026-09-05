# Cookbook: tracking upstream on a dedicated `master-deepseek` branch

English | [中文](fork-master-sync.zh.md)

This repository is a fork of `deepseek-ai/deepseek-harness`. To keep the fork's own `master` free for local work while still following upstream, this policy mirrors exactly one upstream branch — `master` — onto a dedicated local/fork branch called `master-deepseek`.

- `master` — your own development line. It may carry commits that upstream does not.
- `master-deepseek` — a read-only mirror of `deepseek-ai/deepseek-harness` `master`. It only ever receives upstream code; it never pushes code back to the source repository (the branch's push target is your own fork, and GitHub rejects pushes to upstream anyway).

Other upstream branches and every tag are not fetched; a clone must not reintroduce them. The configuration below lives in each clone's `.git/config` and does not version, so every clone repeats the setup once.

## 1. Restrict remotes and disable tag import

```
git remote add upstream https://github.com/deepseek-ai/deepseek-harness.git   # if not already present
git remote set-branches upstream master
git config remote.upstream.tagOpt --no-tags
git config remote.origin.tagOpt --no-tags
git config fetch.prune true
git config fetch.pruneTags true
```

`set-branches` rewrites the upstream fetch refspec to `+refs/heads/master:refs/remotes/upstream/master`, so a routine `git fetch` never downloads another upstream branch. `tagOpt --no-tags` stops automatic tag following on both remotes; `fetch.prune` and `fetch.pruneTags` drop remote-tracking refs and tags that the remotes no longer carry.

Verify:

```
git config --get-all remote.upstream.fetch   # +refs/heads/master:refs/remotes/upstream/master
git config remote.upstream.tagOpt            # --no-tags
git config remote.origin.tagOpt              # --no-tags
```

## 2. Create `master-deepseek` from a synced point

Branch off a commit that equals current upstream `master` (after a `git fetch upstream`, check with `git rev-parse upstream/master`):

```
git switch -c master-deepseek
git config branch.master-deepseek.remote upstream
git config branch.master-deepseek.merge refs/heads/master
git config branch.master-deepseek.pushRemote origin
```

The three config lines define the split personality on purpose:

- `remote upstream` + `merge refs/heads/master` → `git pull` (and `git status` tracking) syncs against upstream `master`.
- `pushRemote origin` → `git push` sends the branch only to your own fork, never to `deepseek-ai`.

Verify:

```
git branch -vv                                   # master-deepseek [upstream/master]
git config branch.master-deepseek.pushRemote     # origin
```

## 3. Sync `master-deepseek` on demand

```
git switch master-deepseek
git pull                                         # fetch upstream master + fast-forward
git push                                         # backup to your fork via pushRemote
```

`git pull` fast-forwards the branch because it is kept free of own commits. Should it ever carry commits upstream does not have, replace the pull with `git fetch upstream && git rebase upstream/master` (linear history) or `git merge upstream/master` (merge commit); either may conflict and needs resolution.

Verify:

```
git log --oneline -1                             # newest upstream commit
git ls-remote origin refs/heads/master-deepseek  # fork copy, same hash
```

Pushing to the source repository is impossible by construction: `pushRemote` points at `origin`, and `deepseek-ai` grants the fork no write access as a second safeguard.

## 4. Bring upstream changes into your own `master`

```
git switch master
git merge master-deepseek                        # or: git rebase master-deepseek
```

This is the only step that touches `master`; resolve conflicts there as usual.

## 5. Housekeeping

Do not broaden the remotes: the refspec and `tagOpt` settings keep non-`master` branches and tags out of every routine fetch. When local or fork copies of `master-deepseek` are no longer needed, delete them the same way as any branch:

```
git branch -d master-deepseek                    # local, only when merged elsewhere
git push origin --delete master-deepseek         # fork copy
```
