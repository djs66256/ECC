# 测试要求

## 最低测试覆盖率：80%

测试类型（全部必需）：
1. **单元测试** - 独立函数、工具方法、组件
2. **集成测试** - API 端点、数据库操作
3. **端到端测试 (E2E)** - 关键用户流程（框架由语言决定）

## 测试驱动开发 (TDD)

强制工作流程：
1. 先编写测试（红）
2. 运行测试 - 必须**失败**
3. 编写最小实现（绿）
4. 运行测试 - 必须**通过**
5. 重构（优化）
6. 验证覆盖率（80%+）

## 测试失败排查

1. 使用 **tdd-guide** 代理
2. 检查测试隔离性
3. 验证 mock 是否正确
4. 修正实现，而非测试（除非测试本身有误）

## 代理支持

- **tdd-guide** - 在新功能开发中**主动**使用，遵循先写测试的原则

## 测试结构（AAA 模式）

优先使用 Arrange-Act-Assert（排列-执行-断言）结构编写测试：

```typescript
test('calcula la similitud correctamente', () => {
  // Arrange
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert
  expect(similarity).toBe(0)
})
```

### 测试命名规范

使用能够说明被测行为的描述性名称：

```typescript
test('retorna array vacío cuando ningún mercado coincide con la consulta', () => {})
test('lanza error cuando falta la clave de API', () => {})
test('cae de vuelta a búsqueda por substring cuando Redis no está disponible', () => {})
```
