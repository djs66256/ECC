---
name: verification-loop
description: "Claude Code 会话的完整验证系统。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 验证循环技能 (Verification Loop Skill)

Claude Code 会话的完整验证系统。

## 何时使用 (When to Use)

调用此技能：
- 在完成一个功能或重大代码变更后
- 在创建 PR 前
- 当想要确保质量关卡全部通过时
- 在重构后

## 验证阶段 (Verification Phases)

### 阶段 1：构建验证 (Phase 1: Build Verification)
```bash
# Verificar si el proyecto compila
npm run build 2>&1 | tail -20
# O
pnpm build 2>&1 | tail -20
```

如果构建失败，**停止**并在继续前修复。

### 阶段 2：类型验证 (Phase 2: Type Checking)
```bash
# Proyectos TypeScript
npx tsc --noEmit 2>&1 | head -30

# Proyectos Python
pyright . 2>&1 | head -30
```

报告所有类型错误。在继续前修复关键错误。

### 阶段 3：Lint 验证 (Phase 3: Lint Verification)
```bash
# JavaScript/TypeScript
npm run lint 2>&1 | head -30

# Python
ruff check . 2>&1 | head -30
```

### 阶段 4：测试套件 (Phase 4: Test Suite)
```bash
# Ejecutar pruebas con cobertura
npm run test -- --coverage 2>&1 | tail -50

# Verificar umbral de cobertura
# Objetivo: mínimo 80%
```

报告：
- 总测试数：X
- 通过：X
- 失败：X
- 覆盖率：X%

### 阶段 5：安全扫描 (Phase 5: Security Scan)
```bash
# Verificar secretos
grep -rn "sk-" --include="*.ts" --include="*.js" . 2>/dev/null | head -10
grep -rn "api_key" --include="*.ts" --include="*.js" . 2>/dev/null | head -10

# Verificar console.log
grep -rn "console.log" --include="*.ts" --include="*.tsx" src/ 2>/dev/null | head -10
```

### 阶段 6：Diff 审查 (Phase 6: Diff Review)
```bash
# Mostrar qué cambió
git diff --stat
git diff HEAD~1 --name-only
```

审查每个修改过的文件，检查：
- 非预期的变更
- 缺失的错误处理
- 潜在的边界情况

## 输出格式 (Output Format)

执行完所有阶段后，生成一份验证报告：

```
REPORTE DE VERIFICACIÓN
=======================

Build:      [PASS/FAIL]
Tipos:      [PASS/FAIL] (X errores)
Lint:       [PASS/FAIL] (X advertencias)
Pruebas:    [PASS/FAIL] (X/Y pasadas, Z% cobertura)
Seguridad:  [PASS/FAIL] (X problemas)
Diff:       [X archivos modificados]

General:    [LISTO/NO LISTO] para PR

Problemas a Corregir:
1. ...
2. ...
```

## 持续模式 (Continuous Mode)

对于长时间会话，每 15 分钟或在重大变更后执行验证：

```markdown
Establecer un checkpoint mental:
- Después de completar cada función
- Después de terminar un componente
- Antes de pasar a la siguiente tarea

Ejecutar: /verify
```

## 与 Hooks 集成 (Integration with Hooks)

此技能补充了 PostToolUse hooks，但提供更深入的验证。
Hooks 可立即检测问题；此技能提供完整的全面审查。
