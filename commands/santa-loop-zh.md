---
description: 对抗性双审收敛循环——两独立模型评审员均批准后方可提交代码。
translated_from: santa-loop.md
translated_at: 2026-06-21
---

# Santa Loop（圣诞老人循环）

对抗性双审收敛循环，依托 santa-method skill 工作。两名独立评审员（不同模型，无共享上下文）必须同时返回 NICE 后，代码方可提交。

## 目的

对当前任务产出同时运行两名独立评审员（Claude Opus + 外部模型）。两者都必须返回 NICE 后代码方可推送。若任一返回 NAUGHTY，则修复所有标出的问题、提交，然后重新运行全新评审员——最多 3 轮。

## 用法

```
/santa-loop [file-or-glob | description]
```

## 工作流

### 第 1 步：确定审查范围

从 `$ARGUMENTS` 确定审查范围，若无参数则回退到未提交的变更：

```bash
git diff --name-only HEAD
```

读取所有变更文件以构建完整的审查上下文。如果 `$ARGUMENTS` 指定了路径、文件或描述，则以此作为范围。

### 第 2 步：构建评分表

根据被审查的文件类型构建合适的评分表。每个标准必须具有客观的 PASS/FAIL 条件。至少包含：

| Criterion | Pass Condition |
|-----------|---------------|
| 正确性 (Correctness) | 逻辑无误、无缺陷、处理边界情况 |
| 安全性 (Security) | 无密钥泄露、注入、XSS 或 OWASP Top 10 问题 |
| 错误处理 (Error handling) | 错误被显式处理，无静默吞没 |
| 完整性 (Completeness) | 所有需求均已覆盖，无遗漏情况 |
| 内部一致性 (Internal consistency) | 文件或章节之间无矛盾 |
| 无回归 (No regressions) | 变更不破坏现有行为 |

根据文件类型补充领域特定标准（例如 TypeScript 的类型安全、Rust 的内存安全、SQL 的迁移安全等）。

### 第 3 步：双轨独立审查

使用 Agent 工具**并行**启动两名评审员（在单条消息中同时发起，实现并发执行）。两者均须完成后方可进入裁决门。

每位评审员对每项评分标准评定 PASS 或 FAIL，然后返回结构化 JSON：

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

裁决门（第 4 步）将其映射为 NICE/NAUGHTY：两者均为 PASS → NICE，任一为 FAIL → NAUGHTY。

#### 评审员 A：Claude Agent（始终运行）

启动一个 Agent（subagent_type: `code-reviewer`，model: `opus`），附带完整评分表和所有待审文件。提示词中必须包含：
- 完整的评分表
- 所有待审文件的完整内容
- "你是一名独立质量评审员。你未看到任何其他评审结果。你的任务是发现问题，而非批准通过。"
- 返回上述结构化 JSON 裁决

#### 评审员 B：外部模型（仅当无外部 CLI 安装时才回退到 Claude）

首先，检测哪些 CLI 可用：
```bash
command -v codex >/dev/null 2>&1 && echo "codex" || true
command -v gemini >/dev/null 2>&1 && echo "gemini" || true
```

构建评审员提示词（与评审员 A 相同的评分表和指令），写入一个唯一的临时文件：
```bash
PROMPT_FILE=$(mktemp /tmp/santa-reviewer-b-XXXXXX.txt)
cat > "$PROMPT_FILE" << 'EOF'
... full rubric + file contents + reviewer instructions ...
EOF
```

使用第一个可用的 CLI：

**Codex CLI**（如果已安装）
```bash
codex exec --sandbox read-only -m gpt-5.4 -C "$(pwd)" - < "$PROMPT_FILE"
rm -f "$PROMPT_FILE"
```

**Gemini CLI**（如果已安装且未安装 codex）
```bash
gemini -p "$(cat "$PROMPT_FILE")" -m gemini-2.5-pro
rm -f "$PROMPT_FILE"
```

**Claude Agent 回退**（仅当既未安装 `codex` 也未安装 `gemini` 时）
启动第二个 Claude Agent（subagent_type: `code-reviewer`，model: `opus`）。记录一条警告：两名评审员使用相同模型族——未实现真正的模型多样性，但上下文隔离仍然得到保障。

在所有情况下，评审员必须返回与评审员 A 相同的结构化 JSON 裁决。

### 第 4 步：裁决门

- **均为 PASS** → **NICE** — 进入第 6 步（推送）
- **任一为 FAIL** → **NAUGHTY** — 合并两名评审员的所有关键问题，去重，进入第 5 步

### 第 5 步：修复循环（NAUGHTY 路径）

1. 展示两名评审员的所有关键问题
2. 修复所有标出的问题——仅更改被标记的内容，不做驱动式重构
3. 在单次提交中提交所有修复：
   ```
   fix: address santa-loop review findings (round N)
   ```
4. 使用**全新评审员**（无之前轮次的记忆）重新运行第 3 步
5. 重复直到两者均返回 PASS

**最多 3 次迭代。** 若 3 轮后仍为 NAUGHTY，则停止并展示剩余问题：

```
SANTA LOOP ESCALATION (exceeded 3 iterations)

Remaining issues after 3 rounds:
- [list all unresolved critical issues from both reviewers]

Manual review required before proceeding.
```

不要推送。

### 第 6 步：推送（NICE 路径）

当两名评审员均返回 PASS 时：

```bash
git push -u origin HEAD
```

### 第 7 步：最终报告

打印输出报告（参见下方输出章节）。

## 输出

```
SANTA VERDICT: [NICE / NAUGHTY (escalated)]

Reviewer A (Claude Opus):   [PASS/FAIL]
Reviewer B ([model used]):  [PASS/FAIL]

Agreement:
  Both flagged:      [issues caught by both]
  Reviewer A only:   [issues only A caught]
  Reviewer B only:   [issues only B caught]

Iterations: [N]/3
Result:     [PUSHED / ESCALATED TO USER]
```

## 说明

- 评审员 A（Claude Opus）始终运行——无论工具环境如何，至少保证一名强有力的评审员。
- 评审员 B 的目标是实现模型多样性。GPT-5.4 或 Gemini 2.5 Pro 提供了真正的独立性——不同的训练数据、不同的偏差、不同的盲区。仅使用 Claude 回退虽仍能通过上下文隔离提供价值，但会丧失模型多样性。
- 使用当前最强的可用模型：评审员 A 使用 Opus，评审员 B 使用 GPT-5.4 或 Gemini 2.5 Pro。
- 外部评审员运行在 `--sandbox read-only`（Codex）模式下，防止审查期间对仓库的修改。
- 每轮使用全新评审员，防止先前的发现导致锚定偏差。
- 评分表是最重要的输入。若评审员过度放行或标记主观风格问题，请收紧评分表。
- NAUGHTY 轮次中会产生提交记录，这样即使循环被中断，修复内容也能得到保留。
- 仅在 NICE 后进行推送——绝不在循环过程中推送。
