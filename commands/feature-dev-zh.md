---
description: 引导式功能开发，注重代码库理解与架构设计
translated_from: feature-dev.md
translated_at: 2026-06-21
---

一种结构化的功能开发工作流，强调在编写新代码之前先理解现有代码。

## 阶段

### 1. 探索发现 (Discovery)

- 仔细阅读功能需求
- 明确需求、约束条件和验收标准
- 如果需求表述模糊，提出澄清性问题

### 2. 代码库探索 (Codebase Exploration)

- 使用 `code-explorer` 分析相关的现有代码
- 追踪执行路径和架构层次
- 理解集成点和代码约定

### 3. 澄清性问题 (Clarifying Questions)

- 展示探索阶段的发现
- 提出有针对性的设计和边界情况问题
- 等待用户回复后再继续

### 4. 架构设计 (Architecture Design)

- 使用 `code-architect` 设计功能
- 提供实现蓝图
- 等待审批后再实施

### 5. 实现 (Implementation)

- 按照已批准的设计实现功能
- 在适当情况下优先使用 TDD (测试驱动开发)
- 保持提交小而专注

### 6. 质量审查 (Quality Review)

- 使用 `code-reviewer` 审查实现代码
- 处理关键和重要的问题
- 验证测试覆盖率

### 7. 总结 (Summary)

- 总结已构建的内容
- 列出后续事项或局限性
- 提供测试指南
