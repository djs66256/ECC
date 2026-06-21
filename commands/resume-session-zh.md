---
description: 从 ~/.claude/session-data/ 加载最近的会话文件，并在上次会话结束的位置恢复完整上下文的会话。
translated_from: resume-session.md
translated_at: 2026-06-21
---

# 恢复会话命令 (Resume Session Command)

在开始任何工作之前，加载最后保存的会话状态并全面了解情况。
此命令是 `/save-session` 的对应命令。

## 何时使用 (When to Use)

- 启动新会话以继续前一天的工作
- 因上下文限制启动全新会话后
- 从其他来源移交会话文件时（只需提供文件路径）
- 任何时候当你有会话文件并希望 Claude 在继续前完全理解它时

## 用法 (Usage)

```
/resume-session                                                      # 加载 ~/.claude/session-data/ 中最近的文件
/resume-session 2024-01-15                                           # 加载该日期最近的会话
/resume-session ~/.claude/session-data/2024-01-15-abc123de-session.tmp  # 加载当前短 ID 格式的会话文件
/resume-session ~/.claude/sessions/2024-01-15-session.tmp               # 加载特定的旧格式文件
```

## 流程 (Process)

### 第 1 步：查找会话文件 (Find the session file)

如果未提供参数：

1. 检查 `~/.claude/session-data/`
2. 选择最近修改的 `*-session.tmp` 文件
3. 如果文件夹不存在或没有匹配的文件，告知用户：
   ```
   No session files found in ~/.claude/session-data/
   Run /save-session at the end of a session to create one.
   ```
   然后停止。

如果提供了参数：

- 如果参数看起来像日期（`YYYY-MM-DD`），先在 `~/.claude/session-data/` 中搜索，然后在旧的 `~/.claude/sessions/` 中查找匹配 `YYYY-MM-DD-session.tmp`（旧格式）或 `YYYY-MM-DD-<shortid>-session.tmp`（当前格式）的文件，并加载该日期下最近修改的变体
- 如果参数看起来像文件路径，直接读取该文件
- 如果未找到，清晰报告并停止

### 第 2 步：读取整个会话文件 (Read the entire session file)

完整读取文件。此时不要进行总结。

### 第 3 步：确认理解 (Confirm understanding)

用以下精确格式回复结构化简报：

```
SESSION LOADED: [文件的实际解析路径]
════════════════════════════════════════════════

PROJECT: [来自文件的项目名称/主题]

WHAT WE'RE BUILDING:
[用你自己的话给出 2-3 句总结]

CURRENT STATE:
PASS: Working: [确认通过的项数]
 In Progress: [列出进行中的文件]
 Not Started: [列出已计划但未开始的项]

WHAT NOT TO RETRY:
[列出每个失败的方法及其原因 — 这至关重要]

OPEN QUESTIONS / BLOCKERS:
[列出任何阻塞项或未解答的问题]

NEXT STEP:
[文件中定义的具体下一步操作]
[如果未定义："No next step defined — recommend reviewing 'What Has NOT Been Tried Yet' together before starting"]

════════════════════════════════════════════════
Ready to continue. What would you like to do?
```

### 第 4 步：等待用户 (Wait for the user)

不要自动开始工作。不要触碰任何文件。等待用户告诉你下一步做什么。

如果会话文件中清晰定义了下一步，且用户说"继续"或"是的"或类似表述 — 则执行该确切的下一步操作。

如果未定义下一步 — 询问用户从哪里开始，并可选择从"尚未尝试的内容"部分建议一种方法。

---

## 边缘情况 (Edge Cases)

**同一天有多个会话**（`2024-01-15-session.tmp`、`2024-01-15-abc123de-session.tmp`）：
加载该日期下最近修改的匹配文件，无论它使用的是旧的 no-id 格式还是当前的 short-id 格式。

**会话文件引用的文件已不存在**：
在简报中注明这一点 — "WARNING: `path/to/file.ts` referenced in session but not found on disk."

**会话文件来自 7 天以前**：
注明时间间隔 — "WARNING: This session is from N days ago (threshold: 7 days). Things may have changed." — 然后正常继续。

**用户直接提供文件路径（例如，从队友处转发）**：
读取文件并遵循相同的简报流程 — 无论来源如何，格式相同。

**会话文件为空或格式错误**：
报告："Session file found but appears empty or unreadable. You may need to create a new one with /save-session."

---

## 输出示例 (Example Output)

```
SESSION LOADED: /Users/you/.claude/session-data/2024-01-15-abc123de-session.tmp
════════════════════════════════════════════════

PROJECT: my-app — JWT Authentication

WHAT WE'RE BUILDING:
User authentication with JWT tokens stored in httpOnly cookies.
Register and login endpoints are partially done. Route protection
via middleware hasn't been started yet.

CURRENT STATE:
PASS: Working: 3 items (register endpoint, JWT generation, password hashing)
 In Progress: app/api/auth/login/route.ts (token works, cookie not set yet)
 Not Started: middleware.ts, app/login/page.tsx

WHAT NOT TO RETRY:
FAIL: Next-Auth — conflicts with custom Prisma adapter, threw adapter error on every request
FAIL: localStorage for JWT — causes SSR hydration mismatch, incompatible with Next.js

OPEN QUESTIONS / BLOCKERS:
- Does cookies().set() work inside a Route Handler or only Server Actions?

NEXT STEP:
In app/api/auth/login/route.ts — set the JWT as an httpOnly cookie using
cookies().set('token', jwt, { httpOnly: true, secure: true, sameSite: 'strict' })
then test with Postman for a Set-Cookie header in the response.

════════════════════════════════════════════════
Ready to continue. What would you like to do?
```

---

## 备注 (Notes)

- 加载会话文件时绝不修改它 — 它是只读的历史记录
- 简报格式是固定的 — 即使某些部分为空也不要跳过
- "不可重试项 (What Not To Retry)"必须始终展示，即使它只写着"无 (None)" — 这部分太重要了，不能遗漏
- 恢复后，用户可能希望在结束新会话时再次运行 `/save-session` 以创建新的日期文件
