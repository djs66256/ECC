---
inclusion: fileMatch
fileMatchPattern: "*.cpp,*.hpp,*.h,*.cc,*.cxx"
description: C++ 编码规范、RAII、智能指针和现代 C++ 模式。
translated_from: cpp-patterns.md
translated_at: 2026-06-21
---

# C++ 模式 (C++ Patterns)

> 此文件对通用模式进行了 C++ 特定内容的扩展。

## 现代 C++（C++17/20/23）

- 优先使用现代 C++ 特性而非 C 风格构造
- 当类型从上下文中显而易见时，使用 `auto`
- 对编译时常量使用 `constexpr`
- 使用结构化绑定：`auto [key, value] = map_entry;`

## RAII（资源获取即初始化）

将资源生命周期绑定到对象生命周期 — 无需手动的 `new`/`delete`：

```cpp
class FileHandle {
public:
    explicit FileHandle(const std::string& path) : file_(std::fopen(path.c_str(), "r")) {}
    ~FileHandle() { if (file_) std::fclose(file_); }
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
private:
    std::FILE* file_;
};
```

## 智能指针 (Smart Pointers)

- 对独占所有权使用 `std::unique_ptr`
- 仅在真正需要共享所有权时使用 `std::shared_ptr`
- 使用 `std::make_unique` / `std::make_shared` 而非裸 `new`

## 五/零法则 (Rule of Five/Zero)

- **零法则**：优先使用无需自定义析构函数、拷贝/移动构造函数或赋值操作符的类
- **五法则**：如果你定义了析构函数、拷贝构造函数、拷贝赋值运算符、移动构造函数、移动赋值运算符中的任何一个，则需要定义全部五个

## 值语义与错误处理 (Value Semantics & Error Handling)

- 小型/平凡类型按值传递，大型类型按 `const&` 传递
- 按值返回（依赖 RVO/NRVO）
- 对可能不存在的值使用 `std::optional`
- 对预期内的失败使用 `std::expected`（C++23）或结果类型

## 内存安全 (Memory Safety)

- 绝不使用裸 `new`/`delete` — 使用智能指针
- 绝不使用 C 风格数组 — 使用 `std::array` 或 `std::vector`
- 使用 `std::string` 替代 `char*`
- 在安全性重要时，使用 `.at()` 进行边界检查访问
- 绝不使用 `strcpy`、`strcat`、`sprintf`

## 格式化与静态分析 (Formatting & Static Analysis)

```bash
clang-format -i <file>
clang-tidy --checks='*' src/*.cpp
cppcheck --enable=all src/
```

## 测试 (Testing)

使用 GoogleTest（gtest/gmock）与 CMake/CTest：

```bash
cmake --build build && ctest --test-dir build --output-on-failure
```

始终在 CI 中启用 sanitizer 运行测试：

```bash
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" ..
```

## 命名约定 (Naming Conventions)

- 类型/类：`PascalCase`
- 函数/方法：`snake_case` 或 `camelCase`（遵循项目约定）
- 常量：`kPascalCase` 或 `UPPER_SNAKE_CASE`
- 命名空间：`lowercase`

## 参考 (Reference)

参见 agents（代理）：`cpp-reviewer`、`cpp-build-resolver`，用于 C++ 代码审查和构建错误解析。
参见 skill（技能）：`cpp-coding-standards`，获取全面的 C++ 指南。
