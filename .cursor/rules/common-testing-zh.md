---
description: "测试要求：80% 覆盖率，TDD 工作流，测试类型"
alwaysApply: true
translated_from: common-testing.md
translated_at: 2026-06-21
---
# 测试要求 (Testing Requirements)

## 最低测试覆盖率：80% (Minimum Test Coverage: 80%)

测试类型（全部必需）：
1. **单元测试 (Unit Tests)** - 独立函数、工具方法、组件
2. **集成测试 (Integration Tests)** - API 端点、数据库操作
3. **端到端测试 (E2E Tests)** - 关键用户流程（每种语言选择相应的框架）

## 测试驱动开发 (Test-Driven Development)

**强制**工作流：
1. 先编写测试（红 / RED）
2. 运行测试——应失败
3. 编写最小实现（绿 / GREEN）
4. 运行测试——应通过
5. 重构（改进 / IMPROVE）
6. 验证覆盖率（80%+）

## 排查测试失败 (Troubleshooting Test Failures)

1. 使用 **tdd-guide** 代理
2. 检查测试隔离性
3. 验证模拟 (Mock) 是否正确
4. 修复实现，而非测试（除非测试有误）

## 代理支持 (Agent Support)

- **tdd-guide** - 主动用于新功能，强制先写测试
