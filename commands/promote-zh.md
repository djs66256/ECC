---
name: promote
description: 将项目级别的 instinct 提升至全局作用域
command: true
translated_from: promote.md
translated_at: 2026-06-21
---

# 提升命令 (Promote Command)

将 instinct 从项目作用域提升至 continuous-learning-v2 中的全局作用域。

## 实现方式 (Implementation)

使用插件根路径运行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" promote [instinct-id] [--force] [--dry-run]
```

或者如果 `CLAUDE_PLUGIN_ROOT` 未设置（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py promote [instinct-id] [--force] [--dry-run]
```

## 使用方法 (Usage)

```bash
/promote                      # 自动检测可提升的候选 instinct
/promote --dry-run            # 预览自动提升候选
/promote --force              # 直接提升所有符合条件的候选，不进行提示
/promote grep-before-edit     # 从当前项目中提升指定的 instinct
```

## 执行步骤 (What to Do)

1. 检测当前项目
2. 如果提供了 `instinct-id`，仅提升该 instinct（前提是它存在于当前项目中）
3. 否则，寻找跨项目候选，需满足以下条件：
   - 至少在 2 个项目中出现
   - 达到置信度阈值
4. 将提升后的 instinct 写入 `~/.claude/homunculus/instincts/personal/`，并设置 `scope: global`
