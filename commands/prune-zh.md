---
name: prune
description: 删除超过 30 天且从未被提升的待处理直觉记录
command: true
translated_from: prune.md
translated_at: 2026-06-21
---

# 修剪待处理直觉记录 (Prune Pending Instincts)

移除自动生成但从未被审查或提升的过期待处理直觉记录。

## 实现方式

使用插件根目录路径运行直觉 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" prune
```

或者如果未设置 `CLAUDE_PLUGIN_ROOT`（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py prune
```

## 使用方式

```
/prune                    # Delete instincts older than 30 days
/prune --max-age 60      # Custom age threshold (days)
/prune --dry-run         # Preview without deleting
```
