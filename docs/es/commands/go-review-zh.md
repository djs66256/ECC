---
description: 完整的 Go 代码审查，涵盖惯用模式、并发安全性、错误处理和安全。调用 go-reviewer agent。
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go 代码审查

该命令调用 **go-reviewer** agent 进行完整且专业的 Go 代码审查。

## 此命令的功能

1. **识别 Go 变更**：通过 `git diff` 查找已修改的 `.go` 文件
2. **执行静态分析**：运行 `go vet`、`staticcheck` 和 `golangci-lint`
3. **安全扫描**：检查 SQL 注入、命令注入、竞态条件
4. **并发审查**：分析 goroutine 安全性、channel 使用、mutex 模式
5. **惯用 Go 验证**：验证代码是否符合 Go 的约定和最佳实践
6. **生成报告**：按严重程度对问题进行分类

## 何时使用

在以下情况下使用 `/go-review`：

- 编写或修改 Go 代码之后
- 在提交 Go 代码变更之前
- 审查包含 Go 代码的 Pull Request 时
- 接手新的 Go 代码库时
- 学习 Go 惯用模式时

## 审查分类

### 严重 (必须修复)
- SQL/命令注入漏洞
- 未同步的竞态条件
- Goroutine 泄漏
- 硬编码凭据
- 使用不安全指针
- 关键路径中忽略的错误

### 高 (应当修复)
- 无 context 的错误处理
- 使用 panic 而非返回错误
- Context 未传播
- 无缓冲 channel 导致死锁
- 接口未实现错误
- 缺少 mutex 保护

### 中 (可考虑修复)
- 非惯用代码模式
- 导出项缺少 godoc 注释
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

# 竞态条件检测
go build -race ./...

# 安全漏洞
govulncheck ./...
```

## 使用示例

```text
Usuario: /go-review

Agente:
# Reporte de Revisión de Código Go

## Archivos Revisados
- internal/handler/user.go (modificado)
- internal/service/auth.go (modificado)

## Resultados del Análisis Estático
✓ go vet: Sin problemas
✓ staticcheck: Sin problemas

## Problemas Encontrados

[CRÍTICO] Condición de Carrera
Archivo: internal/service/auth.go:45
Problema: Mapa compartido accedido sin sincronización
Fix: Usar sync.RWMutex o sync.Map

[ALTO] Context de Error Faltante
Archivo: internal/handler/user.go:28
Problema: Error retornado sin context
Fix: Envolver con context
return fmt.Errorf("get user %s: %w", userID, err)

## Resumen
- CRÍTICO: 1
- ALTO: 1
- MEDIO: 0

Recomendación: FALLAR: Bloquear merge hasta que se corrija el problema CRÍTICO
```

## 批准标准

| 状态 | 条件 |
|--------|-----------|
| 通过：批准 | 无严重或高优先级问题 |
| 警告 | 仅存在中优先级问题（谨慎合并） |
| 失败：阻止 | 存在严重或高优先级问题 |

## 与其他命令的集成

- 首先使用 `/go-test` 确保测试通过
- 如果出现构建错误，使用 `/go-build`
- 在提交前使用 `/go-review`
- 对于非特定于 Go 的问题，使用 `/code-review`

## 相关资源

- Agent：`agents/go-reviewer.md`
- Skill：`skills/golang-patterns/`、`skills/golang-testing/`
