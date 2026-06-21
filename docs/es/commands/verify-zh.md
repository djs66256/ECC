# Verify 命令

对代码库当前状态执行全面验证。

## 操作说明

严格按照以下顺序执行验证：

1. **构建验证**
   - 执行此项目的构建命令
   - 如果失败，报告错误并停止

2. **类型检查**
   - 运行 TypeScript/类型检查器
   - 报告所有错误（文件:行号）

3. **代码检查**
   - 运行 linter
   - 报告警告和错误

4. **测试套件**
   - 运行所有测试
   - 报告通过/失败数量
   - 报告覆盖率百分比

5. **console.log 审计**
   - 在源文件中搜索 console.log
   - 报告位置信息

6. **Git 状态**
   - 显示未提交的更改
   - 显示自上次提交以来修改的文件

## 输出

生成摘要验证报告：

```
VERIFICACIÓN: [PASÓ/FALLÓ]

Build:    [OK/FALLÓ]
Tipos:    [OK/X errores]
Lint:     [OK/X problemas]
Pruebas:  [X/Y pasaron, Z% cobertura]
Secretos: [OK/X encontrados]
Logs:     [OK/X console.log]

Listo para PR: [SÍ/NO]
```

如果存在任何关键问题，列出它们并附上修正建议。

## 参数

$ARGUMENTS 可以是：
- `quick` - 仅构建 + 类型检查
- `full` - 所有验证（默认）
- `pre-commit` - 与提交相关的验证
- `pre-pr` - 安全扫描加全面验证
