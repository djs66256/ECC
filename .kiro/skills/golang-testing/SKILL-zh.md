---
name: golang-testing
description: >
  Go 测试最佳实践，涵盖表格驱动测试 (table-driven tests)、测试辅助函数 (test helpers)、
  基准测试 (benchmarking)、竞态检测 (race detection)、覆盖率分析 (coverage analysis)
  以及集成测试 (integration testing) 模式。在编写或改进 Go 测试时使用。
metadata:
  origin: ECC
  globs: ["**/*.go", "**/go.mod", "**/go.sum"]
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Go 测试

> 本 skill 提供了全面的 Go 测试模式，在通用测试原则基础上扩展了 Go 特有的惯用写法。

## 测试框架

使用标准 `go test`，以**表格驱动测试 (table-driven tests)** 作为主要模式。

### 表格驱动测试

Go 惯用的测试模式：

```go
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {
            name:    "valid email",
            email:   "user@example.com",
            wantErr: false,
        },
        {
            name:    "missing @",
            email:   "userexample.com",
            wantErr: true,
        },
        {
            name:    "empty string",
            email:   "",
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if (err != nil) != tt.wantErr {
                t.Errorf("ValidateEmail(%q) error = %v, wantErr %v",
                    tt.email, err, tt.wantErr)
            }
        })
    }
}
```

**优点：**
- 易于添加新的测试用例
- 清晰的测试用例文档
- 通过 `t.Parallel()` 实现并行测试执行
- 通过 `t.Run()` 实现独立的子测试

## 测试辅助函数

使用 `t.Helper()` 标记辅助函数：

```go
func assertNoError(t *testing.T, err error) {
    t.Helper()
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
}

func assertEqual(t *testing.T, got, want interface{}) {
    t.Helper()
    if !reflect.DeepEqual(got, want) {
        t.Errorf("got %v, want %v", got, want)
    }
}
```

**优点：**
- 测试失败时显示正确的行号
- 可复用的测试工具
- 更简洁的测试代码

## 测试夹具

使用 `t.Cleanup()` 进行资源清理：

```go
func testDB(t *testing.T) *sql.DB {
    t.Helper()

    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatalf("failed to open test db: %v", err)
    }

    // Cleanup runs after test completes
    t.Cleanup(func() {
        if err := db.Close(); err != nil {
            t.Errorf("failed to close db: %v", err)
        }
    })

    return db
}

func TestUserRepository(t *testing.T) {
    db := testDB(t)
    repo := NewUserRepository(db)
    // ... test logic
}
```

## 竞态检测

始终使用 `-race` 标志运行测试以检测数据竞态：

```bash
go test -race ./...
```

**在 CI/CD 中：**
```yaml
- name: Test with race detector
  run: go test -race -timeout 5m ./...
```

**原因：**
- 检测并发访问错误
- 防止生产环境竞态条件
- 测试中性能开销极小

## 覆盖率分析

### 基本覆盖率

```bash
go test -cover ./...
```

### 详细覆盖率报告

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### 覆盖率阈值

```bash
# Fail if coverage below 80%
go test -cover ./... | grep -E 'coverage: [0-7][0-9]\.[0-9]%' && exit 1
```

## 基准测试

```go
func BenchmarkValidateEmail(b *testing.B) {
    email := "user@example.com"

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        ValidateEmail(email)
    }
}
```

**运行基准测试：**
```bash
go test -bench=. -benchmem
```

**比较基准测试：**
```bash
go test -bench=. -benchmem > old.txt
# make changes
go test -bench=. -benchmem > new.txt
benchstat old.txt new.txt
```

## 模拟

### 基于接口的模拟

```go
type UserRepository interface {
    GetUser(id string) (*User, error)
}

type mockUserRepository struct {
    users map[string]*User
    err   error
}

func (m *mockUserRepository) GetUser(id string) (*User, error) {
    if m.err != nil {
        return nil, m.err
    }
    return m.users[id], nil
}

func TestUserService(t *testing.T) {
    mock := &mockUserRepository{
        users: map[string]*User{
            "1": {ID: "1", Name: "Alice"},
        },
    }

    service := NewUserService(mock)
    // ... test logic
}
```

## 集成测试

### 构建标签

```go
//go:build integration
// +build integration

package user_test

func TestUserRepository_Integration(t *testing.T) {
    // ... integration test
}
```

**运行集成测试：**
```bash
go test -tags=integration ./...
```

### 测试容器

```go
func TestWithPostgres(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping integration test")
    }

    // Setup test container
    ctx := context.Background()
    container, err := testcontainers.GenericContainer(ctx, ...)
    assertNoError(t, err)

    t.Cleanup(func() {
        container.Terminate(ctx)
    })

    // ... test logic
}
```

## 测试组织

### 文件结构

```
package/
├── user.go
├── user_test.go          # Unit tests
├── user_integration_test.go  # Integration tests
└── testdata/             # Test fixtures
    └── users.json
```

### 包命名

```go
// Black-box testing (external perspective)
package user_test

// White-box testing (internal access)
package user
```

## 常见模式

### 测试 HTTP 处理器

```go
func TestUserHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/users/1", nil)
    rec := httptest.NewRecorder()

    handler := NewUserHandler(mockRepo)
    handler.ServeHTTP(rec, req)

    assertEqual(t, rec.Code, http.StatusOK)
}
```

### 使用 Context 进行测试

```go
func TestWithTimeout(t *testing.T) {
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()

    err := SlowOperation(ctx)
    if !errors.Is(err, context.DeadlineExceeded) {
        t.Errorf("expected timeout error, got %v", err)
    }
}
```

## 最佳实践

1. **对独立测试使用 `t.Parallel()`**
2. **使用 `testing.Short()`** 跳过慢速测试
3. **使用 `t.TempDir()`** 管理临时目录
4. **使用 `t.Setenv()`** 设置环境变量
5. **避免在测试文件中使用 `init()`**
6. **保持测试聚焦** — 每个测试只测试一种行为
7. **使用有意义的测试名称** — 描述测试的内容

## 何时使用本技能

- 编写新的 Go 测试
- 改进测试覆盖率
- 搭建测试基础设施
- 调试不稳定的测试
- 优化测试性能
- 实现集成测试
