# Checkpoint 命令

在工作流中创建或验证一个 checkpoint。

## 用法

`/checkpoint [create|verify|list|clear] [名称]`

## 创建 Checkpoint

创建 checkpoint 时：

1. 运行 `/verify quick` 确保当前状态是干净的
2. 使用 checkpoint 名称创建一个 git stash 或 commit
3. 将 checkpoint 保存到 `.claude/checkpoints.log`：

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. 报告 checkpoint 已创建

## 验证 Checkpoint

针对 checkpoint 进行验证时：

1. 从日志中读取 checkpoint
2. 将当前状态与 checkpoint 进行比较：
   - Checkpoint 之后新增的文件
   - Checkpoint 之后修改的文件
   - 当前与当时的测试通过率
   - 当前与当时的覆盖率

3. 报告：
```
CHECKPOINT KARŞILAŞTIRMASI: $NAME
============================
Değişen dosyalar: X
Testler: +Y geçti / -Z başarısız
Kapsama: +X% / -Y%
Build: [GEÇTİ/BAŞARISIZ]
```

## 列出 Checkpoint

显示所有 checkpoint，包含：
- 名称
- 时间戳
- Git SHA
- 状态（当前、落后、超前）

## 工作流

典型的 checkpoint 流程：

```
[Başlangıç] --> /checkpoint create "feature-start"
   |
[Uygula] --> /checkpoint create "core-done"
   |
[Test] --> /checkpoint verify "core-done"
   |
[Refactor] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## 参数

$ARGUMENTS:
- `create <名称>` - 创建命名的 checkpoint
- `verify <名称>` - 针对命名的 checkpoint 进行验证
- `list` - 显示所有 checkpoint
- `clear` - 移除旧的 checkpoint（保留最近 5 个）
