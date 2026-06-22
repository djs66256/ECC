---
description: 强制执行 Go 语言的 TDD (Test-Driven Development, 测试驱动开发) 工作流程。先编写 table-driven tests (表驱动测试)，然后实现代码。使用 go test -cover 验证 80% 以上的覆盖率。
translated_from: go-test.md
translated_at: 2026-06-22
---

# Go TDD 命令

此命令使用地道的 Go 测试模式，对 Go 代码强制执行测试驱动开发方法论。

## 此命令的功能

1. **定义类型/接口 (Interfaces)**：先设计函数签名
2. **编写表驱动测试 (Table-Driven Tests)**：创建全面的测试场景 (RED 阶段)
3. **运行测试**：验证测试因正确原因而失败
4. **实现代码**：编写使测试通过的最小代码 (GREEN 阶段)
5. **重构 (Refactor)**：在保持测试通过的同时改进代码
6. **检查覆盖率**：确保 80% 以上的覆盖率

## 何时使用

在以下情况下使用 `/go-test` 命令：
- 实现新的 Go 函数时
- 为现有代码添加测试覆盖时
- 修复错误时（先编写失败的测试）
- 创建关键业务逻辑时
- 学习 Go 语言的 TDD 工作流程时

## TDD 循环

```
RED     → 编写失败的表驱动测试
GREEN   → 编写使测试通过的最小代码
REFACTOR → 改进代码，保持测试通过
重复    → 下一个测试场景
```

## 示例会话

````
用户：/go-test 我需要一个验证电子邮件地址的函数

Agent：
# TDD 会话：电子邮件验证器

## 第 1 步：定义接口

```go
// validator/email.go
package validator

// ValidateEmail 检查给定的字符串是否为有效的电子邮件地址。
// 如果有效则返回 nil，否则返回描述问题的错误。
func ValidateEmail(email string) error {
    panic("not implemented")
}
```

## 第 2 步：编写表驱动测试 (RED)

```go
// validator/email_test.go
package validator

import (
    "testing"
)

func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        // 有效电子邮件
        {"简单电子邮件", "user@example.com", false},
        {"带子域名", "user@mail.example.com", false},
        {"带加号", "user+tag@example.com", false},
        {"带点号", "first.last@example.com", false},

        // 无效电子邮件
        {"空字符串", "", true},
        {"缺少 @ 符号", "userexample.com", true},
        {"缺少域名", "user@", true},
        {"缺少本地部分", "@example.com", true},
        {"双 @ 符号", "user@@example.com", true},
        {"包含空格", "user @example.com", true},
        {"缺少顶级域名", "user@example", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if tt.wantErr && err == nil {
                t.Errorf("ValidateEmail(%q) = nil; 期望错误", tt.email)
            }
            if !tt.wantErr && err != nil {
                t.Errorf("ValidateEmail(%q) = %v; 期望 nil", tt.email, err)
            }
        })
    }
}
```

## 第 3 步：运行测试 — 验证失败

```bash
$ go test ./validator/...

--- FAIL: TestValidateEmail (0.00s)
    --- FAIL: TestValidateEmail/basit_e-posta (0.00s)
        panic: not implemented

FAIL
```

✓ 测试按预期失败 (panic)。

## 第 4 步：实现最小代码 (GREEN)

```go
// validator/email.go
package validator

import (
    "errors"
    "regexp"
)

var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

var (
    ErrEmailEmpty   = errors.New("电子邮件不能为空")
    ErrEmailInvalid = errors.New("电子邮件格式无效")
)

func ValidateEmail(email string) error {
    if email == "" {
        return ErrEmailEmpty
    }
    if !emailRegex.MatchString(email) {
        return ErrEmailInvalid
    }
    return nil
}
```

## 第 5 步：运行测试 — 验证通过

```bash
$ go test ./validator/...

PASS
ok      project/validator    0.003s
```

✓ 所有测试通过！

## 第 6 步：检查覆盖率

```bash
$ go test -cover ./validator/...

PASS
coverage: 100.0% of statements
ok      project/validator    0.003s
```

✓ 覆盖率：100%

## TDD 完成！
````

## 测试模式

### 表驱动测试
```go
tests := []struct {
    name     string
    input    InputType
    want     OutputType
    wantErr  bool
}{
    {"场景 1", input1, want1, false},
    {"场景 2", input2, want2, true},
}

for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        got, err := Function(tt.input)
        // 断言
    })
}
```

### 并行测试
```go
for _, tt := range tests {
    tt := tt // 捕获变量
    t.Run(tt.name, func(t *testing.T) {
        t.Parallel()
        // 测试体
    })
}
```

### 测试辅助函数 (Test Helpers)
```go
func setupTestDB(t *testing.T) *sql.DB {
    t.Helper()
    db := createDB()
    t.Cleanup(func() { db.Close() })
    return db
}
```

## 覆盖率命令

```bash
# 基本覆盖率
go test -cover ./...

# 覆盖率分析文件
go test -coverprofile=coverage.out ./...

# 在浏览器中查看
go tool cover -html=coverage.out

# 按函数查看覆盖率
go tool cover -func=coverage.out

# 结合竞态检测
go test -race -cover ./...
```

## 覆盖率目标

| 代码类型 | 目标 |
|-----------|--------|
| 关键业务逻辑 | 100% |
| 公开 API (Public APIs) | 90% 以上 |
| 通用代码 | 80% 以上 |
| 生成的代码 | 排除 |

## TDD 最佳实践

**应做的：**
- 在任何实现**之前**编写测试
- 每次修改后运行测试
- 使用表驱动测试实现全面覆盖率
- 测试行为，而非实现细节
- 包含边界情况（空值、nil、最大值）

**不应做的：**
- 在测试之前编写实现
- 跳过 RED 阶段
- 直接测试私有函数 (private functions)
- 在测试中使用 `time.Sleep`
- 忽略不稳定测试 (flaky tests)

## 相关命令

- `/go-build` — 修复构建错误
- `/go-review` — 实现后的代码审查
- `/verify` — 运行完整验证循环

## 相关资源

- Skill: `skills/golang-testing/`
- Skill: `skills/tdd-workflow/`
