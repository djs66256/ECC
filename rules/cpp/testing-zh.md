---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.cc"
  - "**/*.hh"
  - "**/*.cxx"
  - "**/*.h"
  - "**/CMakeLists.txt"
translated_from: testing.md
translated_at: 2026-06-22
---
# C++ 测试

> 本文以 C++ 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

使用 **GoogleTest** (gtest/gmock) 配合 **CMake/CTest**。

## 运行测试

```bash
cmake --build build && ctest --test-dir build --output-on-failure
```

## 覆盖率

```bash
cmake -DCMAKE_CXX_FLAGS="--coverage" -DCMAKE_EXE_LINKER_FLAGS="--coverage" ..
cmake --build .
ctest --output-on-failure
lcov --capture --directory . --output-file coverage.info
```

## 消毒器（Sanitizers）

在 CI 中始终使用消毒器运行测试：

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" ..
```

## 参考

有关 C++ 测试模式、TDD 工作流以及 GoogleTest/GMock 用法的详细信息，请参阅 skill：`cpp-testing`。
