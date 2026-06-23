# 用于会话停止自评估 (Session-Stop Self-Evaluation) 的 Hook 集成 (Hook Integration)

将此 hook 添加到 `hooks/hooks.json`，以在每个会话结束时提醒 agent 进行自评估（该 hook 仅输出提醒信息，不会自动运行评估器）：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Self-Eval] Session complete. Consider running agent-self-evaluation to rate your output.'"
          }
        ],
        "description": "Remind agent to self-evaluate at session end"
      }
    ]
  }
}
```

`Stop` 事件不需要 `matcher` 字段（根据 `scripts/ci/validate-hooks.js`，`Stop`、`Notification`、`UserPromptSubmit` 和 `SubagentStop` 事件中该字段为可选）。如果省略该字段，hook 对象仅需 `hooks` 和元数据（例如 `description`）即可。

## 与 Python 评估器 (Evaluator) 的集成

`scripts/evaluate.py` 脚本可作为独立工具使用：

```bash
# 直接通过管道传入 agent 输出
echo "Your agent response here" | python3 skills/agent-self-evaluation/scripts/evaluate.py

# 从文件读取
python3 skills/agent-self-evaluation/scripts/evaluate.py --task task.txt --output response.txt
```

要将其集成到 hooks 中，先将最后一条 agent 输出保存到文件，然后运行评估器。对于基于 shell 验证后的轻量级提醒，可使用简单的受支持匹配器 (matcher) 字符串：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Self-Eval] If this command completed verification for a non-trivial task, consider running agent-self-evaluation.'"
          }
        ],
        "description": "Remind agent to self-evaluate after shell verification"
      }
    ]
  }
}
```

这样可以避免使用不支持的命令表达式匹配器语法。如果你的 harness 支持命令级别的匹配器表达式，建议使用词边界正则表达式，例如 `\b(pytest|npm test|go test)\b`，而不是宽泛的 `test` 子串匹配。

这些 hook 是可选加入 (opt-in) 的。如果你需要自动化的评估提示，请将它们添加到本地的 `hooks/hooks.json`。

## 手动使用（推荐）

最可靠的方式是手动调用 (manual invocation) —— 当 `agent-self-evaluation` skill 处于激活状态时，agent 会将其自评估作为工作流的一部分运行，无需配置 hook。该 skill 的"何时激活"章节已经涵盖了触发条件（多文件变更、调试会话、设计文档等）。
