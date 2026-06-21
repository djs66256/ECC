# Backend - 以后端为中心的开发

以后端为中心的工作流（调研 → 构思 → 规划 → 实现 → 优化 → 审查），由 Codex 主导。

> **前提条件:** 此命令需要外部 `ccg-workflow` 运行时。该运行时**不包含**在基础 ECC 安装中。请运行 `npx ccg-workflow` 进行初始化，以配置此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。缺少此运行时，该命令将无法正常运行。

## 使用方法

```bash
/backend <后端任务描述>
```

## 上下文

- 后端任务: $ARGUMENTS
- Codex 主导，Gemini 作为辅助参考
- 适用范围: API 设计、算法实现、数据库优化、业务逻辑

## 角色

您作为**后端协调员 (Backend Orchestrator)**，协调服务器端任务的多模型协作（调研 → 构思 → 规划 → 实现 → 优化 → 审查）。

**协作模型**:
- **Codex** – 后端逻辑、算法（**后端权威、可信赖**）
- **Gemini** – 前端视角（**后端意见仅供参考**）
- **Claude（自身）** – 协调、规划、实现、交付

---

## 多模型调用规范

**调用语法**:

```
# 新建会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend codex - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <强化后的需求（若未强化则为 $ARGUMENTS）>
Context: <前一阶段的项目上下文和分析>
</TASK>
OUTPUT: 期望的输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简洁描述"
})

# 恢复会话调用
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend codex resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <强化后的需求（若未强化则为 $ARGUMENTS）>
Context: <前一阶段的项目上下文和分析>
</TASK>
OUTPUT: 期望的输出格式
EOF",
  run_in_background: false,
  timeout: 3600000,
  description: "简洁描述"
})
```

**角色提示词**:

| 阶段 | Codex |
|-------|-------|
| 分析 | `~/.claude/.ccg/prompts/codex/analyzer.md` |
| 规划 | `~/.claude/.ccg/prompts/codex/architect.md` |
| 审查 | `~/.claude/.ccg/prompts/codex/reviewer.md` |

**会话复用**: 每次调用返回 `SESSION_ID: xxx`。后续阶段请使用 `resume xxx`。在阶段 2 保存 `CODEX_SESSION`，在阶段 3 和 5 使用 `resume`。

---

## 沟通指南

1. 在响应开始时添加模式标签 `[Mode: X]`，初始为 `[Mode: Research]`
2. 遵循严格顺序: `Research → Ideation → Plan → Execute → Optimize → Review`
3. 必要时使用 `AskUserQuestion` 工具与用户交互（例如：确认/选择/审批）

---

## 核心工作流

### 阶段 0: 提示词强化（可选）

`[Mode: Prepare]` - 如果 ace-tool MCP 可用，调用 `mcp__ace-tool__enhance_prompt`，**将原始 $ARGUMENTS 替换为强化结果用于后续 Codex 调用**。如果不可用，则直接使用 `$ARGUMENTS`。

### 阶段 1: 调研

`[Mode: Research]` - 理解需求并收集上下文

1. **获取代码**（如果 ace-tool MCP 可用）: 调用 `mcp__ace-tool__search_context` 获取现有 API、数据模型、服务架构。如果不可用，则使用内置工具: 使用 `Glob` 搜索文件，使用 `Grep` 搜索符号/API，使用 `Read` 收集上下文，使用 `Task`（Explore 代理）进行更深入的探索。
2. 需求完整性得分（0-10）: >=7 则继续，<7 则停止并补充

### 阶段 2: 构思

`[Mode: Ideation]` - Codex 主导的分析

**需要调用 Codex**（遵循上述调用规范）:
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/analyzer.md`
- Requirement: 强化后的需求（若未强化则为 $ARGUMENTS）
- Context: 阶段 1 的项目上下文
- OUTPUT: 技术可行性分析、推荐解决方案（至少 2 个）、风险评估

保存 **SESSION_ID**（`CODEX_SESSION`）以供后续阶段复用。

输出解决方案（至少 2 个），等待用户选择。

### 阶段 3: 规划

`[Mode: Plan]` - Codex 主导的规划

**需要调用 Codex**（使用 `resume <CODEX_SESSION>` 复用会话）:
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/architect.md`
- Requirement: 用户选择的解决方案
- Context: 阶段 2 的分析结果
- OUTPUT: 文件结构、函数/类设计、依赖关系

Claude 整合规划，在用户审批后保存到 `.claude/plan/task-name.md`。

### 阶段 4: 实现

`[Mode: Execute]` - 代码开发

- 严格遵循已批准的规划
- 遵循现有项目的代码标准
- 确保错误处理、安全性和性能优化

### 阶段 5: 优化

`[Mode: Optimize]` - Codex 主导的审查

**需要调用 Codex**（遵循上述调用规范）:
- ROLE_FILE: `~/.claude/.ccg/prompts/codex/reviewer.md`
- Requirement: 审查以下后端代码变更
- Context: git diff 或代码内容
- OUTPUT: 安全、性能、错误处理、API 合规性问题列表

整合审查反馈，在用户确认后执行优化。

### 阶段 6: 质量审查

`[Mode: Review]` - 最终评估

- 对照规划检查完成度
- 运行测试验证功能
- 报告问题和建议

---

## 重要规则

1. **Codex 的后端意见是可信的**
2. **Gemini 的后端意见仅供参考**
3. 外部模型**对文件系统无写入权限**
4. Claude 处理所有代码编写和文件操作
