---
description: 对 Go 代码进行全面审查，涵盖惯用模式、并发安全、错误处理和安全性。调用 go-reviewer agent。
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go 代码审查

该命令调用 **go-reviewer** agent 执行针对 Go 语言的全面代码审查。

## 该命令的功能

1. **识别 Go 变更**：通过 `git diff` 查找修改后的 `.go` 文件
2. **运行静态分析**：执行 `go vet`、`staticcheck` 和 `golangci-lint`
3. **安全扫描**：检查 SQL 注入、命令注入、竞态条件
4. **并发审查**：分析 goroutine 安全性、channel 使用模式、互斥锁模式
5. **惯用 Go 检查**：验证代码是否遵循 Go 约定和最佳实践
6. **生成报告**：按严重程度对问题进行分类

## 何时使用

在以下情况使用 `/go-review`：
- 编写或修改 Go 代码后
- 提交 Go 变更前
- 审查包含 Go 代码的拉取请求（Pull Request）
- 接入新的 Go 代码库时
- 学习惯用 Go 模式时

## 审查分类

### CRITICAL（必须修复）
- SQL/命令注入漏洞
- 缺少同步的竞态条件
- goroutine 泄漏
- 硬编码的凭据
- 不安全的指针使用
- 关键路径上被忽略的错误

### HIGH（建议修复）
- 缺少带有上下文的错误包装
- 使用 Panic 而非返回错误
- 未传播上下文（Context）
- 无缓冲 channel 导致死锁
- 接口未满足的错误
- 缺少互斥锁保护

### MEDIUM（考虑修复）
- 非惯用代码模式
- 导出的标识符缺少 godoc 注释
- 低效的字符串拼接
- 切片未预分配
- 未使用表格驱动测试

## 运行的自动化检查

```bash
# 静态分析
go vet ./...

# 高级检查（如已安装）
staticcheck ./...
golangci-lint run

# 竞态检测
go build -race ./...

# 安全漏洞检查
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

## 审批标准

| 状态 | 条件 |
|------|------|
| PASS：批准 | 没有 CRITICAL 或 HIGH 级别的问题 |
| WARNING：警告 | 仅有 MEDIUM 级别的问题（谨慎合并） |
| FAIL：阻止 | 发现 CRITICAL 或 HIGH 级别的问题 |

## 与其他命令的集成

- 先使用 `/go-test` 确保测试通过
- 如果出现构建错误，使用 `/go-build`
- 在提交前使用 `/go-review`
- 对于非 Go 特定的问题，使用 `/code-review`

## 相关资源

- Agent：`agents/go-reviewer.md`
- Skills：`skills/golang-patterns/`、`skills/golang-testing/`
