---
name: workspace-surface-audit
description: 审计当前活跃的仓库、MCP (Model Context Protocol) 服务器、插件、连接器、环境表面和工具链配置，然后推荐最高价值的 ECC (Everything Claude Code) 原生技能、钩子、代理和操作工作流。当用户希望帮助设置 Claude Code 或了解其环境中实际可用的能力时使用。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# 工作空间表面审计 (Workspace Surface Audit)

只读审计技能，用于回答"这个工作空间和机器目前实际上能做什么，以及我们应该添加或启用什么？"

这是 ECC 原生版本的设置审计插件。除非用户明确要求后续实现，否则不会修改文件。

## 何时使用 (When to Use)

- 用户说"设置 Claude Code"、"推荐自动化"、"我应该使用什么插件或 MCP？"或"我缺少什么？"
- 在安装更多技能、钩子或连接器之前审计机器或仓库
- 对比官方市场插件与 ECC 原生覆盖范围
- 审查 `.env`、`.mcp.json`、插件设置或已连接的应用表面，以发现缺失的工作流层
- 决定一个能力应该以技能、钩子、代理、MCP 还是外部连接器的形式实现

## 不可协商的规则 (Non-Negotiable Rules)

- 绝不打印秘密值。仅展示提供商名称、能力名称、文件路径以及密钥或配置是否存在。
- 当 ECC 能够合理拥有该表面时，优先选择 ECC 原生工作流，而非通用的"安装另一个插件"建议。
- 将外部插件视为基准和灵感来源，而非权威的产品边界。
- 清晰区分三类事项：
  - 当前已可用
  - 可用但 ECC 未良好封装
  - 不可用且需要新的集成

## 审计输入 (Audit Inputs)

仅检查回答当前问题所需的文件和设置：

1. 仓库表面 (Repo surface)
   - `package.json`、锁定文件、语言标记、框架配置、`README.md`
   - `.mcp.json`、`.lsp.json`、`.claude/settings*.json`、`.codex/*`
   - `AGENTS.md`、`CLAUDE.md`、安装清单、钩子配置
2. 环境表面 (Environment surface)
   - 当前仓库及明显相邻的 ECC 工作空间中的 `.env*` 文件
   - 仅展示密钥名称，如 `STRIPE_API_KEY`、`TWILIO_AUTH_TOKEN`、`FAL_KEY`
3. 已连接工具表面 (Connected tool surface)
   - 已安装的插件、已启用的连接器、MCP 服务器、LSP (Language Server Protocol) 及应用集成
4. ECC 表面 (ECC surface)
   - 已有的技能、命令、钩子、代理和安装模块，这些已覆盖当前需求

## 审计流程 (Audit Process)

### 阶段 1: 清点现有内容 (Phase 1: Inventory What Exists)

生成一份简洁的清点清单：

- 活跃的工具链目标
- 已安装的插件和已连接的应用
- 已配置的 MCP 服务器
- 已配置的 LSP 服务器
- 通过密钥名称推断的基于环境变量的服务
- 已与工作空间相关的现有 ECC 技能

如果某个表面仅以原始形式存在，请明确指出。例如：

- "Stripe 可通过已连接应用使用，但 ECC 缺少一个计费操作 (billing-operator) 技能"
- "Google Drive 已连接，但尚无 ECC 原生的 Google Workspace 操作工作流"

### 阶段 2: 对照官方和已安装表面进行基准测试 (Phase 2: Benchmark Against Official and Installed Surfaces)

将工作空间与以下内容进行对比：

- 与设置、审查、文档、设计或工作流质量重叠的官方 Claude 插件
- Claude 或 Codex 中本地安装的插件
- 用户当前已连接的应用表面

不要仅罗列名称。对于每次对比，回答以下问题：

1. 它们实际做什么
2. ECC 是否已具备同等能力
3. ECC 是否仅有原始基础
4. ECC 是否完全缺失该工作流

### 阶段 3: 将差距转化为 ECC 决策 (Phase 3: Turn Gaps Into ECC Decisions)

对于每一个实际存在的差距，推荐正确的 ECC 原生形态：

| 差距类型 | 推荐的 ECC 形态 |
|----------|----------------|
| 可重复的操作工作流 | 技能 (Skill) |
| 自动执行或副作用 | 钩子 (Hook) |
| 专业化的委派角色 | 代理 (Agent) |
| 外部工具桥接 | MCP 服务器或连接器 |
| 安装/引导指导 | 设置或审计技能 |

当需求属于操作型而非基础设施型时，默认推荐编排现有工具的用户面向技能。

## 输出格式 (Output Format)

按以下顺序返回五个部分：

1. **当前表面 (Current surface)**
   - 当前已经可用的内容
2. **对等功能 (Parity)**
   - ECC 已匹配或超越基准的地方
3. **仅有原始基础的差距 (Primitive-only gaps)**
   - 工具存在，但 ECC 缺少一个清晰的操作技能
4. **缺失的集成 (Missing integrations)**
   - 尚不可用的能力
5. **接下来的 3-5 个优先行动 (Top 3-5 next moves)**
   - 具体的 ECC 原生新增内容，按影响排序

## 推荐规则 (Recommendation Rules)

- 每个类别最多推荐 1-2 个最高价值的想法。
- 偏向具有明确用户意图和业务价值的技能：
  - 设置审计 (setup audit)
  - 计费/客户运营 (billing/customer ops)
  - 问题/项目运营 (issue/program ops)
  - Google Workspace 运营 (Google Workspace ops)
  - 部署/运维控制 (deployment/ops control)
- 如果连接器是公司特定的，仅在其确实可用或对用户工作流明显有用时才推荐。
- 如果 ECC 已有强大的原始基础，建议编写封装技能而非发明全新的子系统。

## 理想成果 (Good Outcomes)

- 用户可以立即看到哪些已连接、哪些缺失、以及 ECC 下一步应该拥有什么。
- 推荐内容足够具体，无需再次调研即可在仓库中实现。
- 最终回答围绕工作流而非 API 品牌进行组织。
