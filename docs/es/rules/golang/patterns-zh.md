---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Go 语言模式 (Go Patterns)

> 此文件以 Go 专属内容扩展了 [common/patterns.md](../common/patterns.md)。

## 函数选项模式 (Functional Options)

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

## 小接口 (Interfaces Pequenas)

在接口被使用的地方定义，而非在实现处定义。

## 依赖注入 (Dependency Injection)

使用构造函数来注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考 (Reference)

查看 skill：`golang-patterns` 以获取 Go 的完整模式，包括并发、错误处理和包组织。
