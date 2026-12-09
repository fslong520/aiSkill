---
name: git-squash-merged-detection
description: 清理已合并的远程分支时，不要用 merge-base 判断，要用「已合并 PR 的头分支名单 ∩ 远端分支」求交集。
version: 0.1.0
allowed-tools:
  - Read
  - Write
  - Bash
metadata:
  slug: git-squash-merged-detection
  trigger: 清理分支, 删除已合并分支, squash 合并判据, merge-base 不准, 分支清理, prune
---

# 判定哪些分支真的已合并

## 问题背景

仓库跑一段时间后会攒下几十条功能分支，其中大部分早已合入主干，但**用常规命令去判「是否已合并」会漏判**：

```bash
git branch --merged main          # 漏判
git merge-base --is-ancestor <br> main && echo merged   # 漏判
```

原因是 **`squash` 和 `rebase` 合并会重写提交历史**：分支上的提交在主干里变成了内容相同、SHA 完全不同的新提交，于是 `merge-base` 判定它「不是主干的祖先」，给出**未合并**的错误结论。

本次实例：用上述方法一批分支全被判成未合并，实际其中 19 条早已通过 squash 合入；若照判据直接删，会误删未合并的分支（当时确有 2 条真未合并的必须留）。

## 做法步骤

核心思路：**已合并的判据来自 PR 记录，不来自提交图**。用「平台已合并 PR 的头分支名单」去和「远端分支名单」求交集。

```bash
# 1. 同步远端状态，清掉已删除的远程跟踪分支
git fetch --prune

# 2. 取「已合并 PR 的头分支」名单（平台权威数据）
gh pr list --state merged --json headRefName --limit 500 \
  | jq -r '.[].headRefName' > /tmp/merged.txt

# 3. 取远端分支名单（去掉 origin/ 前缀）
git branch -r | sed 's|origin/||' | grep -v '^HEAD$' > /tmp/remote.txt

# 4. 求交集 = 真正可删的
comm -12 <(sort /tmp/merged.txt) <(sort /tmp/remote.txt) > /tmp/deletable.txt
cat /tmp/deletable.txt

# 5. 批量删远程
git push origin --delete $(cat /tmp/deletable.txt | tr '\n' ' ')

# 6. 切回主干并同步，再删本地同名分支
git switch main
git reset --hard origin/main
git branch -D $(cat /tmp/deletable.txt | tr '\n' ' ')
```

若平台没有 `gh`，可用 API 直接取已合并 PR 列表，判据不变。

## 判据与坑点

- **判据 1：`gh pr list --state merged --json headRefName` 是唯一可信来源。** 它来自 PR 记录，与提交图的祖先关系无关，因此 squash / rebase 合并都能正确识别。
- **判据 2：交集求完必须人工过一眼再删。** 未合并的分支（长期开着的试验分支、还在评审中的分支）不会出现在交集里，**留着**；出现在交集里而你不确定的，先 `gh pr view <分支名>` 确认 PR 状态。
- **坑点 1：禁只凭 `merge-base --is-ancestor` 判定。** 这是本技能要解决的核心误判——squash/rebase 合并的分支**非祖先却已并**。
- **坑点 2：`git branch --merged` 同样漏判**，原因相同。
- **坑点 3：删远程前先 `git fetch --prune`**，否则本地还挂着早已不存在的远程跟踪分支，名单会虚高。
- **坑点 4：第 6 步的 `git switch main` 不可省**，在被删分支上执行 `branch -D` 会失败或把工作区带乱。
