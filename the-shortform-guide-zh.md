# Everything Claude Code 速成指南

![Header: Anthropic Hackathon Winner - Tips & Tricks for Claude Code](./assets/images/shortform/00-header.png)

---

**自二月份实验性发布以来，我一直是 Claude Code 的忠实用户，并凭借 [zenith.chat](https://zenith.chat) 与 [@DRodriguezFX](https://x.com/DRodriguezFX) 合作赢得了 Anthropic x Forum Ventures 黑客马拉松——全程使用 Claude Code。**

以下是我经过 10 个月日常使用后的完整配置：skills (技能)、hooks (钩子)、subagents (子代理)、MCPs (模型上下文协议)、plugins (插件)，以及真正行之有效的方法。

---

## Skills 和 Commands

Skills 是主要的工作流界面。它们像是作用域限定的工作流包：可复用的提示词、结构、支持文件，以及当你需要特定执行模式时的 codemaps。

在用 Opus 4.5 进行长时间编码后，想要清理死代码和散落的 .md 文件？运行 `/refactor-clean`。需要测试？运行 `/tdd`、`/e2e`、`/test-coverage`。这些斜杠命令很方便，但真正持久化的单元是底层的 skill。Skills 还可以包含 codemaps——一种让 Claude 快速浏览代码库而不消耗上下文进行探索的方式。

![Terminal showing chained commands](./assets/images/shortform/02-chaining-commands.jpeg)
*Chaining commands together (串联命令)*

ECC 仍然提供了 `commands/` 层，但最好将其视为迁移期间的旧版斜杠命令兼容层。持久的逻辑应该放在 skills 中。

- **Skills**：`~/.claude/skills/` - 标准工作流定义
- **Commands**：`~/.claude/commands/` - 当你仍需要时的旧版斜杠命令垫片

```bash
# Example skill structure
~/.claude/skills/
  pmx-guidelines.md      # Project-specific patterns
  coding-standards.md    # Language best practices
  tdd-workflow/          # Multi-file skill with SKILL.md
  security-review/       # Checklist-based skill
```

---

## Hooks (钩子)

Hooks 是基于触发器的自动化机制，在特定事件发生时触发。与 skills 不同，它们被限定在工具调用和生命周期事件中。

**Hook 类型：**

1. **PreToolUse** - 在工具执行之前（验证、提醒）
2. **PostToolUse** - 在工具执行之后（格式化、反馈循环）
3. **UserPromptSubmit** - 当你发送消息时
4. **Stop** - 当 Claude 完成响应时
5. **PreCompact** - 在上下文压缩之前
6. **Notification** - 权限请求

**示例：长时间运行命令前的 tmux 提醒**

```json
{
  "PreToolUse": [
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"(npm|pnpm|yarn|cargo|pytest)\"",
      "hooks": [
        {
          "type": "command",
          "command": "if [ -z \"$TMUX\" ]; then echo '[Hook] Consider tmux for session persistence' >&2; fi"
        }
      ]
    }
  ]
}
```

![PostToolUse hook feedback](./assets/images/shortform/03-posttooluse-hook.png)
*Example of what feedback you get in Claude Code, while running a PostToolUse hook (运行 PostToolUse hook 时在 Claude Code 中获得的反馈示例)*

**专业提示：** 使用 `hookify` 插件以对话方式创建 hooks，无需手动编写 JSON。运行 `/hookify` 并描述你的需求。

---

## Subagents (子代理)

Subagents 是可由主 Claude 编排器委托任务的进程，具有限定作用域。它们可以在后台或前台运行，释放主 agent 的上下文空间。

Subagents 与 skills 配合良好——一个能够执行部分 skills 的子代理可以被委托任务并自主使用这些 skills。它们还可以通过特定的工具权限进行沙盒化。

```bash
# Example subagent structure
~/.claude/agents/
  planner.md           # Feature implementation planning
  architect.md         # System design decisions
  tdd-guide.md         # Test-driven development
  code-reviewer.md     # Quality/security review
  security-reviewer.md # Vulnerability analysis
  build-error-resolver.md
  e2e-runner.md
  refactor-cleaner.md
```

为每个子代理配置允许的工具、MCPs 和权限，以实现适当的作用域限定。

---

## Rules 和 Memory

你的 `.rules` 文件夹包含 `.md` 文件，其中是 Claude 应始终遵循的最佳实践。两种方法：

1. **单一 CLAUDE.md** - 所有内容放在一个文件中（用户或项目级别）
2. **Rules 文件夹** - 按关注点分组的模块化 `.md` 文件

```bash
~/.claude/rules/
  security.md      # No hardcoded secrets, validate inputs
  coding-style.md  # Immutability, file organization
  testing.md       # TDD workflow, 80% coverage
  git-workflow.md  # Commit format, PR process
  agents.md        # When to delegate to subagents
  performance.md   # Model selection, context management
```

**规则示例：**

- 代码库中不使用 emoji
- 前端避免使用紫色调
- 部署前始终测试代码
- 优先使用模块化代码而非巨型文件
- 绝不提交 console.log

---

## MCPs (模型上下文协议)

MCPs 将 Claude 直接连接到外部服务。不是 API 的替代品——而是围绕 API 的提示驱动封装，提供更大的信息导航灵活性。

**示例：** Supabase MCP 让 Claude 直接拉取特定数据、运行上游 SQL，无需复制粘贴。数据库、部署平台等也是如此。

![Supabase MCP listing tables](./assets/images/shortform/04-supabase-mcp.jpeg)
*Example of the Supabase MCP listing the tables within the public schema (Supabase MCP 列出公共模式中表的示例)*

**Chrome in Claude：** 是一个内置的插件 MCP，让 Claude 自主控制你的浏览器——点击查看事物如何运行。

**关键：上下文窗口管理**

对 MCPs 要保持挑剔。我将所有 MCPs 保存在用户配置中，但**禁用所有未使用的**。导航到 `/plugins` 并向下滚动，或运行 `/mcp`。

![/plugins interface](./assets/images/shortform/05-plugins-interface.jpeg)
*Using /plugins to navigate to MCPs to see which ones are currently installed and their status (使用 /plugins 导航到 MCPs 查看当前安装的及其状态)*

在压缩之前，你的 200k 上下文窗口如果启用了太多工具可能只剩下 70k。性能会显著下降。

**经验法则：** 配置中可以有 20-30 个 MCPs，但保持启用的少于 10 个 / 活跃工具少于 80 个。

```bash
# Check enabled MCPs
/mcp

# Disable unused ones in ~/.claude/settings.json or in the current repo's .mcp.json
```

---

## Plugins (插件)

Plugins 将工具打包以便于安装，省去繁琐的手动设置。一个 plugin 可以是 skill 与 MCP 的组合，或者 hooks/tools 的捆绑。

**安装 plugins：**

```bash
# Add a marketplace
# mgrep plugin by @mixedbread-ai
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# Open Claude, run /plugins, find new marketplace, install from there
```

![Marketplaces tab showing mgrep](./assets/images/shortform/06-marketplaces-mgrep.jpeg)
*Displaying the newly installed Mixedbread-Grep marketplace (显示新安装的 Mixedbread-Grep 市场)*

**LSP 插件** 如果你经常在编辑器之外运行 Claude Code，特别有用。语言服务器协议（Language Server Protocol, LSP）为 Claude 提供实时的类型检查、跳转到定义和智能补全，无需打开 IDE。

```bash
# Enabled plugins example
typescript-lsp@claude-plugins-official  # TypeScript intelligence
pyright-lsp@claude-plugins-official     # Python type checking
hookify@claude-plugins-official         # Create hooks conversationally
mgrep@Mixedbread-Grep                   # Better search than ripgrep
```

与 MCPs 相同的警告——注意你的上下文窗口。

---

## Tips and Tricks (技巧与窍门)

### 键盘快捷键

- `Ctrl+U` - 删除整行（比反复按退格键更快）
- `!` - 快速 bash 命令前缀
- `@` - 搜索文件
- `/` - 启动斜杠命令
- `Shift+Enter` - 多行输入
- `Tab` - 切换思考显示
- `Esc Esc` - 中断 Claude / 恢复代码

### 并行工作流

- **Fork** (`/fork`) - 分叉对话以并行执行不重叠的任务，而不是排队发送消息
- **Git Worktrees** - 用于重叠并行使用 Claude 而不产生冲突。每个 worktree 是一个独立的检出

```bash
git worktree add ../feature-branch feature-branch
# Now run separate Claude instances in each worktree
```

### 用于长时间运行命令的 tmux

流式传输和查看 Claude 运行的日志/bash 进程：

[Watch: tmux session streaming a long-running command (video)](./assets/images/shortform/07-tmux-video.mp4)

```bash
tmux new -s dev
# Claude runs commands here, you can detach and reattach
tmux attach -t dev
```

### mgrep 优于 grep

`mgrep` 相比 ripgrep/grep 有显著改进。通过插件市场安装，然后使用 `/mgrep` skill。同时支持本地搜索和网络搜索。

```bash
mgrep "function handleSubmit"  # Local search
mgrep --web "Next.js 15 app router changes"  # Web search
```

### 其他有用命令

- `/rewind` - 回退到之前的状态
- `/statusline` - 自定义状态栏，显示分支、上下文百分比、待办事项
- `/checkpoints` - 文件级别的撤销点
- `/compact` - 手动触发上下文压缩

### GitHub Actions CI/CD

通过 GitHub Actions 在你的 PR 上设置代码审查。配置后，Claude 可以自动审查 PRs。

![Claude bot approving a PR](./assets/images/shortform/08-github-pr-review.jpeg)
*Claude approving a bug fix PR (Claude 批准一个 bug 修复 PR)*

### Sandboxing (沙盒模式)

对风险操作使用沙盒模式——Claude 在受限环境中运行，不会影响你的实际系统。

---

## 关于编辑器

你的编辑器选择会显著影响 Claude Code 的工作流。虽然 Claude Code 可以在任何终端中工作，但配合一个功能强大的编辑器可以实现实时文件跟踪、快速导航和集成命令执行。

### Zed（我的首选）

我使用 [Zed](https://zed.dev)——用 Rust 编写，因此速度极快。启动迅速，处理大型代码库毫无压力，且几乎不占用系统资源。

**为什么 Zed + Claude Code 是绝佳组合：**

- **速度** - 基于 Rust 的性能意味着当 Claude 快速编辑文件时没有延迟。你的编辑器能跟得上
- **Agent 面板集成** - Zed 的 Claude 集成让你在 Claude 编辑时实时跟踪文件变化。在编辑器内跳转 Claude 引用的文件，无需离开
- **CMD+Shift+R 命令面板** - 在可搜索的 UI 中快速访问所有自定义斜杠命令、调试器、构建脚本
- **资源占用极低** - 在繁重操作期间不会与 Claude 争夺 RAM/CPU。运行 Opus 时这一点很重要
- **Vim 模式** - 如果你偏好 Vim，支持完整的 Vim 键绑定

![Zed Editor with custom commands](./assets/images/shortform/09-zed-editor.jpeg)
*Zed Editor with custom commands dropdown using CMD+Shift+R. Following mode shown as the bullseye in the bottom right. (Zed 编辑器使用 CMD+Shift+R 显示自定义命令下拉菜单。跟随模式显示为右下角的靶心图标。)*

**编辑器无关的技巧：**

1. **分屏** - 一侧是运行 Claude Code 的终端，另一侧是编辑器
2. **Ctrl + G** - 在 Zed 中快速打开 Claude 当前正在处理的文件
3. **自动保存** - 启用自动保存，以便 Claude 读取的文件始终是最新的
4. **Git 集成** - 使用编辑器的 Git 功能在提交前审查 Claude 的更改
5. **文件监视器** - 大多数编辑器会自动重新加载变更的文件，确认此项已启用

### VSCode / Cursor

这也是一个可行的选择，与 Claude Code 配合良好。你可以使用终端格式，通过 `\ide` 自动与编辑器同步启用 LSP 功能（现在与 plugins 有些重叠）。或者你可以选择扩展方式，它与编辑器更深度集成并有匹配的 UI。

![VS Code Claude Code Extension](./assets/images/shortform/10-vscode-extension.jpeg)
*The VS Code extension provides a native graphical interface for Claude Code, integrated directly into your IDE. (VS Code 扩展为 Claude Code 提供了原生图形界面，直接集成到你的 IDE 中。)*

---

## 我的配置

### Plugins

**已安装：** （我通常一次只启用其中 4-5 个）

```markdown
ralph-wiggum@claude-code-plugins       # Loop automation
frontend-patterns@claude-code-plugins  # UI/UX patterns
commit-commands@claude-code-plugins    # Git workflow
security-guidance@claude-code-plugins  # Security checks
pr-review-toolkit@claude-code-plugins  # PR automation
typescript-lsp@claude-plugins-official # TS intelligence
hookify@claude-plugins-official        # Hook creation
code-simplifier@claude-plugins-official
feature-dev@claude-code-plugins
explanatory-output-style@claude-code-plugins
code-review@claude-code-plugins
context7@claude-plugins-official       # Live documentation
pyright-lsp@claude-plugins-official    # Python types
mgrep@Mixedbread-Grep                  # Better search
```

### MCP 服务器

**已配置（用户级别）：**

```json
{
  "github": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"] },
  "firecrawl": { "command": "npx", "args": ["-y", "firecrawl-mcp"] },
  "supabase": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server-supabase@latest", "--project-ref=YOUR_REF"]
  },
  "memory": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory"] },
  "sequential-thinking": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
  },
  "vercel": { "type": "http", "url": "https://mcp.vercel.com" },
  "railway": { "command": "npx", "args": ["-y", "@railway/mcp-server"] },
  "cloudflare-docs": { "type": "http", "url": "https://docs.mcp.cloudflare.com/mcp" },
  "cloudflare-workers-bindings": {
    "type": "http",
    "url": "https://bindings.mcp.cloudflare.com/mcp"
  },
  "clickhouse": { "type": "http", "url": "https://mcp.clickhouse.cloud/mcp" },
  "AbletonMCP": { "command": "uvx", "args": ["ableton-mcp"] },
  "magic": { "command": "npx", "args": ["-y", "@magicuidesign/mcp@latest"] }
}
```

这是关键——我配置了 14 个 MCPs，但每个项目只启用约 5-6 个。保持上下文窗口健康。

### 关键 Hooks

```json
{
  "PreToolUse": [
    { "matcher": "npm|pnpm|yarn|cargo|pytest", "hooks": ["tmux reminder"] },
    { "matcher": "Write && .md file", "hooks": ["block unless README/CLAUDE"] },
    { "matcher": "git push", "hooks": ["open editor for review"] }
  ],
  "PostToolUse": [
    { "matcher": "Edit && .ts/.tsx/.js/.jsx", "hooks": ["prettier --write"] },
    { "matcher": "Edit && .ts/.tsx", "hooks": ["tsc --noEmit"] },
    { "matcher": "Edit", "hooks": ["grep console.log warning"] }
  ],
  "Stop": [
    { "matcher": "*", "hooks": ["check modified files for console.log"] }
  ]
}
```

### 自定义状态栏

显示用户、目录、git 分支（含脏状态指示）、剩余上下文百分比、模型、时间和待办事项计数：

![Custom status line](./assets/images/shortform/11-statusline.jpeg)
*Example statusline in my Mac root directory (我的 Mac 根目录中的示例状态栏)*

```
affoon:~ ctx:65% Opus 4.5 19:52
▌▌ plan mode on (shift+tab to cycle)
```

### Rules 结构

```
~/.claude/rules/
  security.md      # Mandatory security checks
  coding-style.md  # Immutability, file size limits
  testing.md       # TDD, 80% coverage
  git-workflow.md  # Conventional commits
  agents.md        # Subagent delegation rules
  patterns.md      # API response formats
  performance.md   # Model selection (Haiku vs Sonnet vs Opus)
  hooks.md         # Hook documentation
```

### Subagents

```
~/.claude/agents/
  planner.md           # Break down features
  architect.md         # System design
  tdd-guide.md         # Write tests first
  code-reviewer.md     # Quality review
  security-reviewer.md # Vulnerability scan
  build-error-resolver.md
  e2e-runner.md        # Playwright tests
  refactor-cleaner.md  # Dead code removal
  doc-updater.md       # Keep docs synced
```

---

## 关键要点

1. **不要过度复杂化** - 将配置视为微调，而非架构
2. **上下文窗口很宝贵** - 禁用来使用的 MCPs 和 plugins
3. **并行执行** - 分叉对话，使用 git worktrees
4. **自动化重复性工作** - 使用 hooks 进行格式化、代码检查、提醒
5. **限定子代理的作用域** - 有限的工具 = 专注的执行

---

## 参考资料

- [Plugins Reference](https://code.claude.com/docs/en/plugins-reference)
- [Hooks Documentation](https://code.claude.com/docs/en/hooks)
- [Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [Interactive Mode](https://code.claude.com/docs/en/interactive-mode)
- [Memory System](https://code.claude.com/docs/en/memory)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [MCP Overview](https://code.claude.com/docs/en/mcp-overview)

---

**注意：** 这只是部分内容。高级模式请参阅 [Longform Guide](./the-longform-guide.md)。

---

*Won the Anthropic x Forum Ventures hackathon in NYC building [zenith.chat](https://zenith.chat) with [@DRodriguezFX](https://x.com/DRodriguezFX)*
