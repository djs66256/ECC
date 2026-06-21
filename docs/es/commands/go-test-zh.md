---
description: 强化 Go 的 TDD 工作流程。先编写表格驱动（table-driven）测试，再实现代码。使用 go test -cover 验证 80%+ 的测试覆盖率。
translated_from: go-test.md
translated_at: 2026-06-21
---

# Go TDD 命令

此命令使用 Go 惯用的测试模式，强化 Go 代码的测试驱动开发方法。

## 此命令的功能

1. **定义类型/接口**：先搭建函数签名的脚手架
2. **编写表格驱动测试**：创建详尽的测试用例（红色——RED）
3. **运行测试**：验证测试因正确原因而失败
4. **实现代码**：编写可通过测试的最简代码（绿色——GREEN）
5. **重构**：在保持测试通过的前提下改进代码
6. **验证覆盖率**：确保 80%+ 的覆盖率

## 何时使用

在以下情况下使用 `/go-test`：
- 实现新的 Go 函数
- 为现有代码添加测试覆盖
- 修复 Bug（先编写会失败的测试）
- 构建关键业务逻辑
- 学习 Go 的 TDD 工作流程

## TDD 周期

```
ROJO     → Escribir prueba table-driven que falla
VERDE    → Implementar código mínimo para que pase
REFACTOR → Mejorar código, las pruebas se mantienen en verde
REPETIR  → Siguiente caso de prueba
```

## 会话示例

```
Usuario: /go-test Necesito una función para validar direcciones de email

Agente:
# Sesión TDD: Validador de Email

## Paso 1: Definir Interfaz

// validator/email.go
package validator

// ValidateEmail verifica si el string dado es una dirección de email válida.
// Retorna nil si es válido, error describiendo el problema de lo contrario.
func ValidateEmail(email string) error {
    panic("not implemented")
}

## Paso 2: Escribir Pruebas Table-Driven (ROJO)

// validator/email_test.go
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        // Emails válidos
        {"email simple", "user@example.com", false},
        {"con subdominio", "user@mail.example.com", false},
        // Emails inválidos
        {"string vacío", "", true},
        {"sin arroba", "userexample.com", true},
        {"sin dominio", "user@", true},
    }
    // ...
}

## Paso 3: Ejecutar Pruebas - Verificar FALLO

$ go test ./validator/...
FAIL (panic: not implemented)
✓ Las pruebas fallan como se esperaba.

## Paso 4: Implementar Código Mínimo (VERDE)

var emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)

func ValidateEmail(email string) error {
    if email == "" {
        return ErrEmailEmpty
    }
    if !emailRegex.MatchString(email) {
        return ErrEmailInvalid
    }
    return nil
}

## Paso 5: Ejecutar Pruebas - Verificar PASAN

$ go test ./validator/...
PASS ✓ Todas las pruebas pasando!

## Paso 6: Verificar Cobertura

$ go test -cover ./validator/...
coverage: 100.0% of statements
```

## 测试模式

### 表格驱动测试（Table-Driven Tests）
```go
tests := []struct {
    name     string
    input    InputType
    want     OutputType
    wantErr  bool
}{
    {"caso 1", input1, want1, false},
    {"caso 2", input2, want2, true},
}

for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        got, err := Function(tt.input)
        // afirmaciones
    })
}
```

### 并行测试（Parallel Tests）
```go
for _, tt := range tests {
    tt := tt // Capturar
    t.Run(tt.name, func(t *testing.T) {
        t.Parallel()
        // cuerpo de prueba
    })
}
```

## 覆盖率命令

```bash
# Cobertura básica
go test -cover ./...

# Perfil de cobertura
go test -coverprofile=coverage.out ./...

# Ver en navegador
go tool cover -html=coverage.out

# Cobertura por función
go tool cover -func=coverage.out

# Con detección de condiciones de carrera
go test -race -cover ./...
```

## 覆盖率目标

| 代码类型 | 目标 |
|---------|------|
| 关键业务逻辑 | 100% |
| 公共 API | 90%+ |
| 通用代码 | 80%+ |
| 生成的代码 | 排除 |

## TDD 最佳实践

**要做：**
- 在任何实现之前，先编写测试
- 每次变更后运行测试
- 使用表格驱动测试实现全面覆盖
- 测试行为，而非实现细节
- 包含边界情况（空值、nil、最大值）

**不要做：**
- 在编写测试之前编写实现
- 跳过红色（RED）阶段
- 直接测试私有函数
- 在测试中使用 `time.Sleep`
- 忽略不稳定的测试

## 相关命令

- `/go-build` - 修复构建错误
- `/go-review` - 实现后审查代码

## 相关资源

- Skill: `skills/golang-testing/`
- Skill: `skills/tdd-workflow/`
