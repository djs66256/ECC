---
name: safety-guard
description: 用于在生产系统上工作或以自主模式运行 Agent 时防止破坏性操作的技能。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 安全防护 (Safety Guard) — 预防破坏性操作

## 何时使用 (When to Use)

- 在生产系统上工作时
- Agent 以自主模式（全自动模式）运行时
- 希望将编辑限制在特定目录时
- 在敏感操作期间（迁移、部署、数据变更）

## 工作原理 (How It Works)

三种保护模式：

### 模式 1：谨慎模式 (Careful Mode)

在执行前拦截破坏性命令并发出警告：

```
Watched patterns:
- rm -rf (especially /, ~, or project root)
- git push --force
- git reset --hard
- git checkout . (discard all changes)
- DROP TABLE / DROP DATABASE
- docker system prune
- kubectl delete
- chmod 777
- sudo rm
- npm publish (accidental publishes)
- Any command with --no-verify
```

检测到时：显示命令的作用，请求确认，建议更安全的替代方案。

### 模式 2：冻结模式 (Freeze Mode)

将文件编辑锁定到特定的目录树：

```
/safety-guard freeze src/components/
```

任何在 `src/components/` 之外的写入/编辑操作将被阻止并给出解释。当你希望 Agent 专注于某个区域而不触及无关代码时非常有用。

### 模式 3：防护模式 (Guard Mode)（谨慎模式 + 冻结模式组合）

两种保护同时生效。为自主 Agent 提供最大安全性。

```
/safety-guard guard --dir src/api/ --allow-read-all
```

Agent 可以读取任何内容，但只能写入 `src/api/`。破坏性命令在所有地方均被阻止。

### 解锁 (Unlock)

```
/safety-guard off
```

## 实现 (Implementation)

使用 PreToolUse 钩子拦截 Bash、Write、Edit 和 MultiEdit 工具调用。在执行前检查命令或路径是否违反了活动规则。

## 集成 (Integration)

- 在 `codex -a never` 会话中默认启用
- 在 ECC 2.0 中与可观测性风险评估 (observability risk scoring) 配合使用
- 将所有被阻止的操作记录到 `~/.claude/safety-guard.log`
