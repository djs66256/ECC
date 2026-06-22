---
name: blueprint
description: >-
  将一句话目标转化为多会话、多智能体（multi-agent）工程项目的分步构建计划。每个步骤都包含独立的上下文摘要（context brief），使新智能体能够冷启动（cold-start）执行。包含对抗性审查关卡（adversarial review gate）、依赖关系图（dependency graph）、并行步骤检测、反模式目录（anti-pattern catalog）和计划变更协议（plan mutation protocol）。触发时机：当用户请求复杂多PR任务的计划、蓝图或路线图，或描述需要多个会话的工作时。不触发时机：任务可在单个PR或少于3次工具调用内完成，或用户说"直接做"时。
metadata:
  origin: community
translated_from: blueprint/SKILL.md
translated_at: 2026-06-22
---

# Blueprint（蓝图）— 构建计划生成器

将一句话目标转化为分步构建计划，任何编码智能体都能冷启动执行。

## 何时使用

- 将大型功能拆分为多个 PR，并明确依赖顺序
- 规划跨多个会话的重构或迁移
- 协调跨子智能体（sub-agent）的并行工作流
- 任何会话间上下文丢失会导致返工的任务

**不要使用**于可在单个 PR、少于 3 次工具调用内完成的任务，或当用户说"直接做"时。

## 工作原理

Blueprint 运行一个 5 阶段流水线：

1. **研究（Research）** — 预检（git、gh 认证、远程仓库、默认分支），然后读取项目结构、现有计划和记忆文件以收集上下文。
2. **设计（Design）** — 将目标拆分为每个 PR 大小的步骤（通常 3-12 步）。为每个步骤分配依赖边、并行/串行顺序、模型层级（最强 vs 默认）和回滚策略。
3. **起草（Draft）** — 将独立的 Markdown 计划文件写入 `plans/` 目录。每个步骤包含上下文摘要、任务列表、验证命令和退出标准——以便新智能体无需阅读先前步骤即可执行任何步骤。
4. **审查（Review）** — 将对抗性审查委托给最强模型子智能体（如 Opus），依据检查清单和反模式目录进行审查。在最终定稿前修复所有关键问题。
5. **注册（Register）** — 保存计划、更新记忆索引，并向用户呈现步骤数量和并行度摘要。

Blueprint 自动检测 git/gh 的可用性。在 git + GitHub CLI 可用时，生成完整的分支/PR/CI 工作流计划。不可用时，切换到直接模式（原地编辑，无分支）。

## 示例

### 基本用法

```
/blueprint myapp "migrate database to PostgreSQL"
```

生成 `plans/myapp-migrate-database-to-postgresql.md`，包含如下步骤：
- 步骤 1：添加 PostgreSQL 驱动和连接配置
- 步骤 2：为每个表创建迁移脚本
- 步骤 3：更新仓储层以使用新驱动
- 步骤 4：针对 PostgreSQL 添加集成测试
- 步骤 5：移除旧的数据库代码和配置

### 多智能体项目

```
/blueprint chatbot "extract LLM providers into a plugin system"
```

生成包含尽可能多的并行步骤的计划（例如，"实现 Anthropic 插件"和"实现 OpenAI 插件"在插件接口步骤完成后并行运行）、模型层级分配（接口设计步骤使用最强模型，实现步骤使用默认模型），以及每一步之后验证的不变量（如"所有现有测试通过"、"核心代码中无 provider 导入"）。

## 主要特性

- **冷启动执行（Cold-start execution）** — 每个步骤包含独立的上下文摘要。无需先前上下文。
- **对抗性审查关卡（Adversarial review gate）** — 每个计划由最强模型子智能体根据检查清单进行审查，涵盖完整性、依赖正确性和反模式检测。
- **分支/PR/CI 工作流** — 内置于每个步骤中。在无 git/gh 时优雅降级到直接模式。
- **并行步骤检测** — 依赖关系图识别没有共享文件或输出依赖的步骤。
- **计划变更协议（Plan mutation protocol）** — 步骤可通过正式协议和审计轨迹进行拆分、插入、跳过、重新排序或放弃。
- **零运行时风险** — 纯 Markdown 技能。整个仓库仅包含 `.md` 文件——无钩子、无 Shell 脚本、无可执行代码、无 `package.json`、无构建步骤。安装或调用时除了 Claude Code 原生 Markdown 技能加载器外，没有任何代码运行。

## 安装

本技能随 Everything Claude Code 一起提供。安装 ECC 后无需单独安装。

### 完整 ECC 安装

如果您从 ECC 仓库检出版本工作，请使用以下命令验证技能是否存在：

```bash
test -f skills/blueprint/SKILL.md
```

后续更新时，请在更新前审阅 ECC 差异：

```bash
cd /path/to/everything-claude-code
git fetch origin main
git log --oneline HEAD..origin/main       # review new commits before updating
git checkout <reviewed-full-sha>          # pin to a specific reviewed commit
```

### 独立供应商安装

如果您在完整 ECC 安装之外仅供应商（vendoring）此技能，请将经审阅的文件从 ECC 仓库复制到 `~/.claude/skills/blueprint/SKILL.md`。供应商副本没有 git 远程仓库，因此请通过从经审阅的 ECC 提交重新复制文件来更新，而不是运行 `git pull`。

## 要求

- Claude Code（用于 `/blueprint` 斜杠命令）
- Git + GitHub CLI（可选——启用完整的分支/PR/CI 工作流；Blueprint 会检测缺失并自动切换到直接模式）

## 来源

灵感来自 antbotlab/blueprint——上游项目和参考设计。
