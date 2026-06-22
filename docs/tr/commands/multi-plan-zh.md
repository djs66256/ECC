# Plan - 多模型协作规划 (Multi-Model Isbirlikci Planlama)

多模型协作规划 - Context retrieval + 双模型分析 → 逐步生成 implementation 计划。

> **前置条件:** 此命令**不**是基础 ECC 安装的一部分，需要外部 `ccg-workflow` runtime。运行 `npx ccg-workflow` 命令以提供此命令依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。缺少此 runtime 时，此命令无法正常工作。

$ARGUMENTS

---

## 主要协议 (Ana Protokoller)

- **语言协议 (Dil Protokolu)**: 与工具/模型交互时使用**英语**，与用户以其母语沟通
- **强制并行 (Zorunlu Parallel)**: Codex/Gemini 调用必须使用 `run_in_background: true`（即使是单模型调用，也要避免阻塞主线程）
- **代码主权 (Kod Egemenligi)**: 外部模型**零文件系统写入权限**，所有变更由 Claude 执行
- **止损机制 (Stop-Loss Mekanizmasi)**: 当前阶段输出未验证前，不得进入下一阶段
- **仅规划 (Sadece Planlama)**: 此命令允许读取 context 和写入 `.claude/plan/*` 计划文件，但**绝不修改 production 代码**

---

## 多模型调用规范 (Multi-Model Cagri Spesifikasyonu)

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

**模型参数说明 (Model Parametre Notlari)**:
- `{{GEMINI_MODEL_FLAG}}`: 使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意末尾空格）；codex 使用空字符串

**角色提示 (Role Prompts)**:

| Phase | Codex | Gemini |
|-------|-------|--------|
| Analysis | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| Planning | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |

**会话复用 (Session Reuse)**: 每次调用返回 `SESSION_ID: xxx`（通常由 wrapper 输出），**务必保存**以供后续 `/ccg:execute` 使用。

**等待后台任务 (Background Task'leri Bekle)**（最大超时 600000ms = 10 分钟）：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要 (ONEMLI)**:
- 必须指定 `timeout: 600000`，否则默认的 30 秒会导致过早超时
- 10 分钟后仍未完成，使用 `TaskOutput` 继续轮询，**切勿杀死进程**
- 如果因等待超时而跳过，**务必调用 `AskUserQuestion` 询问用户是否继续等待或终止任务**

---

## 执行工作流 (Execution Workflow)

**规划任务 (Planlama Gorevi)**: $ARGUMENTS

### 阶段 1: 完整 Context 检索 (Tam Context Retrieval)

`[Mode: Research]`

#### 1.1 提示增强 (Prompt Enhancement)（必须**首先**执行）

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__enhance_prompt` 工具：

```
mcp__ace-tool__enhance_prompt({
  prompt: "$ARGUMENTS",
  conversation_history: "<最近 5-10 轮对话>",
  project_root_path: "$PWD"
})
```

等待增强后的 prompt，**将所有后续阶段的原始 $ARGUMENTS 替换为增强结果**。

**如果 ace-tool MCP 不可用**: 跳过此步骤，所有后续阶段直接使用原始 `$ARGUMENTS`。

#### 1.2 Context 检索 (Context Retrieval)

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__search_context` 工具：

```
mcp__ace-tool__search_context({
  query: "<基于增强需求 (enhanced requirement) 的语义查询>",
  project_root_path: "$PWD"
})
```

- 使用自然语言构建语义查询（Where/What/How）
- **切勿基于假设作答**

**如果 ace-tool MCP 不可用**，使用 Claude Code 内置工具作为回退方案：
1. **Glob**: 按模式查找相关文件（例如 `Glob("**/*.ts")`、`Glob("src/**/*.py")`）
2. **Grep**: 搜索关键符号、函数名、类定义（例如 `Grep("className|functionName")`）
3. **Read**: 读取发现的文件以收集完整 context
4. **Task (Explore agent)**: 如需更深层探索，使用 `Task` 配合 `subagent_type: "Explore"` 在整个代码库中搜索

#### 1.3 完整性检查 (Tamanlilik Kontrolu)

- 必须获取相关类、函数、变量的**完整定义和签名**
- 如果 context 不足，触发**递归检索 (recursive retrieval)**
- 输出优先级：入口文件 + 行号 + 关键符号名；在必要时添加最小代码片段以消除歧义

#### 1.4 需求对齐 (Requirement Alignment)

- 如果需求仍有歧义，**务必**输出引导性问题给用户
- 直到需求边界清晰为止（无遗漏，无冗余）

### 阶段 2: 多模型协作分析 (Multi-Model Isbirlikci Analiz)

`[Mode: Analysis]`

#### 2.1 分发输入 (Input'lari Dagit)

**并行调用** Codex 和 Gemini（`run_in_background: true`）：

**将原始需求 (original requirement)**（不带预设观点）分发给两个模型：

1. **Codex 后端分析 (Backend Analysis)**：
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/analyzer.md`
   - 重点：技术可行性、架构影响、性能评估、潜在风险
   - 输出：多视角解决方案 + 优缺点分析

2. **Gemini 前端分析 (Frontend Analysis)**：
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/analyzer.md`
   - 重点：UI/UX 影响、用户体验、视觉设计
   - 输出：多视角解决方案 + 优缺点分析

使用 `TaskOutput` 等待两个模型的完整结果。**保存 SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

#### 2.2 交叉验证 (Cross-Validation)

整合视角并进行迭代优化：

1. **识别共识 (Consensus tanimla)**（强信号）
2. **识别分歧 (Divergence tanimla)**（需要评估）
3. **互补优势 (Tamamlayici guclu yonler)**: 后端逻辑遵循 Codex，前端设计遵循 Gemini
4. **逻辑推理 (Mantiksal akil yurutme)**: 消除解决方案中的逻辑漏洞

#### 2.3（可选但推荐）双模型计划草案 (Dual-Model Plan Tasiagi)

为降低 Claude 综合计划中存在遗漏的风险，让两个模型并行输出"计划草案"（同样**不允许修改文件**）：

1. **Codex 计划草案 (Plan Draft)**（后端权威）：
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/architect.md`
   - 输出：逐步计划 + 伪代码（重点：数据流/边界情况/错误处理/测试策略）

2. **Gemini 计划草案 (Plan Draft)**（前端权威）：
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/architect.md`
   - 输出：逐步计划 + 伪代码（重点：信息架构/交互/可访问性/视觉一致性）

使用 `TaskOutput` 等待两个模型的完整结果，记录其建议中的关键差异。

#### 2.4 生成实施计划 (Implementation Plani Olustur)（Claude 最终版本）

综合两种分析，生成**逐步实施计划 (Adim Adim Implementation Plani)**：

```markdown
## Implementation Plan: <Task Name>

### Task Type
- [ ] Frontend (→ Gemini)
- [ ] Backend (→ Codex)
- [ ] Fullstack (→ Parallel)

### Technical Solution
<从 Codex + Gemini 分析中综合得出的最优解决方案>

### Implementation Steps
1. <Step 1> - 预期交付物
2. <Step 2> - 预期交付物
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

### 阶段 2 结束：计划交付 (Plan Teslimi)（非执行 (Execution Degil)）

**`/ccg:plan` 职责到此为止，务必执行以下操作**：

1. 向用户展示完整的实施计划（包括伪代码）
2. 将计划保存到 `.claude/plan/<feature-name>.md`（从需求中提取功能名称，例如 `user-auth`、`payment-module`）
3. **以粗体文本**输出提示（**务必使用实际保存的文件路径**）：

   ---
   **计划已创建并保存至 `.claude/plan/actual-feature-name.md`**

   **请审阅上述计划。您可以执行以下操作：**
   - **修改计划**：告诉我需要调整的内容，我将更新计划
   - **执行计划**：将以下命令复制到新会话中

   ```
   /ccg:execute .claude/plan/actual-feature-name.md
   ```
   ---

   **注意**：上述 `actual-feature-name.md` 必须替换为实际保存的文件名！

4. **立即终止当前响应**（在此处停止。不再进行工具调用。）

**严格禁止 (KESINLIKLE YASAK)**：
- 询问用户"是/否"后自动执行（执行是 `/ccg:execute` 的职责）
- 对 production 代码进行任何写入操作
- 自动调用 `/ccg:execute` 或任何实施操作
- 在用户未明确要求变更时继续触发模型调用

---

## 计划保存 (Plan Kaydetme)

规划完成后，将计划保存到：

- **首次规划**: `.claude/plan/<feature-name>.md`
- **迭代版本**: `.claude/plan/<feature-name>-v2.md`、`.claude/plan/<feature-name>-v3.md`...

计划文件的写入必须在向用户展示计划之前完成。

---

## 计划变更流程 (Plan Degisiklik Akisi)

如果用户要求修改计划：

1. 根据用户反馈调整计划内容
2. 更新 `.claude/plan/<feature-name>.md` 文件
3. 重新展示修改后的计划
4. 邀请用户再次审阅或执行

---

## 后续步骤 (Sonraki Adimlar)

用户确认后，**手动**执行：

```bash
/ccg:execute .claude/plan/<feature-name>.md
```

---

## 核心规则 (Ana Kurallar)

1. **仅规划，不实施** – 此命令不执行任何代码修改
2. **无 是/否 提示** – 仅展示计划，让用户决定后续步骤
3. **信任规则** – 后端遵循 Codex，前端遵循 Gemini
4. 外部模型**零文件系统写入权限**
5. **SESSION_ID 传递** – 计划末尾必须包含 `CODEX_SESSION` / `GEMINI_SESSION`（供 `/ccg:execute resume <SESSION_ID>` 使用）
