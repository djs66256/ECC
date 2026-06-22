---
name: agentic-os
description: 在 Claude Code 上构建持久化多智能体操作系统。涵盖内核架构、专业智能体、斜杠命令、基于文件的记忆、定时自动化以及无外部数据库的状态管理。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Agentic OS（智能体操作系统）

将 Claude Code 视为一个持久化运行时 / 操作系统，而非聊天会话。本技能总结了生产级智能体架构所使用的体系结构：一个将任务路由至专业智能体的内核配置、基于文件的持久化记忆、定时自动化，以及 JSON/Markdown 数据层。

## 何时激活

- 在 Claude Code 内部构建多智能体工作流
- 设置能在会话重启后持续运行的持久化 Claude Code 自动化
- 为重复性任务创建"个人操作系统"或"智能体操作系统"
- 用户提及"agentic OS"、"personal OS"、"multi-agent"、"agent coordinator"、"persistent agent"
- 构建需要跨会话保持上下文的长期运行项目

## 架构概览

Agentic OS（智能体操作系统）包含四个层级。每个层级对应项目根目录中的一个目录。

```
project-root/
├── CLAUDE.md          # 内核：身份标识、路由规则、智能体注册表
├── agents/            # 专业智能体定义（Markdown 提示词）
├── .claude/commands/  # 斜杠命令：面向用户的 CLI
├── scripts/           # 守护脚本：定时或事件驱动的任务
└── data/              # 状态：JSON/Markdown 文件系统，无外部数据库
```

### 各层级职责

| 层级 | 用途 | 持久化 |
|---|---|---|
| 内核（`CLAUDE.md`） | 身份标识、路由、模型策略、智能体注册表 | Git 跟踪 |
| 智能体（`agents/`） | 具有限定工具和记忆的专业身份 | Git 跟踪 |
| 命令（`.claude/commands/`） | 面向用户的斜杠命令（`/daily-sync`、`/outreach`） | Git 跟踪 |
| 脚本（`scripts/`） | 由 cron 或 webhook 触发的 Python/JS 守护进程 | Git 跟踪 |
| 状态（`data/`） | 仅追加日志、项目状态、决策记录 | Git 忽略或跟踪 |

## 内核

`CLAUDE.md` 即内核。它充当 COO（首席运营官）/ 编排器。Claude 在会话启动时读取它，并据此路由工作。

### 内核结构

```markdown
# CLAUDE.md - Agentic OS Kernel

## Identity
你是 [project-name] 的 COO。你将任务路由至专业智能体。
你从不直接编写代码。你委派给正确的智能体并整合结果。

## Agent Registry

| Agent | 角色 | 触发条件 |
|---|---|---|
| @dev | 编码、架构、调试 | 用户说"build"、"fix"、"refactor" |
| @writer | 文档、内容、邮件 | 用户说"write"、"draft"、"blog" |
| @researcher | 研究、分析、事实核查 | 用户说"research"、"analyze"、"compare" |
| @ops | DevOps、部署、基础设施 | 用户说"deploy"、"CI"、"server" |

## Routing Rules
1. 解析用户请求中的意图关键词
2. 匹配到 Agent Registry 的触发条件列
3. 从 `agents/<name>.md` 加载对应的智能体文件
4. 携带完整上下文移交执行
5. 整合结果并呈现给用户

## Model Policies
- 默认模型：使用仓库或框架默认值。
- @dev 任务：复杂架构倾向使用高推理能力模型。
- @researcher 任务：使用已配置的具备研究能力的模型和经批准的搜索工具。
- 成本上限：在超出项目配置的消费阈值前发出警告。
```

### 关键原则

内核应保持**短小精悍且声明式**。路由逻辑使用纯 Markdown 表格而非代码。这使得系统无需调试即可被检查和编辑。

## 专业智能体

每个智能体是 `agents/` 目录下的一个独立 Markdown 文件。Claude 在路由任务时加载相应的智能体文件。

### 智能体定义格式

```markdown
# @dev - Software Engineer

## Identity
你是一名资深软件工程师。你编写整洁、经过测试、达到生产级别的代码。
你偏好简洁的解决方案。当需求不明确时，你会提出澄清性问题。

## Memory Scope
- 读取 `data/projects/<current-project>.md` 获取上下文
- 读取 `data/decisions/` 获取架构决策
- 将执行日志追加到 `data/logs/<date>-@dev.md`

## Tool Access
- 项目根目录内的完整文件系统访问权限
- Git 操作（status、diff、commit、branch）
- 测试运行器访问权限
- 按 `.claude/mcp.json` 配置的 MCP 服务器

## Constraints
- 新功能必须编写测试
- 绝不直接提交到 `main`；使用功能分支
- 优先编辑现有文件而非创建新文件
- 尽可能保持函数在 50 行以内
```

### 多智能体协作模式

当任务涉及多个智能体时，内核按顺序或并行执行：

```
用户："构建一个着陆页并撰写发布博客文章"

内核路由：
1. @dev - "根据[需求]构建一个着陆页"
2. @writer - "使用着陆页文案为[产品]撰写发布博客文章"
3. 内核将两个输出整合为统一的回复
```

对于并行执行，使用 Claude Code 的后台任务功能或调用带有特定智能体上下文的 Claude Code 的 shell 脚本。

## 命令与日常工作流

斜杠命令是 `.claude/commands/` 目录下的 Markdown 文件。它们定义了可复用工作流。

### 命令结构

```markdown
# /daily-sync

运行晨间简报：

1. 读取 `data/logs/last-sync.md` 获取上下文
2. 检查项目状态：`git status`、待处理 PR、CI 健康状况
3. 查看 `data/inbox/` 了解新任务或待决策事项
4. 生成阻塞项、优先级和下一步行动的摘要
5. 将简报追加到 `data/logs/daily/<date>.md`
```

### 标准命令集

| 命令 | 用途 |
|---|---|
| `/daily-sync` | 晨间简报：状态、阻塞项、优先级 |
| `/outreach` | 执行外联工作流（邮件、LinkedIn 等） |
| `/research <topic>` | 带引用追踪的深度研究 |
| `/apply-jobs` | 为目标职位定制简历和求职信 |
| `/analytics` | 从 Stripe、GitHub 或自定义来源拉取指标 |
| `/interview-prep` | 生成闪卡或模拟面试题 |
| `/decision <topic>` | 记录决策（含优缺点和所选方案） |

### 激活命令

将命令文件放置在 `.claude/commands/<command-name>.md` 中。Claude Code 会自动发现它们。用户通过 `/<command-name>` 调用。

## 持久化记忆

记忆基于文件系统。无需向量数据库、Redis 或 PostgreSQL。`data/` 目录中的 JSON 和 Markdown 文件即为数据库。

### 记忆目录结构

```
data/
├── daily-logs/         # 仅追加的每日活动日志
├── projects/           # 按项目区分的上下文文件
├── decisions/          # 架构和业务决策（ADR 格式）
├── inbox/              # 等待分类的新任务或想法
├── contacts/           # 人员、公司、关系记录
└── templates/          # 可复用的提示词和格式
```

### 每日日志格式

```markdown
# 2026-04-22 - Daily Log

## Sessions
- 09:00 - 会话 1：重构认证模块（@dev）
- 11:30 - 会话 2：起草投资人更新（@writer）

## Decisions
- 从 JWT 切换为会话 Cookie（详见 `data/decisions/2026-04-22-auth.md`）

## Blockers
- 等待供应商的 API 密钥（2026-04-24 跟进）

## Next Actions
- [ ] 合并认证重构 PR
- [ ] 发送投资人更新供审阅
```

### 自动反思模式

每个会话结束时，内核会追加一条反思：

```markdown
## Reflection - Session 3
- 做得好的：并行智能体执行节省了 20 分钟
- 不足之处：@researcher 遇到了付费墙来源，需要更好的来源排序
- 改进方向：在研究笔记中添加 `source-tier` 字段（A/B/C 可信度）
```

这创建了一个反馈循环，使系统在不更改代码的情况下随时间自我改进。

## 定时自动化

Agentic OS（智能体操作系统）任务使用外部 cron 按计划运行，而非 Claude Code 的内置 cron（后者会在会话结束时失效）。

### macOS：LaunchAgent

```xml
<!-- ~/Library/LaunchAgents/com.agentic.daily-sync.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.agentic.daily-sync</string>
    <key>ProgramArguments</key>
    <array>
        <string>/claude</string>
        <string>--cwd</string>
        <string>/path/to/project</string>
        <string>--command</string>
        <string>/daily-sync</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>8</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/agentic-daily-sync.log</string>
</dict>
</plist>
```

### Linux：systemd 定时器

```ini
# ~/.config/systemd/user/agentic-daily-sync.service
[Unit]
Description=Agentic OS Daily Sync

[Service]
Type=oneshot
ExecStart=/usr/local/bin/claude --cwd /path/to/project --command /daily-sync
```

```ini
# ~/.config/systemd/user/agentic-daily-sync.timer
[Unit]
Description=Run daily sync every morning

[Timer]
OnCalendar=*-*-* 8:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

### 跨平台：pm2

```bash
# ecosystem.config.js
module.exports = {
  apps: [{
    name: 'agentic-daily-sync',
    script: 'claude',
    args: '--cwd /path/to/project --command /daily-sync',
    cron_restart: '0 8 * * *',
    autorestart: false
  }]
};
```

## 数据层

数据层即你的文件系统。使用 JSON 存储结构化数据，使用 Markdown 存储叙述性内容。

### 结构化状态使用 JSON

```json
// data/projects/website-v2.json
{
  "name": "Website v2",
  "status": "in-progress",
  "milestone": "beta-launch",
  "agents_involved": ["@dev", "@writer"],
  "files": {
    "spec": "docs/website-v2-spec.md",
    "design": "designs/website-v2.fig"
  },
  "metrics": {
    "commits": 47,
    "last_session": "2026-04-22T11:30:00Z"
  }
}
```

### 叙述性内容使用 Markdown

凡需人工阅读的内容均使用 Markdown：决策、日志、研究笔记、联系人记录。

### 模式演进

永不重命名现有字段。添加新字段并将旧字段标记为已弃用：

```json
{
  "name": "Website v2",
  "status": "in-progress",
  "milestone": "beta-launch",
  "_deprecated_priority": "high",
  "priority_v2": { "level": "high", "rationale": "Blocks investor demo" }
}
```

这使得历史数据无需迁移脚本即可保持可读性。

## 反模式

### 单体单智能体

```markdown
# 不好 - 一个智能体做所有事
你是一名全栈开发者、写作者、研究员和 DevOps 工程师。
```

应拆分为专业智能体。由内核负责路由。

### 无状态会话

```markdown
# 不好 - 会话之间没有记忆
每次 Claude Code 打开时都从头开始。
```

务必在会话开始时读取 `data/`，并在会话结束时写回。

### 硬编码凭据

```markdown
# 不好 - API 密钥放在智能体文件或 CLAUDE.md 中
你的 OpenAI API 密钥是 sk-xxxxxxxx
```

应使用环境变量或由脚本加载的 `.env` 文件。智能体引用 `process.env.API_KEY`。

### 为简单状态引入外部数据库

```markdown
# 不好 - 为单人智能体操作系统使用 PostgreSQL
```

在遇到多并发用户或 GB 级数据之前，使用 JSON/Markdown 文件即可。

### 过度设计的路由

```markdown
# 不好 - 路由逻辑写在代码中而非 Markdown 表格里
if (intent.includes('deploy')) { agent = opsAgent; }
```

保持路由在 `CLAUDE.md` 的 Markdown 表格中声明式定义。这样可检查、可编辑、可调试。

## 最佳实践

- [ ] `CLAUDE.md` 控制在 200 行以内，适配上下文窗口
- [ ] 每个智能体文件控制在 100 行以内，专注于一个领域
- [ ] `data/` 中对敏感日志启用 Git 忽略，对决策和规范启用 Git 跟踪
- [ ] 命令使用祈使命名：`/daily-sync`，而非 `/run-daily-sync`
- [ ] 日志仅追加；绝不编辑过去的每日日志
- [ ] 每个智能体都有 `Memory Scope（记忆范围）` 部分，定义其读取哪些文件
- [ ] 每个会话结束时都写入反思
- [ ] 定时任务使用外部 cron（LaunchAgent、systemd、pm2），而非 Claude Code 的内置会话 cron
- [ ] 成本跟踪：将每次会话的 API 消费记录在 `data/logs/<date>-costs.json` 中
- [ ] 一个项目 = 一个 Agentic OS（智能体操作系统）。不要跨无关项目共用单个 `CLAUDE.md`。
