---
name: git-pr-merge-main-first
description: 用久未更新的旧分支提交 PR 前，先把主干合进该分支，避免 PR 夹带大量无关 diff 与重复代码。
version: 0.1.0
allowed-tools:
  - Read
  - Write
  - Bash
metadata:
  slug: git-pr-merge-main-first
  trigger: 旧分支提 PR, 分支落后主干, merge 主干, stash 重复代码, 解冲突重复定义, PR 夹带无关改动
---

# 旧分支提 PR 前先合主干

## 问题背景

一条功能分支从主干切出后搁置了一段时间，期间主干已经合入若干他人 PR。此时直接提 PR，会带来两个后果：

1. **PR diff 膨胀**——评审者要在一大片与本任务无关的改动里找你的那几行；
2. **解冲突时重复带入代码**——主干已合入的改动，往往也躺在你本地的 `stash` 或未提交改动里，合并时两边各放一份，编译期直接报**重复定义**（Rust 是 `E0428`，C++ 是 redefinition，Java 是 duplicate method）。

本次实例：功能分支基点落后主干 3 个提交（其中两个是他人 PR），合并时出现 4 处冲突，3 处只是措辞差异、1 处是主干版本更新的真冲突；解完冲突后又因 stash 里存着主干已有的同一批测试，编译报重复定义。

## 做法步骤

按顺序执行，不要跳步：

1. **先看差距**，确认主干领先了什么：

   ```bash
   git fetch origin
   git log --oneline HEAD..origin/main        # 主干有、我没有
   git log --oneline origin/main..HEAD        # 我有、主干没有（这些才是本任务的贡献）
   ```

2. **把本地未提交改动收进 stash**（直接 merge 会被工作区改动挡住）：

   ```bash
   git stash push -m wip-<分支用途>
   git merge origin/main                       # 通常可快进；有冲突则进入第 3 步
   ```

3. **逐个解冲突，分两类处理**：
   - **措辞/格式差异**（两边表达同一件事）→ 取主干版，别纠结；
   - **真冲突**（主干已把某决策推进得比你新）→ **保留主干版，只把本任务的贡献叠加上去**，不要把旧决策盖回去。

4. **恢复 stash 并复查暂存区**：

   ```bash
   git stash pop
   git status                                  # 必看
   ```

5. **把 stash 带进来的无关文件显式撤出暂存区**（禁 `git add -A`）：

   ```bash
   git restore --staged <无关文件...>
   ```

6. **跑测试**——这一步不能省，见下方判据。

7. 开 PR。

## 判据与坑点

- **判据：解完冲突必须跑一次项目测试**，只看「冲突标记清没清」不算通过。冲突标记清干净 ≠ 代码不重复——重复定义是编译期错误，测试/构建必炸。
- **坑点 1：主干已合入的内容会与你的 stash 重复。** 你 stash 里存的可能是「主干早就有了」的旧版本。恢复后若报重复定义，先删你这边那份，别去改主干那份。
- **坑点 2：`stash pop` 会把无关改动一起带进暂存区。** 典型是别任务的文档索引、构建产物（`binaries/*`、`dist/*`、`*.lock`）。**恢复后必 `git status`，用 `git restore --staged` 逐个撤出**，只暂存本任务的文件。
- **坑点 3：禁用 `git add -A` / `git add .` 收尾。** 它会把上一条坑点里的垃圾一并提交，PR 里出现与主题无关的文件。
- **坑点 4：别让 PR 夹带无关 diff。** 提 PR 前用 `git diff --stat origin/main...HEAD` 自查一遍，确认改动文件数与本任务预期一致。
