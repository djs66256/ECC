---
description: Go TDD 工作流，包含表格驱动测试
agent: everything-claude-code:tdd-guide
subtask: true
translated_from: go-test.md
translated_at: 2026-06-21
---

# Go 测试命令

使用 Go TDD 方法实现：$ARGUMENTS

## 你的任务

使用 Go 惯用方式应用测试驱动开发：

1. **定义类型** - 接口和结构体
2. **编写表格驱动测试** - 全面覆盖
3. **实现最小化代码** - 通过测试
4. **基准测试** - 验证性能

## Go 的 TDD 周期

### 步骤 1：定义接口
```go
type Calculator interface {
    Calculate(input Input) (Output, error)
}

type Input struct {
    // fields
}

type Output struct {
    // fields
}
```

### 步骤 2：表格驱动测试
```go
func TestCalculate(t *testing.T) {
    tests := []struct {
        name    string
        input   Input
        want    Output
        wantErr bool
    }{
        {
            name:  "valid input",
            input: Input{...},
            want:  Output{...},
        },
        {
            name:    "invalid input",
            input:   Input{...},
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Calculate(tt.input)
            if (err != nil) != tt.wantErr {
                t.Errorf("Calculate() error = %v, wantErr %v", err, tt.wantErr)
                return
            }
            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("Calculate() = %v, want %v", got, tt.want)
            }
        })
    }
}
```

### 步骤 3：运行测试（RED）
```bash
go test -v ./...
```

### 步骤 4：实现（GREEN）
```go
func Calculate(input Input) (Output, error) {
    // Minimal implementation
}
```

### 步骤 5：基准测试
```go
func BenchmarkCalculate(b *testing.B) {
    input := Input{...}
    for i := 0; i < b.N; i++ {
        Calculate(input)
    }
}
```

## Go 测试命令

```bash
# Run all tests
go test ./...

# Run with verbose output
go test -v ./...

# Run with coverage
go test -cover ./...

# Run with race detector
go test -race ./...

# Run benchmarks
go test -bench=. ./...

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

## 测试文件组织

```
package/
├── calculator.go       # Implementation
├── calculator_test.go  # Tests
├── testdata/           # Test fixtures
│   └── input.json
└── mock_test.go        # Mock implementations
```

---

**提示**：使用 `testify/assert` 进行更简洁的断言，或为简单起见使用标准库。
