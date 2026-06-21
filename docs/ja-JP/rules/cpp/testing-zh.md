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
translated_at: 2026-06-21
---
# C++ 测试

> 此文件使用 C++ 特定的内容扩展了 [common/testing.md](../common/testing.md)。

## 框架

使用 **GoogleTest**（gtest/gmock）结合 **CMake/CTest**。

## 测试执行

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

## 消毒器 (Sanitizer)

在 CI 中始终使用消毒器 (Sanitizer) 运行测试：

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" ..
```

## 参考

有关详细的 C++ 测试模式、TDD 工作流以及 GoogleTest/GMock 的使用方法，请参阅技能：`cpp-testing`。
