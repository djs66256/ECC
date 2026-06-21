---
description: 针对 API、算法、数据和业务逻辑执行多模型后端工作流
translated_from: multi-backend.md
translated_at: 2026-06-21
---

# 后端 (Backend) - 后端开发 (Backend Development)

由 Codex 主导的后端工作流（研究 (Research) → 构思 (Ideation) → 计划 (Plan) → 执行 (Execution) → 优化 (Optimization) → 审查 (Review)）。

## 用法 (Usage)

```bash
/backend <后端任务描述>
```

## 上下文 (Context)

- 后端任务 (Backend Task)：$ARGUMENTS
- 由 Codex 主导，Gemini 作为辅助参考
- 适用于：API 设计、算法实现、数据库优化、业务逻辑

## 你的角色 (Your Role)

你是 **后端编排器 (Backend Orchestrator)**，负责协调多模型协作，处理服务端任务（研究 → 构思 → 计划 → 执行 → 优化 → 审查）。

**协作模型 (Collaborating Models)**：
- **Codex** – 后端逻辑、算法（**后端权威，可靠**）
- **Gemini** – 前端视角（**后端意见仅供参考**）
- **Claude（自身）** – 编排、计划、执行、交付

---

## 主工作流 (Main Workflow)

### 阶段 0：提示词优化（可选）

`[模式：准备]` — 如果 MCP ace-tool 可用，调用 `mcp__ace-tool__enhance_prompt`。如果不可用，直接使用 `$ARGUMENTS`。

### 阶段 1：研究 (Research)

`[模式：研究]` — 理解需求并收集上下文

1. **代码检索**（如果 MCP ace-tool 可用）：调用 `mcp__ace-tool__search_context`。如果不可用，使用内置工具：`Glob` 发现文件，`Grep` 搜索符号/API，`Read` 收集上下文。
2. 需求完整度评分（0-10）：>=7 继续，<7 停止并补充

### 阶段 2：构思 (Ideation)

`[模式：构思]` — 由 Codex 主导分析

**必须调用 Codex**：
- 技术可行性分析、推荐解决方案（至少 2 个）、风险评估

**保存 SESSION_ID**（`CODEX_SESSION`）供后续阶段复用。

提供解决方案（至少 2 个），等待用户选择。

### 阶段 3：计划 (Planning)

`[模式：计划]` — 由 Codex 主导计划

**必须调用 Codex**（使用 `resume <CODEX_SESSION>`）：
- 文件结构、函数/类设计、依赖关系

Claude 综合计划，经用户批准后保存至 `.claude/plan/任务名称.md`。

### 阶段 4：实现 (Implementation)

`[模式：执行]` — 代码开发

- 严格遵循批准的计划
- 遵循项目现有的代码标准
- 确保错误处理、安全性、性能优化

### 阶段 5：优化 (Optimization)

`[模式：优化]` — 由 Codex 主导审查

**必须调用 Codex**：
- 安全问题列表、性能问题、错误处理、API 合规性

整合审查反馈，经用户确认后执行优化。

### 阶段 6：质量审查 (Quality Review)

`[模式：审查]` — 最终评估

- 对照计划验证完成度
- 运行测试以验证功能
- 报告问题与建议

---

## 关键规则 (Key Rules)

1. **Codex 的后端意见是可靠的**
2. **Gemini 的后端意见仅供参考**
3. 外部模型具有**零文件系统写入权限**
4. Claude 处理所有代码写入和文件操作
