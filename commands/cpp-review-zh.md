---
description: 全面的 C++ 代码审查，涵盖内存安全、现代 C++ 惯用法、并发和安全。调用 cpp-reviewer agent。
translated_from: cpp-review.md
translated_at: 2026-06-21
---

# C++ 代码审查 (C++ Code Review)

该命令调用 **cpp-reviewer** agent 进行全面的 C++ 特定代码审查。

## 功能说明

1. **识别 C++ 变更**：通过 `git diff` 查找修改的 `.cpp`、`.hpp`、`.cc`、`.h` 文件
2. **运行静态分析**：执行 `clang-tidy` 和 `cppcheck`
3. **内存安全扫描**：检查原始的 new/delete、缓冲区溢出、释放后使用 (use-after-free)
4. **并发审查**：分析线程安全、互斥锁使用、数据竞争 (data race)
5. **现代 C++ 检查**：验证代码是否符合 C++17/20 规范及最佳实践
6. **生成报告**：按严重程度对问题进行归类

## 何时使用

在以下情况下使用 `/cpp-review`：
- 编写或修改 C++ 代码后
- 提交 C++ 变更前
- 审查包含 C++ 代码的拉取请求 (pull request) 时
- 接手新的 C++ 代码库时
- 检查内存安全问题时

## 审查分类

### 严重 (CRITICAL，必须修复)
- 未使用 RAII 的原始 `new`/`delete`
- 缓冲区溢出和释放后使用 (use-after-free)
- 无同步机制的数据竞争 (data race)
- 通过 `system()` 执行的命令注入 (command injection)
- 读取未初始化的变量
- 空指针解引用 (null pointer dereference)

### 高 (HIGH，应当修复)
- 违反五法则 (Rule of Five)
- 缺少 `std::lock_guard` / `std::scoped_lock`
- 分离线程 (detached thread) 缺少正确的生命周期管理
- 使用 C 风格强制转换而非 `static_cast`/`dynamic_cast`
- 缺少 `const` 正确性 (const correctness)

### 中 (MEDIUM，可以考虑)
- 不必要的拷贝（用传值代替 `const&`）
- 已知大小的容器缺少 `reserve()` 调用
- 在头文件中使用 `using namespace std;`
- 重要返回值缺少 `[[nodiscard]]`
- 过于复杂的模板元编程 (template metaprogramming)

## 自动执行的检查

```bash
# Static analysis
clang-tidy --checks='*,-llvmlibc-*' src/*.cpp -- -std=c++17

# Additional analysis
cppcheck --enable=all --suppress=missingIncludeSystem src/

# Build with warnings
cmake --build build -- -Wall -Wextra -Wpedantic
```

## 使用示例

```text
User: /cpp-review

Agent:
# C++ Code Review Report

## Files Reviewed
- src/handler/user.cpp (modified)
- src/service/auth.cpp (modified)

## Static Analysis Results
✓ clang-tidy: 2 warnings
✓ cppcheck: No issues

## Issues Found

[CRITICAL] Memory Leak
File: src/service/auth.cpp:45
Issue: Raw `new` without matching `delete`
```cpp
auto* session = new Session(userId);  // Memory leak!
cache[userId] = session;
```
Fix: Use `std::unique_ptr`
```cpp
auto session = std::make_unique<Session>(userId);
cache[userId] = std::move(session);
```

[HIGH] Missing const Reference
File: src/handler/user.cpp:28
Issue: Large object passed by value
```cpp
void processUser(User user) {  // Unnecessary copy
```
Fix: Pass by const reference
```cpp
void processUser(const User& user) {
```

## Summary
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

Recommendation: FAIL: Block merge until CRITICAL issue is fixed
```

## 批准标准

| 状态 | 条件 |
|------|------|
| 通过 (PASS)：批准 | 无严重 (CRITICAL) 或高 (HIGH) 级别问题 |
| 警告 (WARNING)：提醒 | 仅有中 (MEDIUM) 级别问题（谨慎合并） |
| 失败 (FAIL)：阻止 | 发现严重 (CRITICAL) 或高 (HIGH) 级别问题 |

## 与其他命令的集成

- 先使用 `/cpp-test` 确保测试通过
- 若出现构建错误，使用 `/cpp-build`
- 在提交前使用 `/cpp-review`
- 对于非 C++ 特定问题，使用 `/code-review`

## 相关资源

- Agent：`agents/cpp-reviewer.md`
- Skills：`skills/cpp-coding-standards/`、`skills/cpp-testing/`
