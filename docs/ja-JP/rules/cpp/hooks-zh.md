---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.cc"
  - "**/*.hh"
  - "**/*.cxx"
  - "**/*.h"
  - "**/CMakeLists.txt"
translated_from: hooks.md
translated_at: 2026-06-21
---

# C++ 钩子 (Hooks)

> 此文件使用 C++ 特定内容扩展了 [common/hooks.md](../common/hooks.md)。

## 构建钩子 (Build Hooks)

在提交 C++ 更改之前运行这些检查：

```bash
# 格式检查
clang-format --dry-run --Werror src/*.cpp src/*.hpp

# 静态分析
clang-tidy src/*.cpp -- -std=c++17

# 构建
cmake --build build

# 测试
ctest --test-dir build --output-on-failure
```

## 推荐的 CI 流水线

1. **clang-format** — 格式检查
2. **clang-tidy** — 静态分析
3. **cppcheck** — 附加分析
4. **cmake 构建** — 编译
5. **ctest** — 使用 sanitizer 运行测试
