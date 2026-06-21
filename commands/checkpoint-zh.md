---
description: 在运行验证检查后创建、验证或列出工作流检查点。
translated_from: checkpoint.md
translated_at: 2026-06-21
---

# 检查点命令 (Checkpoint Command)

在工作流中创建或验证检查点。

## 用法 (Usage)

`/checkpoint [create|verify|list] [name]`

## 创建检查点 (Create Checkpoint)

创建检查点时：

1. 运行 `/verify quick` 确保当前状态是干净的
2. 使用检查点名称创建一个 git stash 或 commit
3. 将检查点记录到 `.claude/checkpoints.log`：

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. 报告检查点已创建

## 验证检查点 (Verify Checkpoint)

对照检查点进行验证时：

1. 从日志中读取检查点
2. 将当前状态与检查点比较：
   - 检查点之后新增的文件
   - 检查点之后修改的文件
   - 现在与当时的测试通过率
   - 现在与当时的覆盖率

3. 报告：
```
CHECKPOINT COMPARISON: $NAME
============================
Files changed: X
Tests: +Y passed / -Z failed
Coverage: +X% / -Y%
Build: [PASS/FAIL]
```

## 列出检查点 (List Checkpoints)

显示所有检查点，包含：
- 名称 (Name)
- 时间戳 (Timestamp)
- Git SHA
- 状态（当前、落后、超前）

## 工作流 (Workflow)

典型的检查点流程：

```
[开始] --> /checkpoint create "feature-start"
   |
[实施] --> /checkpoint create "core-done"
   |
[测试] --> /checkpoint verify "core-done"
   |
[重构] --> /checkpoint create "refactor-done"
   |
[PR]   --> /checkpoint verify "feature-start"
```

## 参数 (Arguments)

$ARGUMENTS:
- `create <name>` - 创建命名检查点
- `verify <name>` - 对照命名检查点进行验证
- `list` - 显示所有检查点
- `clear` - 移除旧检查点（保留最近 5 个）
