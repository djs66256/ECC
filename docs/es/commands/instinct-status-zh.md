---
name: instinct-status
description: 显示已学习的本能（项目 + 全局）及其置信度
command: true
translated_from: instinct-status.md
translated_at: 2026-06-21
---

# Instinct Status 命令

显示当前项目已学习的本能以及全局本能，按领域分组。

## 实现

使用插件根路径运行本能 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" status
```

或者如果 `CLAUDE_PLUGIN_ROOT` 未配置（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py status
```

## 使用

```
/instinct-status
```

## 操作步骤

1. 检测当前项目上下文（remote 哈希 / git 路径）
2. 从 `~/.claude/homunculus/projects/<project-id>/instincts/` 读取项目本能
3. 从 `~/.claude/homunculus/instincts/` 读取全局本能
4. 按优先级规则合并（ID 冲突时项目本能覆盖全局本能）
5. 按领域分组显示，附带置信度条和观察统计信息

## 输出格式

```
============================================================
  本能状态 - 共 12 条
============================================================

  项目: my-app (a1b2c3d4e5f6)
  项目本能: 8
  全局本能:  4

## 项目范围 (my-app)
  ### WORKFLOW (工作流, 3)
    ███████░░░  70%  grep-before-edit [项目]
              触发条件: when modifying code

## 全局 (适用于所有项目)
  ### SECURITY (安全, 2)
    █████████░  85%  validate-user-input [全局]
              触发条件: when handling user input
```
