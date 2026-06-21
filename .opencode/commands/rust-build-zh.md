---
description: 修复 Rust 构建错误和借用检查器问题
agent: everything-claude-code:rust-build-resolver
subtask: true
translated_from: rust-build.md
translated_at: 2026-06-21
---

# Rust 构建命令

修复 Rust 构建、clippy 和依赖错误：$ARGUMENTS

## 你的任务

1. **运行 cargo check**：`cargo check 2>&1`
2. **运行 cargo clippy**：`cargo clippy -- -D warnings 2>&1`
3. **逐个修复错误**
4. **验证修复**不会引入新错误

## 常见 Rust 错误

### 借用检查器 (Borrow Checker)
```
cannot borrow `x` as mutable because it is also borrowed as immutable
```
**修复**：重新组织代码，先结束不可变借用；仅在有充分理由时使用 clone

### 类型不匹配 (Type Mismatch)
```
mismatched types: expected `T`, found `U`
```
**修复**：添加 `.into()`、`as` 或显式类型转换

### 缺少导入 (Missing Import)
```
unresolved import `crate::module`
```
**修复**：修正 `use` 路径或声明该模块（仅对外部 crate 添加 Cargo.toml 依赖）

### 生命周期错误 (Lifetime Errors)
```
does not live long enough
```
**修复**：使用所有权类型或添加生命周期注解

### 未实现 Trait (Trait Not Implemented)
```
the trait `X` is not implemented for `Y`
```
**修复**：添加 `#[derive(Trait)]` 或手动实现

## 修复顺序

1. **构建错误** — 代码必须能编译
2. **Clippy 警告** — 修复可疑结构
3. **格式化** — 确保 `cargo fmt` 合规

## 构建命令

```bash
cargo check 2>&1
cargo clippy -- -D warnings 2>&1
cargo fmt --check 2>&1
cargo tree --duplicates
cargo test
```

## 验证

修复完成后：
```bash
cargo check                  # 应成功
cargo clippy -- -D warnings  # 不允许有警告
cargo fmt --check            # 格式化应通过
cargo test                   # 测试应通过
```

---

**重要提示**：仅修复错误。不进行重构，不做改进。以最小改动让构建通过。
