---
description: "性能：模型选择、上下文管理、构建故障排除"
alwaysApply: true
translated_from: common-performance.md
translated_at: 2026-06-21
---
# 性能优化

## 模型选择策略

**Haiku 4.5**（具备 Sonnet 约 90% 的能力，成本节省 3 倍）：
- 频繁调用的轻量级代理
- 结对编程与代码生成
- 多代理系统中的工作代理

**Sonnet 4.6**（最佳编程模型）：
- 主要开发工作
- 协调多代理工作流
- 复杂编程任务

**Opus 4.6**（最深层的推理能力）：
- 复杂架构决策
- 最高推理需求场景
- 研究与分析任务

## 上下文窗口管理

避免使用上下文窗口末尾的 20% 空间进行以下操作：
- 大规模重构
- 跨多个文件的特性实现
- 调试复杂交互

对上下文敏感度较低的任务：
- 单文件编辑
- 创建独立工具
- 文档更新
- 简单 Bug 修复

## 扩展思考 + 计划模式

扩展思考默认启用，最多预留 31,999 个 token 用于内部推理。

通过以下方式控制扩展思考：
- **开关**：Option+T (macOS) / Alt+T (Windows/Linux)
- **配置**：在 `~/.claude/settings.json` 中设置 `alwaysThinkingEnabled`
- **预算上限**：`export MAX_THINKING_TOKENS=10000` (bash) 或 `$env:MAX_THINKING_TOKENS = "10000"` (PowerShell)
- **详细模式**：Ctrl+O 查看思考输出

对于需要深度推理的复杂任务：
1. 确保扩展思考已启用（默认开启）
2. 启用**计划模式**以获得结构化方法
3. 使用多轮批评进行彻底分析
4. 使用分角色子代理以获得多元视角

## 构建故障排除

如果构建失败：
1. 使用 **build-error-resolver** 代理
2. 分析错误信息
3. 增量修复
4. 每次修复后验证
