---
description: "扩展通用规则的 Go 模式"
globs: ["**/*.go", "**/go.mod", "**/go.sum"]
alwaysApply: false
translated_from: golang-patterns.md
translated_at: 2026-06-21
---
# Go 模式

> 本文件以 Go 特定内容扩展通用模式规则。

## 函数选项模式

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

## 小接口

在使用的代码处定义接口，而非实现处。

## 依赖注入

使用构造函数注入依赖：

```go
func NewUserService(repo UserRepository, logger Logger) *UserService {
    return &UserService{repo: repo, logger: logger}
}
```

## 参考

参见 `golang-patterns` 技能，了解全面的 Go 模式，包括并发、错误处理和包组织。
