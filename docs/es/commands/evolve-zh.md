---
name: evolve
description: 分析本能并建议或生成进化后的结构
command: true
translated_from: evolve.md
translated_at: 2026-06-21
---

# Evolve 命令

## 实现

使用插件根路径运行本能 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" evolve [--generate]
```

如果 `CLAUDE_PLUGIN_ROOT` 未配置（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py evolve [--generate]
```

分析本能并将相关的本能分组为更高级别的结构：
- **命令 (Commands)**：当本能描述的是由用户调用的操作时
- **技能 (Skills)**：当本能描述的是自动触发的行为时
- **智能体 (Agents)**：当本能描述的是复杂的多步骤流程时

## 用法

```
/evolve                    # 分析所有本能并建议进化方案
/evolve --generate         # 同时在 evolved/{skills,commands,agents} 下生成文件
```

## 进化规则

### → 命令（由用户调用）
当本能描述的是用户会显式请求的操作时：
- 多个关于"当用户请求……"的本能
- 带有诸如"当创建新的 X 时"触发条件的本能
- 遵循可重复序列的本能

示例：
- `new-table-step1`："当添加数据库表时，创建迁移"
- `new-table-step2`："当添加数据库表时，更新 schema"
- `new-table-step3`："当添加数据库表时，重新生成类型"

→ 创建：**new-table** 命令

### → 技能（自动触发）
当本能描述的是应当自动发生的行为时：
- 模式匹配触发器
- 错误处理响应
- 代码风格应用

示例：
- `prefer-functional`："当编写函数时，优先使用函数式风格"
- `use-immutable`："当修改状态时，使用不可变模式"
- `avoid-classes`："当设计模块时，避免基于类的设计"

→ 创建：`functional-patterns` 技能 (skill)

### → 智能体（需要深度/隔离）
当本能描述的是复杂的多步骤流程，且受益于隔离运行时：
- 调试工作流
- 重构序列
- 研究任务

示例：
- `debug-step1`："调试时，首先检查日志"
- `debug-step2`："调试时，隔离故障组件"
- `debug-step3`："调试时，创建最小复现"
- `debug-step4`："调试时，通过测试验证修复"

→ 创建：**debugger** 智能体 (agent)

## 操作步骤

1. 检测当前项目上下文
2. 读取项目和全局本能（ID 冲突时项目优先）
3. 按触发模式/领域对本能进行分组
4. 识别：
   - 技能候选 (skill candidates)（触发集群，2 个以上本能）
   - 命令候选 (command candidates)（高置信度工作流本能）
   - 智能体候选 (agent candidates)（更大的高置信度集群）
5. 在适当时显示晋升候选（项目 → 全局）
6. 如果传入 `--generate`，将文件写入：
   - 项目范围：`~/.claude/homunculus/projects/<project-id>/evolved/`
   - 全局后备：`~/.claude/homunculus/evolved/`

## 输出格式

```
============================================================
  EVOLVE 分析 - 12 个本能
  项目：my-app (a1b2c3d4e5f6)
  项目范围：8 | 全局：4
============================================================

高置信度本能（>=80%）：5

## 技能候选
1. 集群："adding tests"
   本能数：3
   平均置信度：82%
   领域：testing
   范围：项目

## 命令候选（2）
  /adding-tests
    来自：test-first-workflow [项目]
    置信度：84%

## 智能体候选（1）
  adding-tests-agent
    覆盖 3 个本能
    平均置信度：82%
```

## 标志

- `--generate`：除分析输出外，还生成进化后的文件

## 生成的文件格式

### 命令
```markdown
---
name: new-table
description: 创建新的数据库表，包含迁移、schema 更新和类型生成
command: /new-table
evolved_from:
  - new-table-migration
  - update-schema
  - regenerate-types
---

# New Table 命令

[基于分组本能生成的内容]

## 步骤
1. ...
2. ...
```

### 技能
```markdown
---
name: functional-patterns
description: 强化函数式编程模式
evolved_from:
  - prefer-functional
  - use-immutable
  - avoid-classes
---

# 函数式模式技能 (Skill)

[基于分组本能生成的内容]
```

### 智能体
```markdown
---
name: debugger
description: 系统化调试智能体
model: sonnet
evolved_from:
  - debug-check-logs
  - debug-isolate
  - debug-reproduce
---

# Debugger 智能体 (Agent)

[基于分组本能生成的内容]
```
