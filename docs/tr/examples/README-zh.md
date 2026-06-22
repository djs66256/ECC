# 示例配置文件

该目录包含 Claude Code 的示例配置文件。

## 文件

### CLAUDE.md
项目级别配置文件示例。将此文件放置于项目根目录。

**内容：**
- 项目概览
- 关键规则（代码组织、代码风格、测试、安全）
- 文件结构
- 基础模式
- 环境变量 (Environment Variables)
- 可用命令
- Git 工作流

**位置：** `<project-root>/CLAUDE.md`

### user-CLAUDE.md
用户级别配置文件示例。这是适用于您所有项目的全局设置。

**内容：**
- 核心理念与原则
- 模块化规则
- 可用 Agent
- 个人偏好（隐私、代码风格、Git、测试）
- 信息捕获策略
- 编辑器集成
- 成功指标

**位置：** `~/.claude/CLAUDE.md`

### statusline.json
自定义状态行配置。自定义 Claude Code 终端界面中显示的状态行。

**特性：**
- 用户名和工作目录
- Git 分支和脏状态 (Dirty Status)
- 剩余上下文百分比
- 模型名称
- 时钟
- 待办事项数量

**位置：** 添加到 `~/.claude/settings.json` 中

## 使用方法

### 项目级别配置
```bash
# 复制到项目根目录
cp docs/tr/examples/CLAUDE.md ./CLAUDE.md
# 根据您的项目编辑内容
```

### 用户级别配置
```bash
# 复制到主目录
mkdir -p ~/.claude
cp docs/tr/examples/user-CLAUDE.md ~/.claude/CLAUDE.md
# 根据您的个人偏好进行编辑
```

### 状态行配置
```bash
# 添加到您的 settings.json 文件
cat docs/tr/examples/statusline.json >> ~/.claude/settings.json
```

## 注意事项

- 配置文件为 Markdown 格式
- 技术术语保留了英文原文
- 配置语法保持不变
- 仅说明和注释被翻译为土耳其语

## 相关资源

- [主文档](../README.md)
