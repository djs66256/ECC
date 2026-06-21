---
description: 强制执行 C++ TDD 工作流。先编写 GoogleTest 测试，再实现代码。使用 gcov/lcov 验证覆盖率。
translated_from: cpp-test.md
translated_at: 2026-06-21
---

# C++ TDD 命令

此命令强制执行基于 CMake/CTest 和 GoogleTest/GoogleMock 的 C++ 代码测试驱动开发方法论。

## 此命令的工作方式

1. **接口定义**：先脚手架出类/函数的签名
2. **编写测试**：创建全面的 GoogleTest 测试用例（RED）
3. **运行测试**：验证测试因正确原因而失败
4. **实现代码**：编写足以通过测试的最小代码（GREEN）
5. **重构**：保持测试通过的同时进行改进
6. **检查覆盖率**：确保覆盖率在 80% 以上

## 使用时机

使用 `/cpp-test` 的时机：
- 实现新的 C++ 函数或类时
- 为现有代码添加测试覆盖率时
- 修复 Bug 时（先编写会失败的测试）
- 构建关键业务逻辑时
- 学习 C++ TDD 工作流时

## TDD 循环

```
RED     → 编写会失败的 GoogleTest 测试
GREEN   → 实现通过测试的最小代码
REFACTOR → 改进代码，测试保持绿色
REPEAT  → 进入下一个测试用例
```

## 测试模式

### 基本测试
```cpp
TEST(SuiteName, TestName) {
    EXPECT_EQ(add(2, 3), 5);
    EXPECT_NE(result, nullptr);
    EXPECT_TRUE(is_valid);
    EXPECT_THROW(func(), std::invalid_argument);
}
```

### Fixture
```cpp
class DatabaseTest : public ::testing::Test {
protected:
    void SetUp() override { db_ = create_test_db(); }
    void TearDown() override { db_.reset(); }
    std::unique_ptr<Database> db_;
};

TEST_F(DatabaseTest, InsertsRecord) {
    db_->insert("key", "value");
    EXPECT_EQ(db_->get("key"), "value");
}
```

### 参数化测试
```cpp
class PrimeTest : public ::testing::TestWithParam<std::pair<int, bool>> {};

TEST_P(PrimeTest, ChecksPrimality) {
    auto [input, expected] = GetParam();
    EXPECT_EQ(is_prime(input), expected);
}

INSTANTIATE_TEST_SUITE_P(Primes, PrimeTest, ::testing::Values(
    std::make_pair(2, true),
    std::make_pair(4, false),
    std::make_pair(7, true)
));
```

## 覆盖率命令

```bash
# 带覆盖率的构建
cmake -DCMAKE_CXX_FLAGS="--coverage" -DCMAKE_EXE_LINKER_FLAGS="--coverage" -B build

# 运行测试
cmake --build build && ctest --test-dir build

# 生成覆盖率报告
lcov --capture --directory build --output-file coverage.info
lcov --remove coverage.info '/usr/*' --output-file coverage.info
genhtml coverage.info --output-directory coverage_html
```

## 覆盖率目标

| 代码类型 | 目标 |
|-------------|------|
| 关键业务逻辑 | 100% |
| 公共 API | 90% 以上 |
| 一般代码 | 80% 以上 |
| 生成代码 | 排除 |

## TDD 最佳实践

**应做事项：**
- 先编写测试，再实现
- 每次修改后运行测试
- 适当情况下使用 `EXPECT_*`（继续执行）而非 `ASSERT_*`（停止执行）
- 测试行为而非实现细节
- 包含边界情况（空值、null、最大值、边界条件）

**不应做事项：**
- 在测试之前编写实现
- 跳过 RED 阶段
- 直接测试私有方法（应通过公共 API 进行测试）
- 在测试中使用 `sleep`
- 忽略不稳定的测试（Flaky Test）

## 相关命令

- `/cpp-build` — 修复构建错误
- `/cpp-review` — 实现后审查代码
- `verification-loop` 技能 — 执行完整的验证循环

## 相关资源

- 技能：`skills/cpp-testing/`
- 技能：`skills/tdd-workflow/`
