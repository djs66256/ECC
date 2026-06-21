---
name: golang-patterns
description: >
  Go 语言特有的设计模式和最佳实践，包括函数选项模式（Functional Options）、
  小接口（Small Interfaces）、依赖注入（Dependency Injection）、并发模式（Concurrency Patterns）、
  错误处理（Error Handling）和包组织（Package Organization）。在编写 Go 代码时使用，
  以应用惯用的 Go 模式。
metadata:
  origin: ECC
  globs: ["**/*.go", "**/go.mod", "**/go.sum"]
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Go 模式 (Go Patterns)

> 本技能提供全面的 Go 模式，将通用设计原则与 Go 特有的惯用法相结合。

## 函数选项模式 (Functional Options)

使用函数选项模式实现灵活的构造函数配置：

```go
type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func NewServer(opts ...Option) *Server {
    s := &Server{port: 8080}
    for _, opt := range opts {
        opt(s)
    }
    return s
}
```

**优点：**
- 向后兼容的 API 演进
- 带默认值的可选参数
- 自文档化的配置

## 小接口 (Small Interfaces)

在使用处定义接口，而非实现处。

**原则：** 接受接口，返回结构体

```go
// 好：小巧、聚焦的接口，在使用处定义
type UserStore interface {
    GetUser(id string) (*User, error)
}

func ProcessUser(store UserStore, id string) error {
    user, err := store.GetUser(id)
    // ...
}
```

**优点：**
- 更易测试和模拟
- 松散耦合
- 清晰的依赖关系

## 依赖注入 (Dependency Injection)

使用构造函数注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{
        repo:   repo,
        logger: logger,
    }
}
```

**模式：**
- 构造函数（New* 前缀）
- 将依赖显式作为参数
- 返回具体类型
- 在构造函数中验证依赖

## 并发模式 (Concurrency Patterns)

### 工作池 (Worker Pool)

```go
func workerPool(jobs <-chan Job, results chan<- Result, workers int) {
    var wg sync.WaitGroup
    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {
                results <- processJob(job)
            }
        }()
    }
    wg.Wait()
    close(results)
}
```

### 上下文传播 (Context Propagation)

始终将 context 作为第一个参数传递：

```go
func FetchUser(ctx context.Context, id string) (*User, error) {
    // 检查上下文是否已取消
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
    }
    // ... 获取逻辑
}
```

## 错误处理 (Error Handling)

### 错误包装 (Error Wrapping)

```go
if err != nil {
    return fmt.Errorf("failed to fetch user %s: %w", id, err)
}
```

### 自定义错误 (Custom Errors)

```go
type ValidationError struct {
    Field string
    Msg   string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Msg)
}
```

### 哨兵错误 (Sentinel Errors)

```go
var (
    ErrNotFound = errors.New("not found")
    ErrInvalid  = errors.New("invalid input")
)

// 使用 errors.Is 检查
if errors.Is(err, ErrNotFound) {
    // 处理未找到的情况
}
```

## 包组织 (Package Organization)

### 目录结构

```
project/
├── cmd/              # 主应用程序
│   └── server/
│       └── main.go
├── internal/         # 私有应用代码
│   ├── domain/       # 业务逻辑
│   ├── handler/      # HTTP 处理器
│   └── repository/   # 数据访问层
└── pkg/              # 公开库
```

### 命名约定

- 包名：小写，单个单词
- 避免重复：`user.User` 而非 `user.UserModel`
- 私有代码使用 `internal/`
- 保持 `main` 包尽可能精简

## 测试模式 (Testing Patterns)

### 表格驱动测试 (Table-Driven Tests)

```go
func TestValidate(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        wantErr bool
    }{
        {"valid", "test@example.com", false},
        {"invalid", "not-an-email", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := Validate(tt.input)
            if (err != nil) != tt.wantErr {
                t.Errorf("got error %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}
```

### 测试辅助函数 (Test Helpers)

```go
func testDB(t *testing.T) *sql.DB {
    t.Helper()
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatalf("failed to open test db: %v", err)
    }
    t.Cleanup(func() { db.Close() })
    return db
}
```

## 何时使用本技能

- 设计 Go API 和包
- 实现并发系统
- 组织 Go 项目结构
- 编写地道的 Go 代码
- 重构 Go 代码库
