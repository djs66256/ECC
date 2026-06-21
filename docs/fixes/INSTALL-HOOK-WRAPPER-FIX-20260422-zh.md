# install_hook_wrapper.ps1 argv 重复错误的解决方案 (2026-04-22)

## 摘要

`docs/fixes/install_hook_wrapper.ps1` 是一个 PowerShell 辅助脚本，负责将 `observe-wrapper.sh` 复制到 `~/.claude/skills/continuous-learning/hooks/`，并重写 `~/.claude/settings.local.json`，使观察者钩子指向该脚本。

之前的版本生成的钩子命令格式如下：

```
"C:\Program Files\Git\bin\bash.exe" "C:\Users\...\observe-wrapper.sh"
```

在 Claude Code v2.1.116 中，第一个 argv 令牌会被重复。当该令牌是一个带引号的 Windows 可执行文件路径时，`bash.exe` 会以自身作为 `$0` 被重新调用，从而导致 `cannot execute binary file` 错误（退出码 126）。PR #1524 记录了根本原因；本脚本是一个配套文件，用于确保安装程序与修复后的 `settings.local.json` 布局保持一致。

## 该修复的作用

- 第一个令牌现在改为通过 PATH 解析的 `bash`（不再使用带引号的 `.exe` 路径），因此 argv 重复错误不会再传入二进制文件作为脚本。
- 包装器路径在嵌入钩子命令之前被规范化为正斜杠，避免了 MSYS 反斜杠处理带来的意外问题。
- `PreToolUse` 和 `PostToolUse` 现在接收不同的命令，带有明确的 `pre` / `post` 位置参数，与包装器期望的形式保持一致。
- 设置文件以 LF 换行符写入，这样下游的 JSON 解析器永远不会看到来自 `ConvertTo-Json` 的混合 CRLF/LF 输出。

## 生成的命令格式

```
bash "C:/Users/<you>/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" pre
bash "C:/Users/<you>/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" post
```

## 使用方法

```powershell
# 将 observe-wrapper.sh 放置在该脚本旁边，然后执行：
pwsh -File docs/fixes/install_hook_wrapper.ps1
```

该脚本会在写入之前将 `settings.local.json` 备份为 `settings.local.json.bak-<timestamp>`。

## PowerShell 5.1 兼容性

`ConvertFrom-Json -AsHashtable` 仅适用于 PowerShell 7 及以上版本。该脚本会先尝试 `-AsHashtable`，如果失败，则在 Windows PowerShell 5.1 上回退到手动将 `PSCustomObject` 转换为 `Hashtable`。两个钩子桶（`PreToolUse`、`PostToolUse`）及其内部的 `hooks` 数组在序列化之前都会被实例化为 `System.Collections.ArrayList`，这样 PS 5.1 的 `ConvertTo-Json` 就不会将单元素数组折叠为裸对象。已验证方法：在仅安装了 Windows PowerShell 5.1（没有 `pwsh`）的 Windows 11 机器上运行 `powershell -NoProfile -File docs/fixes/install_hook_wrapper.ps1`。

## 相关链接

- PR #1524 — settings.local.json 格式修复（同一 argv 重复根本原因）
- PR #1511 — 在观察者 Python 解析中跳过 `AppInstallerPythonRedirector.exe`
- PR #1539 — 区域设置无关的 `detect-project.sh`
- PR #1542 — `patch_settings_cl_v2_simple.ps1` 配套修复
