---
description: 对 Go 代码进行全面审查，涵盖惯用模式、并发安全性、错误处理和安全方面。调用 go-reviewer 代理。
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go 代码审查 (Code Review Go)

此命令调用 **go-reviewer** 代理，对 Go 代码进行全面且针对性的审查。

## 此命令的功能

1. **识别 Go 变更**：通过 `git diff` 查找修改过的 `.go` 文件
2. **运行静态分析**：执行 `go vet`、`staticcheck` 和 `golangci-lint`
3. **安全扫描**：检查 SQL 注入 (SQL injection)、命令注入 (command injection) 和竞态条件 (race conditions)
4. **并发审查**：分析 goroutine 安全性、channel 使用及 mutex 模式
5. **Go 惯用法检查**：验证代码是否遵循 Go 的约定和最佳实践
6. **生成报告**：按严重程度对问题进行分类

## 何时使用

在以下情况下使用 `/go-review`：
- 编写或修改 Go 代码之后
- 提交 Go 变更之前
- 审查包含 Go 代码的 pull request 时
- 加入新的 Go 代码库时
- 学习 Go 惯用模式时

## 审查分类

### CRITICAL（必须修复）
- SQL/命令注入 (SQL/Command injection) 漏洞
- 无同步机制的竞态条件 (race conditions)
- goroutine 泄漏
- 硬编码凭据
- 不安全的指针使用
- 关键路径上忽略的错误

### HIGH（应当修复）
- 错误缺少上下文封装 (wrapping)
- 使用 Panic 而非返回错误
- 未传播的 Context (Context not propagated)
- 未缓冲的 channel 导致死锁
- 接口未满足 (interface not satisfied) 的错误
- 缺少 mutex 保护

### MEDIUM（考虑修复）
- 非惯用模式
- 导出项缺少 godoc 注释
- 低效的字符串拼接
- 切片未预分配
- 未使用表驱动测试 (table-driven tests)

## 执行的自动检查

```bash
# Static analysis
go vet ./...

# Advanced checks (if installed)
staticcheck ./...
golangci-lint run

# Race detection
go build -race ./...

# Security vulnerabilities
govulncheck ./...
```

## 使用示例

```text
User: /go-review

Agent:
# Go Code Review Report

## Files Reviewed
- internal/handler/user.go (modified)
- internal/service/auth.go (modified)

## Static Analysis Results
✓ go vet: No issues
✓ staticcheck: No issues

## Issues Found

[CRITICAL] Race Condition
File: internal/service/auth.go:45
Issue: Shared map accessed without synchronization
```go
var cache = map[string]*Session{}  // Concurrent access!

func GetSession(id string) *Session {
    return cache[id]  // Race condition
}
```
Fix: Use sync.RWMutex or sync.Map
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

[HIGH] Missing Error Context
File: internal/handler/user.go:28
Issue: Error returned without context
```go
return err  // No context
```
Fix: Wrap with context
```go
return fmt.Errorf("get user %s: %w", userID, err)
```

## Summary
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

Recommendation: FAIL: Block merge until CRITICAL issue is fixed
```

## 批准标准

| 状态 | 条件 |
|--------|----------|
| PASS: 已通过 | 无 CRITICAL 或 HIGH 级别问题 |
| WARNING: 警告 | 仅有 MEDIUM 级别问题（谨慎合并） |
| FAIL: 已阻止 | 发现 CRITICAL 或 HIGH 级别问题 |

## 与其他命令的集成

- 先使用 `/go-test` 确保测试通过
- 如果有构建错误，使用 `/go-build`
- 在提交前使用 `/go-review`
- 对于非 Go 特定问题，使用 `/code-review`

## 相关资源

- Agent：`agents/go-reviewer.md`
- Skills：`skills/golang-patterns/`、`skills/golang-testing/`
