---
name: git-branch-cleanup
description: 用 gh pr merge --squash --delete-branch 合并后，远程分支往往还在，需要手动 push --delete 与 remote prune 收尾。
version: 0.1.0
allowed-tools:
  - Read
  - Write
  - Bash
metadata:
  slug: git-branch-cleanup
  trigger: --delete-branch 只删本地, 远程分支残留, PR 合并后清分支, remote prune, 分支收尾
---

# PR 合并后的分支收尾

## 问题背景

用 `gh pr merge --squash --delete-branch` 合并 PR 后，很多人以为分支已经清干净了——**实际上它只删本地分支，远程分支经常还挂着**。

后果是：仓库的分支列表越积越多，下次清理时又要走一遍「判定哪些已合并」的流程；CI 也可能继续为已合并的分支跑任务。

本次实例：合并后本地分支没了，`git branch -r` 里却还留着同名远程分支，需要补两步才清干净。

## 做法步骤

1. **合并 PR**（CI 全绿后再合）：

   ```bash
   gh pr merge <PR号> --squash --delete-branch
   ```

2. **补删远程分支**——`--delete-branch` 不覆盖这一步：

   ```bash
   git push origin --delete <分支名>
   ```

3. **清理本地的远程跟踪引用**，让 `git branch -r` 反映真实状态：

   ```bash
   git remote prune origin
   ```

4. **回到主干并同步**，确保工作区干净：

   ```bash
   git switch main
   git pull --ff-only
   git status          # 应为 clean
   ```

5. **回验改动确实落在主干上**（见判据）。

## 判据与坑点

- **判据 1：`git branch -r | grep <分支名>` 应为空。** 只看本地 `git branch` 为空不算数——那正是 `--delete-branch` 的作用范围。
- **判据 2：回验改动真的进了主干。** 合并完在主干上逐项 grep/检索你改过的点，确认都在，且**旧的错误写法已归零**。只看「PR 显示 merged」不等于改动落地（squash 后 SHA 变了，容易看花眼）。
- **判据 3：`git status` 必须 clean。** 有残留说明有文件没进提交或被 merge 弄乱了。
- **坑点 1：`--delete-branch` 的语义是「删本地」。** 这是本技能的核心认知——远程要手动清。
- **坑点 2：`git remote prune origin` 别省。** 不 prune 的话本地还挂着已不存在的远程跟踪分支，后续清理名单会虚高，甚至误判。
- **坑点 3：合并前确认 CI 全绿**（测试、构建、镜像、代码评审机器人等），否则合进去的是坏代码，回验会白忙。
- **坑点 4：多分支批量清理时**，把「判定可删」与「执行删除」分成两步，先打印名单人工过目再执行，避免一条命令删掉未合并分支。
