---
description: 分析覆盖率，识别缺口，并为达到目标阈值生成缺失的测试。
translated_from: test-coverage.md
translated_at: 2026-06-21
---

# 测试覆盖率 (Test Coverage)

分析测试覆盖率，识别缺口，并生成缺失的测试以达到 80%+ 的覆盖率。

## 第一步：检测测试框架 (Detect Test Framework)

| 指标 (Indicator) | 覆盖率命令 (Coverage Command) |
|-----------|-----------------|
| `jest.config.*` 或 `package.json` 中存在 jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / `pyproject.toml` 中存在 pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| 含有 JaCoCo 的 `pom.xml` | `mvn test jacoco:report` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

## 第二步：分析覆盖率报告 (Analyze Coverage Report)

1. 运行覆盖率命令
2. 解析输出（JSON 摘要或终端输出）
3. 列出**低于 80% 覆盖率**的文件，按覆盖率从低到高排序
4. 对于每个覆盖不足的文件，识别：
   - 未测试的函数或方法
   - 缺失的分支覆盖（if/else、switch、错误路径）
   - 虚增分母的死代码

## 第三步：生成缺失的测试 (Generate Missing Tests)

对于每个覆盖不足的文件，按以下优先级生成测试：

1. **Happy path（正常路径）** — 使用有效输入的核心功能
2. **Error handling（错误处理）** — 无效输入、数据缺失、网络故障
3. **Edge cases（边界情况）** — 空数组、null/undefined、边界值（0, -1, MAX_INT）
4. **Branch coverage（分支覆盖）** — 每个 if/else、switch case、三元表达式

### 测试生成规则 (Test Generation Rules)

- 测试文件紧邻源文件放置：`foo.ts` → `foo.test.ts`（或按项目约定）
- 使用项目已有的测试模式（导入风格、断言库、模拟方式）
- 模拟外部依赖（数据库、API、文件系统）
- 每个测试应相互独立 — 测试之间不共享可变状态
- 为测试命名时要有描述性：`test_create_user_with_duplicate_email_returns_409`

## 第四步：验证 (Verify)

1. 运行完整的测试套件 — 所有测试必须通过
2. 重新运行覆盖率 — 验证改进情况
3. 如果仍低于 80%，对剩余的缺口重复第三步

## 第五步：报告 (Report)

展示改进前后的对比：

```
Coverage Report
──────────────────────────────
File                   Before  After
src/services/auth.ts   45%     88%
src/utils/validation.ts 32%    82%
──────────────────────────────
Overall:               67%     84%  PASS:
```

## 重点关注领域 (Focus Areas)

- 分支复杂的函数（高圈复杂度）
- 错误处理器和 catch 代码块
- 在整个代码库中使用的工具函数
- API 端点处理器（请求 → 响应流程）
- 边界情况：null、undefined、空字符串、空数组、零、负数
