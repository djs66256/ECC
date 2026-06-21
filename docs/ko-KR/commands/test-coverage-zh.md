---
name: test-coverage
description: 分析测试覆盖率 (test coverage)，以 80% 以上为目标，识别并生成缺失的测试。
translated_from: test-coverage.md
translated_at: 2026-06-21
---

# 测试覆盖率 (Test Coverage)

分析测试覆盖率 (test coverage)，识别缺口 (gap)，并生成缺失的测试以达到 80% 以上的覆盖率。

## 第 1 步：检测测试框架 (Test Framework)

| 指标 | 覆盖率命令 |
|------|----------------|
| `jest.config.*` 或 `package.json` 中的 jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / `pyproject.toml` 中的 pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| 包含 JaCoCo 的 `pom.xml` | `mvn test jacoco:report` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

## 第 2 步：分析覆盖率报告 (Coverage Report)

1. 运行覆盖率命令
2. 解析输出（JSON 摘要或终端输出）
3. 将**低于 80% 的文件**按从低到高排序，列出清单
4. 对每个覆盖率未达标的文件，识别以下内容：
   - 未被测试的函数或方法
   - 缺失的分支覆盖率 (branch coverage)（if/else、switch、错误路径）
   - 膨胀分母的死代码 (dead code)

## 第 3 步：生成缺失的测试

对每个覆盖率未达标的文件，按以下优先级生成测试：

1. **Happy path** — 有效输入的核心功能
2. **错误处理 (error handling)** — 无效输入、缺失数据、网络故障
3. **边缘情况 (edge cases)** — 空数组、null/undefined、边界值 (0, -1, MAX_INT)
4. **分支覆盖率 (branch coverage)** — 每个 if/else、switch case、三元运算符

### 测试生成规则

- 将测试放在源文件旁边：`foo.ts` → `foo.test.ts`（或遵循项目约定）
- 使用项目现有的测试模式（import 风格、assertion 库、mocking 方式）
- 对外部依赖进行 mock 处理（数据库、API、文件系统）
- 每个测试必须是独立的 —— 测试之间不能共享可变状态
- 测试名称应具有描述性：`test_create_user_with_duplicate_email_returns_409`

## 第 4 步：验证

1. 运行完整的测试套件 —— 所有测试必须通过
2. 重新运行覆盖率 —— 确认改进
3. 如果仍低于 80%，对剩余的缺口重复第 3 步

## 第 5 步：报告

展示前后对比：

```
커버리지 보고서
──────────────────────────────
파일                         이전    이후
src/services/auth.ts         45%     88%
src/utils/validation.ts      32%     82%
──────────────────────────────
전체:                        67%     84%  PASS:
```

## 重点关注区域

- 具有复杂分支的函数（高圈复杂度）
- 错误处理器和 catch 块
- 整个代码库中使用的工具函数
- API 端点处理器（请求 → 响应流程）
- 边界情况：null、undefined、空字符串、空数组、0、负数
