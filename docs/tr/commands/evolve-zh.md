---
name: evolve
description: 分析直觉 (instincts) 并建议或创建演化后的结构
command: true
translated_from: evolve.md
translated_at: 2026-06-22
---

# Evolve 命令

## 执行

使用 plugin 根路径运行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" evolve [--generate]
```

或者如果 `CLAUDE_PLUGIN_ROOT` 未配置（手动安装时）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py evolve [--generate]
```

分析直觉 (instincts) 并将相关的直觉聚类成更高级别结构：
- **Commands（命令）**：当直觉定义了用户可调用的操作时
- **Skills（技能）**：当直觉定义了自动触发的行为时
- **Agents（代理）**：当直觉定义了复杂的多步骤流程时

## 使用方式

```
/evolve                    # 分析所有直觉并提出演化建议
/evolve --generate         # 同时在 evolved/{skills,commands,agents} 下生成文件
```

## 演化规则

### → Command（由用户调用）
当直觉定义了用户会明确请求的操作时：
- 多条关于"当用户...请求时"的直觉
- 带有"创建新 X 时"等触发条件的直觉
- 遵循可重复顺序的直觉

示例：
- `new-table-step1`："添加数据库表时，创建迁移 (migration)"
- `new-table-step2`："添加数据库表时，更新模式 (schema)"
- `new-table-step3`："添加数据库表时，重新生成类型"

→ 生成：**new-table** 命令

### → Skill（自动触发）
当直觉定义了应自动发生的行为时：
- 模式匹配 (pattern-matching) 触发条件
- 错误处理响应
- 代码风格强制

示例：
- `prefer-functional`："编写函数时，优先使用函数式风格"
- `use-immutable`："修改状态时，使用不可变 (immutable) 模式"
- `avoid-classes`："设计模块时，避免基于类 (class-based) 的设计"

→ 生成：`functional-patterns` 技能 (skill)

### → Agent（需要深度/隔离）
当直觉定义了需要隔离处理的复杂多步骤流程时：
- 调试 (debugging) 工作流
- 重构 (refactoring) 序列
- 研究任务

示例：
- `debug-step1`："调试时，首先检查日志"
- `debug-step2`："调试时，隔离失败的组件"
- `debug-step3`："调试时，创建最小复现 (minimal reproduction)"
- `debug-step4`："调试时，用测试验证修复"

→ 生成：**debugger** 代理 (agent)

## 执行步骤

1. 检测当前项目上下文
2. 读取项目及全局直觉（ID 冲突时项目优先）
3. 根据触发条件/领域模式对直觉进行分组
4. 识别以下内容：
   - 技能候选（拥有 2 条以上直觉的触发条件集合）
   - 命令候选（高置信度的工作流直觉）
   - 代理候选（更大、高置信度的集合）
5. 在可适用情况下展示升级候选（project -> global）
6. 如果传入了 `--generate`，将文件写入：
   - 项目范围：`~/.claude/homunculus/projects/<project-id>/evolved/`
   - 全局回退：`~/.claude/homunculus/evolved/`

## 输出格式

```
============================================================
  EVOLVE ANALYSIS - 12 instincts
  Project: my-app (a1b2c3d4e5f6)
  Project-scoped: 8 | Global: 4
============================================================

High confidence instincts (>=80%): 5

## SKILL CANDIDATES
1. Cluster: "adding tests"
   Instincts: 3
   Avg confidence: 82%
   Domains: testing
   Scopes: project

## COMMAND CANDIDATES (2)
  /adding-tests
    From: test-first-workflow [project]
    Confidence: 84%

## AGENT CANDIDATES (1)
  adding-tests-agent
    Covers 3 instincts
    Avg confidence: 82%
```

## 标志

- `--generate`：除分析输出外，同时生成演化后的文件

## 生成的文件格式

### Command（命令）
```markdown
---
name: new-table
description: 通过迁移、模式更新和类型创建来添加新的数据库表
command: /new-table
evolved_from:
  - new-table-migration
  - update-schema
  - regenerate-types
---

# New Table Command

[基于聚类直觉生成的内容]

## Steps
1. ...
2. ...
```

### Skill（技能）
```markdown
---
name: functional-patterns
description: 强制执行函数式编程模式
evolved_from:
  - prefer-functional
  - use-immutable
  - avoid-classes
---

# Functional Patterns Skill

[基于聚类直觉生成的内容]
```

### Agent（代理）
```markdown
---
name: debugger
description: 系统化调试代理
model: sonnet
evolved_from:
  - debug-check-logs
  - debug-isolate
  - debug-reproduce
---

# Debugger Agent

[基于聚类直觉生成的内容]
```
