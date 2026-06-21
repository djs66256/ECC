---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Go 模式

> 此文件使用 Go 特定的内容扩展了 [common/patterns.md](../common/patterns.md)。

## Functional Options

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

## 小接口 (Small Interfaces)

接口应在使用处而非实现处定义。

## 依赖注入 (Dependency Injection)

使用构造函数注入依赖关系：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考

技能：可通过 `golang-patterns` 查阅包含并发处理、错误处理、包结构在内的全面 Go 模式。
