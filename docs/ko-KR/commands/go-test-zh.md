---
description: 强制执行 Go TDD 工作流。先编写基于表格的测试，再实现代码。通过 go test -cover 验证覆盖率不低于 80%。
translated_from: go-test.md
translated_at: 2026-06-21
---

# Go TDD 命令

此命令通过使用惯用的 Go 测试模式，对 Go 代码强制执行测试驱动开发方法论。

## 此命令的功能

1. **类型/接口定义**：先构建函数签名的骨架
2. **编写基于表格的测试**：生成全面的测试用例（RED）
3. **运行测试**：确认测试因正确原因而失败
4. **实现代码**：编写足以通过测试的最小代码（GREEN）
5. **重构**：在保持测试通过的前提下改进代码
6. **检查覆盖率**：确保覆盖率不低于 80%

## 使用时机

应在以下情况使用 `/go-test`：
- 实现新的 Go 函数
- 为现有代码添加测试覆盖率
- 修复 Bug（先编写会失败的测试）
- 实现核心业务逻辑
- 在 Go 中学习 TDD 工作流

## TDD 循环

```
RED     → 编写会失败的基于表格的测试
GREEN   → 实现足以通过测试的最小代码
REFACTOR → 改进代码，保持测试通过
REPEAT  → 进入下一个测试用例
```

## 示例会话

````
User: /go-test 需要一个验证电子邮件地址的函数

Agent:
# TDD 会话：电子邮件验证器

## 第 1 步：定义接口

```go
// validator/email.go
package validator

// ValidateEmail 检查给定字符串是否为有效的电子邮件地址。
// 有效则返回 nil，否则返回描述问题的 error。
func ValidateEmail(email string) error {
    panic("not implemented")
}
```

## 第 2 步：编写基于表格的测试（RED）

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
        {"简单邮箱", "user@example.com", false},
        {"包含子域名", "user@mail.example.com", false},
        {"包含加号", "user+tag@example.com", false},
        {"包含点号", "first.last@example.com", false},

        // 无效电子邮件
        {"空字符串", "", true},
        {"无 @ 符号", "userexample.com", true},
        {"无域名", "user@", true},
        {"无本地部分", "@example.com", true},
        {"双 @ 符号", "user@@example.com", true},
        {"包含空格", "user @example.com", true},
        {"无 TLD", "user@example", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if tt.wantErr && err == nil {
                t.Errorf("ValidateEmail(%q) = nil; want error", tt.email)
            }
            if !tt.wantErr && err != nil {
                t.Errorf("ValidateEmail(%q) = %v; want nil", tt.email, err)
            }
        })
    }
}
```

## 第 3 步：运行测试 —— 确认失败

```bash
$ go test ./validator/...

--- FAIL: TestValidateEmail (0.00s)
    --- FAIL: TestValidateEmail/简单_邮箱 (0.00s)
        panic: not implemented

FAIL
```

✓ 测试按预期失败（panic）。

## 第 4 步：实现最小代码（GREEN）

```go
// validator/email.go
package validator

import (
    "errors"
    "regexp"
)

var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

var (
    ErrEmailEmpty   = errors.New("email cannot be empty")
    ErrEmailInvalid = errors.New("email format is invalid")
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

## 第 5 步：运行测试 —— 确认通过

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

### 基于表格的测试
```go
tests := []struct {
    name     string
    input    InputType
    want     OutputType
    wantErr  bool
}{
    {"用例 1", input1, want1, false},
    {"用例 2", input2, want2, true},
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
        // 测试主体
    })
}
```

### 测试辅助函数
```go
func setupTestDB(t *testing.T) *sql.DB {
    t.Helper()
    db := createDB()
    t.Cleanup(func() { db.Close() })
    return db
}
```

## 覆盖率相关命令

```bash
# 基本覆盖率
go test -cover ./...

# 覆盖率配置文件
go test -coverprofile=coverage.out ./...

# 在浏览器中查看
go tool cover -html=coverage.out

# 按函数查看覆盖率
go tool cover -func=coverage.out

# 同时启用竞态检测
go test -race -cover ./...
```

## 覆盖率目标

| 代码类型 | 目标 |
|-----------|------|
| 核心业务逻辑 | 100% |
| 公开 API | 90%+ |
| 通用代码 | 80%+ |
| 生成的代码 | 排除 |

## TDD 最佳实践

**应做事项：**
- 在实现之前先编写测试
- 每次变更后运行测试
- 使用基于表格的测试以获得全面的覆盖率
- 测试行为而非实现细节
- 包含边界情况（空值、nil、最大值）

**不应做事项：**
- 在编写测试之前就实现代码
- 跳过 RED 阶段
- 直接测试私有函数
- 在测试中使用 `time.Sleep`
- 忽视不稳定的测试

## 相关命令

- `/go-build` — 修复构建错误
- `/go-review` — 实现后的代码审查
- `/verify` — 完整的验证循环

## 相关条目

- 技能：`skills/golang-testing/`
- 技能：`skills/tdd-workflow/`
