---
inclusion: auto
description: 测试要求，包括 80% 覆盖率、测试驱动开发（TDD）工作流和测试类型。
translated_from: testing.md
translated_at: 2026-06-21
---

# 测试要求

## 最低测试覆盖率：80%

测试类型（全部必需）：
1. **单元测试 (Unit Tests)** - 单个函数、工具函数、组件
2. **集成测试 (Integration Tests)** - API 端点、数据库操作
3. **端到端测试 (E2E Tests)** - 关键用户流程（按语言选择框架）

## 测试驱动开发 (Test-Driven Development)

强制工作流：
1. 先写测试（RED 阶段）
2. 运行测试 - 应失败
3. 编写最小实现（GREEN 阶段）
4. 运行测试 - 应通过
5. 重构（IMPROVE 阶段）
6. 验证覆盖率（80% 以上）

## 测试失败排查

1. 使用 **tdd-guide** agent
2. 检查测试隔离
3. 验证 Mock 是否正确
4. 修复实现，而非测试（除非测试本身有误）

## Agent 支持

- **tdd-guide** - 主动用于新功能，强制执行先写测试
