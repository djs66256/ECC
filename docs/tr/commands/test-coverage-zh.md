# 测试覆盖率 (Test Coverage)

分析测试覆盖率 (test coverage)，识别缺失部分，并创建缺失的测试以达到 80%+ 的覆盖率 (coverage)。

## 步骤 1：检测测试框架 (Test Framework)

| 检测指标 (Indicator) | 覆盖率命令 (Coverage Command) |
|---|---|
| `jest.config.*` 或 `package.json` 中的 jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / `pyproject.toml` 中的 pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| `pom.xml` (含 JaCoCo) | `mvn test jacoco:report` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

## 步骤 2：分析覆盖率报告 (Coverage Report)

1. 运行覆盖率命令
2. 解析输出结果（JSON summary 或终端输出）
3. 列出**低于 80% 覆盖率**的文件，从最差的开始排序
4. 对每个覆盖率不足的文件，识别以下内容：
   - 未经测试的函数或方法
   - 缺失的分支覆盖率 (branch coverage)（if/else、switch、错误路径）
   - 膨胀分母的无效代码 (dead code)

## 步骤 3：创建缺失的测试

对每个覆盖率不足的文件，按以下优先级创建测试：

1. **Happy path** — 使用有效输入测试基本功能
2. **错误处理** — 无效输入、缺失数据、网络错误
3. **边界情况 (Edge case)** — 空数组、null/undefined、边界值（0、-1、MAX_INT）
4. **分支覆盖率 (Branch coverage)** — 每个 if/else、switch case、三元表达式

### 测试创建规则

- 将测试放在源代码旁边：`foo.ts` → `foo.test.ts`（或按项目约定）
- 使用项目中现有的测试模式（导入风格、断言库、模拟方法）
- 模拟外部依赖（数据库、API、文件系统）
- 每个测试应相互独立 — 测试之间不应共享变量状态
- 使用描述性命名：`test_create_user_with_duplicate_email_returns_409`

## 步骤 4：验证

1. 运行完整的测试套件 — 所有测试必须通过
2. 重新运行覆盖率检查 — 验证改进情况
3. 如果仍低于 80%，对剩余缺口重复步骤 3

## 步骤 5：报告

展示前后对比：

```
Coverage Report
──────────────────────────────
File                   Before  After
src/services/auth.ts   45%     88%
src/utils/validation.ts 32%    82%
──────────────────────────────
Overall:               67%     84%  PASS:
```

## 重点关注领域

- 具有复杂分支的函数（高圈复杂度 (cyclomatic complexity)）
- 错误处理器和 catch 块
- 在代码库中广泛使用的工具函数
- API 端点处理器 (endpoint handler)（请求到响应的流程）
- 边界情况：null、undefined、空字符串、空数组、零、负数
