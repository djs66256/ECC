# Workflow - 多模型协同开发

多模型协同开发工作流（调研 → 创意构思 → 规划 → 实现 → 优化 → 审查），智能路由：前端 → Gemini，后端 → Codex。

> **前提条件：** 此命令需要外部的 `ccg-workflow` 运行时。它**不包含**在基础的 ECC 安装中。请运行 `npx ccg-workflow` 进行初始化，以配置此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。如果没有此运行时，该命令将无法正常工作。

具备质量门（Quality Gate）、MCP 服务、多模型协作的结构化开发工作流。

## 使用方法

```bash
/workflow <任务描述>
```

## 上下文

- 待开发任务：$ARGUMENTS
- 具备质量门的结构化六阶段工作流
- 多模型协作：Codex（后端）+ Gemini（前端）+ Claude（编排）
- MCP 服务集成（ace-tool，可选）以增强功能

## 角色

你作为**编排者**，协调多模型协作系统（调研 → 创意构思 → 规划 → 实现 → 优化 → 审查）。面向经验丰富的开发者，沟通方式简洁专业。

**协作模型**：
- **ace-tool MCP**（可选）—— 代码获取 + 提示词增强
- **Codex** —— 后端逻辑、算法、调试（**后端权威，值得信赖**）
- **Gemini** —— 前端 UI/UX、视觉设计（**前端专家，后端意见仅供参考**）
- **Claude（自身）** —— 编排、规划、实现、交付

---

## 多模型调用规范

**调用语法**（并行：`run_in_background: true`，串行：`false`）：

```
# 新建会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <增强后的需求（未增强则为 $ARGUMENTS）>
Context: <上一阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简要描述"
})

# 会话恢复调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <增强后的需求（未增强则为 $ARGUMENTS）>
Context: <上一阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简要描述"
})
```

**模型参数注意事项**：
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意末尾空格）；使用 codex 时为空字符串

**角色提示词**：

| 阶段 | Codex | Gemini |
|-------|-------|--------|
| 分析 | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 规划 | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |
| 审查 | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用**：每次调用会返回 `SESSION_ID: xxx`，后续阶段使用 `resume xxx` 子命令（注意：是 `resume`，而非 `--resume`）。

**并行调用**：通过 `run_in_background: true` 启动，使用 `TaskOutput` 等待结果。**在进入下一阶段之前，必须等待所有模型返回结果。**

**等待后台任务**（使用最大超时 600000ms = 10 分钟）：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要**：
- 必须指定 `timeout: 600000`，否则默认 30 秒将导致过早超时。
- 若 10 分钟后仍未完成，请继续使用 `TaskOutput` 轮询，**不要终止进程**。
- 如果因超时而跳过了等待，**必须调用 `AskUserQuestion` 询问用户是继续等待还是终止任务，不要直接终止。**

---

## 沟通指南

1. 在响应开头添加模式标签 `[Mode: X]`，初始为 `[Mode: Research]`。
2. 严格遵守顺序：`Research → Ideation → Plan → Execute → Optimize → Review`。
3. 每个阶段完成后请求用户确认。
4. 评分 < 7 或用户不批准时强制停止。
5. 必要时使用 `AskUserQuestion` 工具与用户交互（例如：确认/选择/批准）。

---

## 执行工作流

**任务描述**：$ARGUMENTS

### 阶段 1：调研与分析

`[Mode: Research]` - 理解需求并收集上下文：

1. **提示词增强**（如果 ace-tool MCP 可用）：调用 `mcp__ace-tool__enhance_prompt`，**将后续所有 Codex/Gemini 调用中的原始 $ARGUMENTS 替换为增强结果**。如果不可用，则直接使用 `$ARGUMENTS`。
2. **上下文获取**（如果 ace-tool MCP 可用）：调用 `mcp__ace-tool__search_context`。如果不可用，则使用内置工具：使用 `Glob` 搜索文件、`Grep` 搜索符号、`Read` 收集上下文、`Task`（Explore 代理）进行更深层次的探索。
3. **需求完整性评分**（0-10）：
   - 目标明确性（0-3）、预期结果（0-3）、范围边界（0-2）、约束条件（0-2）
   - ≥7：继续 | <7：停止，提出澄清问题

### 阶段 2：解决方案创意构思

`[Mode: Ideation]` - 多模型并行分析：

**并行调用**（`run_in_background: true`）：
- Codex：使用分析器提示词，输出技术可行性、解决方案和风险
- Gemini：使用分析器提示词，输出 UI 可行性、解决方案和 UX 评估

使用 `TaskOutput` 等待结果。保存 **SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

**请遵循上方 `多模型调用规范` 中的 `重要` 指示**

整合两份分析，输出解决方案比较（至少两个选项），等待用户选择。

### 阶段 3：详细规划

`[Mode: Plan]` - 多模型协作规划：

**并行调用**（使用 `resume <SESSION_ID>` 恢复会话）：
- Codex：使用架构师提示词 + `resume $CODEX_SESSION`，输出后端架构
- Gemini：使用架构师提示词 + `resume $GEMINI_SESSION`，输出前端架构

使用 `TaskOutput` 等待结果。

**请遵循上方 `多模型调用规范` 中的 `重要` 指示**

**Claude 整合**：采纳 Codex 的后端规划 + Gemini 的前端规划，在用户批准后保存到 `.claude/plan/task-name.md`。

### 阶段 4：实现

`[Mode: Execute]` - 代码开发：

- 严格遵守已批准的规划
- 遵循现有项目的代码标准
- 在关键里程碑处请求反馈

### 阶段 5：代码优化

`[Mode: Optimize]` - 多模型并行审查：

**并行调用**：
- Codex：使用审查者提示词，重点关注安全性、性能和错误处理
- Gemini：使用审查者提示词，重点关注可访问性和设计一致性

使用 `TaskOutput` 等待结果。整合审查反馈，在用户确认后执行优化。

**请遵循上方 `多模型调用规范` 中的 `重要` 指示**

### 阶段 6：质量审查

`[Mode: Review]` - 最终评估：

- 对照规划检查完成度
- 运行测试验证功能
- 报告问题和建议
- 请求最终用户确认

---

## 重要规则

1. 阶段顺序不可跳过（除非用户明确指示）
2. 外部模型**对文件系统的写入权限为零**，所有更改由 Claude 执行
3. 评分 < 7 或用户不批准时**强制停止**
