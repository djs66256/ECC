---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.cc"
  - "**/*.hh"
  - "**/*.cxx"
  - "**/*.h"
  - "**/CMakeLists.txt"
translated_from: security.md
translated_at: 2026-06-21
---

# C++ 安全

> 此文件使用 C++ 特定内容扩展了 [common/security.md](../common/security.md)。

## 内存安全性

- 绝不使用裸 `new`/`delete` — 使用智能指针 (smart pointer)
- 绝不使用 C 风格数组 — 使用 `std::array` 或 `std::vector`
- 绝不使用 `malloc`/`free` — 使用 C++ 分配
- 除非绝对必要，否则避免使用 `reinterpret_cast`

## 缓冲区溢出 (Buffer Overflow)

- 使用 `std::string` 替代 `char*`
- 在安全性重要的情况下，使用带边界检查的 `.at()` 进行访问
- 绝不使用 `strcpy`、`strcat`、`sprintf` — 使用 `std::string` 或 `fmt::format`

## 未定义行为 (Undefined Behavior)

- 务必初始化变量
- 避免有符号整数溢出
- 绝不解引用 NULL 或悬空指针 (dangling pointer)
- 在 CI 中使用 sanitizer:
  ```bash
  cmake -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" ..
  ```

## 静态分析 (Static Analysis)

- 使用 **clang-tidy** 进行自动检查:
  ```bash
  clang-tidy --checks='*' src/*.cpp
  ```
- 使用 **cppcheck** 进行附加分析:
  ```bash
  cppcheck --enable=all src/
  ```

## 参考

有关详细的安全指南，请参考技能: `cpp-coding-standards`。
