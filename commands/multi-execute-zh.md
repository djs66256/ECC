---
description: 执行多模型实现计划，同时保留 Claude 作为唯一的文件系统写入者。
translated_from: multi-execute.md
translated_at: 2026-06-21
---

# Execute - 多模型协作执行 (Multi-Model Collaborative Execution)

多模型协作执行 — 从计划获取原型 → Claude 重构并实现 → 多模型审计与交付。

> **前置条件：** 需要外部的 `ccg-workflow` 运行时，该运行时**不属于**基础 ECC 安装的一部分。通过 `npx ccg-workflow` 初始化以配置 `~/.claude/bin/codeagent-wrapper` 及此命令依赖的 `~/.claude/.ccg/prompts/*` 角色文件。缺少该运行时，此命令将无法正常运行。

$ARGUMENTS

---

## 核心协议 (Core Protocols)

- **语言协议 (Language Protocol)**：与工具/模型交互时使用**英文**，与用户沟通时使用用户的语言
- **代码主权 (Code Sovereignty)**：外部模型具有**零文件系统写入权限**，所有修改由 Claude 执行
- **脏原型重构 (Dirty Prototype Refactoring)**：将 Codex/Gemini Unified Diff 视为"脏原型"，必须重构为生产级代码
- **止损机制 (Stop-Loss Mechanism)**：当前阶段输出未经验证前，不得进入下一阶段
- **前置条件 (Prerequisite)**：仅在用户明确对 `/ccg:plan` 输出回复"Y"后执行（如缺失，必须先确认）

---

## 多模型调用规范 (Multi-Model Call Specification)

**调用语法**（并行调用：使用 `run_in_background: true`）：

```
# Resume session 调用（推荐）- 实现原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <task description>
Context: <plan content + target files>
</TASK>
OUTPUT: Unified Diff Patch ONLY. Strictly prohibit any actual modifications.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})

# New session 调用 - 实现原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <task description>
Context: <plan content + target files>
</TASK>
OUTPUT: Unified Diff Patch ONLY. Strictly prohibit any actual modifications.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**审计调用语法 (Audit Call Syntax)**（代码审查 / 审计）：

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Scope: Audit the final code changes.
Inputs:
- The applied patch (git diff / final unified diff)
- The touched files (relevant excerpts if needed)
Constraints:
- Do NOT modify any files.
- Do NOT output tool commands that assume filesystem access.
</TASK>
OUTPUT:
1) A prioritized list of issues (severity, file, rationale)
2) Concrete fixes; if code changes are needed, include a Unified Diff Patch in a fenced code block.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**模型参数说明 (Model Parameter Notes)**：
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意尾部空格）；使用 codex 时设为空字符串

**角色提示词 (Role Prompts)**：

| 阶段 (Phase) | Codex | Gemini |
|-------|-------|--------|
| 实现 (Implementation) | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/frontend.md` |
| 审查 (Review) | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用 (Session Reuse)**：如果 `/ccg:plan` 提供了 SESSION_ID，使用 `resume <SESSION_ID>` 复用上下文。

**等待后台任务 (Wait for Background Tasks)**（最大超时 600000ms = 10 分钟）：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要 (IMPORTANT)**：
- 必须指定 `timeout: 600000`，否则默认 30 秒会导致过早超时
- 如果 10 分钟后仍未完成，继续使用 `TaskOutput` 轮询，**切勿终止进程**
- 如果因超时而跳过等待，**必须调用 `AskUserQuestion`** 询问用户是继续等待还是终止任务

---

## 执行工作流 (Execution Workflow)

**执行任务 (Execute Task)**：$ARGUMENTS

### 阶段 0：读取计划 (Phase 0: Read Plan)

`[Mode: Prepare]`

1. **识别输入类型 (Identify Input Type)**：
   - 计划文件路径（例如 `.claude/plan/xxx.md`）
   - 直接任务描述

2. **读取计划内容 (Read Plan Content)**：
   - 如果提供了计划文件路径，则读取并解析
   - 提取：任务类型、实现步骤、关键文件、SESSION_ID

3. **执行前确认 (Pre-Execution Confirmation)**：
   - 如果输入是"直接任务描述"或计划缺少 `SESSION_ID` / 关键文件：先与用户确认
   - 如果无法确认用户已对计划回复"Y"：必须在继续之前再次确认

4. **任务类型路由 (Task Type Routing)**：

   | 任务类型 (Task Type) | 检测依据 (Detection) | 路由 (Route) |
   |-----------|-----------|-------|
   | **前端 (Frontend)** | 页面、组件、UI、样式、布局 | Gemini |
   | **后端 (Backend)** | API、接口、数据库、逻辑、算法 | Codex |
   | **全栈 (Fullstack)** | 同时包含前端和后端 | Codex ∥ Gemini 并行 |

---

### 阶段 1：快速上下文检索 (Phase 1: Quick Context Retrieval)

`[Mode: Retrieval]`

**如果 ace-tool MCP 可用**，使用它进行快速上下文检索：

根据计划中的"关键文件"列表，调用 `mcp__ace-tool__search_context`：

```
mcp__ace-tool__search_context({
  query: "<semantic query based on plan content, including key files, modules, function names>",
  project_root_path: "$PWD"
})
```

**检索策略 (Retrieval Strategy)**：
- 从计划的"关键文件"表中提取目标路径
- 构建语义查询，覆盖：入口文件、依赖模块、相关类型定义
- 如果结果不足，追加 1-2 次递归检索

**如果 ace-tool MCP 不可用**，使用 Claude Code 内置工具作为备用：
1. **Glob**：从计划的"关键文件"表中查找目标文件（例如 `Glob("src/components/**/*.tsx")`）
2. **Grep**：在代码库中搜索关键符号、函数名、类型定义
3. **Read**：读取已发现的文件以获取完整上下文
4. **Task (Explore 代理)**：如需更大范围探索，使用 `Task` 配合 `subagent_type: "Explore"`

**检索完成后 (After Retrieval)**：
- 整理检索到的代码片段
- 确认实现了完整上下文
- 进入阶段 3

---

### 阶段 3：原型获取 (Phase 3: Prototype Acquisition)

`[Mode: Prototype]`

**根据任务类型路由 (Route Based on Task Type)**：

#### 路由 A：前端/UI/样式 → Gemini (Route A: Frontend/UI/Styles → Gemini)

**限制 (Limit)**：上下文 < 32k 令牌

1. 调用 Gemini（使用 `~/.claude/.ccg/prompts/gemini/frontend.md`）
2. 输入：计划内容 + 检索到的上下文 + 目标文件
3. 输出：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Gemini 是前端设计权威，其 CSS/React/Vue 原型是最终的视觉基线**
5. **警告 (WARNING)**：忽略 Gemini 的后端逻辑建议
6. 如果计划包含 `GEMINI_SESSION`：优先使用 `resume <GEMINI_SESSION>`

#### 路由 B：后端/逻辑/算法 → Codex (Route B: Backend/Logic/Algorithms → Codex)

1. 调用 Codex（使用 `~/.claude/.ccg/prompts/codex/architect.md`）
2. 输入：计划内容 + 检索到的上下文 + 目标文件
3. 输出：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Codex 是后端逻辑权威，利用其逻辑推理和调试能力**
5. 如果计划包含 `CODEX_SESSION`：优先使用 `resume <CODEX_SESSION>`

#### 路由 C：全栈 → 并行调用 (Route C: Fullstack → Parallel Calls)

1. **并行调用 (Parallel Calls)**（`run_in_background: true`）：
   - Gemini：处理前端部分
   - Codex：处理后端部分
2. 使用 `TaskOutput` 等待两个模型的完整结果
3. 每个模型使用计划中对应的 `SESSION_ID` 进行 `resume`（如缺失则创建新会话）

**遵循上方"多模型调用规范 (Multi-Model Call Specification)"中的 `IMPORTANT` 说明**

---

### 阶段 4：代码实现 (Phase 4: Code Implementation)

`[Mode: Implement]`

**Claude 作为代码主权者 (Code Sovereign) 执行以下步骤**：

1. **读取 Diff (Read Diff)**：解析 Codex/Gemini 返回的 Unified Diff Patch

2. **沙箱推演 (Mental Sandbox)**：
   - 模拟将 Diff 应用于目标文件
   - 检查逻辑一致性
   - 识别潜在冲突或副作用

3. **重构与清理 (Refactor and Clean)**：
   - 将"脏原型"重构为**高可读性、可维护、企业级代码**
   - 移除冗余代码
   - 确保符合项目现有代码标准
   - **除非必要，不生成注释/文档**，代码应具备自解释性

4. **最小范围 (Minimal Scope)**：
   - 更改仅限于需求范围
   - **必须审查 (Mandatory review)** 副作用
   - 进行针对性修正

5. **应用更改 (Apply Changes)**：
   - 使用 Edit/Write 工具执行实际修改
   - **仅修改必要的代码**，绝不影响用户的其它现有功能

6. **自我验证 (Self-Verification)**（强烈推荐）：
   - 运行项目现有的 lint / typecheck / 测试（优先最小相关范围）
   - 如果失败：先修复回归问题，然后进入阶段 5

---

### 阶段 5：审计与交付 (Phase 5: Audit and Delivery)

`[Mode: Audit]`

#### 5.1 自动审计 (Automatic Audit)

**更改生效后，必须立即并行调用** Codex 和 Gemini 进行代码审查：

1. **Codex 审查 (Codex Review)**（`run_in_background: true`）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/codex/reviewer.md`
   - 输入：更改的 Diff + 目标文件
   - 关注点：安全性、性能、错误处理、逻辑正确性

2. **Gemini 审查 (Gemini Review)**（`run_in_background: true`）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/gemini/reviewer.md`
   - 输入：更改的 Diff + 目标文件
   - 关注点：可访问性、设计一致性、用户体验

使用 `TaskOutput` 等待两个模型的完整审查结果。优先复用阶段 3 的会话（`resume <SESSION_ID>`）以保证上下文一致性。

#### 5.2 整合与修复 (Integrate and Fix)

1. 综合 Codex + Gemini 的审查反馈
2. 按信任规则权衡：后端遵循 Codex，前端遵循 Gemini
3. 执行必要的修复
4. 根据需要重复阶段 5.1（直到风险可接受）

#### 5.3 交付确认 (Delivery Confirmation)

审计通过后，向用户报告：

```markdown
## Execution Complete

### Change Summary
| File | Operation | Description |
|------|-----------|-------------|
| path/to/file.ts | Modified | Description |

### Audit Results
- Codex: <Passed/Found N issues>
- Gemini: <Passed/Found N issues>

### Recommendations
1. [ ] <Suggested test steps>
2. [ ] <Suggested verification steps>
```

---

## 关键规则 (Key Rules)

1. **代码主权 (Code Sovereignty)** — 所有文件修改由 Claude 执行，外部模型具有零写入权限
2. **脏原型重构 (Dirty Prototype Refactoring)** — Codex/Gemini 输出视为草稿，必须重构
3. **信任规则 (Trust Rules)** — 后端遵循 Codex，前端遵循 Gemini
4. **最小更改 (Minimal Changes)** — 仅修改必要代码，无副作用
5. **强制审计 (Mandatory Audit)** — 更改后必须执行多模型代码审查

---

## 使用方法 (Usage)

```bash
# Execute plan file
/ccg:execute .claude/plan/feature-name.md

# Execute task directly (for plans already discussed in context)
/ccg:execute implement user authentication based on previous plan
```

---

## 与 /ccg:plan 的关系 (Relationship with /ccg:plan)

1. `/ccg:plan` 生成计划 + SESSION_ID
2. 用户确认"Y"
3. `/ccg:execute` 读取计划，复用 SESSION_ID，执行实现
