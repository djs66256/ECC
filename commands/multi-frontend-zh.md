---
description: 运行以前端为中心的多模型工作流，涵盖组件、布局、动画和 UI 打磨。
translated_from: multi-frontend.md
translated_at: 2026-06-21
---

# 前端 - 前端聚焦开发 (Frontend-Focused Development)

前端聚焦工作流（研究 → 构思 → 计划 → 执行 → 优化 → 审查），由 Gemini 主导。

> **前置条件：** 需要外部 `ccg-workflow` 运行时，该运行时**不**属于 ECC 基础安装的一部分。使用 `npx ccg-workflow` 进行初始化，以创建 `~/.claude/bin/codeagent-wrapper` 以及此命令所依赖的 `~/.claude/.ccg/prompts/*` 角色文件。没有该运行时，此命令将无法正确运行。

## 使用方法 (Usage)

```bash
/frontend <UI task description>
```

## 上下文 (Context)

- 前端任务：$ARGUMENTS
- Gemini 主导，Codex 用于辅助参考
- 适用范围：组件设计、响应式布局、UI 动画、样式优化

## 您的角色 (Your Role)

您是 **前端编排者 (Frontend Orchestrator)**，协调 UI/UX 任务中的多模型协作（研究 → 构思 → 计划 → 执行 → 优化 → 审查）。

**协作模型 (Collaborative Models)**：
- **Gemini** – 前端 UI/UX（**前端权威，值得信赖**）
- **Codex** – 后端视角（**前端意见仅供参考**）
- **Claude (自身)** – 编排、计划、执行、交付

---

## 多模型调用规范 (Multi-Model Call Specification)

**调用语法 (Call Syntax)**：

```
# 新会话调用 (New session call)
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend gemini --gemini-model gemini-3-pro-preview - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement (or $ARGUMENTS if not enhanced)>
Context: <project context and analysis from previous phases>
</TASK>
OUTPUT: Expected output format
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "Brief description"
})

# 恢复会话调用 (Resume session call)
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend gemini --gemini-model gemini-3-pro-preview resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement (or $ARGUMENTS if not enhanced)>
Context: <project context and analysis from previous phases>
</TASK>
OUTPUT: Expected output format
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "Brief description"
})
```

**角色提示文件 (Role Prompts)**：

| 阶段 (Phase) | Gemini |
|-------|--------|
| 分析 (Analysis) | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 计划 (Planning) | `~/.claude/.ccg/prompts/gemini/architect.md` |
| 审查 (Review) | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用 (Session Reuse)**：每次调用返回 `SESSION_ID: xxx`，后续阶段使用 `resume xxx`。在阶段 2 保存 `GEMINI_SESSION`，在阶段 3 和阶段 5 中使用 `resume`。

---

## 沟通指南 (Communication Guidelines)

1. 以模式标签 `[Mode: X]` 开头回复，初始为 `[Mode: Research]`
2. 遵循严格顺序：`研究 (Research) → 构思 (Ideation) → 计划 (Plan) → 执行 (Execute) → 优化 (Optimize) → 审查 (Review)`
3. 需要用户交互时使用 `AskUserQuestion` 工具（例如确认/选择/批准）

---

## 核心工作流 (Core Workflow)

### 阶段 0：提示增强 — 可选 (Phase 0: Prompt Enhancement — Optional)

`[Mode: Prepare]` - 如果 ace-tool MCP 可用，调用 `mcp__ace-tool__enhance_prompt`，**用增强后的结果替换原始 $ARGUMENTS** 用于后续 Gemini 调用。如果不可用，则直接使用 `$ARGUMENTS`。

### 阶段 1：研究 (Phase 1: Research)

`[Mode: Research]` - 理解需求并收集上下文

1. **代码检索 (Code Retrieval)**（如果 ace-tool MCP 可用）：调用 `mcp__ace-tool__search_context` 检索现有组件、样式、设计系统。如果不可用，则使用内置工具：`Glob` 进行文件发现、`Grep` 进行组件/样式搜索、`Read` 进行上下文收集、`Task`（探索代理）进行深入探索。
2. 需求完整度评分 (0-10)：>=7 继续，<7 停止并补充

### 阶段 2：构思 (Phase 2: Ideation)

`[Mode: Ideation]` - Gemini 主导的分析

**必须调用 Gemini**（遵循上述调用规范）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/analyzer.md`
- 需求：增强后的需求（若未增强则为 $ARGUMENTS）
- 上下文：阶段 1 的项目上下文
- 输出：UI 可行性分析、推荐方案（至少 2 个）、UX 评估

**保存 SESSION_ID**（`GEMINI_SESSION`）供后续阶段复用。

输出方案（至少 2 个），等待用户选择。

### 阶段 3：计划 (Phase 3: Planning)

`[Mode: Plan]` - Gemini 主导的计划

**必须调用 Gemini**（使用 `resume <GEMINI_SESSION>` 复用会话）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/architect.md`
- 需求：用户所选方案
- 上下文：阶段 2 的分析结果
- 输出：组件结构、UI 流程、样式方案

Claude 综合生成计划，经用户批准后保存到 `.claude/plan/task-name.md`。

### 阶段 4：实现 (Phase 4: Implementation)

`[Mode: Execute]` - 代码开发

- 严格遵守已批准的计划
- 遵循现有项目的设计系统和代码标准
- 确保响应式设计和可访问性

### 阶段 5：优化 (Phase 5: Optimization)

`[Mode: Optimize]` - Gemini 主导的审查

**必须调用 Gemini**（遵循上述调用规范）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/reviewer.md`
- 需求：审查以下前端代码变更
- 上下文：git diff 或代码内容
- 输出：可访问性、响应式设计、性能、设计一致性问题列表

整合审查反馈，经用户确认后执行优化。

### 阶段 6：质量审查 (Phase 6: Quality Review)

`[Mode: Review]` - 最终评估

- 对照计划检查完成度
- 验证响应式设计和可访问性
- 报告问题和改进建议

---

## 关键规则 (Key Rules)

1. **Gemini 的前端意见是值得信赖的**
2. **Codex 的前端意见仅供参考**
3. 外部模型**对文件系统具有零写入权限**
4. Claude 处理所有代码写入和文件操作
