---
translated_from: AGENTS.md
translated_at: 2026-06-21
---

# Codex CLI 的 ECC

本文档补充根目录的 `AGENTS.md`，提供针对 Codex 的专项指导。

## 模型推荐

| 任务类型 | 推荐模型 |
|-----------|------------------|
| 日常编码、测试、格式化 | GPT 5.5 |
| 复杂功能、架构设计 | GPT 5.5 |
| 调试、重构 | GPT 5.5 |
| 安全审查 | GPT 5.5 |

## 技能发现

技能从 `.agents/skills/` 目录自动加载。每个技能包含：
- `SKILL.md` — 详细说明与工作流
- `agents/openai.yaml` — Codex 接口元数据

可用技能：
- tdd-workflow — 测试驱动开发，覆盖率 80% 以上
- security-review — 综合安全检查清单
- coding-standards — 通用编码规范
- frontend-patterns — React/Next.js 模式
- frontend-slides — 视口安全的 HTML 演示文稿及 PPTX 转网页转换
- article-writing — 基于笔记和语音参考的长文写作
- content-engine — 平台原生社交内容与再利用
- market-research — 注明来源的市场与竞品调研
- investor-materials — 演示文稿、备忘录、模型、一页纸概览
- investor-outreach — 个性化的投资者外联与跟进
- backend-patterns — API 设计、数据库、缓存
- e2e-testing — Playwright E2E 测试
- eval-harness — 评估驱动开发
- strategic-compact — 上下文管理
- api-design — REST API 设计模式
- verification-loop — 构建、测试、代码检查、类型检查、安全
- deep-research — 基于 firecrawl 和 exa MCP 的多来源调研
- exa-search — 通过 Exa MCP 实现的面向网页、代码和公司的神经搜索
- claude-api — Anthropic Claude API 模式与 SDK
- x-api — X/Twitter API 集成，支持发帖、讨论串和分析
- crosspost — 多平台内容分发
- fal-ai-media — 通过 fal.ai 实现 AI 图像/视频/音频生成
- dmux-workflows — 基于 dmux 的多智能体编排

## MCP 服务器

将项目本地的 `.codex/config.toml` 视为 ECC 的默认 Codex 基线。当前 ECC 基线启用了 GitHub、Context7、Exa、Memory、Playwright 和 Sequential Thinking；仅在任务确实需要时才在 `~/.codex/config.toml` 中添加更重的扩展。

ECC 规范化的 Codex 配置段名称为 `[mcp_servers.context7]`。启动器包仍为 `@upstash/context7-mcp`；仅对 TOML 段名称进行规范化，以便与 `codex mcp list` 和参考配置保持一致。

### 自动 config.toml 合并

同步脚本（`scripts/sync-ecc-to-codex.sh`）使用基于 Node.js 的 TOML 解析器，将 ECC 的 MCP 服务器安全合并到 `~/.codex/config.toml` 中：

- **默认仅新增** — 缺失的 ECC 服务器会被追加；已有服务器从不修改或删除。
- **7 个受管理服务器** — Supabase、Playwright、Context7、Exa、GitHub、Memory、Sequential Thinking。
- **规范化命名** — ECC 以 `[mcp_servers.context7]` 管理 Context7；更新时将旧的 `[mcp_servers.context7-mcp]` 条目视为别名。
- **包管理器感知** — 使用项目配置的包管理器（npm/pnpm/yarn/bun），而非硬编码 `pnpm`。
- **漂移警告** — 若已有服务器的配置与 ECC 推荐不一致，脚本会记录一条警告。
- **`--update-mcp`** — 显式将所有 ECC 管理的服务器替换为最新推荐配置（安全移除子表，如 `[mcp_servers.supabase.env]`）。
- **用户配置始终保留** — ECC 管理段落之外的自定义服务器、参数、环境变量和凭据从不被触碰。

## 外部操作边界

默认将网络化工具视为只读。在用户请求的范围内可以自由搜索、查看和起草，但在发布、推送、合并、开启付费任务、调度远程智能体、修改第三方资源或修改凭据之前，需要获得用户的明确批准。

当审批状态不明确时，生成本地方案或草稿产物，而非执行外部操作。保留用户配置和私有状态，除非用户明确要求进行限定范围的更改。

## 多智能体支持

Codex 现已支持实验性 `features.multi_agent` 标志背后的多智能体工作流。

- 在 `.codex/config.toml` 中通过 `[features] multi_agent = true` 启用
- 在 `[agents.<name>]` 下定义项目级角色
- 将每个角色指向 `.codex/agents/` 下的 TOML 层
- 在 Codex CLI 中使用 `/agent` 检查和引导子智能体

本仓库中的示例角色配置：
- `.codex/agents/explorer.toml` — 只读证据收集
- `.codex/agents/reviewer.toml` — 正确性/安全审查
- `.codex/agents/docs-researcher.toml` — API 与发布说明验证

## 与 Claude Code 的主要区别

| 特性 | Claude Code | Codex CLI |
|---------|------------|-----------|
| 钩子 | 8 种以上事件类型 | 暂不支持 |
| 上下文文件 | CLAUDE.md + AGENTS.md | 仅 AGENTS.md |
| 技能 | 通过插件加载的技能 | `.agents/skills/` 目录 |
| 命令 | `/slash` 命令 | 基于指令 |
| 智能体 | 子智能体 Task 工具 | 通过 `/agent` 和 `[agents.<name>]` 角色实现多智能体 |
| 安全 | 基于钩子的执行保障 | 基于指令 + 沙箱 |
| MCP | 完整支持 | 通过 `config.toml` 和 `codex mcp add` 支持 |

## 无钩子场景下的安全保障

由于 Codex 缺少钩子，安全执行采用基于指令的方式：
1. 始终在系统边界验证输入
2. 绝不硬编码密钥 — 使用环境变量
3. 在提交前运行 `npm audit` / `pip audit`
4. 每次推送前审查 `git diff`
5. 在配置中使用 `sandbox_mode = "workspace-write"`
