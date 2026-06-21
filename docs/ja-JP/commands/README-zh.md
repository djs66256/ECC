---
translated_from: README.md
translated_at: 2026-06-21
---

# 命令

命令是通过斜杠（`/command-name`）启动的用户操作。它们执行有用的工作流和开发任务。

## 命令分类

### 构建与错误修复
- `/build-fix` - 修复构建错误
- `/go-build` - 解决 Go 构建错误
- `/go-test` - 运行 Go 测试

### 代码质量
- `/code-review` - 审查代码变更
- `/python-review` - 审查 Python 代码
- `/go-review` - 审查 Go 代码

### 测试与验证
- `/tdd` - 测试驱动开发工作流
- `/e2e` - 运行 E2E 测试
- `/test-coverage` - 查看测试覆盖率
- `/verify` - 验证实现

### 计划与实现
- `/plan` - 创建功能实现计划
- `/skill-create` - 创建新技能
- `/multi-*` - 多项目工作流

### 文档
- `/update-docs` - 更新文档
- `/update-codemaps` - 更新 Codemap

### 开发与部署
- `/checkpoint` - 实现检查点
- `/evolve` - 演进功能
- `/learn` - 了解项目
- `/orchestrate` - 工作流编排
- `/pm2` - PM2 部署管理
- `/setup-pm` - 配置 PM2
- `/sessions` - 会话管理

### Instinct 功能
- `/instinct-import` - 导入 Instinct
- `/instinct-export` - 导出 Instinct
- `/instinct-status` - Instinct 状态

## 命令执行

在 Claude Code 中执行命令：

```bash
/plan
/tdd
/code-review
/build-fix
```

或通过 AI 代理：

```
用户："规划新功能"
Claude：执行 → `/plan` 命令
```

## 常用命令

### 开发工作流
1. `/plan` - 创建实现计划
2. `/tdd` - 编写测试并实现功能
3. `/code-review` - 审查代码质量
4. `/build-fix` - 修复构建错误
5. `/e2e` - 运行 E2E 测试
6. `/update-docs` - 更新文档

### 调试工作流
1. `/verify` - 验证实现
2. `/code-review` - 检查质量
3. `/build-fix` - 修复错误
4. `/test-coverage` - 查看覆盖率

## 添加自定义命令

创建自定义命令：

1. 在 `commands/` 中创建 `.md` 文件
2. 添加 Frontmatter：

```markdown
---
description: 在 /help 中显示的简要描述
---

# 命令名称

## 目的

此命令的功能。

## 用法

\`\`\`
/command-name [args]
\`\`\`

## 工作流

1. 步骤 1
2. 步骤 2
3. 步骤 3
```

---

**请记住**：命令可以自动化工作流并简化重复任务。建议为团队常见模式创建新命令。
