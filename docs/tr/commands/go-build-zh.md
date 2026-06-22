---
description: 逐步修复 Go build 错误、go vet 警告和 linter 问题。调用 go-build-resolver agent 进行最小化、精准修复。
translated_from: go-build.md
translated_at: 2026-06-22
---

# Go 构建与修复 (Go Build and Fix)

此命令调用 **go-build-resolver** agent，以最小化修改逐步修复 Go build 错误。

## 此命令的功能

1. **运行诊断 (Diagnostics)**：执行 `go build`、`go vet`、`staticcheck`
2. **解析错误**：按文件分组并按严重程度排序
3. **逐步修复**：一次修复一个错误
4. **验证每次修复**：每次更改后重新运行构建
5. **报告摘要**：显示已修复内容和剩余问题

## 何时使用

在以下情况下使用 `/go-build` 命令：
- `go build ./...` 因错误失败时
- `go vet ./...` 报告问题时
- `golangci-lint run` 显示警告时
- 模块依赖关系损坏时
- 拉取破坏构建的更改后

## 执行的诊断命令

```bash
# Birincil build kontrolü
go build ./...

# Static analiz
go vet ./...

# Genişletilmiş linting (mevcutsa)
staticcheck ./...
golangci-lint run

# Modül sorunları
go mod verify
go mod tidy -v
```

## 示例会话

```text
Kullanıcı: /go-build

Agent:
# Go Build Çözümü

## İlk Diagnostics

```bash
$ go build ./...
internal/service/user.go:25:15: undefined: UserRepository
internal/handler/api.go:42:9: cannot use x (type string) as type int
internal/handler/api.go:58:2: missing return at end of function
```

Bulunan hatalar: 3

## Düzeltme 1: Tanımsız Tanımlayıcı

Dosya: internal/service/user.go:25
Hata: undefined: UserRepository
Neden: Eksik import

```go
// Import eklendi
import "project/internal/repository"

// Değiştirildi
var repo UserRepository
// Şuna
var repo repository.UserRepository
```

```bash
$ go build ./...
# 2 hata kaldı
```

## Düzeltme 2: Tip Uyuşmazlığı

Dosya: internal/handler/api.go:42
Hata: cannot use x (type string) as type int

```go
// Değiştirildi
count := params.Get("count")
// Şuna
countStr := params.Get("count")
count, _ := strconv.Atoi(countStr)
```

```bash
$ go build ./...
# 1 hata kaldı
```

## Düzeltme 3: Eksik Return

Dosya: internal/handler/api.go:58
Hata: missing return at end of function

```go
func GetUser(id string) (*User, error) {
    if id == "" {
        return nil, ErrInvalidID
    }
    user := findUser(id)
    // Eksik return eklendi
    return user, nil
}
```

```bash
$ go build ./...
# Build başarılı!
```

## Son Doğrulama

```bash
$ go vet ./...
# Sorun yok

$ go test ./...
ok      project/internal/service   0.015s
ok      project/internal/handler   0.023s
```

## Özet

| Metrik | Sayı |
|--------|-------|
| Düzeltilen build hataları | 3 |
| Düzeltilen vet uyarıları | 0 |
| Değiştirilen dosyalar | 2 |
| Kalan sorunlar | 0 |

Build Durumu: PASS: BAŞARILI
```

## 常见修复的错误类型

| 错误 | 典型修复 |
|-------|-------------|
| `undefined: X` | 添加 import 或修复拼写错误 |
| `cannot use X as Y` | 修复类型转换或赋值 |
| `missing return` | 添加 return 语句 |
| `X does not implement Y` | 添加缺失的方法 |
| `import cycle` | 重新组织包结构 |
| `declared but not used` | 移除或使用该变量 |
| `cannot find package` | 执行 `go get` 或 `go mod tidy` |

## 修复策略

1. **优先修复 build 错误** - 代码必须能够编译通过
2. **其次修复 vet 警告** - 修复可疑的结构
3. **最后修复 lint 警告** - 处理代码风格和最佳实践
4. **一次只修复一个** - 验证每次更改
5. **最小化修改** - 只修复，不重构

## 停止条件

Agent 在以下情况下停止并报告：
- 同一错误经过 3 次尝试仍未解决
- 修复导致更多错误
- 需要架构变更
- 缺少外部依赖

## 相关命令

- `/go-test` - 构建成功后运行测试
- `/go-review` - 审查代码质量
- `/verify` - 完整验证循环

## 相关资源

- Agent: `agents/go-build-resolver.md`
- Skill: `skills/golang-patterns/`
