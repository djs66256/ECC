# 测试要求 (Testing Requirements)

## 最低测试覆盖率：80%

测试类型（全部必需）：
1. **单元测试 (Unit Tests)** — 独立函数、工具方法、组件
2. **集成测试 (Integration Tests)** — API 端点、数据库操作
3. **端到端测试 (E2E Tests)** — 关键用户流程（按语言选择框架）

## 测试驱动开发 (Test-Driven Development)

强制性工作流程：
1. 先编写测试（RED 阶段）
2. 运行测试 — 预期失败
3. 编写最小化实现（GREEN 阶段）
4. 运行测试 — 预期通过
5. 重构（IMPROVE 阶段）
6. 验证覆盖率（80% 以上）

## 测试失败排查

1. 使用 **tdd-guide** agent
2. 检查测试隔离性
3. 验证 Mock 是否正确
4. 修正实现代码，而非测试代码（除非测试本身有误）

## Agent 支持

- **tdd-guide** — 针对新功能主动使用，强制先编写测试

## 测试结构（AAA 模式）

优先采用 Arrange-Act-Assert（准备-执行-断言）结构编写测试：

```typescript
test('calculates similarity correctly', () => {
  // Arrange
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert
  expect(similarity).toBe(0)
})
```

### 测试命名

使用描述性名称说明被测行为：

```typescript
test('returns empty array when no markets match query', () => {})
test('throws error when API key is missing', () => {})
test('falls back to substring search when Redis is unavailable', () => {})
```
