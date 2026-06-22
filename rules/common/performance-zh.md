# 性能优化

## 模型选择策略

**Haiku**（Sonnet 90% 的能力，节省 3 倍成本）：
- 频繁调用的轻量级 Agent
- 结对编程与代码生成
- 多 Agent 系统中的 Worker Agent

**Sonnet**（最佳编码模型）：
- 主要开发工作
- 编排多 Agent 工作流
- 复杂编码任务

**Opus**（最深推理能力）：
- 复杂架构决策
- 最高推理需求
- 研究与分析任务

## 上下文窗口管理

避免在上下文窗口的后 20% 区间处理以下任务：
- 大规模重构
- 跨多个文件的功能实现
- 调试复杂交互

低上下文敏感度任务：
- 单文件编辑
- 独立工具创建
- 文档更新
- 简单 Bug 修复

## 扩展思考 + 计划模式

扩展思考默认启用，最多保留 31,999 个 token 用于内部推理。

可通过以下方式控制扩展思考：
- **开关**：Option+T (macOS) / Alt+T (Windows/Linux)
- **配置**：在 `~/.claude/settings.json` 中设置 `alwaysThinkingEnabled`
- **预算上限**：`export MAX_THINKING_TOKENS=10000` (bash) 或 `$env:MAX_THINKING_TOKENS = "10000"` (PowerShell)
- **详细模式**：按 Ctrl+O 查看思考输出

对于需要深入推理的复杂任务：
1. 确保扩展思考已启用（默认开启）
2. 启用**计划模式**以获得结构化方案
3. 使用多轮评审进行彻底分析
4. 使用分角色子 Agent 获取多元视角

## 构建故障排查

如果构建失败：
1. 使用 **build-error-resolver** Agent
2. 分析错误消息
3. 逐步修复
4. 每次修复后进行验证
