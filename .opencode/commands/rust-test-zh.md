---
description: Rust 的 TDD 工作流，包含单元测试和属性测试
agent: everything-claude-code:tdd-guide
subtask: true
translated_from: rust-test.md
translated_at: 2026-06-21
---

# Rust 测试命令 (Rust Test Command)

使用 Rust TDD 方法论实现：$ARGUMENTS

## 你的任务 (Your Task)

运用 Rust 惯用风格（idioms）进行测试驱动开发：

1. **定义类型 (Define types)** - 结构体、枚举、特征（traits）
2. **编写测试 (Write tests)** - 在 `#[cfg(test)]` 模块中编写单元测试
3. **实现最简代码 (Implement minimal code)** - 通过测试
4. **检查覆盖率 (Check coverage)** - 目标 80% 以上

## Rust 的 TDD 周期 (TDD Cycle for Rust)

### 第 1 步：定义接口 (Define Interface)
```rust
pub struct Input {
    // fields
}

pub fn process(input: &Input) -> Result<Output, Error> {
    todo!()
}
```

### 第 2 步：编写测试 (Write Tests)
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn valid_input_succeeds() {
        let input = Input { /* ... */ };
        let result = process(&input);
        assert!(result.is_ok());
    }

    #[test]
    fn invalid_input_returns_error() {
        let input = Input { /* ... */ };
        let result = process(&input);
        assert!(result.is_err());
    }
}
```

### 第 3 步：运行测试 (RED)
```bash
cargo test
```

### 第 4 步：实现 (GREEN)
```rust
pub fn process(input: &Input) -> Result<Output, Error> {
    // Minimal implementation that handles both paths
    validate(input)?;
    Ok(Output { /* ... */ })
}
```

### 第 5 步：检查覆盖率 (Check Coverage)
```bash
cargo llvm-cov
cargo llvm-cov --fail-under-lines 80
```

## Rust 测试命令 (Rust Testing Commands)

```bash
cargo test                        # 运行所有测试
cargo test -- --nocapture         # 显示 println 输出
cargo test test_name              # 运行指定测试
cargo test --no-fail-fast         # 遇到第一个失败时不停止
cargo test --lib                  # 仅单元测试
cargo test --test integration     # 仅集成测试
cargo test --doc                  # 仅文档测试
cargo bench                       # 运行基准测试
```

## 测试文件组织结构 (Test File Organization)

```
src/
├── lib.rs             # 库根文件
├── service.rs         # 实现
└── service/
    └── tests.rs       # 或内联 #[cfg(test)] mod tests {}
tests/
└── integration.rs     # 集成测试
benches/
└── benchmark.rs       # Criterion 基准测试
```

---

**提示 (TIP)**：使用 `rstest` 进行参数化测试，使用 `proptest` 进行基于属性的测试（property-based testing）。
