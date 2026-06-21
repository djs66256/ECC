---
inclusion: auto
description: 性能优化指南，包括模型选择策略、上下文窗口管理和构建故障排除
translated_from: performance.md
translated_at: 2026-06-21
---

# 性能优化 (Performance Optimization)

## 模型选择策略 (Model Selection Strategy)

**Claude Haiku 4.5**（具备 Sonnet 90% 的能力，成本节省 3 倍）：
- 频繁调用的轻量级代理
- 结对编程和代码生成
- 多代理系统中的工作代理

**Claude Sonnet 4.6**（最佳编码模型）：
- 主要开发工作
- 编排多代理工作流
- 复杂编码任务

**Claude Opus 4.6**（最深层次的推理）：
- 复杂架构决策
- 最高推理需求
- 研究与分析任务

## 上下文窗口管理 (Context Window Management)

避免使用上下文窗口的最后 20% 进行以下操作：
- 大规模重构
- 跨多个文件的功能实现
- 调试复杂交互

对上下文敏感度较低的任务：
- 单文件编辑
- 独立工具创建
- 文档更新
- 简单错误修复

## 扩展思考 (Extended Thinking)

扩展思考在 Kiro 中默认启用，为内部推理预留令牌。

对于需要深度推理的复杂任务：
1. 确保扩展思考已启用
2. 使用结构化方法进行规划
3. 使用多轮评判进行彻底分析
4. 使用子代理获取多样化视角

## 构建故障排除 (Build Troubleshooting)

如果构建失败：
1. 使用构建错误解析代理 (build-error-resolver agent)
2. 分析错误信息
3. 逐步修复
4. 每次修复后验证
