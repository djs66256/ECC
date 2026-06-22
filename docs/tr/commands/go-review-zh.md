---
description: 全面的 Go 代码审查 (Code Review)，涵盖惯用模式 (Idiomatic Patterns)、并发安全 (Concurrency Safety)、错误处理 (Error Management) 和安全性 (Security)。调用 go-reviewer agent。
translated_from: go-review.md
translated_at: 2026-06-22
---

# Go 代码审查 (Go Code Review)

此命令调用 **go-reviewer** agent，对 Go 代码进行全面的审查。

## 此命令的功能

1. **识别 Go 更改 (Identify Go Changes)**：通过 `git diff` 查找已修改的 `.go` 文件
2. **运行静态分析 (Run Static Analysis)**：执行 `go vet`、`staticcheck` 和 `golangci-lint`
3. **安全扫描 (Security Scan)**：检查 SQL 注入 (SQL injection)、命令注入 (command injection)、竞态条件 (race condition)
4. **并发审查 (Concurrency Review)**：分析 Goroutine 安全性、channel 使用、mutex 模式
5. **惯用 Go 检查 (Idiomatic Go Check)**：验证代码是否符合 Go 规范和最佳实践
6. **生成报告 (Generate Report)**：按严重程度对问题进行分类

## 何时使用

在以下情况下使用 `/go-review` 命令：
- 编写或修改 Go 代码后
- 提交 Go 更改之前
- 审查包含 Go 代码的 Pull Request 时
- 适应新的 Go 代码库时
- 学习惯用 Go 模式 (Idiomatic Go Patterns) 时

## 审查类别 (Review Categories)

### 严重 (CRITICAL) — 必须修复
- SQL/命令注入漏洞
- 无同步的竞态条件
- Goroutine 泄漏
- 硬编码凭据
- 不安全的指针使用
- 关键路径中忽略的错误

### 高 (HIGH) — 必须修复
- 缺少带上下文的错误包装
- 使用 panic 而非返回错误
- Context 未传播
- 导致死锁的无缓冲 channel
- 接口未实现错误
- 缺少 mutex 保护

### 中 (MEDIUM) — 建议考虑
- 非惯用代码模式
- 导出元素缺少 godoc 注释
- 低效的字符串拼接
- 未预分配容量的 slice
- 未使用表格驱动测试 (Table-driven Tests)

## 运行的自动检查 (Automated Checks Run)

```bash
# Static analiz
go vet ./...

# Gelişmiş kontroller (kuruluysa)
staticcheck ./...
golangci-lint run

# Race tespiti
go build -race ./...

# Güvenlik açıklıkları
govulncheck ./...
```

## 使用示例 (Usage Example)

```text
Kullanıcı: /go-review

Agent:
# Go Kod İnceleme Raporu

## İncelenen Dosyalar
- internal/handler/user.go (değiştirildi)
- internal/service/auth.go (değiştirildi)

## Static Analiz Sonuçları
✓ go vet: Sorun yok
✓ staticcheck: Sorun yok

## Bulunan Sorunlar

[KRİTİK] Race Condition
Dosya: internal/service/auth.go:45
Sorun: Paylaşılan map senkronizasyon olmadan erişiliyor
```go
var cache = map[string]*Session{}  // Eşzamanlı erişim!

func GetSession(id string) *Session {
    return cache[id]  // Race condition
}
```
Düzeltme: sync.RWMutex veya sync.Map kullan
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

[YÜKSEK] Eksik Hata Bağlamı
Dosya: internal/handler/user.go:28
Sorun: Hata bağlam olmadan döndürülüyor
```go
return err  // Bağlam yok
```
Düzeltme: Bağlamla sarmala
```go
return fmt.Errorf("get user %s: %w", userID, err)
```

## Özet
- KRİTİK: 1
- YÜKSEK: 1
- ORTA: 0

Öneri: FAIL: KRİTİK sorun düzeltilene kadar merge'i engelle
```

## 批准标准 (Approval Criteria)

| 状态 | 条件 |
|--------|-----------|
| PASS: 批准 | 无严重或高等级问题 |
| WARNING: 警告 | 仅有中等问题（谨慎合并） |
| FAIL: 阻止 | 发现严重或高等级问题 |

## 与其他命令的集成 (Integration with Other Commands)

- 先使用 `/go-test` 确保测试通过
- 如果出现构建错误，使用 `/go-build`
- 提交前使用 `/go-review`
- 对于非 Go 特定的问题，使用 `/code-review`

## 相关资源 (Related)

- Agent: `agents/go-reviewer.md`
- Skills: `skills/golang-patterns/`, `skills/golang-testing/`
