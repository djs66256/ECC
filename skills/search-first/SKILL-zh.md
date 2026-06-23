---
name: search-first
description: 编码前调研工作流。在编写自定义代码之前，先搜索现有的工具、库和模式。调用 researcher agent（研究员代理）。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# /search-first — 先搜索，再编码

将"在实现之前先搜索现有解决方案"的工作流系统化。

## 触发条件

在以下情况下使用此 skill（技能）：
- 开始一个可能有现有解决方案的新功能
- 添加依赖或集成
- 用户要求"添加 X 功能"，而你正准备编写代码
- 在创建新的工具函数、辅助方法或抽象层之前

## 工作流

```
┌─────────────────────────────────────────────┐
│  0. TOOL AVAILABILITY PREFLIGHT             │
│     Check search channels before relying on │
│     them; report skipped channels honestly   │
├─────────────────────────────────────────────┤
│  1. NEED ANALYSIS                           │
│     Define what functionality is needed      │
│     Identify language/framework constraints  │
├─────────────────────────────────────────────┤
│  2. PARALLEL SEARCH (researcher agent)      │
│     ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│     │  npm /   │ │  MCP /   │ │  GitHub / │  │
│     │  PyPI    │ │  Skills  │ │  Web      │  │
│     └──────────┘ └──────────┘ └──────────┘  │
├─────────────────────────────────────────────┤
│  3. EVALUATE                                │
│     Score candidates (functionality, maint, │
│     community, docs, license, deps)         │
├─────────────────────────────────────────────┤
│  4. DECIDE                                  │
│     ┌─────────┐  ┌──────────┐  ┌─────────┐  │
│     │  Adopt  │  │  Extend  │  │  Build   │  │
│     │ as-is   │  │  /Wrap   │  │  Custom  │  │
│     └─────────┘  └──────────┘  └─────────┘  │
├─────────────────────────────────────────────┤
│  5. IMPLEMENT                               │
│     Install package / Configure MCP /       │
│     Write minimal custom code               │
└─────────────────────────────────────────────┘
```

## 决策矩阵

| 信号 | 行动 |
|--------|--------|
| 完全匹配、维护良好、MIT/Apache 许可证 | **采用 (Adopt)** — 直接安装使用 |
| 部分匹配、基础良好 | **扩展 (Extend)** — 安装并编写薄封装层 |
| 多个弱匹配 | **组合 (Compose)** — 结合 2-3 个小包 |
| 未找到合适的方案 | **自建 (Build)** — 编写自定义实现，但以调研结果为依据 |

## 使用方法

### 第 0 步：工具可用性预检

这是 agent（代理）指导，而非可执行的设置脚本。仅检查与你当前任务和项目相关的渠道。

| 渠道 | 检查方式 | 缺失时处理 |
|---------|-------|------------|
| 仓库搜索 | `rg --files` 和定向的 `rg` 查询 | 声明仅检查了可见文件 |
| 包注册表 | `npm --version`、`python -m pip --version` 或项目包管理器 | 使用网页/文档搜索，避免声称覆盖注册表 |
| GitHub CLI | `gh auth status` | 仅使用公开网页或本地 git 历史 |
| MCP/文档工具 | 可用工具列表或本地 MCP 配置 | 回退到官方文档/网页搜索 |
| Skills 目录 | 适用的 `ls ~/.claude/skills ~/.codex/skills` | 说明没有可用的本地 skill 目录 |

### 快速模式（内联）

在编写工具函数或添加功能之前，快速在脑中过一遍：

0. 仓库中是否已存在？→ 首先通过 `rg` 在相关模块/测试中搜索
1. 这是常见问题吗？→ 搜索 npm/PyPI
2. 是否有对应的 MCP？→ 检查 `~/.claude/settings.json` 并搜索
3. 是否有对应的 skill？→ 检查 `~/.claude/skills/`
4. 是否有 GitHub 实现/模板？→ 在编写全新代码之前，运行 GitHub 代码搜索查找维护中的 OSS

### 完整模式（代理）

对于非琐碎的功能需求，启动 researcher agent（研究员代理）：

```
Agent(subagent_type="general-purpose", prompt="
  Research existing tools for: [DESCRIPTION]
  Language/framework: [LANG]
  Constraints: [ANY]

  Search: npm/PyPI, MCP servers, Claude Code skills, GitHub
  Return: Structured comparison with recommendation
")
```

较旧的 Claude Code 文档可能将其称为 `Task(...)`；请使用当前活跃的 harness（运行框架）暴露的 agent/subagent 工具名称。

## 按类别划分的搜索快捷方式

### 开发工具
- 代码检查 (Linting) → `eslint`、`ruff`、`textlint`、`markdownlint`
- 格式化 (Formatting) → `prettier`、`black`、`gofmt`
- 测试 (Testing) → `jest`、`pytest`、`go test`
- 提交前检查 (Pre-commit) → `husky`、`lint-staged`、`pre-commit`

### AI/LLM 集成
- Claude SDK → 查阅 Context7 获取最新文档
- Prompt 管理 → 检查 MCP servers
- 文档处理 → `unstructured`、`pdfplumber`、`mammoth`

### 数据与 API
- HTTP 客户端 → `httpx` (Python)、`ky`/`undici` (Node)
- 数据验证 → `zod` (TS)、`pydantic` (Python)
- 数据库 → 优先检查 MCP servers

### 内容与发布
- Markdown 处理 → `remark`、`unified`、`markdown-it`
- 图片优化 → `sharp`、`imagemin`

## 集成点

### 与 planner agent（规划代理）的集成
Planner 应在第一阶段（架构审查）之前调用 researcher：
- Researcher 识别可用工具
- Planner 将工具纳入实现计划
- 避免在计划中出现"重复造轮子"的情况

### 与 architect agent（架构代理）的集成
Architect 应就以下事项咨询 researcher：
- 技术栈决策
- 集成模式发现
- 现有参考架构

### 与 iterative-retrieval skill（迭代检索技能）的集成
结合使用以进行渐进式发现：
- 第一轮：广泛搜索（npm、PyPI、MCP）
- 第二轮：详细评估最佳候选方案
- 第三轮：测试与项目约束的兼容性

## 示例

### 示例 1："添加死链检查"
```
Need: Check markdown files for broken links
Search: npm "markdown dead link checker"
Found: textlint-rule-no-dead-link (score: 9/10)
Action: ADOPT — npm install textlint-rule-no-dead-link
Result: Zero custom code, battle-tested solution
```

### 示例 2："添加 HTTP 客户端封装"
```
Need: Resilient HTTP client with retries and timeout handling
Search: npm "http client retry", PyPI "httpx retry"
Found: got (Node) with retry plugin, httpx (Python) with built-in retry
Action: ADOPT — use got/httpx directly with retry config
Result: Zero custom code, production-proven libraries
```

### 示例 3："添加配置文件检查工具"
```
Need: Validate project config files against a schema
Search: npm "config linter schema", "json schema validator cli"
Found: ajv-cli (score: 8/10)
Action: ADOPT + EXTEND — install ajv-cli, write project-specific schema
Result: 1 package + 1 schema file, no custom validation logic
```

## 反模式

- **直接上手编码 (Jumping to code)**：未检查是否存在现有工具就编写工具函数
- **忽略 MCP**：未检查是否已有 MCP server 提供该能力
- **静默跳过 (Silent skipping)**：搜索渠道不可用时报告"未找到任何内容"
- **过度自定义 (Over-customizing)**：对库的封装过重，导致失去其优势
- **依赖膨胀 (Dependency bloat)**：为一个小功能安装一个庞大的包
