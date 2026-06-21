---
name: evolve
description: 分析直觉（instincts）并建议或生成演化后的结构
command: true
translated_from: evolve.md
translated_at: 2026-06-21
---

# Evolve 命令

## 实现方式

使用插件根路径运行直觉 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" evolve [--generate]
```

如果未设置 `CLAUDE_PLUGIN_ROOT`（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py evolve [--generate]
```

分析直觉（instincts）并将相关的直觉聚类成更高级别的结构：
- **Commands（命令）**：当直觉描述的是用户主动调用的操作时
- **Skills**：当直觉描述的是自动触发的行为时
- **Agents（代理）**：当直觉描述的是复杂的多步骤流程时

## 用法

```
/evolve                    # 分析所有直觉并给出演化建议
/evolve --generate         # 同时在 evolved/{skills,commands,agents} 下生成文件
```

## 演化规则

### → Command（用户主动调用）

当直觉描述的是用户会主动请求的操作时：
- 多条关于"当用户要求……"的直觉
- 带有类似"当创建一个新的 X 时"触发条件的直觉
- 遵循可重复序列的直觉

示例：
- `new-table-step1`："添加数据库表时，创建迁移文件"
- `new-table-step2`："添加数据库表时，更新 schema"
- `new-table-step3`："添加数据库表时，重新生成类型"

→ 创建：**new-table** 命令

### → Skill（自动触发）

当直觉描述的是应当自动发生的行为时：
- 模式匹配触发器
- 错误处理响应
- 代码风格强制

示例：
- `prefer-functional`："编写函数时，优先使用函数式风格"
- `use-immutable`："修改状态时，使用不可变模式"
- `avoid-classes`："设计模块时，避免基于类的设计"

→ 创建：`functional-patterns` skill

### → Agent（需要深度/隔离）

当直觉描述的是需要隔离执行的复杂多步骤流程时：
- 调试工作流
- 重构序列
- 调研任务

示例：
- `debug-step1`："调试时，首先检查日志"
- `debug-step2`："调试时，隔离出故障组件"
- `debug-step3`："调试时，创建最小复现"
- `debug-step4`："调试时，通过测试验证修复"

→ 创建：**debugger** agent

## 执行步骤

1. 检测当前项目上下文
2. 读取项目及全局直觉（ID 冲突时以项目为准）
3. 按触发条件/领域模式对直觉进行分组
4. 识别：
   - Skill 候选（2 条以上直觉的触发条件聚类）
   - Command 候选（高置信度的工作流直觉）
   - Agent 候选（较大、高置信度的聚类）
5. 在适用时展示提升候选（project -> global）
6. 如果传入了 `--generate`，将文件写入：
   - 项目范围：`~/.claude/homunculus/projects/<project-id>/evolved/`
   - 全局回退：`~/.claude/homunculus/evolved/`

## 输出格式

```
============================================================
  EVOLVE ANALYSIS - 12 条直觉
  Project: my-app (a1b2c3d4e5f6)
  项目范围: 8 | 全局: 4
============================================================

高置信度直觉（>=80%）：5

## SKILL CANDIDATES
1. 聚类："adding tests"
   直觉数：3
   平均置信度：82%
   领域：testing
   范围：project

## COMMAND CANDIDATES（2）
  /adding-tests
    来源：test-first-workflow [project]
    置信度：84%

## AGENT CANDIDATES（1）
  adding-tests-agent
    覆盖 3 条直觉
    平均置信度：82%
```

## 标志

- `--generate`：在输出分析结果的同时生成演化后的文件

## 生成的文件格式

### Command
```markdown
---
name: new-table
description: Create a new database table with migration, schema update, and type generation
command: /new-table
evolved_from:
  - new-table-migration
  - update-schema
  - regenerate-types
---

# New Table Command

[基于聚类的直觉生成的内容]

## 步骤
1. ...
2. ...
```

### Skill
```markdown
---
name: functional-patterns
description: Enforce functional programming patterns
evolved_from:
  - prefer-functional
  - use-immutable
  - avoid-classes
---

# Functional Patterns Skill

[基于聚类的直觉生成的内容]
```

### Agent
```markdown
---
name: debugger
description: Systematic debugging agent
model: sonnet
evolved_from:
  - debug-check-logs
  - debug-isolate
  - debug-reproduce
---

# Debugger Agent

[基于聚类的直觉生成的内容]
```
