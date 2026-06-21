# Orchestrate 命令

针对复杂任务的连续 agent 工作流。

## 使用方法

`/orchestrate [工作流类型] [任务说明]`

## 工作流类型

### feature
完整功能实现工作流：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
Bug 调查与修复工作流：
```
explorer -> tdd-guide -> code-reviewer
```

### refactor
安全重构工作流：
```
architect -> code-reviewer -> tdd-guide
```

### security
安全优先的审查：
```
security-reviewer -> code-reviewer -> architect
```

## 执行模式

对工作流中的每个 agent：

1. 使用前一个 agent 提供的上下文**调用 agent**
2. **收集**输出作为结构化的交接文档
3. **传递给**链中的下一个 agent
4. **汇总**结果至最终报告

## 交接文档格式

在 agent 之间创建交接文档：

```markdown
## HANDOFF: [前一个 Agent] -> [下一个 Agent]

### 上下文
[已执行内容的摘要]

### 发现
[重要发现或决策]

### 已修改的文件
[已修改文件的列表]

### 未解决的问题
[供下一个 Agent 处理的未完成项]

### 建议
[建议的下一步操作]
```

## 示例：功能工作流

```
/orchestrate feature "Add user authentication"
```

将执行以下步骤：

1. **Planner Agent**
   - 分析需求
   - 制定实现计划
   - 识别依赖关系
   - 输出：`HANDOFF: planner -> tdd-guide`

2. **TDD Guide Agent**
   - 读取 Planner 的交接文档
   - 先编写测试
   - 实现使测试通过
   - 输出：`HANDOFF: tdd-guide -> code-reviewer`

3. **Code Reviewer Agent**
   - 审查实现
   - 检查问题
   - 提出改进建议
   - 输出：`HANDOFF: code-reviewer -> security-reviewer`

4. **Security Reviewer Agent**
   - 安全审计
   - 漏洞检查
   - 最终批准
   - 输出：最终报告

## 最终报告格式

```
编排报告
====================
工作流: feature
任务: 添加用户认证
Agent: planner -> tdd-guide -> code-reviewer -> security-reviewer

摘要
-------
[一段话的摘要]

Agent 输出
-------------
Planner: [摘要]
TDD Guide: [摘要]
Code Reviewer: [摘要]
Security Reviewer: [摘要]

变更文件
-------------
[列出所有已修改的文件]

测试结果
------------
[测试通过/失败的摘要]

安全状态
---------------
[安全发现]

建议
--------------
[可发布 / 需修改 / 已阻塞]
```

## 并行执行

对于独立的检查，可以并行执行 agent：

```markdown
### 并行阶段
同时执行：
- code-reviewer (质量)
- security-reviewer (安全)
- architect (设计)

### 结果合并
将输出合并到单一报告中
```

## 参数

$ARGUMENTS:
- `feature <说明>` - 完整功能工作流
- `bugfix <说明>` - Bug 修复工作流
- `refactor <说明>` - 重构工作流
- `security <说明>` - 安全审查工作流
- `custom <Agent序列> <说明>` - 自定义 Agent 序列

## 自定义工作流示例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "Redesign caching layer"
```

## 提示

1. 对于复杂功能，**从 planner 开始**
2. 在合并前**始终包含 code-reviewer**
3. 涉及认证/支付/个人信息时**使用 security-reviewer**
4. **保持交接文档简洁** - 专注于下一个 agent 所需的内容
5. 必要时**在 agent 之间执行验证**
