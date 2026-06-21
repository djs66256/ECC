# Eval 命令

管理基于 eval 的开发流程。

## 用法

`/eval [define|check|report|list] [feature-name]`

## 定义 Evals

`/eval define feature-name`

创建新的 eval 定义：

1. 使用模板创建 `.claude/evals/feature-name.md`：

```markdown
## EVAL: feature-name
Created: $(date)

### Evals de Capacidade
- [ ] [Descrição da capacidade 1]
- [ ] [Descrição da capacidade 2]

### Evals de Regressão
- [ ] [Comportamento existente 1 ainda funciona]
- [ ] [Comportamento existente 2 ainda funciona]

### Critérios de Sucesso
- pass@3 > 90% para evals de capacidade
- pass^3 = 100% para evals de regressão
```

2. 请用户填写具体标准

## 检查 Evals

`/eval check feature-name`

针对某个功能运行 evals：

1. 读取 `.claude/evals/feature-name.md` 中的 eval 定义
2. 对每个 capability eval：
   - 尝试验证标准
   - 记录 PASS/FAIL
   - 将尝试结果保存到 `.claude/evals/feature-name.log`
3. 对每个回归 eval：
   - 运行相关测试
   - 与基线比较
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

生成完整的 eval 报告：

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
[Any issues, edge cases, or observations]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 列出 Evals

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
- `check <name>` - 运行并检查 evals
- `report <name>` - 生成完整报告
- `list` - 显示所有 evals
- `clean` - 删除旧的 eval 日志（保留最近 10 次执行）
