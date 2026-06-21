# Execute - 多模型协作实现

多模型协作实现 - 从计划获取原型 → Claude 重构并实现 → 多模型审计与交付。

> **前置条件:** 此命令需要外部的 `ccg-workflow` 运行时。它**不包含**在基础的 ECC 安装中。请运行 `npx ccg-workflow` 进行初始化，以配置此命令所依赖的 `~/.claude/bin/codeagent-wrapper` 和 `~/.claude/.ccg/prompts/*` 角色文件。如果没有此运行时，此命令将无法正常工作。

$ARGUMENTS

---

## 核心协议

- **语言协议**: 与工具/模型交互时使用**英语**，与用户交流时使用用户的语言
- **代码主权**: 外部模型**对文件系统的写入权限为零**，所有变更由 Claude 执行
- **脏原型重构**: 将 Codex/Gemini 的统一差异视为"脏原型"，需要重构为生产级代码
- **损失限制机制**: 当前阶段的输出未经验证前，不得进入下一阶段
- **前置条件**: 仅在用户对 `/ccg:plan` 的输出明确回复"Y"后执行（若缺失则需先确认）

---

## 多模型调用规范

**调用语法**（并行：使用 `run_in_background: true`）:

```
# 会话恢复调用（推荐）- 实现原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <任务描述>
Context: <计划内容 + 目标文件>
</TASK>
OUTPUT: 仅限统一差异补丁。严格禁止实际变更。
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简洁描述"
})

# 新会话调用 - 实现原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Requirement: <任务描述>
Context: <计划内容 + 目标文件>
</TASK>
OUTPUT: 仅限统一差异补丁。严格禁止实际变更。
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简洁描述"
})
```

**审计调用语法**（代码审查/审计）:

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <角色提示词路径>
<TASK>
Scope: 审计最终的代码变更。
Inputs:
- 已应用的补丁（git diff / 最终统一差异）
- 已变更的文件（根据需要提供相关摘要）
Constraints:
- 不修改文件。
- 不输出假定具有文件系统访问权限的工具命令。
</TASK>
OUTPUT:
1) 按优先级排列的问题列表（严重程度、文件、依据）
2) 具体的修复方案；若需代码变更，请在围栏代码块中提供统一差异补丁。
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "简洁描述"
})
```

**模型参数注意事项**:
- `{{GEMINI_MODEL_FLAG}}`: 使用 `--backend gemini` 时，替换为 `--gemini-model gemini-3-pro-preview`（注意末尾空格）；codex 时使用空字符串

**角色提示词**:

| 阶段   | Codex | Gemini |
|--------|-------|--------|
| 实现   | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/frontend.md` |
| 审查   | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**会话复用**: 若 `/ccg:plan` 提供了 SESSION_ID，则使用 `resume <SESSION_ID>` 重用上下文。

**等待后台任务**（最大超时 600000ms = 10 分钟）:

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要**:
- 必须指定 `timeout: 600000`，否则默认的 30 秒会导致提前超时
- 如果 10 分钟后仍未完成，请继续使用 `TaskOutput` 轮询，**不要终止进程**
- 如果因超时而跳过了等待，**必须调用 `AskUserQuestion` 询问用户是继续等待还是终止任务**

---

## 执行工作流

**执行任务**: $ARGUMENTS

### 阶段 0: 读取计划

`[Mode: Prepare]`

1. **识别输入类型**:
   - 计划文件路径（例如 `.claude/plan/xxx.md`）
   - 直接的任务描述

2. **读取计划内容**:
   - 若提供计划文件路径，则读取并解析
   - 提取：任务类型、实现步骤、关键文件、SESSION_ID

3. **执行前确认**:
   - 若输入为"直接的任务描述"或计划中缺少 `SESSION_ID` / 关键文件：先向用户确认
   - 若无法确认用户已对计划回复"Y"：需在继续前再次确认

4. **任务类型路由**:

   | 任务类型 | 检测依据 | 路由   |
   |----------|----------|--------|
   | **前端** (Frontend) | 页面、组件、UI、样式、布局 | Gemini |
   | **后端** (Backend) | API、接口、数据库、逻辑、算法 | Codex |
   | **全栈** (Full Stack) | 同时包含前端和后端 | Codex ∥ Gemini 并行 |

---

### 阶段 1: 快速上下文获取

`[Mode: Retrieval]`

**若 ace-tool MCP 可用**，用于快速上下文获取：

根据计划的"关键文件"列表，调用 `mcp__ace-tool__search_context`:

```
mcp__ace-tool__search_context({
  query: "<基于计划内容的语义查询，包含关键文件、模块、函数名>",
  project_root_path: "$PWD"
})
```

**获取策略**:
- 从计划的"关键文件"表格中提取目标路径
- 构建覆盖性语义查询：入口文件、依赖模块、相关类型定义
- 若结果不足，额外进行 1-2 次递归获取

**若 ace-tool MCP 不可用**，使用 Claude Code 内置工具作为后备:
1. **Glob**: 从计划的"关键文件"表格中搜索目标文件（例如 `Glob("src/components/**/*.tsx")`）
2. **Grep**: 在整个代码库中搜索关键符号、函数名、类型定义
3. **Read**: 读取发现的文件，收集完整上下文
4. **Task (Explore 代理)**: 若需要更广泛的探索，使用 `Task` 搭配 `subagent_type: "Explore"`

**获取后**:
- 整理获取到的代码片段
- 确认实现的完整上下文
- 进入阶段 3

---

### 阶段 3: 获取原型

`[Mode: Prototype]`

**基于任务类型进行路由**:

#### 路线 A: 前端/UI/样式 → Gemini

**限制**: 上下文 < 32k token

1. 调用 Gemini（使用 `~/.claude/.ccg/prompts/gemini/frontend.md`）
2. 输入：计划内容 + 获取的上下文 + 目标文件
3. OUTPUT: `仅限统一差异补丁。严格禁止实际变更。`
4. **Gemini 是前端设计的权威，其 CSS/React/Vue 原型是最终的视觉基线**
5. **注意**: 忽略 Gemini 的后端逻辑建议
6. 若计划中包含 `GEMINI_SESSION`: 优先使用 `resume <GEMINI_SESSION>`

#### 路线 B: 后端/逻辑/算法 → Codex

1. 调用 Codex（使用 `~/.claude/.ccg/prompts/codex/architect.md`）
2. 输入：计划内容 + 获取的上下文 + 目标文件
3. OUTPUT: `仅限统一差异补丁。严格禁止实际变更。`
4. **Codex 是后端逻辑的权威，充分利用其逻辑推理和调试能力**
5. 若计划中包含 `CODEX_SESSION`: 优先使用 `resume <CODEX_SESSION>`

#### 路线 C: 全栈 → 并行调用

1. **并行调用**（`run_in_background: true`）:
   - Gemini: 处理前端部分
   - Codex: 处理后端部分
2. 使用 `TaskOutput` 等待两个模型的完整结果
3. 各自使用计划中对应的 `SESSION_ID` 执行 `resume`（若缺失则创建新会话）

**请遵循上述`多模型调用规范`中的`重要`指示**

---

### 阶段 4: 代码实现

`[Mode: Implement]`

**作为代码主权者的 Claude 执行以下步骤**:

1. **读取差异**: 解析 Codex/Gemini 返回的统一差异补丁

2. **心智沙盒**:
   - 模拟将差异应用到目标文件
   - 检查逻辑一致性
   - 识别潜在的冲突和副作用

3. **重构与清理**:
   - 将"脏原型"重构为**高可读性、可维护性、企业级代码**
   - 删除冗余代码
   - 确保符合项目现有的代码标准
   - **除非必要，否则不生成注释/文档**，代码应具有自说明性

4. **最小范围**:
   - 变更仅限于需求范围内
   - **必须审查**副作用
   - 执行有针对性的修改

5. **应用变更**:
   - 使用 Edit/Write 工具执行实际变更
   - **仅修改必要的代码**，不影响用户的其他现有功能

6. **自我验证**（强烈推荐）:
   - 运行项目现有的 lint / typecheck / tests（优先选择最小相关范围）
   - 若失败：先修复回归问题，然后进入阶段 5

---

### 阶段 5: 审计与交付

`[Mode: Audit]`

#### 5.1 自动审计

**变更生效后，必须立即并行调用 Codex 和 Gemini 进行代码审查**:

1. **Codex 审查**（`run_in_background: true`）:
   - ROLE_FILE: `~/.claude/.ccg/prompts/codex/reviewer.md`
   - 输入: 已变更的差异 + 目标文件
   - 关注点: 安全性、性能、错误处理、逻辑正确性

2. **Gemini 审查**（`run_in_background: true`）:
   - ROLE_FILE: `~/.claude/.ccg/prompts/gemini/reviewer.md`
   - 输入: 已变更的差异 + 目标文件
   - 关注点: 可访问性、设计一致性、用户体验

使用 `TaskOutput` 等待两个模型的完整审查结果。为保持上下文一致性，优先复用阶段 3 的会话（`resume <SESSION_ID>`）。

#### 5.2 整合与修复

1. 整合 Codex + Gemini 的审查反馈
2. 基于信任规则进行加权：后端遵循 Codex，前端遵循 Gemini
3. 执行必要的修复
4. 根据需要重复阶段 5.1（直到风险可接受为止）

#### 5.3 交付确认

审计通过后，向用户报告:

```markdown
## 实现完成

### 变更概要
| 文件 | 操作 | 说明 |
|------|------|------|
| path/to/file.ts | 修改 | 说明 |

### 审计结果
- Codex: <通过/发现 N 个问题>
- Gemini: <通过/发现 N 个问题>

### 建议
1. [ ] <推荐的测试步骤>
2. [ ] <推荐的验证步骤>
```

---

## 重要规则

1. **代码主权** – 所有文件变更由 Claude 执行，外部模型写入权限为零
2. **脏原型重构** – Codex/Gemini 的输出视为草稿，必须进行重构
3. **信任规则** – 后端遵循 Codex，前端遵循 Gemini
4. **最小变更** – 仅修改必要的代码，无副作用
5. **强制审计** – 变更后必须进行多模型代码审查

---

## 使用方法

```bash
# 执行计划文件
/ccg:execute .claude/plan/feature-name.md

# 直接执行任务（适用于已在上下文中讨论过的计划）
/ccg:execute 基于之前的计划实现用户认证
```

---

## 与 /ccg:plan 的关系

1. `/ccg:plan` 生成计划 + SESSION_ID
2. 用户以"Y"确认
3. `/ccg:execute` 读取计划，复用 SESSION_ID，执行实现
