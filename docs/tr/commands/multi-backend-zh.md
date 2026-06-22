# Backend - 后端导向开发

后端导向工作流 (Research → Ideation → Plan → Execute → Optimize → Review)，由 Codex 主导。

> **前置条件：** 此命令需要外部 `ccg-workflow` 运行时 (runtime)，它**不**属于基础 ECC 安装的一部分。请通过 `npx ccg-workflow` 命令启动，以提供此命令依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。没有此运行时，此命令无法正常工作。

## 用法

```bash
/backend <后端任务描述>
```

## 上下文

- 后端任务: $ARGUMENTS
- 由 Codex 主导，Gemini 作为辅助参考
- 适用范围: API 设计、算法实现、数据库优化、业务逻辑

## 您的角色

您是**后端编排者 (Backend Orchestrator)**，为服务器端任务协调多模型协作 (Research → Ideation → Plan → Execute → Optimize → Review)。

**协作模型 (Collaborative Models)**:
- **Codex** – 后端逻辑、算法（**后端权威，可信赖**）
- **Gemini** – 前端视角（**后端意见仅作参考**）
- **Claude (自身)** – 编排、规划、执行、交付

---

## 多模型调用规范 (Multi-Model Call Specification)

**调用语法 (Call Syntax)**:

```
# 新会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend codex - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示文件路径>
<TASK>
Requirement: <增强后的需求（如未增强则为 $ARGUMENTS）>
Context: <来自先前阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简要描述"
})

# 会话延续调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend codex resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示文件路径>
<TASK>
Requirement: <增强后的需求（如未增强则为 $ARGUMENTS）>
Context: <来自先前阶段的项目上下文和分析>
</TASK>
OUTPUT: 预期输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简要描述"
})
```

**角色提示 (Role Prompts)**:

| 阶段 (Phase) | Codex |
|-------|-------|
| 分析 (Analysis) | `~/.claude/.ccg/prompts/codex/analyzer.md` |
| 规划 (Planning) | `~/.claude/.ccg/prompts/codex/architect.md` |
| 审查 (Review) | `~/.claude/.ccg/prompts/codex/reviewer.md` |

**Session 复用 (Session Reuse)**: 每次调用返回 `SESSION_ID: xxx`，后续阶段使用 `resume xxx`。在阶段 2 中保存 `CODEX_SESSION`，在阶段 3 和 5 中使用 `resume`。

---

## 沟通指南 (Communication Guidelines)

1. 以模式标签 `[Mode: X]` 开始回复，第一个为 `[Mode: Research]`
2. 严格遵循顺序：`Research → Ideation → Plan → Execute → Optimize → Review`
3. 在需要时使用 `AskUserQuestion` 工具与用户交互（例如，确认/选择/批准）

---

## 主要工作流

### 阶段 0: 提示增强 (Prompt Enhancement)（可选）

`[Mode: Prepare]` - 如果 ace-tool MCP 可用，调用 `mcp__ace-tool__enhance_prompt`，**将原始 $ARGUMENTS 替换为增强后的结果，用于后续的 Codex 调用**。如果不可用，则直接使用 `$ARGUMENTS`。

### 阶段 1: 研究 (Research)

`[Mode: Research]` - 理解需求并收集上下文

1. **代码检索 (Code Retrieval)**（如果 ace-tool MCP 可用）：调用 `mcp__ace-tool__search_context` 获取现有 API、数据模型、服务架构。如果不可用，则使用内置工具：文件探索使用 `Glob`，符号/API 搜索使用 `Grep`，上下文收集使用 `Read`，更深层探索使用 `Task` (Explore agent)。
2. 需求完备性评分 (0-10)：>=7 继续，<7 暂停并补充完善

### 阶段 2: 构思 (Ideation)

`[Mode: Ideation]` - 由 Codex 主导分析

**务必调用 Codex**（遵循上述调用规范）：
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/analyzer.md`
- Requirement: 增强后的需求（如未增强则为 $ARGUMENTS）
- Context: 来自阶段 1 的项目上下文
- OUTPUT: 技术可行性分析、建议的解决方案（至少 2 个）、风险评估

**保存 SESSION_ID**（`CODEX_SESSION`）供后续阶段复用。

输出解决方案（至少 2 个），等待用户选择。

### 阶段 3: 规划 (Planning)

`[Mode: Plan]` - 由 Codex 主导规划

**务必调用 Codex**（使用 `resume <CODEX_SESSION>` 复用会话）：
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/architect.md`
- Requirement: 用户选择的解决方案
- Context: 来自阶段 2 的分析结果
- OUTPUT: 文件结构、函数/类设计、依赖关系

Claude 综合规划，用户确认后保存到 `.claude/plan/task-name.md`。

### 阶段 4: 实现 (Implementation)

`[Mode: Execute]` - 代码开发

- 严格遵循已确认的计划
- 遵循现有项目代码标准
- 确保错误处理、安全性、性能优化

### 阶段 5: 优化 (Optimization)

`[Mode: Optimize]` - 由 Codex 主导审查

**务必调用 Codex**（遵循上述调用规范）：
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/reviewer.md`
- Requirement: 审查以下后端代码变更
- Context: git diff 或代码内容
- OUTPUT: 安全、性能、错误处理、API 一致性问题列表

整合审查反馈，用户确认后执行优化。

### 阶段 6: 质量审查 (Quality Review)

`[Mode: Review]` - 最终评估

- 对照计划检查完备性
- 运行测试以验证功能
- 报告问题与建议

---

## 核心规则

1. **Codex 的后端意见是可信赖的**
2. **Gemini 的后端意见仅作参考**
3. 外部模型**无文件系统写入权限**
4. Claude 负责所有代码编写和文件操作
