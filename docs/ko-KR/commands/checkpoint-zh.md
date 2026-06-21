---
name: checkpoint
description: 在工作流中创建、验证、查看或清理检查点 (checkpoint)。
translated_from: checkpoint.md
translated_at: 2026-06-21
---

# Checkpoint 命令

在工作流中创建或验证检查点 (checkpoint)。

## 用法

`/checkpoint [create|verify|list|clear] [name]`

## 创建检查点

创建检查点时：

1. 运行 `/verify quick` 确认当前状态是干净的
2. 使用检查点名称创建 git stash 或 commit
3. 在 `.claude/checkpoints.log` 中记录检查点：

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. 报告检查点创建完成

## 验证检查点

与检查点进行对比验证时：

1. 从日志中读取检查点
2. 将当前状态与检查点进行比较：
   - 检查点之后新增的文件
   - 检查点之后修改的文件
   - 当前与当时的测试通过率
   - 当前与当时的覆盖率

3. 报告：
```
CHECKPOINT COMPARISON: $NAME
============================
Files changed: X
Tests: +Y passed / -Z failed
Coverage: +X% / -Y%
Build: [PASS/FAIL]
```

## 检查点列表

显示所有检查点及其以下信息：
- 名称
- 时间戳
- Git SHA
- 状态（current, behind, ahead）

## 工作流

典型的检查点流程：

```
[开始] --> /checkpoint create "feature-start"
   |
[实现] --> /checkpoint create "core-done"
   |
[测试] --> /checkpoint verify "core-done"
   |
[重构] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## 参数

$ARGUMENTS:
- `create <name>` - 创建指定名称的检查点
- `verify <name>` - 与指定名称的检查点进行验证
- `list` - 显示所有检查点
- `clear` - 移除较早的检查点（仅保留最近 5 个）
