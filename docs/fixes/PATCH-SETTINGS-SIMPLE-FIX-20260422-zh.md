# patch_settings_cl_v2_simple.ps1 argv-dup 错误规避方案（2026-04-22）

## 概要

`docs/fixes/patch_settings_cl_v2_simple.ps1` 是一个极简的 PowerShell 辅助脚本，用于修补 `~/.claude/settings.local.json`，使 observer 钩子指向 `observe-wrapper.sh`。它是 `docs/fixes/install_hook_wrapper.ps1`（PR #1540）的"简单"版本：它从不复制包装脚本，只重写设置文件。

该辅助脚本的先前版本将原始的 `observe.sh` 路径注册为钩子命令，在 `PreToolUse` 和 `PostToolUse` 之间共享同一个命令字符串，并且依赖 `ConvertTo-Json` 的默认行为，该行为可能输出 CRLF 换行符。在 Claude Code v2.1.116 中，第一个 argv 令牌会被重复，因此需要以特定的形式调用包装器，并且两个钩子阶段需要各自独立的条目。

## 此修复的作用

- 第一个令牌是通过 PATH 解析得到的 `bash`（不带引号的 `.exe` 路径），这样 argv-dup 错误就不会将二进制文件当作脚本传递。与 PR #1524 和 PR #1540 保持一致。
- 包装器路径在嵌入钩子命令之前被规范化为正斜杠，避免 MSYS 反斜杠处理带来的意外问题。
- `PreToolUse` 和 `PostToolUse` 接收各自独立的命令，并带有明确的 `pre` / `post` 位置参数。
- 设置文件以 UTF-8（无 BOM）格式写入，CRLF 被规范化为 LF，这样下游的 JSON 解析器永远不会遇到混合换行符。
- 已有的钩子（包括旧的 `observe.sh` 条目以及无关的第三方钩子）都会被保留——脚本仅在尚未注册新包装器条目时才追加它们。
- 重新运行时保持幂等：第二次调用会识别出规范化的命令字符串，并记录 `[SKIP]` 而非重复添加条目。

## 最终命令形式

```
bash "C:/Users/<you>/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" pre
bash "C:/Users/<you>/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" post
```

## 使用方法

```powershell
pwsh -File docs/fixes/patch_settings_cl_v2_simple.ps1
# 也支持 Windows PowerShell 5.1：
powershell -NoProfile -ExecutionPolicy Bypass -File docs/fixes/patch_settings_cl_v2_simple.ps1
```

该脚本在写入之前会将现有设置文件备份到 `settings.local.json.bak-<timestamp>`。

## PowerShell 5.1 兼容性

`ConvertFrom-Json -AsHashtable` 仅适用于 PowerShell 7 及以上版本。脚本会先尝试 `-AsHashtable`，若失败则在 Windows PowerShell 5.1 上回退到手动 `PSCustomObject` 到 `Hashtable` 的转换。两个钩子桶（`PreToolUse`、`PostToolUse`）及其内部的 `hooks` 数组在序列化之前都会被实现为 `System.Collections.ArrayList`，这样 PS 5.1 的 `ConvertTo-Json` 就不会将单元素数组折叠为裸对象。

## 已验证的用例（dry-run）

1. 全新安装——无现有设置文件 → 创建规范化文件。
2. 幂等重新运行——已有规范化文件 → 两个阶段均显示 `[SKIP]`，文件内容除预写备份外保持不变。
3. 存在旧版 `observe.sh` → 保留旧条目，并在其旁边追加新的 `observe-wrapper.sh` 条目。

所有三种情况均产生仅含 LF 的输出，并且与 PR #1524 对 `settings.local.json` 的手动修复所注册的形式一致。

## 相关链接

- PR #1524 — settings.local.json 形式修复（同一 argv-dup 根本原因）
- PR #1539 — 独立于区域设置的 `detect-project.sh`
- PR #1540 — `install_hook_wrapper.ps1` argv-dup 修复（配套脚本）
