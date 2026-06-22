# 性能优化 (Performance Optimization)

## 模型选择策略 (Model Selection Strategy)

**Haiku 4.5** (Sonnet 能力的 90%，节省 3 倍成本):
- 频繁调用的轻量级 agent
- 结对编程 (Pair Programming) 和代码生成
- 多 agent (Multi-agent) 系统中的工作 agent

**Sonnet 4.6** (最佳编码模型):
- 主要开发工作
- 多 agent 工作流编排 (Orchestration)
- 复杂编码任务

**Opus 4.6** (最深度的推理):
- 复杂架构决策
- 最大推理需求
- 研究与分析任务

## 上下文窗口 (Context Window) 管理

避免使用上下文窗口的最后 20%：
- 大规模重构 (Refactoring)
- 跨多个文件的特性实现
- 复杂交互的调试 (Debug)

对上下文敏感度较低的任务：
- 单文件编辑
- 独立工具 (Utility) 创建
- 文档更新
- 简单错误修复

## 扩展思维 (Extended Thinking) + 计划模式 (Plan Mode)

扩展思维默认启用，为内部推理分配最多 31,999 个 token (令牌)。

扩展思维控制：
- **切换 (Toggle)**：Option+T (macOS) / Alt+T (Windows/Linux)
- **配置 (Config)**：在 `~/.claude/settings.json` 中设置 `alwaysThinkingEnabled`
- **预算上限 (Budget cap)**：`export MAX_THINKING_TOKENS=10000` (bash) 或 `$env:MAX_THINKING_TOKENS = "10000"` (PowerShell)
- **详细模式 (Verbose mode)**：按 Ctrl+O 查看思维输出

对于需要深度推理的复杂任务：
1. 确保扩展思维已启用（默认开启）
2. 启用 **计划模式 (Plan Mode)** 以获得结构化方法
3. 使用多轮关键迭代进行全面分析
4. 使用分角色子 agent (Split Role Sub-agent) 以获得不同视角

## 构建故障排除 (Build Troubleshooting)

如果构建失败：
1. 使用 **build-error-resolver** agent
2. 分析错误消息
3. 逐步修复
4. 每次修复后进行验证
