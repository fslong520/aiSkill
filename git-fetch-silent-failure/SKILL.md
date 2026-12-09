---
name: git-fetch-silent-failure
description: git fetch 返回 exit 0 但远端引用纹丝不动时，先怀疑 URL 改写规则绕过了代理，验 ref 哈希才算 fetch 成功。
version: 0.1.0
allowed-tools:
  - Read
  - Write
  - Bash
metadata:
  slug: git-fetch-silent-failure
  trigger: git fetch 静默失败, fetch 卡死, exit 0 但没更新, insteadOf 改写 URL, 代理不生效, ref 哈希未变
---

# fetch 返回 0 ≠ fetch 成功

## 问题背景

`git fetch` 报 **exit 0**，但 `git log origin/main` 纹丝不动——远端明明有新提交，本地引用就是不更新。这是**静默失败**，比直接报错危险得多：自动化脚本看到 exit 0 就往下走，结果基于过期代码做判断。

本次实例连续踩了三次，每次都是同一个根因：

- 第一次：以为是代理没配，加了 `-c http.proxy` 跑 https URL，仍卡死；
- 第二次：翻到「加代理」的旧记录照做，同样无效；
- 第三次：才查出真正原因——**`~/.gitconfig` 里配了两条 `insteadOf`，把 https URL 改写回 ssh 直连**，而 URL 改写发生在代理配置**之前**，所以仓库级的 `-c http.proxy` 根本没机会生效。

## 做法步骤

**动手前先翻忆**（网络/git 类问题尤其如此，凭旧印象用半截方案是最常见的翻车方式），然后按下面顺序排查：

1. **确认到底更没更新**——这是唯一可信的判据：

   ```bash
   git ls-remote origin refs/heads/main     # 远端真实 SHA
   git rev-parse origin/main                 # 本地跟踪的 SHA
   # 两者不等 = fetch 确实失败了
   ```

2. **查有没有 URL 改写规则**：

   ```bash
   git config --get-regexp 'url\..*\.insteadof'
   ```

   命中即说明 URL 在代理之前就被改写了。

3. **加恒等改写规则覆写掉旧规则**（同名规则后配的生效，或直接改写回原 URL）：

   ```bash
   git -c url."https://github.com/<owner>/<repo>/".insteadOf=https://github.com/<owner>/<repo>/ \
       -c http.proxy=http://127.0.0.1:<port> fetch origin
   ```

4. **再次用第 1 步的哈希比对验收**，不看 exit code。

## 判据与坑点

- **判据 1：`git ls-remote origin <ref>` 与 `git rev-parse origin/<ref>` 的 SHA 相等，才算 fetch 成功。** `echo $?` 是 0 只说明命令没崩，不说明数据到了。
- **判据 2：`git fetch` 卡死不返回，本身就是失败信号**，不要干等，Ctrl-C 后直接进第 1 步验哈希。
- **坑点 1：代理配置与 URL 改写的先后顺序。** `insteadOf` 在解析 URL 阶段生效，**早于**任何针对该 URL 的代理设置——所以「配了代理但走不通」时，第一嫌疑人是 `insteadOf`，不是代理本身。
- **坑点 2：仓库级 `-c` 参数可能被全局/系统级改写规则架空。** 排查时要看全量 `--get-regexp`，不要只看当前仓库。
- **坑点 3：网络/git 类问题，动手前先用「症状词」翻忆。** 本次三踩的直接原因就是检索关键词只用了项目名，没带「静默失败 / 卡死」这类症状词，翻不出完整方案。**关键词必须含症状。**
- **坑点 4：教训没进肌肉记忆就会四踩。** 第三次翻车后才定规矩——该仓库的 fetch 径直用「覆写 + 代理」组合，不再试裸 `git fetch`。
