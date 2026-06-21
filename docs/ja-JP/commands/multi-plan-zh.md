# Plan - 多模型协同规划

多模型协同规划 - 上下文获取 + 双模型分析 → 生成逐步实现计划。

> **前提条件:** 此命令需要外部 `ccg-workflow` 运行时。该运行时**不包含**在基础 ECC 安装中。请运行 `npx ccg-workflow` 进行初始化，以配置此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。缺少此运行时，该命令将无法正常工作。

$ARGUMENTS

---

## 核心协议

- **语言协议**: 与工具/模型交互时使用**英语**，与用户沟通时使用用户的语言
- **必须并行**: Codex/Gemini 调用必须使用 `run_in_background: true`（包括单模型调用，以避免阻塞主线程）
- **代码主权**: 外部模型对**文件系统的写入权限为零**，所有更改由 Claude 执行
- **损失限制机制**: 在当前阶段的输出得到验证之前，不得进入下一阶段
- **仅规划**: 此命令允许读取上下文并写入 `.claude/plan/*` 规划文件，但**不得修改生产代码**

---

## 多模型调用规范

**调用语法**（并行：使用 `run_in_background: true`）:

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示路径>
<TASK>
Requirement: <增强后的需求>
Context: <获取的项目上下文>
</TASK>
OUTPUT: 包含伪代码的逐步实现计划。不修改文件。
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简洁的描述"
})
```

**模型参数注意事项**:
- `{{GEMINI_MODEL_FLAG}}`: 使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意末尾空格）；codex 使用空字符串

**角色提示**:

| 阶段 | Codex | Gemini |
|-------|-------|--------|
| 分析 | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 规划 | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |

**会话复用**: 每次调用返回 `SESSION_ID: xxx`（通常由包装器输出），**必须保存**以供后续 `/ccg:execute` 使用。

**等待后台任务**（最大超时时间 600000ms = 10 分钟）:

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要**:
- 必须指定 `timeout: 600000`，否则默认 30 秒会导致过早超时
- 如果 10 分钟后仍未完成，继续使用 `TaskOutput` 轮询，**不要终止进程**
- 如果因超时导致等待被跳过，则**必须调用 `AskUserQuestion` 询问用户是继续等待还是终止任务**

---

## 执行工作流

**规划任务**: $ARGUMENTS

### 阶段 1: 完整上下文获取

`[Mode: Research]`

#### 1.1 提示增强（必须首先执行）

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__enhance_prompt` 工具:

```
mcp__ace-tool__enhance_prompt({
  prompt: "$ARGUMENTS",
  conversation_history: "<最近 5-10 个对话轮次>",
  project_root_path: "$PWD"
})
```

等待增强后的提示，并将**后续所有阶段的原始 $ARGUMENTS 替换为增强结果**。

**如果 ace-tool MCP 不可用**: 跳过此步骤，后续所有阶段直接使用原始 `$ARGUMENTS`。

#### 1.2 上下文获取

**如果 ace-tool MCP 可用**，调用 `mcp__ace-tool__search_context` 工具:

```
mcp__ace-tool__search_context({
  query: "<基于增强需求的语义查询>",
  project_root_path: "$PWD"
})
```

- 使用自然语言构建语义查询（Where/What/How）
- **不要基于假设进行回答**

**如果 ace-tool MCP 不可用**，使用 Claude Code 内置工具进行回退:
1. **Glob**: 按模式搜索相关文件（例如: `Glob("**/*.ts")`, `Glob("src/**/*.py")`)
2. **Grep**: 搜索关键符号、函数名、类定义（例如: `Grep("className|functionName")`)
3. **Read**: 读取发现的文件，收集完整上下文
4. **Task (Explore 代理)**: 如需更深层探索，使用 `Task` 并设置 `subagent_type: "Explore"`

#### 1.3 完整性检查

- 必须获取相关类、函数、变量的**完整定义和签名**
- 如果上下文不足，则触发**递归获取**
- 优先输出: 入口文件 + 行号 + 关键符号名；仅在需要消除歧义时添加最小代码片段

#### 1.4 需求一致性

- 如果需求仍有歧义，**必须**向用户输出引导性问题
- 直到需求边界清晰为止（无缺失，无冗余）

### 阶段 2: 多模型协同分析

`[Mode: Analysis]`

#### 2.1 输入分配

**并行调用 Codex 和 Gemini**（使用 `run_in_background: true`）:

将**原始需求**（无预设意见）分配给两个模型:

1. **Codex 后端分析**:
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/analyzer.md`
   - 关注点: 技术可行性、架构影响、性能考量、潜在风险
   - OUTPUT: 多角度方案 + 优缺点分析

2. **Gemini 前端分析**:
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/analyzer.md`
   - 关注点: UI/UX 影响、用户体验、视觉设计
   - OUTPUT: 多角度方案 + 优缺点分析

使用 `TaskOutput` 等待两个模型的完整结果。保存 **SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

#### 2.2 交叉验证

整合视角，为优化进行迭代:

1. **识别共识**（强信号）
2. **识别分歧**（需要加权）
3. **互补优势**: 后端逻辑遵循 Codex，前端设计遵循 Gemini
4. **逻辑推理**: 消除方案中的逻辑漏洞

#### 2.3（可选但推荐）双模型规划草案

为减少 Claude 整合规划中遗漏的风险，可以让两个模型并行输出"规划草案"（但**不允许**修改文件）:

1. **Codex 规划草案**（后端权威）:
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/architect.md`
   - OUTPUT: 逐步计划 + 伪代码（关注点: 数据流/边界情况/错误处理/测试策略）

2. **Gemini 规划草案**（前端权威）:
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/architect.md`
   - OUTPUT: 逐步计划 + 伪代码（关注点: 信息架构/交互/无障碍/视觉一致性）

使用 `TaskOutput` 等待两个模型的完整结果，并记录建议中的主要分歧点。

#### 2.4 生成实现计划（Claude 最终版本）

整合双方分析，生成**逐步实现计划**:

```markdown
## 实现计划: <任务名称>

### 任务类型
- [ ] 前端(→ Gemini)
- [ ] 后端(→ Codex)
- [ ] 全栈(→ 并行)

### 技术方案
<从 Codex + Gemini 分析中整合的最佳方案>

### 实现步骤
1. <步骤1> - 预期产出物
2. <步骤2> - 预期产出物
...

### 关键文件
| 文件 | 操作 | 说明 |
|------|-----------|-------------|
| path/to/file.ts:L10-L50 | 修改 | 说明 |

### 风险与缓解措施
| 风险 | 缓解措施 |
|------|------------|

### SESSION_ID（供 /ccg:execute 使用）
- CODEX_SESSION: <session_id>
- GEMINI_SESSION: <session_id>
```

### 阶段 2 结束: 交付计划（非实现）

**`/ccg:plan` 的职责到此为止。必须执行以下操作**:

1. 向用户展示完整的实现计划（含伪代码）
2. 将计划保存到 `.claude/plan/<feature-name>.md`（从需求中提取功能名称，例如: `user-auth`、`payment-module`）
3. 以**粗体文本**输出提示（**必须使用实际保存的文件路径**）:

   ---
**计划已生成，保存至 `.claude/plan/actual-feature-name.md`**

**请审阅以上计划。您可以:**
- **修改计划**: 如有需要调整，请告知，我将更新计划
- **执行计划**: 将以下命令复制到新会话中

   ```
   /ccg:execute .claude/plan/actual-feature-name.md
   ```
   ---

**注意**: 上述 `actual-feature-name.md` 必须替换为实际保存的文件名！

4. **立即结束当前响应**（在此处停止。不再进行任何工具调用。）

**绝对禁止**:
- 先询问用户"Y/N"再自动执行（执行是 `/ccg:execute` 的职责）
- 对生产代码进行写入操作
- 自动调用 `/ccg:execute` 或任何实现操作
- 在用户未明确要求变更时，继续触发模型调用

---

## 保存计划

计划完成后，将计划保存到以下位置:

- **初始计划**: `.claude/plan/<feature-name>.md`
- **迭代版本**: `.claude/plan/<feature-name>-v2.md`、`.claude/plan/<feature-name>-v3.md`...

计划文件的写入必须在向用户展示计划之前完成。

---

## 计划变更流程

如果用户要求变更计划:

1. 根据用户反馈调整计划内容
2. 更新 `.claude/plan/<feature-name>.md` 文件
3. 重新展示修改后的计划
4. 再次提示用户进行审阅或执行

---

## 下一步

用户批准后，**手动**执行:

```bash
/ccg:execute .claude/plan/<feature-name>.md
```

---

## 重要规则

1. **仅规划，不实现** – 此命令不执行代码修改
2. **不弹出 Y/N 确认** – 仅展示计划，由用户决定下一步
3. **信任规则** – 后端遵循 Codex，前端遵循 Gemini
4. 外部模型对**文件系统的写入权限为零**
5. **SESSION_ID 传递** – 计划末尾必须包含 `CODEX_SESSION` / `GEMINI_SESSION`（供 `/ccg:execute resume <SESSION_ID>` 使用）
