---
description: 创建多模型实现计划，且不修改生产代码。
translated_from: multi-plan.md
translated_at: 2026-06-21
---

# 计划 - 多模型协同规划 (Multi-Model Collaborative Planning)

多模型协同规划 - 上下文检索 + 双模型分析 → 生成逐步实现计划。

> **前置条件：** 需要外部 `ccg-workflow` 运行时，该运行时**不**属于 ECC 基础安装包。使用 `npx ccg-workflow` 进行初始化，以配置 `~/.claude/bin/codeagent-wrapper` 以及本命令依赖的 `~/.claude/.ccg/prompts/*` 角色文件。如果没有该运行时，本命令将无法正常运行。

$ARGUMENTS

---

## 核心协议 (Core Protocols)

- **语言协议 (Language Protocol)**：与工具/模型交互时使用**英文**，与用户交流时使用用户所用语言
- **强制并行 (Mandatory Parallel)**：Codex/Gemini 调用**必须**使用 `run_in_background: true`（包括单模型调用，以避免阻塞主线程）
- **代码主权 (Code Sovereignty)**：外部模型**没有文件系统写入权限**，所有代码修改由 Claude 执行
- **止损机制 (Stop-Loss Mechanism)**：在当前阶段输出验证通过之前，不得进入下一阶段
- **仅规划 (Planning Only)**：本命令允许读取上下文并写入 `.claude/plan/*` 计划文件，但**绝不修改生产代码**

---

## 多模型调用规范 (Multi-Model Call Specification)

**调用语法**（并行：使用 `run_in_background: true`）：

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement>
Context: <retrieved project context>
</TASK>
OUTPUT: Step-by-step implementation plan with pseudo-code. DO NOT modify any files.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**模型参数说明**：
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意末尾有空格）；使用 codex 时留空字符串

**角色提示词 (Role Prompts)**：

| 阶段 (Phase) | Codex | Gemini |
|-------|-------|--------|
| 分析 (Analysis) | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 规划 (Planning) | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |

**会话复用 (Session Reuse)**：每次调用返回 `SESSION_ID: xxx`（通常由包装器输出），**必须保存**以便后续 `/ccg:execute` 使用。

**等待后台任务**（最大超时时间 600000ms = 10 分钟）：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要**：
- 必须指定 `timeout: 600000`，否则默认 30 秒会导致过早超时
- 如果 10 分钟后仍未完成，继续使用 `TaskOutput` 轮询，**绝不能终止进程**
- 如果因超时而跳过等待，**必须**调用 `AskUserQuestion` 询问用户是否继续等待或终止任务

---

## 执行工作流 (Execution Workflow)

**规划任务**：$ARGUMENTS

### 阶段 1：完整上下文检索 (Phase 1: Full Context Retrieval)

`[模式: 研究 (Mode: Research)]`

#### 1.1 提示增强 (Prompt Enhancement)（必须先执行）

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__enhance_prompt` 工具：

```
mcp__ace-tool__enhance_prompt({
  prompt: "$ARGUMENTS",
  conversation_history: "<last 5-10 conversation turns>",
  project_root_path: "$PWD"
})
```

等待增强后的提示，**将所有后续阶段中的原始 $ARGUMENTS 替换为增强结果**。

**如果 ace-tool MCP 不可用**：跳过此步骤，后续所有阶段直接使用原始 `$ARGUMENTS`。

#### 1.2 上下文检索 (Context Retrieval)

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__search_context` 工具：

```
mcp__ace-tool__search_context({
  query: "<semantic query based on enhanced requirement>",
  project_root_path: "$PWD"
})
```

- 使用自然语言构建语义查询（Where/What/How）
- **绝不相信假设作答**

**如果 ace-tool MCP 不可用**，使用 Claude Code 内置工具作为回退方案：
1. **Glob**：按模式查找相关文件（例如 `Glob("**/*.ts")`、`Glob("src/**/*.py")`）
2. **Grep**：搜索关键符号、函数名、类定义（例如 `Grep("className|functionName")`）
3. **Read**：读取发现到的文件以获取完整上下文
4. **Task（Explore 代理）**：如需更深入探索，使用 `subagent_type: "Explore"` 的 `Task` 在整个代码库中搜索

#### 1.3 完整性检查 (Completeness Check)

- 必须获取相关类、函数、变量的**完整定义和签名**
- 如果上下文不足，触发**递归检索**
- 输出优先级：入口文件 + 行号 + 关键符号名；仅在必要时添加最小代码片段以消除歧义

#### 1.4 需求对齐 (Requirement Alignment)

- 如果需求仍有歧义，**必须**输出引导性问题给用户
- 直到需求边界清晰（不遗漏、不冗余）

### 阶段 2：多模型协同分析 (Phase 2: Multi-Model Collaborative Analysis)

`[模式: 分析 (Mode: Analysis)]`

#### 2.1 分发输入 (Distribute Inputs)

**并行调用** Codex 和 Gemini（`run_in_background: true`）：

向两个模型分发**原始需求**（不预设意见）：

1. **Codex 后端分析 (Codex Backend Analysis)**：
   - 角色提示文件 (ROLE_FILE)：`~/.claude/.ccg/prompts/codex/analyzer.md`
   - 关注点：技术可行性、架构影响、性能考量、潜在风险
   - 输出：多角度解决方案 + 利弊分析

2. **Gemini 前端分析 (Gemini Frontend Analysis)**：
   - 角色提示文件 (ROLE_FILE)：`~/.claude/.ccg/prompts/gemini/analyzer.md`
   - 关注点：UI/UX 影响、用户体验、视觉设计
   - 输出：多角度解决方案 + 利弊分析

使用 `TaskOutput` 等待两个模型的完整结果。**保存 SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

#### 2.2 交叉验证 (Cross-Validation)

整合各视角并进行迭代优化：

1. **识别共识**（强信号）
2. **识别分歧**（需要权衡）
3. **优势互补**：后端逻辑遵循 Codex，前端设计遵循 Gemini
4. **逻辑推理**：消除解决方案中的逻辑漏洞

#### 2.3（可选但推荐）双模型计划草案 (Dual-Model Plan Draft)

为降低 Claude 合成计划时遗漏风险，可并行让两个模型输出"计划草案"（仍然**不允许**修改文件）：

1. **Codex 计划草案**（后端权威）：
   - 角色提示文件 (ROLE_FILE)：`~/.claude/.ccg/prompts/codex/architect.md`
   - 输出：逐步计划 + 伪代码（关注点：数据流/边界情况/错误处理/测试策略）

2. **Gemini 计划草案**（前端权威）：
   - 角色提示文件 (ROLE_FILE)：`~/.claude/.ccg/prompts/gemini/architect.md`
   - 输出：逐步计划 + 伪代码（关注点：信息架构/交互/无障碍/视觉一致性）

使用 `TaskOutput` 等待两个模型的完整结果，记录其建议中的关键差异。

#### 2.4 生成实现计划（Claude 最终版本）(Generate Implementation Plan)

综合两个分析结果，生成**逐步实现计划 (Step-by-step Implementation Plan)**：

```markdown
## Implementation Plan: <Task Name>

### Task Type
- [ ] Frontend (→ Gemini)
- [ ] Backend (→ Codex)
- [ ] Fullstack (→ Parallel)

### Technical Solution
<Optimal solution synthesized from Codex + Gemini analysis>

### Implementation Steps
1. <Step 1> - Expected deliverable
2. <Step 2> - Expected deliverable
...

### Key Files
| File | Operation | Description |
|------|-----------|-------------|
| path/to/file.ts:L10-L50 | Modify | Description |

### Risks and Mitigation
| Risk | Mitigation |
|------|------------|

### SESSION_ID (for /ccg:execute use)
- CODEX_SESSION: <session_id>
- GEMINI_SESSION: <session_id>
```

### 阶段 2 结束：计划交付（非执行）(Phase 2 End: Plan Delivery)

**`/ccg:plan` 的职责到此为止，必须执行以下操作**：

1. 向用户呈现完整的实现计划（包括伪代码）
2. 将计划保存到 `.claude/plan/<feature-name>.md`（从需求中提取功能名称，例如 `user-auth`、`payment-module`）
3. 以**粗体文本**输出提示（**必须**使用实际保存的文件路径）：

---
**计划已生成并保存至 `.claude/plan/actual-feature-name.md`**

**请审阅上述计划。您可以：**
- **修改计划**：告诉我需要调整的内容，我将更新计划
- **执行计划**：将以下命令复制到新会话

```
/ccg:execute .claude/plan/actual-feature-name.md
```
---

**注意**：上述 `actual-feature-name.md` 必须替换为实际保存的文件名！

4. **立即终止当前响应**（在此处停止。不再进行任何工具调用。）

**绝对禁止**：
- 询问用户"是/否"后自动执行（执行是 `/ccg:execute` 的职责）
- 对生产代码进行任何写入操作
- 自动调用 `/ccg:execute` 或任何实现操作
- 在用户未明确要求修改时继续触发模型调用

---

## 计划保存 (Plan Saving)

规划完成后，将计划保存到：

- **首次规划**：`.claude/plan/<feature-name>.md`
- **迭代版本**：`.claude/plan/<feature-name>-v2.md`、`.claude/plan/<feature-name>-v3.md`...

计划文件应在向用户展示计划之前写入完成。

---

## 计划修改流程 (Plan Modification Flow)

如果用户要求修改计划：

1. 根据用户反馈调整计划内容
2. 更新 `.claude/plan/<feature-name>.md` 文件
3. 重新展示修改后的计划
4. 提示用户再次审阅或执行

---

## 后续步骤 (Next Steps)

用户批准后，**手动**执行：

```bash
/ccg:execute .claude/plan/<feature-name>.md
```

---

## 关键规则 (Key Rules)

1. **仅规划，不实现** – 本命令不执行任何代码变更
2. **不询问是/否** – 仅呈现计划，让用户决定后续步骤
3. **信任规则 (Trust Rules)** – 后端遵循 Codex，前端遵循 Gemini
4. 外部模型**没有文件系统写入权限**
5. **SESSION_ID 交接 (SESSION_ID Handoff)** – 计划末尾必须包含 `CODEX_SESSION` / `GEMINI_SESSION`（供 `/ccg:execute resume <SESSION_ID>` 使用）
