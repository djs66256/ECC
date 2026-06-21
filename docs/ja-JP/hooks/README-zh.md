# 钩子 (Hooks)

钩子是事件驱动的自动化机制，在 Claude Code 工具执行前后触发。用于强制执行代码质量、提早发现错误并自动化重复性检查。

## 钩子的工作原理

```
用户请求 → Claude 选择工具 → PreToolUse 钩子执行 → 工具执行 → PostToolUse 钩子执行
```

- **PreToolUse** 钩子在工具执行前运行。可以**阻止**（退出码 2）或**警告**（输出到 stderr，不阻止）。
- **PostToolUse** 钩子在工具完成后运行。可以分析输出，但不能阻止执行。
- **Stop** 钩子在 Claude 每次响应后运行。
- **SessionStart/SessionEnd** 钩子在会话的生命周期边界运行。
- **PreCompact** 钩子在上下文压缩前运行，有助于保存状态。

## 本插件的钩子

内存持久化生命周期定义位于 `hooks/memory-persistence/` 目录中。
可执行的钩子图仍为 `hooks/hooks.json`。内存持久化目录是 SessionStart、PreCompact、观察、活动追踪和 SessionEnd 行为的稳定约定。

## 手动安装这些钩子

如果手动安装 Claude Code，请勿将仓库中的原始 `hooks.json` 粘贴到 `~/.claude/settings.json` 或直接复制到 `~/.claude/hooks/hooks.json`。已检入的文件是针对插件/仓库的，预期通过 ECC 安装程序安装或作为插件加载。

请改用安装程序，它会将钩子命令重写为实际的 Claude 根目录：

```bash
bash ./install.sh --target claude --modules hooks-runtime
```

```powershell
pwsh -File .\install.ps1 --target claude --modules hooks-runtime
```

这会将解析后的钩子安装到 `~/.claude/hooks/hooks.json`。在 Windows 上，Claude 配置根目录为 `%USERPROFILE%\\.claude`。

### PreToolUse 钩子

| 钩子 | 匹配器 | 行为 | 退出码 |
|------|---------|----------|-----------|
| **开发服务器阻止器** | `Bash` | 阻止在 tmux 外运行 `npm run dev` 等 — 确保日志可访问 | 2（阻止） |
| **Tmux 提醒** | `Bash` | 对长时间运行的命令（npm test、cargo build、docker）建议使用 tmux | 0（警告） |
| **Git 推送提醒** | `Bash` | 在 `git push` 前提示审查更改 | 0（警告） |
| **提交前质量检查** | `Bash` | 在 `git commit` 前运行质量检查：对暂存文件进行 lint、验证提交消息格式（若通过 `-m/--message` 提供）、检测 console.log/debugger/密钥 | 2（阻止严重问题）/ 0（警告） |
| **文档文件警告** | `Write` | 对非标准 `.md`/`.txt` 文件发出警告（允许 README、CLAUDE、CONTRIBUTING、CHANGELOG、LICENSE、SKILL、docs/、skills/）；跨平台路径处理 | 0（警告） |
| **策略性压缩** | `Edit\|Write` | 在逻辑间隔（约每 50 次工具调用）建议手动 `/compact` | 0（警告） |

### PostToolUse 钩子

| 钩子 | 匹配器 | 行为 |
|------|---------|-------------|
| **PR 记录器** | `Bash` | 在 `gh pr create` 后记录 PR URL 和审查命令 |
| **构建分析** | `Bash` | 在构建命令后后台进行分析（异步、非阻塞） |
| **质量门禁** | `Edit\|Write\|MultiEdit` | 在编辑后执行快速质量检查 |
| **设计质量检查** | `Edit\|Write\|MultiEdit` | 当前端编辑偏向通用模板风格 UI 时发出警告 |
| **Prettier 格式化** | `Edit` | 在编辑后使用 Prettier 自动格式化 JS/TS 文件 |
| **TypeScript 检查** | `Edit` | 在编辑 `.ts`/`.tsx` 文件后执行 `tsc --noEmit` |
| **console.log 警告** | `Edit` | 对已编辑文件中的 `console.log` 语句发出警告 |

### 生命周期钩子

| 钩子 | 事件 | 行为 |
|------|-------|-------------|
| **会话开始** | `SessionStart` | 加载上次上下文并检测包管理器 |
| **压缩前** | `PreCompact` | 在上下文压缩前保存状态 |
| **Console.log 审计** | `Stop` | 每次响应后检查所有已修改文件中的 `console.log` |
| **会话摘要** | `Stop` | 在可获取转录路径时持久化会话状态 |
| **模式提取** | `Stop` | 评估会话中可提取的模式（持续学习） |
| **成本追踪器** | `Stop` | 输出轻量级执行成本遥测标记 |
| **桌面通知** | `Stop` | 发送带任务摘要的 macOS 桌面通知（standard+） |
| **会话结束标记** | `SessionEnd` | 生命周期标记和清理日志 |

## 自定义钩子

### 禁用钩子

删除或注释掉 `hooks.json` 中的钩子条目。如果作为插件安装，可在 `~/.claude/settings.json` 中覆盖：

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

### 运行时钩子控制（推荐）

通过环境变量控制钩子行为，无需编辑 `hooks.json`：

```bash
# minimal | standard | strict（默认: standard）
export ECC_HOOK_PROFILE=standard

# 禁用特定钩子 ID（逗号分隔）
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# 在设置或恢复期间仅禁用 GateGuard
export ECC_GATEGUARD=off

# 限制 SessionStart 附加上下文（默认: 8000 字符）
export ECC_SESSION_START_MAX_CHARS=4000

# 完全禁用 SessionStart 附加上下文
export ECC_SESSION_START_CONTEXT=off
```

配置文件：
- `minimal` — 仅保留必需的生命周期钩子和安全钩子。
- `standard` — 默认；质量和安全检查的平衡配置。
- `strict` — 启用额外的提醒和更严格的防护措施。

### 编写自定义钩子

钩子是通过 stdin 接收 JSON 格式工具输入，并通过 stdout 输出 JSON 的 shell 命令。

**基本结构：**

```javascript
// my-hook.js
let data = '';
process.stdin.on('data', chunk => data += chunk);
process.stdin.on('end', () => {
  const input = JSON.parse(data);

  // 访问工具信息
  const toolName = input.tool_name;        // 例如 "Edit"、"Bash"、"Write"
  const toolInput = input.tool_input;      // 工具特定参数
  const toolOutput = input.tool_output;    // 仅 PostToolUse 可用

  // 警告（非阻塞）：写入 stderr
  console.error('[Hook] 将显示在 Claude 中的警告消息');

  // 阻止（仅 PreToolUse）：以退出码 2 退出
  // process.exit(2);

  // 始终将原始数据输出到 stdout
  console.log(data);
});
```

**退出码：**
- `0` — 成功（继续执行）
- `2` — 阻止工具调用（仅 PreToolUse）
- 其他非零值 — 错误（会被记录但不阻止执行）

### 钩子输入模式

```typescript
interface HookInput {
  tool_name: string;          // 例如 "Bash"、"Edit"、"Write"、"Read"
  tool_input: {
    command?: string;         // Bash: 要执行的命令
    file_path?: string;       // Edit/Write/Read: 目标文件
    old_string?: string;      // Edit: 被替换的文本
    new_string?: string;      // Edit: 替换文本
    content?: string;         // Write: 文件内容
  };
  tool_output?: {             // 仅 PostToolUse
    output?: string;          // 命令/工具的输出
  };
}
```

### 异步钩子

对于不阻塞主流程的钩子（例如后台分析）：

```json
{
  "type": "command",
  "command": "node my-slow-hook.js",
  "async": true,
  "timeout": 30
}
```

异步钩子在后台运行。它们不能阻止工具执行。

## 常用钩子示例

### 对 TODO 注释发出警告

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

### 阻止创建大文件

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

### 使用 ruff 自动格式化 Python 文件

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

### 要求新源文件附带测试文件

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

## 跨平台注意事项

钩子逻辑已通过 Node.js 脚本实现，以支持 Windows、macOS 和 Linux 的跨平台运行。持续学习观察器以 Node 模式钩子形式发布，通过带配置文件门控的运行器委托给现有的 `observe.sh` 实现，并具有 Windows 安全的回退行为。

## 相关链接

- [rules/common/hooks.md](../rules/common/hooks.md) — 钩子架构指南
- [skills/strategic-compact/](../skills/strategic-compact/) — 策略性压缩技能
- [scripts/hooks/](../scripts/hooks/) — 钩子脚本实现
