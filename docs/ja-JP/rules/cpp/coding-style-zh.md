---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.cc"
  - "**/*.hh"
  - "**/*.cxx"
  - "**/*.h"
  - "**/CMakeLists.txt"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# C++ 编码风格

> 此文件使用 C++ 专有内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 现代 C++（C++17/20/23）

- 优先使用**现代 C++ 功能**而非 C 风格语法
- 当类型从上下文中显而易见时使用 `auto`
- 对编译时常量使用 `constexpr`
- 使用结构化绑定：`auto [key, value] = map_entry;`

## 资源管理

- **彻底贯彻 RAII** — 禁止手动 `new`/`delete`
- 对独占所有权使用 `std::unique_ptr`
- 仅在确实需要共享所有权时使用 `std::shared_ptr`
- 使用 `std::make_unique` / `std::make_shared` 代替裸 `new`

## 命名规则

- 类型/类：`PascalCase`
- 函数/方法：`snake_case` 或 `camelCase`（遵循项目约定）
- 常量：`kPascalCase` 或 `UPPER_SNAKE_CASE`
- 命名空间：`lowercase`
- 成员变量：`snake_case_`（尾随下划线）或 `m_` 前缀

## 格式

- 使用 **clang-format** — 无需争论风格
- 在提交前运行 `clang-format -i <file>`

## 参考

关于全面的 C++ 编码标准和指南，请参考技能：`cpp-coding-standards`。
