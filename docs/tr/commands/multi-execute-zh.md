# Execute - 多模型协同执行 (Multi-Model Collaborative Execution)

多模型协同执行 - 从计划获取原型 (prototype) → Claude 重构并实现 → 多模型审计 (multi-model audit) 与交付。

> **前提条件：** 此命令需要外部的 `ccg-workflow` 运行时，它**不是**基础 ECC 安装的一部分。请使用 `npx ccg-workflow` 命令启动，以提供此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。没有此运行时，此命令将无法正常工作。

$ARGUMENTS

---

## 主要协议 (Main Protocols)

- **语言协议 (Language Protocol)**：与工具/模型交互时使用**英语**，与用户以其自身语言沟通
- **代码主权 (Code Sovereignty)**：外部模型具有**零文件系统写入权限**，所有修改均由 Claude 执行
- **脏原型重构 (Dirty Prototype Refactoring)**：将 Codex/Gemini 的 Unified Diff 视为"脏原型 (dirty prototype)"，需重构为生产级代码
- **止损机制 (Stop-Loss Mechanism)**：在当前阶段输出通过验证之前，不进入下一阶段
- **前置条件 (Prerequisite)**：仅在用户对 `/ccg:plan` 输出明确回答"Y"后执行（若缺失，先获取确认）

---

## 多模型调用规范 (Multi-Model Call Specification)

**调用语法** (并行: 使用 `run_in_background: true`)：

```
# 会话延续调用 (推荐) - Implementation Prototype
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

# 新建会话调用 - Implementation Prototype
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

**审计调用语法 (Audit Call Syntax)** (Code Review / 审计)：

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
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意尾部空格）；codex 使用空字符串

**角色提示 (Role Prompts)**：

| Phase (阶段) | Codex | Gemini |
|-------|-------|--------|
| Implementation (实现) | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/frontend.md` |
| Review (审查) | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用 (Session Reuse)**：如果 `/ccg:plan` 提供了 `SESSION_ID`，使用 `resume <SESSION_ID>` 以复用上下文 (context)。

**等待后台任务 (Wait for Background Tasks)** (最大超时 600000ms = 10 分钟)：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要提示**：
- 必须指定 `timeout: 600000`，否则默认的 30 秒会导致过早超时
- 若 10 分钟后仍未完成，继续使用 `TaskOutput` 进行轮询，**切勿终止进程**
- 如果因超时而跳过等待，**务必调用 `AskUserQuestion` 询问用户是否要继续等待或终止任务**

---

## 执行工作流 (Execution Workflow)

**执行任务 (Execute Task)**：$ARGUMENTS

### 阶段 0: 读取计划 (Phase 0: Read Plan)

`[Mode: Prepare]`

1. **识别输入类型 (Identify Input Type)**：
   - 计划文件路径（例如 `.claude/plan/xxx.md`）
   - 直接任务描述 (direct task description)

2. **读取计划内容 (Read Plan Content)**：
   - 如果提供了计划文件路径，读取并解析
   - 提取：任务类型 (task type)、实现步骤 (implementation steps)、关键文件 (key files)、SESSION_ID

3. **执行前确认 (Pre-Execution Confirmation)**：
   - 如果输入为"直接任务描述"或计划缺少 `SESSION_ID` / 关键文件：先获取用户确认
   - 若无法确认用户已对计划回答"Y"：在继续之前重新获取确认

4. **任务类型路由 (Task Type Routing)**：

   | Task Type (任务类型) | Detection (检测依据) | Route (路由目标) |
   |-----------|-----------|-------|
   | **Frontend (前端)** | 页面、组件、UI、样式、布局 | Gemini |
   | **Backend (后端)** | API、接口、数据库、逻辑、算法 | Codex |
   | **Fullstack (全栈)** | 同时包含前端和后端 | Codex ∥ Gemini 并行 |

---

### 阶段 1: 快速上下文检索 (Phase 1: Fast Context Retrieval)

`[Mode: Retrieval]`

**如果 ace-tool MCP 可用**，用于快速上下文检索 (context retrieval)：

根据计划中的"关键文件 (Key Files)"列表，调用 `mcp__ace-tool__search_context`：

```
mcp__ace-tool__search_context({
  query: "<基于计划内容的语义查询，包含关键文件、模块、函数名称>",
  project_root_path: "$PWD"
})
```

**检索策略 (Retrieval Strategy)**：
- 从计划的"关键文件"表中提取目标路径
- 构建语义查询：入口文件、依赖模块、相关类型定义 (type definitions)
- 如果结果不足，追加 1-2 次递归检索 (recursive retrieval)

**如果 ace-tool MCP 不可用**，回退 (fallback) 使用 Claude Code 内置工具：
1. **Glob**：从计划的"关键文件"表中查找目标文件（例如 `Glob("src/components/**/*.tsx")`）
2. **Grep**：在代码库中搜索关键符号、函数名称、类型定义
3. **Read**：读取发现的文件以收集完整上下文 (context)
4. **Task (Explore agent)**：使用 `Task` 配合 `subagent_type: "Explore"` 进行更广泛的探索

**检索后处理 (Post-Retrieval)**：
- 整理获取的代码片段 (snippet)
- 确认实现的完整上下文 (context)
- 进入阶段 3

---

### 阶段 3: 获取原型 (Phase 3: Prototype Acquisition)

`[Mode: Prototype]`

**根据任务类型路由 (Route by Task Type)**：

#### 路由 A: 前端/UI/样式 → Gemini

**限制 (Limit)**：上下文 < 32k token

1. 调用 Gemini（使用 `~/.claude/.ccg/prompts/gemini/frontend.md`）
2. 输入：计划内容 + 检索到的上下文 + 目标文件
3. 输出：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Gemini 是前端设计权威，其 CSS/React/Vue 原型是最终的视觉基础**
5. **警告**：忽略 Gemini 的后端逻辑建议
6. 如果计划中包含 `GEMINI_SESSION`：优先使用 `resume <GEMINI_SESSION>`

#### 路由 B: 后端/逻辑/算法 → Codex

1. 调用 Codex（使用 `~/.claude/.ccg/prompts/codex/architect.md`）
2. 输入：计划内容 + 检索到的上下文 + 目标文件
3. 输出：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Codex 是后端逻辑权威，利用其逻辑推理和调试能力**
5. 如果计划中包含 `CODEX_SESSION`：优先使用 `resume <CODEX_SESSION>`

#### 路由 C: 全栈 → 并行调用

1. **并行调用 (Parallel Calls)** (`run_in_background: true`)：
   - Gemini：处理前端部分
   - Codex：处理后端部分
2. 使用 `TaskOutput` 等待两个模型的完整结果
3. 每个模型使用计划中的相应 `SESSION_ID` 进行 `resume`（若缺失则创建新会话）

**遵循上述 `多模型调用规范` 中的 `重要提示` 说明**

---

### 阶段 4: 代码实现 (Phase 4: Code Implementation)

`[Mode: Implement]`

**根据代码主权 (Code Sovereignty) 原则，Claude 执行以下步骤**：

1. **读取 Diff**：解析 Codex/Gemini 返回的 Unified Diff Patch

2. **思维沙箱 (Mental Sandbox)**：
   - 模拟将 Diff 应用到目标文件
   - 检查逻辑一致性
   - 识别潜在的冲突或副作用

3. **重构与清理 (Refactor and Clean)**：
   - 将"脏原型 (dirty prototype)"**重构为高可读性、可维护的企业级代码**
   - 移除不必要的代码
   - 确保符合项目现有的代码标准
   - **除非必要，否则不创建注释/文档**，代码应具有自解释性

4. **最小范围 (Minimal Scope)**：
   - 修改仅限于需求范围
   - 对副作用**必须进行审查**
   - 执行有针对性的修复

5. **应用更改 (Apply Changes)**：
   - 使用 Edit/Write 工具执行实际修改
   - **只修改必要的代码**，绝不影响用户的其他现有功能

6. **自我验证 (Self-Verification)**（强烈推荐）：
   - 运行项目现有的 lint / typecheck / 测试（优先最小相关范围）
   - 如果失败：先修复回归问题，然后进入阶段 5

---

### 阶段 5: 审计与交付 (Phase 5: Audit and Delivery)

`[Mode: Audit]`

#### 5.1 自动审计 (Automatic Audit)

**在修改生效后，务必立即并行调用** Codex 和 Gemini 进行代码审查 (Code Review)：

1. **Codex 审查** (`run_in_background: true`)：
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/reviewer.md`
   - 输入：修改的 Diff + 目标文件
   - 关注点：安全性、性能、错误处理、逻辑正确性

2. **Gemini 审查** (`run_in_background: true`)：
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/reviewer.md`
   - 输入：修改的 Diff + 目标文件
   - 关注点：可访问性 (accessibility)、设计一致性、用户体验

使用 `TaskOutput` 等待两个模型的完整审查结果。优先复用阶段 3 的会话以保持上下文一致性（`resume <SESSION_ID>`）。

#### 5.2 整合与修复 (Integrate and Fix)

1. 综合 Codex + Gemini 的审查反馈
2. 根据信任规则评估：后端遵循 Codex，前端遵循 Gemini
3. 执行必要的修复
4. 必要时重复 5.1 阶段（直到风险可接受为止）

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
1. [ ] <Recommended test steps>
2. [ ] <Recommended verification steps>
```

---

## 核心规则 (Core Rules)

1. **代码主权 (Code Sovereignty)** – 所有文件修改均由 Claude 执行，外部模型无写入权限
2. **脏原型重构 (Dirty Prototype Refactoring)** – Codex/Gemini 输出视为草稿，需重构
3. **信任规则 (Trust Rules)** – 后端遵循 Codex，前端遵循 Gemini
4. **最小修改 (Minimal Changes)** – 只修改必要的代码，无副作用
5. **强制审计 (Mandatory Audit)** – 修改后必须进行多模型代码审查 (multi-model Code Review)

---

## 使用方式 (Usage)

```bash
# 执行计划文件
/ccg:execute .claude/plan/feature-name.md

# 直接执行任务（适用于已在上下文中讨论过的计划）
/ccg:execute implement user authentication based on previous plan
```

---

## 与 /ccg:plan 的关系 (Relationship with /ccg:plan)

1. `/ccg:plan` 创建计划 + SESSION_ID
2. 用户以"Y"确认
3. `/ccg:execute` 读取计划，复用 SESSION_ID，执行实现
