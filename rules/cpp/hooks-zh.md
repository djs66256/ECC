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
translated_at: 2026-06-22
---

# C++ 钩子 (C++ Hooks)

> 本文是对 [common/hooks.md](../common/hooks.md) 的扩展，补充了 C++ 专属内容。

## 构建钩子 (Build Hooks)

在提交 C++ 变更之前运行以下检查：

```bash
# Format check
clang-format --dry-run --Werror src/*.cpp src/*.hpp

# Static analysis
clang-tidy src/*.cpp -- -std=c++17

# Build
cmake --build build

# Tests
ctest --test-dir build --output-on-failure
```

## 推荐的 CI 流水线 (Recommended CI Pipeline)

1. **clang-format** — 格式检查
2. **clang-tidy** — 静态分析
3. **cppcheck** — 额外分析
4. **cmake build** — 编译
5. **ctest** — 带消毒器 (sanitizers) 运行测试
