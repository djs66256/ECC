---
description: "从会话中提取可复用模式，保存前自我评估质量，并确定正确的保存位置（全局 vs 项目）。"
translated_from: learn-eval.md
translated_at: 2026-06-21
---

# /learn-eval - 提取、评估、保存

在写入任何技能文件之前，通过质量门禁、保存位置决策和知识放置感知来扩展 `/learn`。

## 提取内容

查找以下内容：

1. **错误解决模式 (Error Resolution Patterns)** — 根本原因 + 修复方法 + 可复用性
2. **调试技巧 (Debugging Techniques)** — 非显而易见的步骤、工具组合
3. **变通方案 (Workarounds)** — 库的怪癖、API 限制、特定版本的修复
4. **项目特定模式 (Project-Specific Patterns)** — 约定、架构决策、集成模式

## 流程

1. 审查会话，寻找可提取的模式
2. 识别最有价值/最可复用的洞见

3. **确定保存位置：**
   - 自问："这个模式在另一个项目中是否有用？"
   - **全局 (Global)** (`~/.claude/skills/learned/`)：适用于 2 个以上项目的通用模式（bash 兼容性、LLM API 行为、调试技巧等）
   - **项目 (Project)** (当前项目中的 `.claude/skills/learned/`)：项目特定知识（某个特定配置文件的怪癖、项目特定的架构决策等）
   - 不确定时选择全局（将全局移到项目比反向操作更容易）

4. 使用以下格式起草技能文件：

```markdown
---
name: pattern-name
description: "Under 130 characters"
user-invocable: false
origin: auto-extracted
---

# [Descriptive Pattern Name]

**Extracted:** [Date]
**Context:** [Brief description of when this applies]

## Problem
[What problem this solves - be specific]

## Solution
[The pattern/technique/workaround - with code examples]

## When to Use
[Trigger conditions]
```

5. **质量门禁 — 检查清单 + 整体裁决**

   ### 5a. 必需检查清单（通过实际阅读文件来验证）

   在评估草稿之前执行**所有**以下检查：

   - [ ] 通过关键字检索 `~/.claude/skills/` 和相关项目 `.claude/skills/` 文件，检查内容重叠
   - [ ] 检查 MEMORY.md（项目和全局的）是否有重叠
   - [ ] 考虑追加到现有技能是否足够
   - [ ] 确认这是一个可复用的模式，而非一次性修复

   ### 5b. 整体裁决 (Holistic Verdict)

   综合检查清单结果和草稿质量，选择以下**一个**裁决：

   | 裁决 | 含义 | 下一步操作 |
   |---------|---------|-------------|
   | **保存 (Save)** | 独特、具体、范围清晰 | 进入第 6 步 |
   | **改进后保存 (Improve then Save)** | 有价值但需要完善 | 列出改进项 → 修订 → 重新评估（一次） |
   | **合并到 [X] (Absorb into [X])** | 应追加到现有技能 | 显示目标技能和新增内容 → 第 6 步 |
   | **放弃 (Drop)** | 琐碎、冗余或过于抽象 | 解释原因并停止 |

   **裁决参考维度**（为裁决提供参考信息，不计分）：

   - **具体性与可操作性 (Specificity & Actionability)**：包含可直接使用的代码示例或命令
   - **范围匹配度 (Scope Fit)**：名称、触发条件和内容保持一致且聚焦于单一模式
   - **独特性 (Uniqueness)**：提供现有技能未覆盖的价值（以检查清单结果为参考）
   - **可复用性 (Reusability)**：未来会话中存在实际的触发场景

6. **裁决对应的确认流程**

   - **改进后保存 (Improve then Save)**：展示所需的改进项 + 修订后的草稿 + 更新后的检查清单/裁决（经过一次重新评估）；如果修订后的裁决是**保存 (Save)**，则在用户确认后保存，否则遵循新裁决
   - **保存 (Save)**：展示保存路径 + 检查清单结果 + 一行裁决理由 + 完整草稿 → 用户确认后保存
   - **合并到 [X] (Absorb into [X])**：展示目标路径 + 新增内容（diff 格式）+ 检查清单结果 + 裁决理由 → 用户确认后追加
   - **放弃 (Drop)**：仅展示检查清单结果 + 理由（无需确认）

7. 保存/追加到确定的位置

## 第 5 步的输出格式

```
### Checklist
- [x] skills/ grep: no overlap (or: overlap found → details)
- [x] MEMORY.md: no overlap (or: overlap found → details)
- [x] Existing skill append: new file appropriate (or: should append to [X])
- [x] Reusability: confirmed (or: one-off → Drop)

### Verdict: Save / Improve then Save / Absorb into [X] / Drop

**Rationale:** (1-2 sentences explaining the verdict)
```

## 设计原理 (Design Rationale)

此版本用基于检查清单的整体裁决系统取代了之前 5 维数值评分方案（针对性、可操作性、范围匹配度、非冗余性、覆盖度各打 1-5 分）。现代前沿模型（Opus 4.6+）具有强大的上下文判断能力——将丰富的定性信号强行塞入数值评分会丢失细微差别，并可能产生误导性的总分。整体方法让模型自然地权衡所有因素，产生更准确的保存/放弃决策，同时显式的检查清单确保不会跳过任何关键检查项。

## 注意事项 (Notes)

- 不要提取琐碎的修复（拼写错误、简单的语法错误）
- 不要提取一次性问题（特定的 API 中断等）
- 关注能在未来会话中节省时间的模式
- 保持技能聚焦——一个模式对应一个技能
- 当裁决为合并时，追加到现有技能而非创建新文件
