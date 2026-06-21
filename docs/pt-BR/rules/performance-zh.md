# 性能优化 (Otimização de Desempenho)

## 模型选择策略 (Estratégia de Seleção de Modelo)

**Haiku 4.5**（达到 Sonnet 90% 的能力，节省 3 倍成本）：
- 轻量级代理，频繁调用
- 结对编程与代码生成
- 多代理系统中的工作代理

**Sonnet 4.6**（最佳编码模型）：
- 主要开发工作
- 编排多代理工作流
- 复杂编码任务

**Opus 4.6**（更深层次的推理）：
- 复杂架构决策
- 最高推理要求
- 研究与分析

## 上下文窗口管理 (Gerenciamento da Janela de Contexto)

避免使用上下文窗口的最后 20% 来处理：
- 大规模重构
- 跨多个文件的特性实现
- 复杂交互调试

对上下文敏感度较低的任务：
- 单文件编辑
- 创建独立工具
- 文档更新
- 简单的错误修复

## 扩展思考 + 计划模式 (Pensamento Estendido + Modo de Plano)

扩展思考默认启用，预留最多 31,999 个 tokens 用于内部推理。

通过以下方式控制扩展思考：
- **开关**：Option+T (macOS) / Alt+T (Windows/Linux)
- **配置**：在 `~/.claude/settings.json` 中设置 `alwaysThinkingEnabled`
- **预算限制**：`export MAX_THINKING_TOKENS=10000` (bash) 或 `$env:MAX_THINKING_TOKENS = "10000"` (PowerShell)
- **详细模式**：按 Ctrl+O 查看思考输出

对于需要深层推理的复杂任务：
1. 确保扩展思考已启用（默认启用）
2. 启用**计划模式**以获得结构化方法
3. 使用多轮批评进行深入分析
4. 使用分工明确的子代理以获得多样化视角

## 构建问题解决 (Resolução de Problemas de Build)

如果构建失败：
1. 使用 **build-error-resolver** 代理
2. 分析错误消息
3. 逐步修正
4. 每次修正后验证
