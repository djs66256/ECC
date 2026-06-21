# 性能优化 (Performance Optimization)

## 模型选择策略 (Model Selection Strategy)

**Haiku 4.5**（Sonnet 能力的 90%，3 倍成本节省）：
- 频繁调用的轻量级 Agent
- 结对编程和代码生成
- 多 Agent 系统中的 Worker Agent

**Sonnet 4.6**（最佳编码模型）：
- 主要开发工作
- 多 Agent 工作流编排
- 复杂编码任务

**Opus 4.5**（更深层推理能力）：
- 复杂架构决策
- 最大推理需求
- 研究和分析任务

## 上下文窗口管理 (Context Window Management)

避免使用上下文窗口的最后 20% 用于：
- 大规模重构 (Refactoring)
- 跨多个文件的特性实现 (Feature Implementation)
- 复杂交互调试

对上下文敏感性较低的任务：
- 单文件编辑
- 创建独立工具
- 文档更新
- 简单 Bug 修复

## Extended Thinking + 计划模式 (Plan Mode)

Extended Thinking 默认启用，保留最多 31,999 个 token 用于内部推理。

通过以下方式控制 Extended Thinking：
- **开关**：Option+T (macOS) / Alt+T (Windows/Linux)
- **配置**：在 `~/.claude/settings.json` 中设置 `alwaysThinkingEnabled`
- **预算限制**：`export MAX_THINKING_TOKENS=10000`
- **详细模式**：Ctrl+O 查看思考输出

对于需要深度推理的复杂任务：
1. 确保 Extended Thinking 已启用（默认开启）
2. 启用**计划模式**以获得结构化方法
3. 使用多轮批评进行彻底分析
4. 使用角色分工的子 Agent 以获得多元视角

## 构建问题排查 (Build Troubleshooting)

如果构建失败：
1. 使用 **build-error-resolver** Agent
2. 分析错误信息
3. 逐步修正
4. 每次修正后进行验证
