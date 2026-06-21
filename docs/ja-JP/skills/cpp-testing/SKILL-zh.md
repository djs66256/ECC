---
name: cpp-testing
description: 仅在创建/更新/修复 C++ 测试、配置 GoogleTest/CTest、诊断失败或飘忽不定的测试、添加覆盖率/消毒器时使用。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# C++ Testing（Agent Skill）

使用 CMake/CTest 结合 GoogleTest/GoogleMock 的面向 Agent 的现代 C++（C++17/20）测试工作流。

## 使用时机

- 创建新的 C++ 测试或修改现有测试
- 设计 C++ 组件的单元/集成测试覆盖范围
- 添加测试覆盖率、CI 门控和回归防护
- 配置 CMake/CTest 工作流以确保一致执行
- 调查测试失败或飘忽不定的行为
- 启用消毒器以进行内存/竞态诊断

### 不应使用的情况

- 实现不涉及测试变更的新产品功能
- 与测试覆盖率或失败无关的大规模重构
- 没有可验证的测试回归的性能调优
- 非 C++ 项目或非测试相关任务

## 核心概念

- **TDD 循环**: red → green → refactor（测试优先、最小修复、然后清理）
- **隔离**: 优先使用依赖注入和假对象（fake），而非全局状态
- **测试布局**: `tests/unit`、`tests/integration`、`tests/testdata`
- **Mock 与 Fake**: 交互使用 mock，有状态行为使用 fake
- **CTest 发现**: 使用 `gtest_discover_tests()` 确保稳定的测试发现
- **CI 信号**: 先运行子集，然后使用 `--output-on-failure` 运行完整套件

## TDD 工作流

遵循 RED → GREEN → REFACTOR 循环：

1. **RED**: 编写一个失败的测试来捕获新行为
2. **GREEN**: 实现通过测试所需的最小变更
3. **REFACTOR**: 在测试保持绿色的前提下清理代码

```cpp
// tests/add_test.cpp
#include <gtest/gtest.h>

int Add(int a, int b); // 由产品代码提供。

TEST(AddTest, AddsTwoNumbers) { // RED
  EXPECT_EQ(Add(2, 3), 5);
}

// src/add.cpp
int Add(int a, int b) { // GREEN
  return a + b;
}

// REFACTOR: 测试通过后简化/重命名
```

## 代码示例

### 基本单元测试（gtest）

```cpp
// tests/calculator_test.cpp
#include <gtest/gtest.h>

int Add(int a, int b); // 由产品代码提供。

TEST(CalculatorTest, AddsTwoNumbers) {
    EXPECT_EQ(Add(2, 3), 5);
}
```

### Fixture（gtest）

```cpp
// tests/user_store_test.cpp
// 伪代码桩: 将 UserStore/User 替换为项目中的实际类型。
#include <gtest/gtest.h>
#include <memory>
#include <optional>
#include <string>

struct User { std::string name; };
class UserStore {
public:
    explicit UserStore(std::string /*path*/) {}
    void Seed(std::initializer_list<User> /*users*/) {}
    std::optional<User> Find(const std::string &/*name*/) { return User{"alice"}; }
};

class UserStoreTest : public ::testing::Test {
protected:
    void SetUp() override {
        store = std::make_unique<UserStore>(":memory:");
        store->Seed({{"alice"}, {"bob"}});
    }

    std::unique_ptr<UserStore> store;
};

TEST_F(UserStoreTest, FindsExistingUser) {
    auto user = store->Find("alice");
    ASSERT_TRUE(user.has_value());
    EXPECT_EQ(user->name, "alice");
}
```

### Mock（gmock）

```cpp
// tests/notifier_test.cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
#include <string>

class Notifier {
public:
    virtual ~Notifier() = default;
    virtual void Send(const std::string &message) = 0;
};

class MockNotifier : public Notifier {
public:
    MOCK_METHOD(void, Send, (const std::string &message), (override));
};

class Service {
public:
    explicit Service(Notifier &notifier) : notifier_(notifier) {}
    void Publish(const std::string &message) { notifier_.Send(message); }

private:
    Notifier &notifier_;
};

TEST(ServiceTest, SendsNotifications) {
    MockNotifier notifier;
    Service service(notifier);

    EXPECT_CALL(notifier, Send("hello")).Times(1);
    service.Publish("hello");
}
```

### CMake/CTest 快速入门

```cmake
# CMakeLists.txt（摘录）
cmake_minimum_required(VERSION 3.20)
project(example LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
# 优先使用项目锁定的版本。如果使用标签，请按照项目策略使用固定版本。
set(GTEST_VERSION v1.17.0) # 根据项目策略进行调整。
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/${GTEST_VERSION}.zip
)
FetchContent_MakeAvailable(googletest)

add_executable(example_tests
  tests/calculator_test.cpp
  src/calculator.cpp
)
target_link_libraries(example_tests GTest::gtest GTest::gmock GTest::gtest_main)

enable_testing()
include(GoogleTest)
gtest_discover_tests(example_tests)
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build --output-on-failure
```

## 运行测试

```bash
ctest --test-dir build --output-on-failure
ctest --test-dir build -R ClampTest
ctest --test-dir build -R "UserStoreTest.*" --output-on-failure
```

```bash
./build/example_tests --gtest_filter=ClampTest.*
./build/example_tests --gtest_filter=UserStoreTest.FindsExistingUser
```

## 调试失败

1. 使用 gtest 过滤器重新运行单个失败的测试。
2. 在失败的断言周围添加带作用域的日志。
3. 启用消毒器后重新运行。
4. 根本原因修复后，扩展到完整套件。

## 覆盖率

优先使用目标级别配置，而非全局标志。

```cmake
option(ENABLE_COVERAGE "Enable coverage flags" OFF)

if(ENABLE_COVERAGE)
  if(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    target_compile_options(example_tests PRIVATE --coverage)
    target_link_options(example_tests PRIVATE --coverage)
  elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(example_tests PRIVATE -fprofile-instr-generate -fcoverage-mapping)
    target_link_options(example_tests PRIVATE -fprofile-instr-generate)
  endif()
endif()
```

GCC + gcov + lcov:

```bash
cmake -S . -B build-cov -DENABLE_COVERAGE=ON
cmake --build build-cov -j
ctest --test-dir build-cov
lcov --capture --directory build-cov --output-file coverage.info
lcov --remove coverage.info '/usr/*' --output-file coverage.info
genhtml coverage.info --output-directory coverage
```

Clang + llvm-cov:

```bash
cmake -S . -B build-llvm -DENABLE_COVERAGE=ON -DCMAKE_CXX_COMPILER=clang++
cmake --build build-llvm -j
LLVM_PROFILE_FILE="build-llvm/default.profraw" ctest --test-dir build-llvm
llvm-profdata merge -sparse build-llvm/default.profraw -o build-llvm/default.profdata
llvm-cov report build-llvm/example_tests -instr-profile=build-llvm/default.profdata
```

## 消毒器 (Sanitizers)

```cmake
option(ENABLE_ASAN "Enable AddressSanitizer" OFF)
option(ENABLE_UBSAN "Enable UndefinedBehaviorSanitizer" OFF)
option(ENABLE_TSAN "Enable ThreadSanitizer" OFF)

if(ENABLE_ASAN)
  add_compile_options(-fsanitize=address -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address)
endif()
if(ENABLE_UBSAN)
  add_compile_options(-fsanitize=undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=undefined)
endif()
if(ENABLE_TSAN)
  add_compile_options(-fsanitize=thread)
  add_link_options(-fsanitize=thread)
endif()
```

## 飘忽不定测试的防护措施

- 不要使用 `sleep` 进行同步。请使用条件变量或 latch。
- 临时目录对每个测试唯一，并始终清理。
- 在单元测试中避免使用真实时间、网络和文件系统依赖。
- 对随机化输入使用确定性种子。

## 最佳实践

### 应该做的

- 保持测试确定性和隔离性
- 优先使用依赖注入而非全局变量
- 前提条件使用 `ASSERT_*`，多个检查使用 `EXPECT_*`
- 通过 CTest 标签或目录区分单元测试和集成测试
- 在 CI 中运行消毒器以检测内存和竞态问题

### 不应该做的

- 在单元测试中依赖真实时间或网络
- 在可以使用条件变量时使用 sleep 进行同步
- 过度 mock 简单的值对象
- 对非关键的日志使用脆弱的字符串匹配

### 常见陷阱

- **使用固定的临时路径** → 为每个测试生成唯一的临时目录并进行清理。
- **依赖挂钟时间** → 注入时钟或使用假时间源。
- **飘忽不定的并发测试** → 使用条件变量/latch 和带边界的等待。
- **隐藏的全局状态** → 在 fixture 中重置全局状态，或移除全局变量。
- **过度 mock** → 有状态行为优先使用 fake，仅对交互使用 mock。
- **缺少消毒器运行** → 在 CI 中添加 ASan/UBSan/TSan 构建。
- **仅在调试构建中进行覆盖率** → 确保覆盖率目标使用一致的标志。

## 可选附录: 模糊测试和属性测试

仅在项目已支持 LLVM/libFuzzer 或属性测试库时使用。

- **libFuzzer**: 最适合最小 I/O 的纯函数。
- **RapidCheck**: 验证不变量的基于属性的测试。

最小 libFuzzer harness（伪代码: 请替换 ParseConfig）：

```cpp
#include <cstddef>
#include <cstdint>
#include <string>

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    std::string input(reinterpret_cast<const char *>(data), size);
    // ParseConfig(input); // 项目函数
    return 0;
}
```

## GoogleTest 的替代方案

- **Catch2**: 仅头文件，表达力丰富的匹配器
- **doctest**: 轻量级，最小的编译开销
