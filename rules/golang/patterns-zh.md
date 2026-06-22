---
paths:
  - "**/*.go"
  - "**/go.mod"
  - "**/go.sum"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Go 模式

> 本文件在 [common/patterns.md](../common/patterns.md) 的基础上补充了 Go 特定的内容。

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

## 小接口 (Small Interfaces)

在使用的定义接口，而非在实现处定义。

## 依赖注入 (Dependency Injection)

使用构造函数注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考

参见 skill：`golang-patterns` 获取全面的 Go 模式，包括并发、错误处理和包组织结构。
