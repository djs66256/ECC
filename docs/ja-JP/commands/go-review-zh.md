---
description: 关于惯用模式、并发安全性、错误处理和安全的全面 Go 代码审查。调用 go-reviewer 智能体。
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go Code Review

该命令会调用 **go-reviewer** 智能体，对 Go 代码进行全面的专项审查。

## 此命令的功能

1. **识别 Go 变更**: 通过 `git diff` 检测修改的 `.go` 文件
2. **执行静态分析**: 运行 `go vet`、`staticcheck`、`golangci-lint`
3. **安全扫描**: 检查 SQL 注入、命令注入和竞态条件
4. **并发审查**: 分析 goroutine 安全性、channel 使用和 mutex 模式
5. **惯用语检查**: 确保代码遵循 Go 的惯例和最佳实践
6. **生成报告**: 按严重性对问题进行分类

## 使用时机

在以下情况下使用 `/go-review`:
- 创建或修改 Go 代码之后
- 提交 Go 变更之前
- 审查包含 Go 代码的拉取请求时
- 新上手 Go 代码库时
- 学习惯用 Go 模式时

## 审查类别

### CRITICAL（必须修复）
- SQL/命令注入漏洞
- 无同步机制的竞态条件
- goroutine 泄漏
- 硬编码凭据
- 不安全指针的使用
- 关键路径上忽略错误

### HIGH（建议修复）
- 缺少包含上下文的错误包装
- 使用 panic 代替返回错误
- 上下文未传播
- 导致死锁的无缓冲 channel
- 接口未实现错误
- 缺少 mutex 保护

### MEDIUM（考虑修复）
- 非惯用代码模式
- 导出的函数缺少 godoc 注释
- 低效的字符串拼接
- 未预分配的 slice
- 未使用表驱动测试

## 自动执行的检查

```bash
# 静态分析
go vet ./...

# 高级检查（如果已安装）
staticcheck ./...
golangci-lint run

# 竞态检测
go build -race ./...

# 安全漏洞
govulncheck ./...
```

## 使用示例

```text
User: /go-review

Agent:
# Go代码审查报告

## 已审查的文件
- internal/handler/user.go (已修改)
- internal/service/auth.go (已修改)

## 静态分析结果
✓ go vet: 无问题
✓ staticcheck: 无问题

## 发现的问题

[CRITICAL] 竞态条件
文件: internal/service/auth.go:45
问题: 在无同步机制的情况下访问共享映射
```go
var cache = map[string]*Session{}  // 并发访问！

func GetSession(id string) *Session {
    return cache[id]  // 竞态条件
}
```
修复: 使用 sync.RWMutex 或 sync.Map
```go
var (
    cache   = map[string]*Session{}
    cacheMu sync.RWMutex
)

func GetSession(id string) *Session {
    cacheMu.RLock()
    defer cacheMu.RUnlock()
    return cache[id]
}
```

[HIGH] 缺少错误上下文
文件: internal/handler/user.go:28
问题: 返回错误时未附带上下文
```go
return err  // 无上下文
```
修复: 使用上下文包装
```go
return fmt.Errorf("get user %s: %w", userID, err)
```

## 总结
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

建议: FAIL — 在 CRITICAL 问题修复之前阻止合并
```

## 批准标准

| 状态 | 条件 |
|--------|-----------|
| PASS: 批准 | 无 CRITICAL 或 HIGH 问题 |
| WARNING: 警告 | 仅有 MEDIUM 问题（谨慎合并） |
| FAIL: 阻止 | 发现 CRITICAL 或 HIGH 问题 |

## 与其他命令的集成

- 首先使用 `/go-test` 确认测试通过
- 出现构建错误时使用 `/go-build`
- 在提交前使用 `/go-review`
- 非 Go 特定问题使用 `/code-review`

## 相关资源

- 智能体: `agents/go-reviewer.md`
- 技能: `skills/golang-patterns/`, `skills/golang-testing/`
