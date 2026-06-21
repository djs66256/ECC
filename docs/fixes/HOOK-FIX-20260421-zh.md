# ECC 钩子修复 (Hook Fix) — 2026年4月21日

## 概述 (Summary)

Windows 上的 Claude Code CLI v2.1.116 在执行所有 Bash 工具钩子调用时失败，错误信息如下：

```
PreToolUse:Bash hook error
Failed with non-blocking status code:
C:\Program Files\Git\bin\bash.exe: C:\Program Files\Git\bin\bash.exe:
cannot execute binary file

PostToolUse:Bash hook error  (同上)
```

结果：`observations.jsonl` 在 `2026-04-20T23:03:38Z` 之后停止更新
（最后一条记录是之前 BOM-on-stdin 问题导致的 `parse_error`）。

## 根本原因 (Root Cause)

`C:\Users\sugig\.claude\settings.local.json` 存在两个缺陷：

### 缺陷 1 — UTF-8 BOM + CRLF 换行符

文件以 `EF BB BF`（UTF-8 BOM）开头，并使用 `CRLF` 行终止符。
这是 PowerShell 的 `ConvertTo-Json | Out-File` 默认行为，也是
`patch_settings_cl_v2_simple.ps1` 在重写文件时遗留的结果。

```
00000000: efbb bf7b 0d0a 2020 2020 2268 6f6f 6b73  ...{..    "hooks
```

### 缺陷 2 — 双重包装的 bash.exe 调用

命令字符串显式地重新调用了 bash.exe：

```json
"command": "\"C:\\Program Files\\Git\\bin\\bash.exe\" \"C:\\Users\\sugig\\.claude\\skills\\continuous-learning\\hooks\\observe-wrapper.sh\""
```

当 Claude Code 在 Windows 上生成此命令时，参数拆分无法正确保留
带引号的 `"C:\Program Files\..."` 令牌。`Program Files` 中的嵌入空格
导致 `argv[0]` 被拆分开来，`bash.exe` 最终被作为脚本文件传递给自身，
产生如下错误：

```
bash.exe: bash.exe: cannot execute binary file
```

### 之前可工作的配置（供参考）

在运行 `patch_settings_cl_v2_simple.ps1` 之前，命令仅仅是：

```json
"command": "C:\\Users\\sugig\\.claude\\skills\\continuous-learning\\hooks\\observe.sh"
```

Windows 上的 Claude Code 会检测 `.sh` 文件并通过 Git Bash 自身来调用它——
无需手动包装 `bash.exe`。

## 修复方案 (Fix)

将 `C:\Users\sugig\.claude\settings.local.json` 重写为 UTF-8（无 BOM）、LF
换行符，命令直接指向包装的 `.sh` 文件，并将钩子阶段作为普通参数传递：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh pre"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh post"
          }
        ]
      }
    ]
  }
}
```

额外收益：`pre` / `post` 参数现在被路由到 `observe.sh` 的
`HOOK_PHASE` 变量，因此事件被正确记录为 `tool_start` 和
`tool_complete`（之前所有事件都被记录为 `tool_complete`）。

## 验证 (Verification)

直接调用新的命令格式，模拟两个钩子阶段：

```bash
# PostToolUse 路径
echo '{"tool_name":"Bash","tool_input":{"command":"pwd"},"session_id":"post-fix-verify-001","cwd":"...","hook_event_name":"PostToolUse"}' \
  | "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" post
# exit=0

# PreToolUse 路径
echo '{"tool_name":"Bash","tool_input":{"command":"ls"},"session_id":"post-fix-verify-pre-001","cwd":"...","hook_event_name":"PreToolUse"}' \
  | "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" pre
# exit=0
```

`observations.jsonl` 新增了以下内容：

```
{"timestamp":"2026-04-21T05:57:54Z","event":"tool_complete","tool":"Bash","session":"post-fix-verify-001",...}
{"timestamp":"2026-04-21T05:57:55Z","event":"tool_start","tool":"Bash","session":"post-fix-verify-pre-001","input":"{\"command\":\"ls\"}",...}
```

两个阶段现在都能产生正确类型的事件。

**关于实时 CLI 验证的说明：** 设置变更会在下一次
`claude` CLI 会话启动时生效。重新启动 CLI 并执行一个 Bash 工具调用，
以确认实际 CLI 会话中 `observations.jsonl` 出现了新行。

## 涉及的文件 (Files Touched)

- `C:\Users\sugig\.claude\settings.local.json` — 已重写
- `C:\Users\sugig\.claude\settings.local.json.bak-hookfix-20260421-145718` — 修复前备份

## 已知上游问题（此处未修复）

- `install_hook_wrapper.ps1` — 在步骤 [3/4] 处停止，从未到达 [4/4]。
- `patch_settings_cl_v2_simple.ps1` — 覆盖 `settings.local.json` 时使用
  UTF-8-BOM + CRLF 并重新引入双重包装的 `bash.exe` 命令。
  应替换为能够输出 UTF-8（无 BOM）、LF 以及直接 `.sh` 路径的修补程序。

## 分支 (Branch)

`claude/hook-fix-20260421`
