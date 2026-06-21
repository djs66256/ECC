# Everything Claude Code 简洁指南

![Header: Anthropic Hackathon Winner - Tips & Tricks for Claude Code](./assets/images/shortform/00-header.png)

---

**自2月的实验性推出以来，我一直是一名热情的 Claude Code 用户，并与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起在 [zenith.chat](https://zenith.chat) 上赢得了 Anthropic x Forum Ventures 黑客马拉松 — 全程使用 Claude Code。**

以下是我经过10个月日常使用后的完整配置分享：技能（Skills）、钩子（Hooks）、子代理（Sub-agents）、MCP、插件（Plugins），以及真正实用的内容。

---

## 技能与命令

技能是主要的工作流界面。它们充当作用域限定的工作流包：当你需要可复用的提示词、结构、支持文件和特定执行模式时的代码图谱（Code Map）。

想在 Opus 4.5 的长编码会话后清理死代码或杂乱的 `.md` 文件？运行 `/refactor-clean`。需要测试？运行 `/tdd`、`/e2e`、`/test-coverage`。这些斜杠入口很方便，但真正持久化的单元是底层的技能。技能还可以包含代码图谱 — 让 Claude 在不消耗上下文来探索的情况下快速导航代码库的方法。

![Terminal showing chained commands](./assets/images/shortform/02-chaining-commands.jpeg)
*命令链式执行*

ECC 仍然提供 `commands/` 层，但最好将其视为迁移中的旧版斜杠入口兼容层。持久化的逻辑应放在技能中。

- **技能（Skills）**: `~/.claude/skills/` - 规范的工作流定义
- **命令（Commands）**: `~/.claude/commands/` - 旧版斜杠入口填充层（仅在仍需时使用）

```bash
# 技能结构示例
~/.claude/skills/
  pmx-guidelines.md      # 项目特定模式
  coding-standards.md    # 语言最佳实践
  tdd-workflow/          # 带 SKILL.md 的多文件技能
  security-review/       # 基于检查清单的技能
```

---

## 钩子

钩子（Hooks）是基于触发器的自动化机制，在特定事件发生时触发。与技能不同，钩子受限于工具调用和生命周期事件。

**钩子类型：**

1. **PreToolUse** - 工具执行前（验证、提醒）
2. **PostToolUse** - 工具完成后（格式化、反馈循环）
3. **UserPromptSubmit** - 消息发送时
4. **Stop** - Claude 响应完成时
5. **PreCompact** - 上下文压缩前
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
*PostToolUse 钩子执行时 Claude Code 中的反馈示例*

**专业提示：** 无需手动编写 JSON，可以使用 `hookify` 插件以对话方式创建钩子。运行 `/hookify` 并描述你需要的功能即可。

---

## 子代理

子代理（Sub-agents）是编排器（主 Claude）可以在限定作用域内委派任务的进程。它们可以在后台或前台运行，从而释放主代理的上下文。

子代理与技能配合良好 — 你可以将任务委派给能够执行技能子集的子代理，让它们自主使用这些技能。此外，还可以使用特定的工具权限对子代理进行沙箱化。

```bash
# 子代理结构示例
~/.claude/agents/
  planner.md           # 功能实现规划
  architect.md         # 系统设计决策
  tdd-guide.md         # 测试驱动开发
  code-reviewer.md     # 质量/安全审查
  security-reviewer.md # 漏洞分析
  build-error-resolver.md
  e2e-runner.md
  refactor-cleaner.md
```

请为每个子代理配置允许的工具、MCP 和权限，以进行适当的范围限定。

---

## 规则与记忆

`.rules` 文件夹包含 Claude **始终**应遵循的最佳实践 `.md` 文件。有两种方法：

1. **单一 CLAUDE.md** - 将所有内容放在一个文件中（用户或项目级别）
2. **规则文件夹** - 按关注点分组的模块化 `.md` 文件

```bash
~/.claude/rules/
  security.md      # 禁止硬编码密钥、输入验证
  coding-style.md  # 不可变性、文件组织
  testing.md       # TDD 工作流、80% 覆盖率
  git-workflow.md  # 提交格式、PR 流程
  agents.md        # 何时委派给子代理
  performance.md   # 模型选择、上下文管理
```

**规则示例：**

- 代码库中不使用表情符号
- 前端避免使用紫色系颜色
- 部署前务必测试代码
- 优先使用模块化代码而非巨型文件
- 不要提交 console.log

---

## MCP（模型上下文协议，Model Context Protocol）

MCP 将 Claude 直接连接到外部服务。它不是 API 的替代品，而是提示驱动的包装器，为信息导航提供了灵活性。

**示例：** Supabase MCP 让 Claude 无需复制粘贴即可获取特定数据，并直接在上游执行 SQL。数据库、部署平台等也是如此。

![Supabase MCP listing tables](./assets/images/shortform/04-supabase-mcp.jpeg)
*Supabase MCP 列出 public 模式中的表示例*

**Claude 内置的 Chrome：** Claude 自主控制浏览器的内置插件 MCP — 可以点击查看实际运行情况。

**重要提示：上下文窗口管理**

请精心挑选 MCP。我将所有 MCP 都放在了用户设置中，但**禁用了所有未使用的**。前往 `/plugins` 滚动查看，或运行 `/mcp`。

![/plugins interface](./assets/images/shortform/05-plugins-interface.jpeg)
*使用 /plugins 查看 MCP 的安装状态和状态*

即使在压缩前有 200k 的上下文窗口，如果启用的工具太多，也可能只剩下 70k。性能会大幅下降。

**参考标准：** 设置中可以有 20-30 个 MCP，但启用的应少于 10 个 / 活跃工具少于 80 个。

```bash
# 查看已启用的 MCP
/mcp

# 在 ~/.claude/settings.json 或当前仓库的 .mcp.json 中禁用未使用的 MCP
```

---

## 插件

插件将工具打包，便于安装，省去繁琐的手动设置。插件可以是技能 + MCP 的组合，也可以是钩子/工具的捆绑包。

**插件安装：**

```bash
# 添加市场
# @mixedbread-ai 的 mgrep 插件
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# 打开 Claude，运行 /plugins，找到新市场并安装
```

![Marketplaces tab showing mgrep](./assets/images/shortform/06-marketplaces-mgrep.jpeg)
*新安装的 Mixedbread-Grep 市场显示*

**LSP 插件**在经常在编辑器外使用 Claude Code 时特别有用。通过语言服务器协议（Language Server Protocol），它可以在不打开 IDE 的情况下为 Claude 提供实时的类型检查、定义跳转和智能补全。

```bash
# 已启用插件的示例
typescript-lsp@claude-plugins-official  # TypeScript 智能提示
pyright-lsp@claude-plugins-official     # Python 类型检查
hookify@claude-plugins-official         # 以对话方式创建钩子
mgrep@Mixedbread-Grep                   # 比 ripgrep 更好的搜索
```

与 MCP 相同的警告 — 注意上下文窗口。

---

## 提示与技巧

### 键盘快捷键

- `Ctrl+U` - 删除整行（比连续按退格键更快）
- `!` - 快速 bash 命令前缀
- `@` - 文件搜索
- `/` - 启动斜杠命令
- `Shift+Enter` - 多行输入
- `Tab` - 切换思考（Thinking）显示
- `Esc Esc` - 中断 Claude / 恢复代码

### 并行工作流

- **分支（Fork）**（`/fork`）— 分叉对话以并行执行不重叠的任务（替代排队消息的连续发送）
- **Git 工作树（Git Worktree）** — 无冲突地运行重叠的并行 Claude。每个工作树是独立的检出副本

```bash
git worktree add ../feature-branch feature-branch
# 在每个工作树中运行独立的 Claude 实例
```

### 长时间运行命令的 tmux

流式传输和监控 Claude 执行的日志/bash 进程：

```bash
tmux new -s dev
# Claude 在此执行命令，可分离后重新附加
tmux attach -t dev
```

### mgrep > grep

`mgrep` 是 ripgrep/grep 的重大改进。从插件市场安装并使用 `/mgrep` 技能。支持本地搜索和网络搜索。

```bash
mgrep "function handleSubmit"  # 本地搜索
mgrep --web "Next.js 15 app router changes"  # 网络搜索
```

### 其他实用命令

- `/rewind` - 回退到之前的状态
- `/statusline` - 自定义状态行（分支、上下文百分比、待办事项）
- `/checkpoints` - 文件级别的撤销点
- `/compact` - 手动触发上下文压缩

### GitHub Actions CI/CD

在 GitHub Actions 中为 PR 设置代码审查。配置完成后，Claude 可以自动审查 PR。

![Claude bot approving a PR](./assets/images/shortform/08-github-pr-review.jpeg)
*Claude 批准了一个修复 bug 的 PR*

### 沙箱

对有风险的操作使用沙箱模式 — Claude 在受限环境中执行，不会影响实际系统。

---

## 关于编辑器

编辑器的选择对 Claude Code 的工作流影响很大。Claude Code 可以在任何终端中运行，但与功能丰富的编辑器配合使用时，可以实现实时文件追踪、快速导航和集成命令执行。

### Zed（我的推荐）

我使用 [Zed](https://zed.dev) — 因为它用 Rust 编写，速度真的很快。启动即时，处理大型代码库毫无问题，且几乎不消耗系统资源。

**Zed + Claude Code 为何是出色的组合：**

- **速度** — 基于 Rust 的性能使得 Claude 快速编辑文件时毫无延迟。编辑器跟得上
- **代理面板集成** — Zed 的 Claude 集成让您可以实时追踪 Claude 编辑时的文件变更。无需离开编辑器即可在 Claude 引用的文件之间跳转
- **CMD+Shift+R 命令面板** — 通过可搜索的 UI 快速访问自定义斜杠命令、调试器、构建脚本
- **资源占用极低** — 在重操作期间不会与 Claude 争抢 RAM/CPU。运行 Opus 时尤为重要
- **Vim 模式** — 如果您喜欢，可以使用完整的 Vim 键位绑定

![Zed Editor with custom commands](./assets/images/shortform/09-zed-editor.jpeg)
*Zed 编辑器显示 CMD+Shift+R 自定义命令下拉菜单。右下角跟随模式以牛眼形式显示。*

**编辑器无关的提示：**

1. **分屏** — 一侧运行 Claude Code 终端，另一侧为编辑器
2. **Ctrl + G** — 在 Zed 中快速打开 Claude 当前正在处理的文件
3. **自动保存** — 启用自动保存，确保 Claude 读取的文件始终是最新的
4. **Git 集成** — 使用编辑器的 Git 功能在提交前审查 Claude 的更改
5. **文件监视器** — 大多数编辑器会自动重新加载已更改的文件，请确认已启用

### VSCode / Cursor

这也是实用的选择，与 Claude Code 配合良好。您可以选择启用 LSP 功能的终端形式（通过插件已略显冗余），也可以选择与编辑器更深度集成的匹配 UI 扩展。

![VS Code Claude Code Extension](./assets/images/shortform/10-vscode-extension.jpeg)
*VS Code 扩展将 Claude Code 的原生图形界面直接集成到 IDE 中。*

---

## 我的配置

### 插件

**已安装：**（通常同时启用的只有 4-5 个）

```markdown
ralph-wiggum@claude-code-plugins       # 循环自动化
frontend-patterns@claude-code-plugins  # UI/UX 模式
commit-commands@claude-code-plugins    # Git 工作流
security-guidance@claude-code-plugins  # 安全检查
pr-review-toolkit@claude-code-plugins  # PR 自动化
typescript-lsp@claude-plugins-official # TS 智能提示
hookify@claude-plugins-official        # 创建钩子
code-simplifier@claude-plugins-official
feature-dev@claude-code-plugins
explanatory-output-style@claude-code-plugins
code-review@claude-code-plugins
context7@claude-plugins-official       # 实时文档
pyright-lsp@claude-plugins-official    # Python 类型
mgrep@Mixedbread-Grep                  # 更好的搜索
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

关键在于 — 我配置了 14 个 MCP，但每个项目只启用 5-6 个。保持上下文窗口健康。

### 主要钩子

```json
{
  "PreToolUse": [
    { "matcher": "npm|pnpm|yarn|cargo|pytest", "hooks": ["tmux 提醒"] },
    { "matcher": "Write && .md 文件", "hooks": ["除 README/CLAUDE 外均阻止"] },
    { "matcher": "git push", "hooks": ["打开编辑器以供审查"] }
  ],
  "PostToolUse": [
    { "matcher": "Edit && .ts/.tsx/.js/.jsx", "hooks": ["prettier --write"] },
    { "matcher": "Edit && .ts/.tsx", "hooks": ["tsc --noEmit"] },
    { "matcher": "Edit", "hooks": ["grep console.log 警告"] }
  ],
  "Stop": [
    { "matcher": "*", "hooks": ["检查变更文件中的 console.log"] }
  ]
}
```

### 自定义状态行

显示用户、目录、带脏状态指示器的 git 分支、剩余上下文百分比、模型、时间、待办事项计数：

![Custom status line](./assets/images/shortform/11-statusline.jpeg)
*Mac 根目录下的状态行示例*

```
affoon:~ ctx:65% Opus 4.5 19:52
▌▌ plan mode on (shift+tab to cycle)
```

### 规则结构

```
~/.claude/rules/
  security.md      # 必需的安全检查
  coding-style.md  # 不可变性、文件大小限制
  testing.md       # TDD、80% 覆盖率
  git-workflow.md  # Conventional Commits
  agents.md        # 子代理委派规则
  patterns.md      # API 响应格式
  performance.md   # 模型选择（Haiku vs Sonnet vs Opus）
  hooks.md         # 钩子文档
```

### 子代理

```
~/.claude/agents/
  planner.md           # 功能分解
  architect.md         # 系统设计
  tdd-guide.md         # 先写测试
  code-reviewer.md     # 质量审查
  security-reviewer.md # 漏洞扫描
  build-error-resolver.md
  e2e-runner.md        # Playwright 测试
  refactor-cleaner.md  # 死代码清理
  doc-updater.md       # 保持文档同步
```

---

## 要点总结

1. **不要过度复杂化** — 将配置视为微调而非架构
2. **上下文窗口很宝贵** — 禁用未使用的 MCP 和插件
3. **并行执行** — 分叉对话、使用 git 工作树
4. **自动化重复操作** — 使用钩子进行格式化、代码检查、提醒
5. **限定子代理的作用域** — 有限的工具 = 专注的执行

---

## 参考文档

- [插件参考](https://code.claude.com/docs/en/plugins-reference)
- [钩子文档](https://code.claude.com/docs/en/hooks)
- [检查点](https://code.claude.com/docs/en/checkpointing)
- [交互模式](https://code.claude.com/docs/en/interactive-mode)
- [记忆系统](https://code.claude.com/docs/en/memory)
- [子代理](https://code.claude.com/docs/en/sub-agents)
- [MCP 概述](https://code.claude.com/docs/en/mcp-overview)

---

**注意：** 这只是部分内容。有关高级模式，请参阅[长文指南](./the-longform-guide.md)。

---

*在纽约市的 Anthropic x Forum Ventures 黑客马拉松中与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起构建 [zenith.chat](https://zenith.chat) 并获胜*
