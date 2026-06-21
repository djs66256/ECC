---
description: 增量修复 Go 构建错误、go vet 警告和 linter 问题。调用 go-build-resolver agent 进行最小化、精准修复。
translated_from: go-build.md
translated_at: 2026-06-21
---

# Go 构建与修复 (Go Build and Fix)

该命令调用 **go-build-resolver** agent 以最小化变更增量修复 Go 构建错误。

## 本命令的功能

1. **运行诊断**：执行 `go build`、`go vet`、`staticcheck`
2. **解析错误**：按文件分组并按严重程度排序
3. **增量修复**：一次只处理一个错误
4. **逐一验证**：每次变更后重新运行构建
5. **报告摘要**：显示已修复内容和剩余问题

## 何时使用

在以下情况下使用 `/go-build`：
- `go build ./...` 执行失败并报错
- `go vet ./...` 报告问题
- `golangci-lint run` 显示警告
- 模块依赖关系已损坏
- 拉取变更后导致构建失败

## 执行的诊断命令

```bash
# 主要构建检查
go build ./...

# 静态分析
go vet ./...

# 扩展 lint（如果可用）
staticcheck ./...
golangci-lint run

# 模块问题
go mod verify
go mod tidy -v
```

## 示例会话

```text
用户：/go-build

Agent：
# Go 构建解析 (Go Build Resolution)

## 初始诊断

```bash
$ go build ./...
internal/service/user.go:25:15: undefined: UserRepository
internal/handler/api.go:42:9: cannot use x (type string) as type int
internal/handler/api.go:58:2: missing return at end of function
```

发现错误数：3

## 修复 1：未定义的标识符

文件：internal/service/user.go:25
错误：undefined: UserRepository
原因：缺少 import

```go
// 添加了 import
import "project/internal/repository"

// 修改前
var repo UserRepository
// 修改后
var repo repository.UserRepository
```

```bash
$ go build ./...
# 剩余 2 个错误
```

## 修复 2：类型不匹配

文件：internal/handler/api.go:42
错误：cannot use x (type string) as type int

```go
// 修改前
count := params.Get("count")
// 修改后
countStr := params.Get("count")
count, _ := strconv.Atoi(countStr)
```

```bash
$ go build ./...
# 剩余 1 个错误
```

## 修复 3：缺少返回值

文件：internal/handler/api.go:58
错误：missing return at end of function

```go
func GetUser(id string) (*User, error) {
    if id == "" {
        return nil, ErrInvalidID
    }
    user := findUser(id)
    // 添加了缺失的 return 语句
    return user, nil
}
```

```bash
$ go build ./...
# 构建成功！
```

## 最终验证

```bash
$ go vet ./...
# 无问题

$ go test ./...
ok      project/internal/service   0.015s
ok      project/internal/handler   0.023s
```

## 摘要

| 指标 | 数量 |
|------|------|
| 构建错误已修复 | 3 个 |
| Vet 警告已修复 | 0 个 |
| 已修改文件 | 2 个 |
| 剩余问题 | 0 个 |

构建状态：PASS: SUCCESS
```

## 常见错误修复

| 错误 | 典型修复 |
|------|----------|
| `undefined: X` | 添加 import 或修正拼写 |
| `cannot use X as Y` | 类型转换或修正赋值 |
| `missing return` | 添加 return 语句 |
| `X does not implement Y` | 添加缺失的方法 |
| `import cycle` | 重构包结构 |
| `declared but not used` | 移除或使用变量 |
| `cannot find package` | 执行 `go get` 或 `go mod tidy` |

## 修复策略

1. **首先修复构建错误** — 代码必须能编译
2. **其次修复 vet 警告** — 修正可疑的构造
3. **再次修复 lint 警告** — 风格和最佳实践
4. **一次只修复一个** — 验证每次变更
5. **最小化变更** — 只修复，不重构

## 停止条件

在以下情况下，agent 将停止并报告：
- 同一条错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构层面的变更
- 缺少外部依赖

## 相关命令

- `/go-test` — 构建成功后运行测试
- `/go-review` — 审查代码质量
- `verification-loop` skill — 完整的验证循环

## 相关资源

- Agent：`agents/go-build-resolver.md`
- Skill：`skills/golang-patterns/`
