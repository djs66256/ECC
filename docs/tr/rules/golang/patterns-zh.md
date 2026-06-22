---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: patterns.md
translated_at: 2026-06-22
---
# Go 模式 (Go Patterns)

> 此文件在 [common/patterns.md](../common/patterns.md) 的基础上扩展了 Go 专属内容。

## 函数式选项 (Functional Options)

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

## 小型接口 (Small Interfaces)

接口应在其被使用的地方定义，而非在其被实现的地方。

## 依赖注入 (Dependency Injection)

使用构造函数注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考 (References)

关于包括并发 (concurrency)、错误处理 (error handling) 和包组织 (package organization) 在内的全面 Go 模式，请参阅技能文件：`golang-patterns`。
