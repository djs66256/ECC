# Checkpoint 命令

在工作流中创建或检查一个 checkpoint。

## 用法

`/checkpoint [create|verify|list] [name]`

## 创建 Checkpoint

创建 checkpoint 时：

1. 运行 `/verify quick` 以确保当前状态是干净的
2. 使用 checkpoint 名称创建一个 git stash 或 commit
3. 在 `.claude/checkpoints.log` 中记录 checkpoint：

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. 告知 checkpoint 已创建

## 验证 Checkpoint

根据 checkpoint 进行验证时：

1. 在日志中读取 checkpoint
2. 将当前状态与 checkpoint 进行比较：
   - 自 checkpoint 以来新增的文件
   - 自 checkpoint 以来修改的文件
   - 当前与之前的测试通过率
   - 当前与之前的覆盖率

3. 报告：
```
CHECKPOINT COMPARISON: $NAME
============================
Files changed: X
Tests: +Y passed / -Z failed
Coverage: +X% / -Y%
Build: [PASS/FAIL]
```

## 列出 Checkpoints

显示所有 checkpoints，包含：
- 名称
- 时间戳
- Git SHA
- 状态（current, behind, ahead）

## 流程

典型的 checkpoint 流程：

```
[Start] --> /checkpoint create "feature-start"
   |
[Implement] --> /checkpoint create "core-done"
   |
[Test] --> /checkpoint verify "core-done"
   |
[Refactor] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## 参数

$ARGUMENTS：
- `create <name>` - 创建指定名称的 checkpoint
- `verify <name>` - 根据指定名称的 checkpoint 进行验证
- `list` - 显示所有 checkpoints
- `clear` - 移除旧的 checkpoints（保留最近 5 个）
