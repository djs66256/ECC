---
description: 对抗性双重审查收敛循环 — 两个独立模型审查员在代码交付前均需批准
translated_from: santa-loop.md
translated_at: 2026-06-21
---

# Santa Loop

使用 santa-method 技能的对抗性双重审查收敛循环。两个独立的审查员（不同模型、无共享上下文）在代码交付前均需返回 NICE。

## 目的

对当前任务输出运行两个独立的审查员（Claude Opus + 外部模型）。代码推送前，两者均需返回 NICE。若任一返回 NAUGHTY，则修复所有被标记的问题，提交，并以新的审查员重新执行（最多 3 轮）。

## 使用方法

```
/santa-loop [file-or-glob | description]
```

## 工作流程

### 步骤 1：确定审查范围

从 `$ARGUMENTS` 判定范围，或者回退到未提交的变更：

```bash
git diff --name-only HEAD
```

读取所有变更文件，构建完整的审查上下文。若 `$ARGUMENTS` 指定了路径、文件或描述，则将其作为范围使用。

### 步骤 2：构建评估标准 (Rubric)

构建适合待审查文件类型的评估标准。所有标准均需具备客观的 PASS/FAIL 条件。至少需包含以下内容：

| 标准 | 通过条件 |
|------|----------|
| 正确性 | 逻辑正确、无 bug、处理了边界情况 |
| 安全性 | 无机密泄露、注入、XSS、OWASP Top 10 问题 |
| 错误处理 | 错误被显式处理，不存在隐式忽略 |
| 完整性 | 所有需求均被处理，无遗漏情况 |
| 内部一致性 | 文件间或章节间无矛盾 |
| 无回归 | 变更不破坏现有行为 |

根据文件类型添加领域特定标准（例如 TypeScript 的类型安全、Rust 的内存安全、SQL 的迁移安全性）。

### 步骤 3：双重独立审查

使用 Agent 工具**并行**启动两个审查员（在同一消息中同时启动以实现并发）。在进入判定门之前，两者均需完成。

每个审查员对评估标准中的所有项目评估为 PASS 或 FAIL，并返回结构化 JSON：

```json
{
  "verdict": "PASS" | "FAIL",
  "checks": [
    {"criterion": "...", "result": "PASS|FAIL", "detail": "..."}
  ],
  "critical_issues": ["..."],
  "suggestions": ["..."]
}
```

判定门（步骤 4）将其映射为 NICE/NAUGHTY：两者均 PASS 则 NICE，任一 FAIL 则 NAUGHTY。

#### 审查员 A：Claude Agent（始终运行）

启动一个包含完整评估标准 + 所有待审查文件的 Agent（subagent_type: `code-reviewer`，model: `opus`）。提示词需包含：
- 完整的评估标准
- 所有待审查的文件内容
- "你是一名独立的质量审查员。你未查看过其他审查意见。你的工作是发现问题，而非批准通过。"
- 返回上述结构化 JSON 判定

#### 审查员 B：外部模型（仅在未安装外部 CLI 时回退到 Claude）

首先，检测可用的 CLI：
```bash
command -v codex >/dev/null 2>&1 && echo "codex" || true
command -v gemini >/dev/null 2>&1 && echo "gemini" || true
```

构建审查提示词（与审查员 A 相同的评估标准和指令），写入唯一的临时文件：
```bash
PROMPT_FILE=$(mktemp /tmp/santa-reviewer-b-XXXXXX.txt)
cat > "$PROMPT_FILE" << 'EOF'
... 完整评估标准 + 文件内容 + 审查员指令 ...
EOF
```

使用第一个可用的 CLI：

**Codex CLI**（如已安装）
```bash
codex exec --sandbox read-only -m gpt-5.4 -C "$(pwd)" - < "$PROMPT_FILE"
rm -f "$PROMPT_FILE"
```

**Gemini CLI**（已安装但 codex 未安装时）
```bash
gemini -p "$(cat "$PROMPT_FILE")" -m gemini-2.5-pro
rm -f "$PROMPT_FILE"
```

**Claude Agent 回退**（仅在 `codex` 和 `gemini` 均未安装时）
启动第二个 Claude Agent（subagent_type: `code-reviewer`，model: `opus`）。记录一条警告：由于两个审查员共享同一模型族，未能实现真正的模型多样性，但上下文隔离仍然适用。

在所有情况下，审查员需返回与审查员 A 相同的结构化 JSON 判定。

### 步骤 4：判定门

- **两者均 PASS** → **NICE** — 进入步骤 6（推送）
- **任一 FAIL** → **NAUGHTY** — 合并两个审查员的所有关键问题，去重，进入步骤 5

### 步骤 5：修复循环（NAUGHTY 路径）

1. 展示两个审查员的所有关键问题
2. 修复所有被标记的问题 — 仅修改被标记的内容，不进行顺手重构
3. 将所有修复合并为一个提交：
   ```
   fix: address santa-loop review findings (round N)
   ```
4. 使用**新审查员**重新执行步骤 3（不保留前一轮的记忆）
5. 重复直至两者均返回 PASS

**最多 3 次迭代。** 若 3 轮后仍为 NAUGHTY，则停止并展示剩余问题：

```
SANTA LOOP ESCALATION (exceeded 3 iterations)

3 轮后的残留问题：
- [列出两个审查员的所有未解决关键问题]

继续前需进行人工审查。
```

请勿推送。

### 步骤 6：推送（NICE 路径）

两个审查员均返回 PASS 时：

```bash
git push -u origin HEAD
```

### 步骤 7：最终报告

展示输出报告（参见下方输出章节）。

## 输出

```
SANTA VERDICT: [NICE / NAUGHTY (escalated)]

Reviewer A (Claude Opus):   [PASS/FAIL]
Reviewer B ([used model]):  [PASS/FAIL]

Agreement:
  Both flagged:      [两者均检测到的问题]
  Reviewer A only:   [仅 A 检测到的问题]
  Reviewer B only:   [仅 B 检测到的问题]

Iterations: [N]/3
Result:     [PUSHED / ESCALATED TO USER]
```

## 注意事项

- 审查员 A（Claude Opus）始终运行 — 无论工具环境如何，至少保证有一个强大的审查员。
- 审查员 B 的目标是模型多样性。GPT-5.4 或 Gemini 2.5 Pro 可提供真正的独立性 — 不同的训练数据、不同的偏差、不同的盲区。即使使用仅 Claude 的回退方案，上下文隔离也具有一定价值，但会失去模型多样性。
- 使用可用的最强模型：审查员 A 使用 Opus，审查员 B 使用 GPT-5.4 或 Gemini 2.5 Pro。
- 外部审查员以 `--sandbox read-only`（Codex）运行，以防止审查中的仓库变更。
- 每轮使用新审查员可防止对先前发现的锚定偏差 (anchoring bias)。
- 评估标准是最重要的输入。若审查员进行橡皮图章式批准或标记主观风格问题，请加强评估标准。
- NAUGHTY 轮次中会进行提交，因此即便循环中断，修复内容也会被保留。
- 推送仅在 NICE 之后发生 — 绝不在循环过程中进行。
