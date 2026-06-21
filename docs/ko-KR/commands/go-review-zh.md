---
description: 对 Go 代码的全面审查，涵盖惯用模式、并发安全性、错误处理和安全性。调用 go-reviewer 智能体 (agent)。
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go 代码审查

此命令调用 **go-reviewer** 智能体 (agent) 来执行针对 Go 语言的全面代码审查。

## 此命令的功能

1. **识别 Go 变更**：通过 `git diff` 查找修改过的 `.go` 文件
2. **执行静态分析**：运行 `go vet`、`staticcheck`、`golangci-lint`
3. **安全扫描**：检查 SQL 注入、命令注入、竞态条件 (race condition)
4. **并发审查**：分析协程安全性 (goroutine safety)、通道使用 (channel usage)、互斥锁模式 (mutex patterns)
5. **惯用 Go 检查**：验证是否符合 Go 约定和最佳实践
6. **生成报告**：按严重程度对问题进行分类

## 使用时机

在以下情况应使用 `/go-review`：
- 编写或修改 Go 代码之后
- 提交 Go 变更之前
- 审查包含 Go 代码的 PR 时
- 刚接触新的 Go 代码库时
- 学习惯用 Go 模式时

## 审查类别

### CRITICAL（必须修复）
- SQL/命令注入漏洞
- 无同步机制的竞态条件 (race condition)
- 协程泄漏 (goroutine leak)
- 硬编码的凭据
- unsafe 指针使用
- 核心路径上忽略错误

### HIGH（建议修复）
- 缺少带上下文 (context) 的错误包装
- 使用 panic 而非返回错误
- 缺少上下文 (context) 传播
- 导致死锁的无缓冲通道 (channel)
- 接口未满足的错误
- 缺少互斥锁 (mutex) 保护

### MEDIUM（可考虑）
- 非惯用的代码模式
- 公开项缺少 godoc 注释
- 低效的字符串拼接
- 未预先分配切片 (slice)
- 未使用表格驱动测试

## 执行的自动检查

```bash
# 静态分析
go vet ./...

# 高级检查（如已安装）
staticcheck ./...
golangci-lint run

# 竞态检测
go build -race ./...

# 安全漏洞扫描
govulncheck ./...
```

## 使用示例

````text
User: /go-review

Agent:
# Go 代码审查报告

## 已审查的文件
- internal/handler/user.go（已修改）
- internal/service/auth.go（已修改）

## 静态分析结果
✓ go vet：无问题
✓ staticcheck：无问题

## 发现的问题

[CRITICAL] 竞态条件
文件：internal/service/auth.go:45
问题：在无同步机制的情况下访问共享映射
```go
var cache = map[string]*Session{}  // 并发访问！

func GetSession(id string) *Session {
    return cache[id]  // 竞态条件
}
```
修复方案：使用 sync.RWMutex 或 sync.Map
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
文件：internal/handler/user.go:28
问题：返回错误时未附带上下文
```go
return err  // 缺少上下文
```
修复方案：附带上下文进行包装
```go
return fmt.Errorf("get user %s: %w", userID, err)
```

## 总结
- CRITICAL：1
- HIGH：1
- MEDIUM：0

建议：FAIL — 在 CRITICAL 问题修复之前阻止合并
````

## 审批标准

| 状态 | 条件 |
|------|------|
| PASS：批准 | 无 CRITICAL 或 HIGH 问题 |
| WARNING：警告 | 仅存在 MEDIUM 问题（谨慎合并） |
| FAIL：阻止 | 发现 CRITICAL 或 HIGH 问题 |

## 与其他命令的联动

- 先使用 `/go-test` 确认测试通过
- 使用 `/go-build` 修复构建错误
- 在提交前使用 `/go-review`
- 使用 `/code-review` 审查 Go 之外的一般性问题

## 相关资源

- 智能体 (agent)：`agents/go-reviewer.md`
- 技能 (skill)：`skills/golang-patterns/`、`skills/golang-testing/`
