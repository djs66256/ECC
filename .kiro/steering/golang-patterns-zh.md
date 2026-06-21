---
inclusion: fileMatch
fileMatchPattern: "*.go"
description: Go 特定模式，包括函数选项模式 (functional options)、小接口 (small interfaces) 和依赖注入 (dependency injection)
translated_from: golang-patterns.md
translated_at: 2026-06-21
---

# Go 模式 (Go Patterns)

> 本文件在通用模式基础上扩展了 Go 特定的内容。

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

## 小接口模式 (Small Interfaces)

在使用的代码处定义接口，而非实现代码处。

## 依赖注入 (Dependency Injection)

使用构造函数注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考

参见 skill：`golang-patterns` 获取全面的 Go 模式，包括并发、错误处理和包组织。
