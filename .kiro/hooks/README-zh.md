---
translated_from: README.md
translated_at: 2026-06-21
---

# Kiro 中的钩子 (Hooks in Kiro)

Kiro 支持**两种类型的钩子**：

1. **IDE 钩子（IDE Hooks）**（本目录）- 独立的 `.kiro.hook` 文件，可在 Kiro IDE 中使用
2. **CLI 钩子（CLI Hooks）** - 嵌入在 Agent 配置文件中的钩子，用于 CLI 场景

## IDE 钩子（独立文件）

IDE 钩子是位于 `.kiro/hooks/` 目录下的 `.kiro.hook` 文件，会显示在 Kiro IDE 的 Agent Hooks 面板中。

### 格式

```json
{
  "version": "1.0.0",
  "enabled": true,
  "name": "hook-name",
  "description": "What this hook does",
  "when": {
    "type": "fileEdited",
    "patterns": ["*.ts", "*.tsx"]
  },
  "then": {
    "type": "runCommand",
    "command": "npx tsc --noEmit",
    "timeout": 30
  }
}
```

### 必填字段

- `version` - 钩子版本（例如："1.0.0"）
- `enabled` - 钩子是否启用（true/false）
- `name` - 钩子标识符（kebab-case 命名）
- `description` - 人类可读的描述
- `when` - 触发器配置
- `then` - 要执行的动作

### 可用的触发器类型

- `fileEdited` - 当匹配模式的文件被编辑时
- `fileCreated` - 当匹配模式的文件被创建时
- `fileDeleted` - 当匹配模式的文件被删除时
- `userTriggered` - 从 Agent Hooks 面板手动触发
- `promptSubmit` - 当用户提交提示词时
- `agentStop` - 当 Agent 完成响应时
- `preToolUse` - 在工具执行之前（需要 `toolTypes`）
- `postToolUse` - 在工具执行之后（需要 `toolTypes`）

### 动作类型

- `runCommand` - 执行 Shell 命令
  - 可选字段 `timeout`（单位：秒）
- `askAgent` - 向 Agent 发送提示词

### 环境变量

钩子运行时，以下环境变量可用：
- `$KIRO_HOOK_FILE` - 触发钩子的文件路径（用于文件事件）

## CLI 钩子（嵌入在 Agent 中）

CLI 钩子嵌入在 Agent 配置文件（`.kiro/agents/*.json`）中，用于配合 `kiro-cli` 使用。

### 格式

```json
{
  "name": "my-agent",
  "hooks": {
    "agentSpawn": [
      {
        "command": "git status"
      }
    ],
    "postToolUse": [
      {
        "matcher": "fs_write",
        "command": "npx tsc --noEmit"
      }
    ]
  }
}
```

完整示例请参见 `.kiro/agents/tdd-guide-with-hooks.json`。

## 文档

- IDE 钩子 (IDE Hooks)：https://kiro.dev/docs/hooks/
- CLI 钩子 (CLI Hooks)：https://kiro.dev/docs/cli/hooks/
