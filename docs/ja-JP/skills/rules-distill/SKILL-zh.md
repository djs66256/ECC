---
name: rules-distill
description: "扫描技能并提取跨领域原则，将其蒸馏为规则——追加、修改或新建规则文件"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 规则蒸馏 (Rules Distill)

扫描已安装的技能，提取出现在多个技能中的共性原则，并将其蒸馏为规则——追加到现有规则文件中、修正过时的内容，或创建新的规则文件。

采用"确定性收集 + LLM 判断"原则：脚本全面收集事实，随后 LLM 通读完整上下文做出裁决。

## 使用场景 (When to Use)

* 定期规则维护（每月一次或安装新技能后）
* 技能盘点后，发现应上升为规则的模式
* 与当前使用的技能相比，感觉规则不够完善时

## 工作原理 (How It Works)

规则蒸馏过程遵循三个阶段：

### 阶段 1：盘点（确定性收集）

#### 1a. 收集技能清单

```bash
bash ~/.claude/skills/rules-distill/scripts/scan-skills.sh
```

#### 1b. 收集规则索引

```bash
bash ~/.claude/skills/rules-distill/scripts/scan-rules.sh
```

#### 1c. 提示用户

```
规则蒸馏 — 阶段 1：盘点
────────────────────────────────────────
技能：扫描了 {N} 个文件
规则：索引了 {M} 个文件（包含 {K} 个标题）

正在执行交叉阅读分析...
```

### 阶段 2：通读、匹配与裁决（LLM 判断）

提取与匹配在单个处理中统一完成。规则文件足够小（总计约 800 行），可以提供给 LLM 全文——无需通过 grep 进行预过滤。

#### 批处理

根据技能描述将技能分组为**主题集群 (Topic Cluster)**。每个集群由获得完整规则文本的子代理进行分析。

#### 跨批合并

所有批次完成后，合并各批候选：

* 对具有相同或重复原则的候选进行去重
* 使用**所有**批次的综合证据重新确认"2+ 技能"要求——每个批次中只出现在一个技能中、但合计出现在 2+ 技能中的原则，视为有效

#### 子代理提示词

使用以下提示词启动通用代理：

````
你是一名分析师，负责交叉阅读技能，提取应提升为规则的原则。

## 输入
- 技能：{本批次技能的全文}
- 现有规则：{所有规则文件的全文}

## 提取标准

仅当**同时满足以下所有条件**时才包含候选原则：

1. **出现在 2+ 个技能中**：仅出现在一个技能中的原则应保留在该技能中
2. **可执行的行动改变**：能以"做 X"或"不做 Y"的形式写出——而非"X 很重要"
3. **明确的违规风险**：忽略此原则会导致什么问题（一句话）
4. **规则中尚不存在**：检查全部规则文本——包括以不同措辞表达的概念

## 匹配与裁决

将每条候选原则与全部规则文本进行比对并做出裁决：

- **追加 (Append)**：追加到现有规则文件的现有章节中
- **修正 (Revise)**：现有规则内容不准确或不足——提出修正方案
- **新章节 (New Section)**：在现有规则文件中新增章节
- **新文件 (New File)**：创建新的规则文件
- **已覆盖 (Covered)**：现有规则已充分覆盖（措辞可能不同）
- **过于具体 (Too Specific)**：应保留在技能层面

## 输出格式（每条候选原则）

```json
{
  "principle": "1~2 句，采用'做 X' / '不做 Y' 的格式",
  "evidence": ["技能名称: §章节", "技能名称: §章节"],
  "violation_risk": "一句话",
  "verdict": "追加 / 修正 / 新章节 / 新文件 / 已覆盖 / 过于具体",
  "target_rule": "文件名 §章节，或'新建'",
  "confidence": "高 / 中 / 低",
  "draft": "用于'追加'/'新章节'/'新文件' 裁决的草案文本",
  "revision": {
    "reason": "现有内容不准确或不足的原因（仅'修正'裁决）",
    "before": "要替换的当前文本（仅'修正'裁决）",
    "after": "建议的替换文本（仅'修正'裁决）"
  }
}
```

## 排除项

- 规则中已有的明显原则
- 语言/框架特定的知识（属于语言特定规则或技能）
- 代码示例和命令（属于技能）
````

#### 裁决参考 (Verdict Reference)

| 裁决 | 含义 | 向用户展示 |
|---------|---------|-------------------|
| **追加 (Append)** | 添加到现有章节 | 目标 + 草案 |
| **修正 (Revise)** | 修正不准确/不充分的内容 | 目标 + 原因 + 修改前/后 |
| **新章节 (New Section)** | 在现有文件中新增章节 | 目标 + 草案 |
| **新文件 (New File)** | 创建新的规则文件 | 文件名 + 完整草案 |
| **已覆盖 (Covered)** | 规则已覆盖（措辞可能不同） | 原因（一行） |
| **过于具体 (Too Specific)** | 应保留在技能中 | 关联技能链接 |

#### 裁决质量要求

```
# 好例子
追加到 rules/common/security.md 的 §输入验证 章节：
「存储或注入知识库的 LLM 输出应视为不可信数据——写入时清理，读取时验证。」
理由：llm-memory-trust-boundary 和 llm-social-agent-anti-pattern 都描述了累积的提示注入风险。当前的 security.md 仅覆盖了人工输入验证，缺少对 LLM 输出信任边界的说明。

# 坏例子
追加到 security.md：添加 LLM 安全原则
```

### 阶段 3：用户审查与执行

#### 汇总表格

```
# 规则蒸馏报告

## 概览
扫描技能数：{N} | 规则文件数：{M} | 候选规则数：{K}

| # | 原则 | 裁决 | 目标文件/章节 | 置信度 |
|---|-----------|---------|--------|------------|
| 1 | ... | 追加 | security.md §输入验证 | 高 |
| 2 | ... | 修正 | testing.md §测试驱动开发 | 中 |
| 3 | ... | 新章节 | coding-style.md | 高 |
| 4 | ... | 过于具体 | — | — |

## 详情
（每条候选规则的详情：证据、违规风险、草案文本）
```

#### 用户操作

用户通过编号响应以下操作：

* **批准 (Approve)**：直接应用草案到规则
* **修改 (Revise)**：在应用前编辑草案
* **跳过 (Skip)**：不应用此候选规则

**不要自动修改规则。始终需要用户批准。**

#### 保存结果

将结果保存到技能目录（`results.json`）：

* **时间戳格式**：`date -u +%Y-%m-%dT%H:%M:%SZ`（UTC，秒级精度）
* **候选 ID 格式**：基于原则的 kebab-case（例如：`llm-output-trust-boundary`）

```json
{
  "distilled_at": "2026-03-18T10:30:42Z",
  "skills_scanned": 56,
  "rules_scanned": 22,
  "candidates": {
    "llm-output-trust-boundary": {
      "principle": "Treat LLM output as untrusted when stored or re-injected",
      "verdict": "Append",
      "target": "rules/common/security.md",
      "evidence": ["llm-memory-trust-boundary", "llm-social-agent-anti-pattern"],
      "status": "applied"
    },
    "iteration-bounds": {
      "principle": "Define explicit stop conditions for all iteration loops",
      "verdict": "New Section",
      "target": "rules/common/coding-style.md",
      "evidence": ["iterative-retrieval", "continuous-agent-loop", "agent-harness-construction"],
      "status": "skipped"
    }
  }
}
```

## 示例 (Examples)

### 端到端执行

```
$ /rules-distill

规则蒸馏 — 阶段 1：盘点
────────────────────────────────────────
技能：已扫描 56 个文件
规则：已索引 22 个文件（75 个标题）

正在执行交叉阅读分析...

[子代理分析：批次 1 (agent/meta 技能) ...]
[子代理分析：批次 2 (coding/pattern 技能) ...]
[跨批合并：删除 2 个重复项，1 个跨批候选晋升]

# 规则蒸馏报告

## 汇总
已扫描技能：56 | 规则：22 个文件 | 候选：4 个

| # | 原则 | 裁决 | 目标 | 置信度 |
|---|-----------|---------|--------|------------|
| 1 | LLM 输出：复用前进行规范化、类型检查和清理 | 新章节 | coding-style.md | 高 |
| 2 | 为迭代循环定义明确的停止条件 | 新章节 | coding-style.md | 高 |
| 3 | 在阶段边界而非任务中间压缩上下文 | 追加 | performance.md §上下文窗口 | 高 |
| 4 | 将业务逻辑与 I/O 框架类型分离 | 新章节 | patterns.md | 高 |

## 详情

### 1. LLM 输出验证
裁决：在 coding-style.md 中创建新章节
证据：parallel-subagent-batch-merge, llm-social-agent-anti-pattern, llm-memory-trust-boundary
违规风险：LLM 输出的格式漂移、类型不匹配、语法错误可能导致下游处理崩溃
草案：
  ## LLM 输出验证
  在复用 LLM 输出之前，进行规范化、类型检查和清理...
  参考技能：parallel-subagent-batch-merge, llm-memory-trust-boundary

[... 候选 2~4 的详情 ...]

请按编号批准、修改或跳过各候选：
> 用户：批准 1, 3。跳过 2, 4。

✓ 已应用：coding-style.md §LLM 输出验证
✓ 已应用：performance.md §上下文窗口管理
✗ 已跳过：迭代边界 (Iteration Bounds)
✗ 已跳过：有界类型转换 (Bounded Type Conversion)

结果已保存到 results.json
```

## 设计原则 (Design Principles)

* **提取"什么"，而非"怎么做"**：只提取原则（规则的范围）。代码示例和命令保留在技能中。
* **保留来源链接**：草案文本中包含对 `参考技能：[名称]` 的引用，以便读者找到详细的"怎么做"。
* **确定性收集，LLM 判断**：脚本保证全面性，LLM 保证上下文理解。
* **防止抽象过度**：三层过滤器（2+ 技能证据、可执行行为测试、违规风险）防止过于抽象的原则混入规则中。
