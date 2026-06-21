---
description: 逐步修复 C++ 构建错误、CMake 问题和链接器错误。调用 cpp-build-resolver agent 执行最小化的精准修复。
translated_from: cpp-build.md
translated_at: 2026-06-21
---

# C++ 构建与修复

本命令调用 **cpp-build-resolver** agent，以最小化变更逐步修复 C++ 构建错误。

## 此命令的功能

1. **运行诊断**：执行 `cmake --build`、`clang-tidy`、`cppcheck`
2. **解析错误**：按文件分组并按严重程度排序
3. **逐步修复**：一次修复一个错误
4. **验证每次修复**：每次更改后重新运行构建
5. **报告摘要**：显示已修复的内容和剩余问题

## 何时使用

在以下情况下使用 `/cpp-build`：
- `cmake --build build` 执行失败并报错
- 链接器错误（未定义的引用、多重定义）
- 模板实例化失败
- 包含/依赖问题
- 拉取导致构建破坏的变更后

## 运行的诊断命令

```bash
# CMake 配置
cmake -B build -S .

# 构建
cmake --build build 2>&1 | head -100

# 静态分析（如果可用）
clang-tidy src/*.cpp -- -std=c++17
cppcheck --enable=all src/
```

## 示例会话

```text
User: /cpp-build

Agent:
# C++ 构建解决

## 初始诊断

```bash
$ cmake --build build
src/service/user.cpp:25:15: error: use of undeclared identifier 'UserRepository'
src/handler/api.cpp:42:9: error: no matching function for call to 'process'
src/handler/api.cpp:58:1: error: non-void function does not return a value
```

发现错误数：3

## 修复 1：未声明的标识符

文件：src/service/user.cpp:25
错误：使用未声明的标识符 'UserRepository'
原因：缺少 include

```cpp
// 添加了 include
#include "repository/user_repository.hpp"
```

```bash
$ cmake --build build
# 剩余 2 个错误
```

## 修复 2：无匹配函数

文件：src/handler/api.cpp:42
错误：调用 'process' 无匹配函数

```cpp
// 修改前
process(params.get("count"));
// 修改后
process(std::stoi(params.get("count")));
```

```bash
$ cmake --build build
# 剩余 1 个错误
```

## 修复 3：缺少返回值

文件：src/handler/api.cpp:58
错误：非 void 函数未返回值

```cpp
std::optional<User> getUser(const std::string& id) {
    if (id.empty()) {
        return std::nullopt;
    }
    auto user = findUser(id);
    // 添加了缺失的 return
    return user;
}
```

```bash
$ cmake --build build
# 构建成功！
```

## 最终验证

```bash
$ ctest --test-dir build --output-on-failure
Test project build
    1/5 Test #1: unit_tests ........   Passed    0.02 sec
    2/5 Test #2: integration_tests    Passed    0.15 sec
All tests passed.
```

## 摘要

| 指标 | 数量 |
|------|------|
| 构建错误修复 | 3 |
| 链接器错误修复 | 0 |
| 修改的文件数 | 2 |
| 剩余问题 | 0 |

构建状态：PASS: SUCCESS
```

## 常见错误修复

| 错误 | 典型修复方法 |
|------|-------------|
| `undeclared identifier` | 添加 `#include` 或修正拼写错误 |
| `no matching function` | 修正参数类型或添加重载 |
| `undefined reference` | 链接库或添加实现 |
| `multiple definition` | 使用 `inline` 或移至 .cpp 文件 |
| `incomplete type` | 将前置声明替换为 `#include` |
| `no member named X` | 修正成员名或添加 include |
| `cannot convert X to Y` | 添加适当的类型转换 |
| `CMake Error` | 修正 CMakeLists.txt 配置 |

## 修复策略

1. **先处理编译错误**——代码必须能编译
2. **再处理链接器错误**——解决未定义的引用
3. **最后处理警告**——使用 `-Wall -Wextra` 修复
4. **每次只修复一个**——验证每个变更
5. **最小化变更**——不重构，只修复

## 停止条件

Agent 将在以下情况下停止并报告：
- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构性变更
- 缺少外部依赖

## 相关命令

- `/cpp-test` ——构建成功后运行测试
- `/cpp-review` ——审查代码质量
- `verification-loop` skill ——完整的验证循环

## 相关资源

- Agent：`agents/cpp-build-resolver.md`
- Skill：`skills/cpp-coding-standards/`
