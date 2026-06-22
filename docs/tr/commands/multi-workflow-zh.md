# Workflow - 多模型协作开发 (Multi-Model Isbirlikci Gelistirme)

多模型协作开发工作流 (Research → Ideation → Plan → Execute → Optimize → Review)，通过智能路由：前端 (Frontend) → Gemini，后端 (Backend) → Codex。

> **前置条件：** 此命令需要外部 `ccg-workflow` 运行时 (runtime)，它**不属于**基础 ECC 安装的一部分。请通过 `npx ccg-workflow` 命令启动，以提供此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。没有此运行时，此命令将无法正常工作。

通过质量检查点、MCP 服务和多模型协作 (multi-model collaboration) 构建的结构化开发工作流。

## 使用方法

```bash
/workflow <任务描述>
```

## 上下文

- 待开发任务：$ARGUMENTS
- 包含质量检查点的 6 阶段结构化工作流
- 多模型协作：Codex (后端) + Gemini (前端) + Claude (编排/orkestrasyon)
- MCP 服务集成 (ace-tool，可选) 用于高级功能

## 您的角色

您是**编排者 (Orkestrator)**，协调多模型协作系统 (Research → Ideation → Plan → Execute → Optimize → Review)。为有经验的开发者保持简洁专业的沟通。

**协作模型 (Isbirlikci Modeller)**：
- **ace-tool MCP** (可选) – 代码检索 (Code retrieval) + 提示增强 (Prompt enhancement)
- **Codex** – 后端逻辑、算法、调试 (**后端权威，可靠**)
- **Gemini** – 前端 UI/UX、视觉设计 (**前端专家，后端意见仅供参考**)
- **Claude (自身)** – 编排 (orkestrasyon)、规划、执行、交付

---

## 多模型调用规范 (Multi-Model Cagri Spesifikasyonu)

**调用语法** (并行: `run_in_background: true`，顺序: `false`)：

```
# 新建会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement (veya enhance edilmediyse $ARGUMENTS)>
Context: <önceki fazlardan proje context'i ve analiz>
</TASK>
OUTPUT: Expected output format
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})

# 继续会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement (veya enhance edilmediyse $ARGUMENTS)>
Context: <önceki fazlardan proje context'i ve analiz>
</TASK>
OUTPUT: Expected output format
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**模型参数说明**：
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview` (注意尾部空格)；Codex 使用空字符串

**角色提示文件 (Role Prompts)**：

| 阶段 | Codex | Gemini |
|-------|-------|--------|
| 分析 (Analysis) | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 规划 (Planning) | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |
| 审查 (Review) | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用 (Session Reuse)**：每次调用返回 `SESSION_ID: xxx`，后续阶段使用 `resume xxx` 子命令 (注意：是 `resume`，而非 `--resume`)。

**并行调用**：使用 `run_in_background: true` 启动，通过 `TaskOutput` 等待结果。**在进入下一阶段之前，必须等待所有模型返回**。

**等待后台任务** (使用最大超时 600000ms = 10 分钟)：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要**：
- 必须指定 `timeout: 600000`，否则默认 30 秒会导致过早超时。
- 10 分钟后仍未完成，继续使用 `TaskOutput` 轮询 (polling)，**绝对不能终止进程**。
- 如果因超时而跳过等待，**必须通过 `AskUserQuestion` 询问用户是否继续等待或终止任务。绝对不能直接终止。**

---

## 沟通指南

1. 回复以模式标签 `[Mode: X]` 开头，第一个为 `[Mode: Research]`。
2. 严格遵循顺序：`Research → Ideation → Plan → Execute → Optimize → Review`。
3. 每个阶段完成后请求用户确认。
4. 评分 < 7 或用户未确认时强制停止。
5. 必要时使用 `AskUserQuestion` 工具与用户交互 (例如，确认/选择/审批)。

## 何时使用外部编排

当需要在并行 worker 之间拆分任务时，使用外部 tmux/worktree 编排；这些 worker 需要隔离的 git 状态、独立的终端或单独的构建/测试运行。对于轻量级分析、规划或审查，使用进程内子 agent (in-process subagent)，主会话保持为唯一写入者。

```bash
node scripts/orchestrate-worktrees.js .claude/plan/workflow-e2e-test.json --execute
```

---

## 执行工作流

**任务描述**：$ARGUMENTS

### 阶段 1：研究与分析 (Research & Analysis)

`[Mode: Research]` - 理解需求并收集上下文：

1. **提示增强 (Prompt Enhancement)** (如果 ace-tool MCP 可用)：调用 `mcp__ace-tool__enhance_prompt`，将**原始 $ARGUMENTS 替换为增强后的结果，用于所有后续的 Codex/Gemini 调用**。如果不可用，直接使用 `$ARGUMENTS`。
2. **上下文检索 (Context Retrieval)** (如果 ace-tool MCP 可用)：调用 `mcp__ace-tool__search_context`。如果不可用，使用内置工具：文件发现用 `Glob`，符号搜索用 `Grep`，上下文收集用 `Read`，更深层探索用 `Task` (探索 agent)。
3. **需求完整性评分 (Requirement Tamamlilik Skoru)** (0-10)：
   - 目标清晰度 (0-3)，预期结果 (0-3)，范围边界 (0-2)，约束条件 (0-2)
   - ≥7：继续 | <7：停止，提出澄清性问题

### 阶段 2：解决方案构思 (Solution Ideation)

`[Mode: Ideation]` - 多模型并行分析：

**并行调用** (`run_in_background: true`)：
- Codex：使用分析器提示 (Analyzer prompt)，输出技术可行性、解决方案、风险
- Gemini：使用分析器提示 (Analyzer prompt)，输出 UI 可行性、解决方案、UX 评估

通过 `TaskOutput` 等待结果。**保存 SESSION_ID** (`CODEX_SESSION` 和 `GEMINI_SESSION`)。

**遵循上述 `多模型调用规范` 中的 `重要` 说明**

综合两个分析结果，输出解决方案对比 (至少 2 个选项)，等待用户选择。

### 阶段 3：详细规划 (Detailed Planning)

`[Mode: Plan]` - 多模型协作规划：

**并行调用** (使用 `resume <SESSION_ID>` 继续会话)：
- Codex：使用架构师提示 (Architect prompt) + `resume $CODEX_SESSION`，输出后端架构
- Gemini：使用架构师提示 (Architect prompt) + `resume $GEMINI_SESSION`，输出前端架构

通过 `TaskOutput` 等待结果。

**遵循上述 `多模型调用规范` 中的 `重要` 说明**

**Claude 综合**：采纳 Codex 后端计划 + Gemini 前端计划，在用户确认后保存到 `.claude/plan/task-name.md`。

### 阶段 4：实施 (Implementation)

`[Mode: Execute]` - 代码开发：

- 严格遵守已批准的计划
- 遵循现有项目代码标准
- 在重要里程碑处请求反馈

### 阶段 5：代码优化 (Code Optimization)

`[Mode: Optimize]` - 多模型并行审查：

**并行调用**：
- Codex：使用审查者提示 (Reviewer prompt)，专注于安全、性能、错误处理
- Gemini：使用审查者提示 (Reviewer prompt)，专注于可访问性 (accessibility)、设计一致性

通过 `TaskOutput` 等待结果。整合审查反馈，在用户确认后执行优化。

**遵循上述 `多模型调用规范` 中的 `重要` 说明**

### 阶段 6：质量审查 (Quality Review)

`[Mode: Review]` - 最终评估：

- 对照计划检查完整性
- 运行测试以验证功能性
- 报告问题和建议
- 请求最终用户确认

---

## 核心规则

1. 阶段顺序不可跳过 (除非用户明确指示)
2. 外部模型**零文件系统写入权限**，所有变更由 Claude 执行
3. 评分 < 7 或用户未确认时**强制停止**
