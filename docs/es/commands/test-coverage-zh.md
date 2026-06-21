---
description: 分析覆盖率、识别缺口，并为目标阈值生成缺失的测试。
translated_from: test-coverage.md
translated_at: 2026-06-21
---

# 测试覆盖率 (Cobertura de Pruebas)

分析测试覆盖率，识别缺口，并生成缺失的测试以达到 80%+ 的覆盖率。

## 步骤 1：检测测试框架 (Detectar el Framework de Pruebas)

| 指示器 | 覆盖率命令 |
|-----------|---------------------|
| `jest.config.*` 或 `package.json` 中的 jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / `pyproject.toml` 中的 pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| 包含 JaCoCo 的 `pom.xml` | `mvn test jacoco:report` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

## 步骤 2：分析覆盖率报告 (Analizar el Reporte de Cobertura)

1. 执行覆盖率命令
2. 解析输出（JSON 摘要或终端输出）
3. 列出**覆盖率低于 80%** 的文件，按从低到高排序
4. 对于每个覆盖率不足的文件，识别：
   - 未经测试的函数或方法
   - 缺失的分支覆盖（if/else、switch、错误路径）
   - 膨胀分母的死代码

## 步骤 3：生成缺失的测试 (Generar Pruebas Faltantes)

对于每个覆盖率不足的文件，按以下优先级生成测试：

1. **快乐路径 (Ruta feliz)** —— 使用有效输入测试主要功能
2. **错误处理 (Manejo de errores)** —— 无效输入、缺失数据、网络故障
3. **边界情况 (Casos límite)** —— 空数组、null/undefined、边界值（0, -1, MAX_INT）
4. **分支覆盖 (Cobertura de ramas)** —— 每个 if/else、switch case、三元表达式

### 测试生成规则

- 将测试文件放置在源码旁边：`foo.ts` → `foo.test.ts`（或按项目约定）
- 使用项目中已有的测试模式（导入风格、断言库、mock 方式）
- Mock 外部依赖（数据库、API、文件系统）
- 每个测试必须独立 —— 测试之间不共享可变状态
- 描述性地命名测试：`test_create_user_with_duplicate_email_returns_409`

## 步骤 4：验证 (Verificar)

1. 运行完整的测试套件 —— 所有测试必须通过
2. 重新运行覆盖率 —— 验证改进
3. 如果仍低于 80%，对剩余缺口重复步骤 3

## 步骤 5：报告 (Reportar)

显示前后对比：

```
覆盖率报告
──────────────────────────────
文件                        之前    之后
src/services/auth.ts       45%    88%
src/utils/validation.ts    32%    82%
──────────────────────────────
总计:                      67%    84%  ✓
```

## 重点关注领域

- 分支逻辑复杂的函数（高圈复杂度）
- 错误处理器和 catch 块
- 在整个代码库中使用的工具函数
- API 端点处理器（请求到响应的流程）
- 边界情况：null、undefined、空字符串、空数组、零、负数
