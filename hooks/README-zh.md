# 钩子 (Hooks)

钩子 (Hooks) 是基于事件的自动化机制，在 Claude Code 工具执行之前或之后触发。它们用于强制执行代码质量、及早发现错误，并自动完成重复性检查。

## 钩子的工作原理 (How Hooks Work)

```
User request → Claude picks a tool → PreToolUse hook runs → Tool executes → PostToolUse hook runs
```

- **PreToolUse** 钩子在工具执行前运行。它们可以**阻止**（退出码 2）或**警告**（stderr 输出且不阻止）。
- **PostToolUse** 钩子在工具完成后运行。它们可以分析输出，但无法阻止执行。
- **停止 (Stop)** 钩子在每次 Claude 响应后运行。
- **会话开始/会话结束 (SessionStart/SessionEnd)** 钩子在会话生命周期边界处运行。
- **预压缩 (PreCompact)** 钩子在上下文压缩前运行，适用于保存状态。

## 本插件中的钩子 (Hooks in This Plugin)

内存持久化生命周期定义位于 `hooks/memory-persistence/`。可执行的钩子图谱仍然为 `hooks/hooks.json`；内存持久化目录是 SessionStart、PreCompact、观察 (observation)、活动跟踪 (activity tracking) 和 SessionEnd 行为的稳定契约 (stable contract)。

## 手动安装这些钩子 (Installing These Hooks Manually)

对于 Claude Code 手动安装，请不要将仓库中的原始 `hooks.json` 粘贴到 `~/.claude/settings.json` 中，也不要直接将其复制到 `~/.claude/hooks/hooks.json`。该入仓文件面向插件/仓库，应通过 ECC 安装程序安装或作为插件加载。

请改用安装程序，以便将钩子命令根据您实际的 Claude 根目录进行重写：

```bash
bash ./install.sh --target claude --modules hooks-runtime
```

```powershell
pwsh -File .\install.ps1 --target claude --modules hooks-runtime
```

这将安装解析后的钩子到 `~/.claude/hooks/hooks.json`。在 Windows 上，Claude 配置根目录为 `%USERPROFILE%\\.claude`。

### 预工具使用钩子 (PreToolUse Hooks)

| 钩子 (Hook) | 匹配器 (Matcher) | 行为 (Behavior) | 退出码 (Exit Code) |
|------|---------|----------|-----------|
| **开发服务器拦截器 (Dev server blocker)** | `Bash` | 阻止在 tmux 之外运行 `npm run dev` 等命令——确保日志可访问 | 2 (阻止) |
| **Tmux 提醒 (Tmux reminder)** | `Bash` | 建议对长时间运行的命令（npm test、cargo build、docker）使用 tmux | 0 (警告) |
| **Git 推送提醒 (Git push reminder)** | `Bash` | 提醒在 `git push` 前审查变更 | 0 (警告) |
| **提交前质量检查 (Pre-commit quality check)** | `Bash` | 在 `git commit` 前运行质量检查：对暂存文件进行 lint 检查，验证通过 `-m/--message` 提供的提交消息格式，检测 console.log/debugger/secret | 2 (阻止关键问题) / 0 (警告) |
| **文档文件警告 (Doc file warning)** | `Write` | 警告非标准 `.md`/`.txt` 文件（允许 README、CLAUDE、CONTRIBUTING、CHANGELOG、LICENSE、SKILL、docs/、skills/）；跨平台路径处理 | 0 (警告) |
| **策略性压缩 (Strategic compact)** | `Edit\|Write` | 建议在逻辑时间间隔（约每 50 次工具调用）后手动执行 `/compact` | 0 (警告) |

### 工具使用后钩子 (PostToolUse Hooks)

| 钩子 (Hook) | 匹配器 (Matcher) | 作用 (What It Does) |
|------|---------|-------------|
| **PR 记录器 (PR logger)** | `Bash` | 在 `gh pr create` 后记录 PR URL 和审查命令 |
| **构建分析 (Build analysis)** | `Bash` | 构建命令后的后台分析（异步，非阻塞） |
| **质量门禁 (Quality gate)** | `Edit\|Write\|MultiEdit` | 编辑后运行快速质量检查 |
| **设计质量检查 (Design quality check)** | `Edit\|Write\|MultiEdit` | 当前端编辑偏向通用模板外观的 UI 时发出警告 |
| **Prettier 格式化 (Prettier format)** | `Edit` | 编辑后使用 Prettier 自动格式化 JS/TS 文件 |
| **TypeScript 检查 (TypeScript check)** | `Edit` | 编辑 `.ts`/`.tsx` 文件后运行 `tsc --noEmit` |
| **console.log 警告 (console.log warning)** | `Edit` | 警告编辑文件中存在的 `console.log` 语句 |

### 生命周期钩子 (Lifecycle Hooks)

| 钩子 (Hook) | 事件 (Event) | 作用 (What It Does) |
|------|-------|-------------|
| **会话开始 (Session start)** | `SessionStart` | 加载之前的上下文并检测包管理器 |
| **预压缩 (Pre-compact)** | `PreCompact` | 在上下文压缩前保存状态 |
| **Console.log 审计 (Console.log audit)** | `Stop` | 在每次响应后检查所有已修改文件中的 `console.log` |
| **会话摘要 (Session summary)** | `Stop` | 在可获取转录路径时持久化会话状态 |
| **模式提取 (Pattern extraction)** | `Stop` | 评估会话中可提取的模式（持续学习） |
| **成本追踪器 (Cost tracker)** | `Stop` | 输出轻量级的运行成本遥测标记 |
| **桌面通知 (Desktop notify)** | `Stop` | 发送 macOS 桌面通知及任务摘要（standard+） |
| **会话结束标记 (Session end marker)** | `SessionEnd` | 生命周期标记和清理日志 |

## 自定义钩子 (Customizing Hooks)

### 禁用钩子 (Disabling a Hook)

移除或注释掉 `hooks.json` 中的钩子条目。如果作为插件安装，可在 `~/.claude/settings.json` 中覆盖：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "hooks": [],
        "description": "Override: allow all .md file creation"
      }
    ]
  }
}
```

### 运行时钩子控制（推荐）(Runtime Hook Controls)

使用环境变量控制钩子行为，无需编辑 `hooks.json`：

```bash
# minimal | standard | strict (默认: standard)
export ECC_HOOK_PROFILE=standard

# 禁用特定钩子 ID（逗号分隔）
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# 在设置或恢复期间仅禁用 GateGuard
export ECC_GATEGUARD=off

# 限制 SessionStart 附加上下文（默认: 8000 字符）
export ECC_SESSION_START_MAX_CHARS=4000

# 完全禁用 SessionStart 附加上下文
export ECC_SESSION_START_CONTEXT=off

# 保留上下文/范围/循环警告，但抑制 API 速率成本估算
export ECC_CONTEXT_MONITOR_COST_WARNINGS=off
```

Windows PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('ECC_CONTEXT_MONITOR_COST_WARNINGS', 'off', 'User')
```

配置文件 (Profiles):
- `minimal` — 仅保留必要的生命周期和安全钩子。
- `standard` — 默认值；平衡的质量 + 安全检查。
- `strict` — 启用更多提醒和更严格的防护准则。

### 编写自己的钩子 (Writing Your Own Hook)

钩子 (Hooks) 是 shell 命令，通过标准输入接收 JSON 格式的工具输入，并必须在标准输出上输出 JSON。

**基本结构:**

```javascript
// my-hook.js
let data = '';
process.stdin.on('data', chunk => data += chunk);
process.stdin.on('end', () => {
  const input = JSON.parse(data);

  // 访问工具信息
  const toolName = input.tool_name;        // "Edit", "Bash", "Write", etc.
  const toolInput = input.tool_input;      // Tool-specific parameters
  const toolOutput = input.tool_output;    // Only available in PostToolUse

  // 警告（非阻塞）：写入 stderr
  console.error('[Hook] Warning message shown to Claude');

  // 阻止（仅 PreToolUse）：以退出码 2 退出
  // process.exit(2);

  // 始终将原始数据输出到 stdout
  console.log(data);
});
```

**退出码 (Exit codes):**
- `0` — 成功（继续执行）
- `2` — 阻止工具调用（仅 PreToolUse）
- 其他非零值 — 错误（记录日志但不阻止）

### 钩子输入模式 (Hook Input Schema)

```typescript
interface HookInput {
  tool_name: string;          // "Bash", "Edit", "Write", "Read", etc.
  tool_input: {
    command?: string;         // Bash: the command being run
    file_path?: string;       // Edit/Write/Read: target file
    old_string?: string;      // Edit: text being replaced
    new_string?: string;      // Edit: replacement text
    content?: string;         // Write: file content
  };
  tool_output?: {             // PostToolUse only
    output?: string;          // Command/tool output
  };
}
```

### 异步钩子 (Async Hooks)

对于不应阻塞主流程的钩子（例如后台分析）：

```json
{
  "type": "command",
  "command": "node my-slow-hook.js",
  "async": true,
  "timeout": 30
}
```

异步钩子在后台运行。它们不能阻止工具执行。

## 常用钩子配方 (Common Hook Recipes)

### 警告 TODO 注释 (Warn about TODO comments)

```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const ns=i.tool_input?.new_string||'';if(/TODO|FIXME|HACK/.test(ns)){console.error('[Hook] New TODO/FIXME added - consider creating an issue')}console.log(d)})\""
  }],
  "description": "Warn when adding TODO/FIXME comments"
}
```

### 阻止创建大文件 (Block large file creation)

```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const c=i.tool_input?.content||'';const lines=c.split('\\n').length;if(lines>800){console.error('[Hook] BLOCKED: File exceeds 800 lines ('+lines+' lines)');console.error('[Hook] Split into smaller, focused modules');process.exit(2)}console.log(d)})\""
  }],
  "description": "Block creation of files larger than 800 lines"
}
```

### 使用 ruff 自动格式化 Python 文件 (Auto-format Python files with ruff)

```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "command",
    "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const p=i.tool_input?.file_path||'';if(/\\.py$/.test(p)){const{execFileSync}=require('child_process');try{execFileSync('ruff',['format',p],{stdio:'pipe'})}catch(e){}}console.log(d)})\""
  }],
  "description": "Auto-format Python files with ruff after edits"
}
```

### 要求新源文件附带测试文件 (Require test files alongside new source files)

```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "command": "node -e \"const fs=require('fs');let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const p=i.tool_input?.file_path||'';if(/src\\/.*\\.(ts|js)$/.test(p)&&!/\\.test\\.|\\.spec\\./.test(p)){const testPath=p.replace(/\\.(ts|js)$/,'.test.$1');if(!fs.existsSync(testPath)){console.error('[Hook] No test file found for: '+p);console.error('[Hook] Expected: '+testPath);console.error('[Hook] Consider writing tests first (/tdd)')}}console.log(d)})\""
  }],
  "description": "Remind to create tests when adding new source files"
}
```

## 跨平台说明 (Cross-Platform Notes)

钩子逻辑通过 Node.js 脚本实现，以在 Windows、macOS 和 Linux 上实现跨平台行为。持续学习观察器 (continuous-learning observer) 以 Node 模式钩子的形式暴露，并通过具有 Windows 安全回退行为的配置文件门控运行器 (profile-gated runner) 委托到其现有的 `observe.sh` 实现。

## 相关链接 (Related)

- [rules/common/hooks.md](../rules/common/hooks.md) — 钩子架构指南 (Hook architecture guidelines)
- [skills/strategic-compact/](../skills/strategic-compact/) — 策略性压缩技能 (Strategic compaction skill)
- [scripts/hooks/](../scripts/hooks/) — 钩子脚本实现 (Hook script implementations)
