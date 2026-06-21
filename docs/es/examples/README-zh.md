# 示例配置文件

本目录包含 Claude Code 的示例配置文件。

## 文件

### CLAUDE.md
项目级配置文件示例。将此文件放置在项目根目录。

**内容：**
- 项目概述
- 关键规则（代码组织、风格、测试、安全性）
- 文件结构
- 关键模式
- 环境变量
- 可用命令
- Git 工作流

**位置：** `<项目根目录>/CLAUDE.md`

### user-CLAUDE.md
用户级配置文件示例。这是应用于所有项目的全局配置。

**内容：**
- 核心理念与原则
- 模块化规则
- 可用代理
- 个人偏好（隐私、代码风格、git、测试）
- 知识捕获策略
- 编辑器集成
- 成功指标

**位置：** `~/.claude/CLAUDE.md`

### statusline.json
自定义状态行配置。自定义 Claude Code 终端界面中显示的状态行。

**特性：**
- 用户名和工作目录
- Git 分支和脏状态
- 剩余上下文百分比
- 模型名称
- 时间
- 任务计数器

**位置：** 添加到 `~/.claude/settings.json` 中

## 使用方式

### 项目级配置
```bash
# 复制到项目根目录
cp docs/es/examples/CLAUDE.md ./CLAUDE.md
# 根据项目需要编辑内容
```

### 用户级配置
```bash
# 复制到用户主目录
mkdir -p ~/.claude
cp docs/es/examples/user-CLAUDE.md ~/.claude/CLAUDE.md
# 根据个人偏好进行编辑
```

### 状态行配置
```bash
# 添加到 settings.json 文件中
cat docs/es/examples/statusline.json >> ~/.claude/settings.json
```

## 注意

- 配置文件采用 Markdown 格式
- 技术术语保留英文
- 配置语法不变
- 仅描述和注释为西班牙语/中文

## 相关资源

- [主文档](../README.md)
