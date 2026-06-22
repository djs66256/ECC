# Eval 命令

管理基于 Eval 的开发工作流。

## 用法

`/eval [define|check|report|list] [feature-name]`

## 定义 Eval (Eval Tanimla)

`/eval define feature-name`

创建新的 eval 定义：

1. 使用模板创建 `.claude/evals/feature-name.md`：

```markdown
## EVAL: feature-name
Created: $(date)

### Capability Evals
- [ ] [Capability 1 açıklaması]
- [ ] [Capability 2 açıklaması]

### Regression Evals
- [ ] [Mevcut davranış 1 hala çalışıyor]
- [ ] [Mevcut davranış 2 hala çalışıyor]

### Success Criteria
- pass@3 > 90% for capability evals
- pass^3 = 100% for regression evals
```

2. 提示用户填写具体标准

## 检查 Eval (Eval Kontrol Et)

`/eval check feature-name`

运行某项功能的评估 (Eval)：

1. 从 `.claude/evals/feature-name.md` 文件中读取 eval 定义
2. 对每个能力评估 (Capability Eval)：
   - 尝试验证标准
   - 记录 PASS/FAIL
   - 将尝试记录到 `.claude/evals/feature-name.log` 文件
3. 对每个回归评估 (Regression Eval)：
   - 运行相关测试
   - 与基准 (Baseline) 对比
   - 记录 PASS/FAIL
4. 报告当前状态：

```
EVAL CHECK: feature-name
========================
Capability: X/Y passing
Regression: X/Y passing
Status: IN PROGRESS / READY
```

## Eval 报告

`/eval report feature-name`

生成全面的评估报告：

```
EVAL REPORT: feature-name
=========================
Generated: $(date)

CAPABILITY EVALS
----------------
[eval-1]: PASS (pass@1)
[eval-2]: PASS (pass@2) - required retry
[eval-3]: FAIL - see notes

REGRESSION EVALS
----------------
[test-1]: PASS
[test-2]: PASS
[test-3]: PASS

METRICS
-------
Capability pass@1: 67%
Capability pass@3: 100%
Regression pass^3: 100%

NOTES
-----
[Herhangi bir sorun, edge case veya gözlem]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 列出 Eval

`/eval list`

显示所有 eval 定义：

```
EVAL DEFINITIONS
================
feature-auth      [3/5 passing] IN PROGRESS
feature-search    [5/5 passing] READY
feature-export    [0/4 passing] NOT STARTED
```

## 参数

$ARGUMENTS:
- `define <name>` - 创建新的 eval 定义
- `check <name>` - 运行并检查 eval
- `report <name>` - 生成完整报告
- `list` - 显示所有 eval
- `clean` - 清理旧的 eval 日志（保留最近 10 次运行）
