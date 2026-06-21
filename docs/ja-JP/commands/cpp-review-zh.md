---
description: 内存安全、现代C++惯用法、并发性、安全性的全面C++代码审查。调用cpp-reviewer代理。
translated_from: cpp-review.md
translated_at: 2026-06-21
---

# C++代码审查（C++ Code Review）

此命令调用 **cpp-reviewer** 代理，对C++代码进行全面的代码审查。

## 此命令的工作方式

1. **识别C++变更**: 通过 `git diff` 查找变更的 `.cpp`、`.hpp`、`.cc`、`.h` 文件
2. **执行静态分析**: 运行 `clang-tidy` 和 `cppcheck`
3. **内存安全扫描**: 检查裸 new/delete、缓冲区溢出、释放后使用（use-after-free）
4. **并发性审查**: 分析线程安全性、互斥锁使用、数据竞争
5. **现代C++检查**: 验证代码是否符合C++17/20的规范与最佳实践
6. **生成报告**: 按严重程度对问题进行分类

## 使用时机

在以下情况下使用 `/cpp-review`：
- 编写或修改C++代码之后
- 提交C++变更之前
- 审查包含C++代码的拉取请求（Pull Request）时
- 接手新的C++代码库时
- 检查内存安全性问题时

## 审查类别

### CRITICAL（必须修复）
- 无RAII的裸 `new`/`delete`
- 缓冲区溢出和释放后使用（use-after-free）
- 无同步机制的数据竞争
- 通过 `system()` 进行的命令注入
- 读取未初始化的变量
- 空指针解引用

### HIGH（建议修复）
- 违反 Rule of Five（五法则）
- 缺少 `std::lock_guard` / `std::scoped_lock`
- 未进行适当生命周期管理的分离线程
- 使用C风格转型代替 `static_cast`/`dynamic_cast`
- 缺少 `const` 正确性

### MEDIUM（考虑修复）
- 不必要的拷贝（值传递代替 `const&`）
- 已知大小的容器未使用 `reserve()`
- 在头文件中使用 `using namespace std;`
- 重要返回值缺少 `[[nodiscard]]`
- 过度复杂的模板元编程

## 执行的自动检查

```bash
# 静态分析
clang-tidy --checks='*,-llvmlibc-*' src/*.cpp -- -std=c++17

# 附加分析
cppcheck --enable=all --suppress=missingIncludeSystem src/

# 带警告的构建
cmake --build build -- -Wall -Wextra -Wpedantic
```

## 批准标准

| 状态 | 条件 |
|-----------|------|
| 批准 | 无CRITICAL或HIGH级别问题 |
| 警告 | 仅有MEDIUM级别问题（谨慎合并） |
| 阻止 | 存在CRITICAL或HIGH级别问题 |

## 与其他命令的集成

- 首先使用 `/cpp-test` 确认测试通过
- 出现构建错误时使用 `/cpp-build`
- 提交前使用 `/cpp-review`
- 非C++特定问题使用 `/code-review`

## 相关

- 代理：`agents/cpp-reviewer.md`
- 技能：`skills/cpp-coding-standards/`、`skills/cpp-testing/`
