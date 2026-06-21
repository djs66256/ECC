---
description: 增量修复 C++ 构建错误、CMake 问题、链接器问题。调用 cpp-build-resolver 智能体进行最小化精准修复。
translated_from: cpp-build.md
translated_at: 2026-06-21
---

# C++ 构建与修复

该命令调用 **cpp-build-resolver** 智能体，以最小化变更增量修复 C++ 构建错误。

## 命令工作方式

1. **执行诊断**：运行 `cmake --build`、`clang-tidy`、`cppcheck`
2. **分析错误**：按文件分组，按严重程度排序
3. **增量修复**：每次修复一个错误
4. **验证每次修复**：每次变更后重新运行构建
5. **报告摘要**：显示已修复和剩余内容

## 使用时机

适用 `cpp-build` 的场景：
- `cmake --build build` 因错误而失败
- 链接器错误（未定义引用、多重定义）
- 模板实例化失败
- 头文件/依赖关系问题
- 拉取了破坏构建的变更之后

## 执行的诊断命令

```bash
# CMake 配置
cmake -B build -S .

# 构建
cmake --build build 2>&1 | head -100

# 静态分析（可用时）
clang-tidy src/*.cpp -- -std=c++17
cppcheck --enable=all src/
```

## 常见修复的错误

| 错误 | 典型修复 |
|--------|------------|
| `undeclared identifier` | 添加 `#include` 或修正拼写错误 |
| `no matching function` | 修正参数类型或添加重载 |
| `undefined reference` | 链接库或添加实现 |
| `multiple definition` | 使用 `inline` 或移至 .cpp |
| `incomplete type` | 将前向声明替换为 `#include` |
| `no member named X` | 修正成员名称或包含头文件 |
| `cannot convert X to Y` | 添加适当的类型转换 |
| `CMake Error` | 修正 CMakeLists.txt 配置 |

## 修复策略

1. **先处理编译错误** — 代码必须能编译通过
2. **再处理链接器错误** — 解决未定义引用
3. **第三处理警告** — 使用 `-Wall -Wextra` 修复
4. **每次只修一个** — 验证每次变更
5. **最小化修改** — 只修复，不重构

## 停止条件

智能体在以下情况停止并报告：
- 同个错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构变更
- 缺少外部依赖

## 相关命令

- `cpp-test` — 构建成功后运行测试
- `cpp-review` — 审查代码质量
- `verification-loop` 技能 — 完整验证循环

## 相关

- 智能体：`agents/cpp-build-resolver.md`
- 技能：`skills/cpp-coding-standards/`
