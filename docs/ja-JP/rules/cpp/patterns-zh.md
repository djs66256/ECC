---
paths:
  - "**/*.cpp"
  - "**/*.hpp"
  - "**/*.cc"
  - "**/*.hh"
  - "**/*.cxx"
  - "**/*.h"
  - "**/CMakeLists.txt"
translated_from: patterns.md
translated_at: 2026-06-21
---

# C++ 模式 (C++ Patterns)

> 此文件是对 [common/patterns.md](../common/patterns.md) 的扩展，补充了 C++ 特有的内容。

## RAII（资源获取即初始化，Resource Acquisition Is Initialization）

将资源的生命周期与对象的生命周期绑定：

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

## 零之法则 / 五之法则 (Rule of Zero / Rule of Five)

- **零之法则 (Rule of Zero)**：优先使用不需要自定义析构函数、拷贝/移动构造函数和赋值运算符的类
- **五之法则 (Rule of Five)**：如果定义了析构函数、拷贝构造函数、拷贝赋值运算符、移动构造函数、移动赋值运算符中的任何一个，则需要定义全部五个

## 值语义 (Value Semantics)

- 小型/平凡类型按值传递
- 大型类型使用 `const&` 传递
- 按值返回（依赖 RVO/NRVO）
- 对接收参数的函数使用移动语义 (Move Semantics)

## 错误处理 (Error Handling)

- 对异常情况使用异常 (Exceptions)
- 对可能不存在的值使用 `std::optional`
- 对预期中的失败使用 `std::expected`（C++23）或结果类型 (Result Type)

## 参考

有关全面的 C++ 模式和反模式，请参考技能：`cpp-coding-standards`。
