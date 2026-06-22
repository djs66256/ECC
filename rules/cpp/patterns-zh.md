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
translated_at: 2026-06-22
---
# C++ 设计模式

> 本文在 [common 设计模式](../common/patterns.md) 的基础上补充 C++ 专属内容。

## RAII（资源获取即初始化）

将资源生命周期绑定到对象生命周期：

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

## 三五法则 / 零法则

- **零法则（Rule of Zero）**：优先使用不需要自定义析构函数、拷贝/移动构造函数或赋值操作的类
- **五法则（Rule of Five）**：如果你定义了析构函数、拷贝构造、拷贝赋值、移动构造、移动赋值中的任何一个，则需要定义全部五个

## 值语义

- 小/平凡类型按值传递
- 大类型使用 `const&` 传递
- 按值返回（依赖 RVO/NRVO 优化）
- 对接收参数的函数使用移动语义

## 错误处理

- 对异常情况使用异常
- 对可能不存在的值使用 `std::optional`
- 对预期内的失败使用 `std::expected`（C++23）或结果类型

## 参考

详见 skill：`cpp-coding-standards`，包含全面的 C++ 设计模式与反模式。
