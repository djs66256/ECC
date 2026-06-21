---
translated_from: multi-execute.md
translated_at: 2026-06-21
description: 执行多模型实现计划，同时保持 Claude 作为唯一的文件系统写入者。
---

# Execute - 多模型协作执行

多模型协作执行 - 获取计划原型 → Claude 重构并实现 → 多模型审计与交付。

$ARGUMENTS

---

## 核心协议

- **代码主权 (Code Sovereignty)**：外部模型对文件系统拥有**零写入权限**，所有修改由 Claude 执行
- **脏原型重构 (Prototype Refactoring)**：将 Codex/Gemini 的统一差异输出 (Unified Diff) 视为"脏原型"，必须重构为生产级代码
- **停止机制 (Stop Mechanism)**：当前阶段输出未验证前，不进入下一阶段
- **前置条件 (Prerequisite)**：仅在用户对 `/ccg:plan` 输出明确回复"Y"后执行

---

## 执行流程

**待执行任务**：$ARGUMENTS

### 阶段 0：读取计划

`[模式: 准备]`

1. **识别输入类型**：
   - 计划文件路径（例如 `.claude/plan/xxx.md`）
   - 直接任务描述

2. **读取计划内容**：
   - 如果提供了文件路径，读取并解析
   - 提取：任务类型、实现步骤、关键文件、SESSION_ID

3. **按任务类型路由**：

   | 任务类型 | 检测依据 | 路由 |
   |----------|----------|------|
   | **前端 (Frontend)** | 页面、组件、UI、样式 | Gemini |
   | **后端 (Backend)** | API、接口、数据库、逻辑 | Codex |
   | **全栈 (Fullstack)** | 同时包含前端和后端 | Codex ∥ Gemini 并行处理 |

---

### 阶段 1：快速上下文检索

`[模式: 检索]`

根据计划中的"关键文件"列表，检索项目相关上下文。

---

### 阶段 3：原型获取

`[模式: 原型]`

**根据任务类型路由**：

#### 路径 A：前端/UI/样式 → Gemini

1. 调用 Gemini
2. 输入：计划内容 + 检索到的上下文 + 目标文件
3. **Gemini 是前端设计权威，其 CSS/React/Vue 原型是最终的视觉基线**

#### 路径 B：后端/逻辑/算法 → Codex

1. 调用 Codex
2. **Codex 是后端逻辑权威，利用其逻辑推理和调试能力**

#### 路径 C：全栈 → 并行调用

1. **并行调用**
2. 等待两个模型都返回完整结果
3. 每个模型使用计划中对应的 `SESSION_ID` 进行 `resume`

---

### 阶段 4：代码实现

`[模式: 实现]`

**Claude 作为代码主权者执行以下步骤**：

1. **读取差异 (Read Diff)**：解析 Codex/Gemini 返回的统一差异补丁 (Unified Diff Patch)
2. **沙箱模拟 (Sandbox Mental)**：在脑海中模拟将差异应用到目标文件
3. **重构与清理 (Refactor and Clean)**：将"脏原型"重构为**高度可读、可维护、企业级的代码**
4. **最小范围 (Minimum Scope)**：变更仅限于需求范围内
5. **应用变更 (Apply Changes)**：使用 Edit/Write 工具执行实际修改

---

### 阶段 5：审计与交付

`[模式: 审计]`

**并行调用** Codex 和 Gemini 进行代码审查：

1. **Codex 审查**：安全性、性能、错误处理、逻辑正确性
2. **Gemini 审查**：可访问性、设计一致性、用户体验

审计通过后，向用户报告：

```markdown
## 执行完成

### 变更摘要
| 文件 | 操作 | 描述 |
|------|------|------|
| 路径/到/文件.ts | 已修改 | 描述 |

### 审计结果
- Codex：<通过/发现 N 个问题>
- Gemini：<通过/发现 N 个问题>
```

---

## 关键规则

1. **代码主权 (Code Sovereignty)** – 所有文件修改由 Claude 执行，外部模型拥有零写入权限
2. **脏原型重构 (Prototype Refactoring)** – Codex/Gemini 的输出视为草稿，必须重构
3. **信任规则 (Trust Rules)** – 后端遵循 Codex，前端遵循 Gemini
4. **最小变更 (Minimum Changes)** – 只修改必要的代码，不产生副作用
5. **强制审计 (Mandatory Audit)** – 变更后必须执行多模型代码审查
