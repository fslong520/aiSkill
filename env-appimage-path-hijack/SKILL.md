---
name: env-appimage-path-hijack
description: 直接调 g++/gcc 报 cannot execute cc1plus 时，怀疑 PATH 首位的 AppImage 运行时劫持了工具链查找，用 env -i 干净环境绕开。
version: 0.1.0
allowed-tools:
  - Read
  - Write
  - Bash
metadata:
  slug: env-appimage-path-hijack
  slug: env-appimage-path-hijack
  trigger: cc1plus 找不到, AppImage 劫持 PATH, cannot execute cc1plus, 编译器找不到, env -i 干净环境, 工具链被劫持
---

# PATH 被 AppImage 运行时劫持

## 问题背景

在桌面上直接调 `g++` / `gcc` 编译，报：

```
<某AppImage>: fatal error: cannot execute cc1plus: No such file or directory
```

报错里出现的**不是编译器，而是某个 AppImage 应用名**——这说明 PATH 的**首位**被那个 AppImage 的 runtime/CLI 占了，`g++` 找 `cc1plus` 时按 PATH 顺序先撞上了它，于是报「找不到」。

实际上 `cc1plus` 一直好好地在 `/usr/lib/gcc/<架构>/<版本>/` 里，**根本没丢**。同理，`podman`、`apt`、`python` 等被某个打包环境污染 PATH 时，也会出现「明明装了却找不到 / 调起来行为诡异」。

## 做法步骤

1. **看 PATH 首位是什么**：

   ```bash
   echo "$PATH" | tr ':' '\n' | head -5
   which g++ gcc cc1plus
   ```

   若 `which g++` 指向某个 AppImage 挂载点或用户级 shim，即确诊。

2. **用 `env -i` 起一个干净环境**，显式给最小 PATH，绕开劫持：

   ```bash
   env -i PATH=/usr/bin:/bin HOME=/tmp /usr/bin/g++ -O2 -o out src.cpp
   ```

   - `env -i`：清空继承的全部环境变量（含被污染的 PATH、`LD_PRELOAD` 等）
   - `PATH=/usr/bin:/bin`：只给系统目录
   - `HOME=/tmp`：避免某些工具因 HOME 缺失而报错
   - 编译器用**绝对路径** `/usr/bin/g++`，双保险

3. **验证**：编译产物能跑起来即通：

   ```bash
   ./out
   ```

4. **若干净环境里仍失败**，说明问题不在 PATH，转查 `LD_LIBRARY_PATH` / `LD_PRELOAD`：

   ```bash
   env -i PATH=/usr/bin:/bin /usr/bin/g++ -O2 -o out src.cpp 2>&1 | head
   ```

## 判据与坑点

- **判据 1：报错里出现非编译器的程序名（如某个 AppImage / shim），即 PATH 劫持的特征指纹。** 正常的 cc1plus 缺失误报不会带这个名字。
- **判据 2：`which g++` 的输出不是 `/usr/bin/g++`，即 PATH 顺序有问题。**
- **判据 3：`env -i ... /usr/bin/g++` 成功 = 确诊 PATH/LD 层污染**，与源码、编译器安装本身无关。
- **坑点 1：不要直接删或改那个 AppImage。** 它是用户在用的应用，劫持是它的打包方式造成的，改它超出排障范围。
- **坑点 2：`env -i` 会清掉所有变量**，包括语言运行时需要的（如 `JAVA_HOME`、`PYTHONPATH`）。需要时逐个补回，别图省事退回不干净的环境。
- **坑点 3：同理适用于其他被包环境干扰的工具。** `podman`（rootless 配置）、`apt`（代理/锁定）、`python`（venv 激活）遇到「装了却调不通」时，`env -i` 是第一把通用钥匙。
- **坑点 4：诊断时先看 PATH 再动手。** 凭印象重装编译器是白费——编译器压根没坏。
