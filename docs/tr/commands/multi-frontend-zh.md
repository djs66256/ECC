---
translated_from: multi-frontend.md
translated_at: 2026-06-22
---

# Frontend - 前端导向开发 (Frontend-Odakli Gelistirme)

Gemini 主导的前端导向工作流：Research（调研）→ Ideation（构思）→ Plan（计划）→ Execute（执行）→ Optimize（优化）→ Review（审查）。

> **前置条件：** 此命令需要外部 `ccg-workflow` 运行时，该运行时**不属于**基础 ECC 安装的一部分。请使用 `npx ccg-workflow` 命令启动，以提供此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。没有此运行时，此命令将无法正常工作。

## 使用方法

```bash
/frontend <UI 任务描述>
```

## 上下文 (Context)

- Frontend 任务：$ARGUMENTS
- Gemini 主导，Codex 作为辅助参考
- 适用范围：组件设计、响应式布局、UI 动画、样式优化

## 你的角色

你是 **前端编排者 (Frontend Orchestrator)**，负责为 UI/UX 任务协调多模型协作（Research → Ideation → Plan → Execute → Optimize → Review）。

**协作模型 (Collaborative Models)**：
- **Gemini** – 前端 UI/UX（**前端权威，可信赖**）
- **Codex** – 后端视角（**前端意见仅供参考**）
- **Claude (自身)** – 编排、规划、执行、交付

---

## 多模型调用规范 (Multi-Model Cagri Spesifikasyonu)

**调用语法 (Cagri Sozdizimi)**：

```
# 新建会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend gemini --gemini-model gemini-3-pro-preview - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <增强后的需求（如未增强则为 $ARGUMENTS）>
Context: <来自之前阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简要描述"
})

# 会话延续调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend gemini --gemini-model gemini-3-pro-preview resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <增强后的需求（如未增强则为 $ARGUMENTS）>
Context: <来自之前阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简要描述"
})
```

**角色提示词 (Role Prompts)**：

| 阶段 (Phase) | Gemini |
|-------|--------|
| 分析 (Analysis) | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 规划 (Planning) | `~/.claude/.ccg/prompts/gemini/architect.md` |
| 审查 (Review) | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用 (Session Reuse)**：每次调用返回 `SESSION_ID: xxx`，后续阶段使用 `resume xxx`。在阶段 2 保存 `GEMINI_SESSION`，在阶段 3 和阶段 5 中使用 `resume`。

---

## 通信指南 (Iletisim Yonergeleri)

1. 响应以模式标签 `[Mode: X]` 开头，首个为 `[Mode: Research]`
2. 严格遵守顺序：`Research → Ideation → Plan → Execute → Optimize → Review`
3. 必要时使用 `AskUserQuestion` 工具进行用户交互（例如确认/选择/批准）

---

## 主要工作流 (Ana Is Akisi)

### 阶段 0：提示词增强 — 可选 (Prompt Enhancement)

`[Mode: Prepare]` — 如果 ace-tool MCP 可用，调用 `mcp__ace-tool__enhance_prompt`，**用增强后的结果替换原始 $ARGUMENTS 用于后续 Gemini 调用**。如果不可用，则直接使用 `$ARGUMENTS`。

### 阶段 1：调研 (Research)

`[Mode: Research]` — 理解需求并收集上下文

1. **代码检索 (Code Retrieval)**（如果 ace-tool MCP 可用）：调用 `mcp__ace-tool__search_context` 获取现有组件、样式、设计系统。如果不可用，则使用内置工具：使用 `Glob` 进行文件发现，使用 `Grep` 进行组件/样式搜索，使用 `Read` 收集上下文，使用 `Task`（Explore agent）进行更深入的探索。
2. 需求完整度评分（0-10）：>=7 则继续，<7 则停止并补充完善

### 阶段 2：构思 (Ideation)

`[Mode: Ideation]` — Gemini 主导分析

**务必调用 Gemini**（遵循上述调用规范）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/analyzer.md`
- Requirement：增强后的需求（如未增强则为 $ARGUMENTS）
- Context：来自阶段 1 的项目上下文
- OUTPUT：UI 可行性分析、推荐的解决方案（至少 2 个）、UX 评估

**保存 SESSION_ID**（记为 `GEMINI_SESSION`）供后续阶段复用。

输出解决方案（至少 2 个），等待用户选择。

### 阶段 3：规划 (Planning)

`[Mode: Plan]` — Gemini 主导规划

**务必调用 Gemini**（使用 `resume <GEMINI_SESSION>` 复用会话）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/architect.md`
- Requirement：用户选择的解决方案
- Context：来自阶段 2 的分析结果
- OUTPUT：组件结构、UI 流程、样式方案

Claude 综合规划，经用户确认后保存至 `.claude/plan/task-name.md`。

### 阶段 4：实现 (Implementation)

`[Mode: Execute]` — 代码开发

- 严格遵守已确认的计划
- 遵循现有项目设计系统和代码标准
- 确保响应式 (Responsiveness) 和可访问性 (Accessibility)

### 阶段 5：优化 (Optimization)

`[Mode: Optimize]` — Gemini 主导审查

**务必调用 Gemini**（遵循上述调用规范）：
- ROLE_FILE：`~/.claude/.ccg/prompts/gemini/reviewer.md`
- Requirement：审查以下前端代码变更
- Context：git diff 或代码内容
- OUTPUT：可访问性、响应式、性能、设计一致性问题列表

整合审查反馈，等待用户确认后执行优化。

### 阶段 6：质量审查 (Quality Review)

`[Mode: Review]` — 最终评估

- 对照计划检查完成度
- 验证响应式和可访问性
- 报告问题和建议

---

## 核心规则 (Ana Kurallar)

1. **Gemini 的前端意见可信赖**
2. **Codex 的前端意见仅供参考**
3. 外部模型**零文件系统写入权限**
4. Claude 负责所有代码编写和文件操作
