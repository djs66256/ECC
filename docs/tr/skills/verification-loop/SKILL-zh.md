---
name: verification-loop
description: "Claude Code 会话的综合验证系统 (Comprehensive Verification System for Claude Code Sessions)"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Verification Loop 技能 (Verification Loop Skill)

Claude Code 会话的综合验证系统 (Comprehensive Verification System for Claude Code Sessions)。

## 何时使用 (Ne Zaman Kullanılır)

在以下情况调用本技能：
- 完成某个功能或重要代码变更之后
- 创建 PR 之前
- 想要确保质量关卡已通过时
- 重构 (Refactoring) 之后

## 验证阶段 (Doğrulama Fazları)

### 阶段 1：构建验证 (Build Doğrulaması)
```bash
# Projenin build olup olmadığını kontrol et
npm run build 2>&1 | tail -20
# VEYA
pnpm build 2>&1 | tail -20
```

如果构建失败，在继续之前请 STOP 并修复。

### 阶段 2：类型检查 (Tip Kontrolü)
```bash
# TypeScript projeleri
npx tsc --noEmit 2>&1 | head -30

# Python projeleri
pyright . 2>&1 | head -30
```

报告所有类型错误。在继续之前修复关键错误。

### 阶段 3：Lint 检查 (Lint Kontrolü)
```bash
# JavaScript/TypeScript
npm run lint 2>&1 | head -30

# Python
ruff check . 2>&1 | head -30
```

### 阶段 4：测试套件 (Test Paketi)
```bash
# Testleri coverage ile çalıştır
npm run test -- --coverage 2>&1 | tail -50

# Coverage eşiğini kontrol et
# Hedef: minimum %80
```

报告：
- 总测试数: X
- 通过: X
- 失败: X
- 覆盖率 (Coverage): %X

### 阶段 5：安全扫描 (Güvenlik Taraması)
```bash
# Secret'ları kontrol et
grep -rn "sk-" --include="*.ts" --include="*.js" . 2>/dev/null | head -10
grep -rn "api_key" --include="*.ts" --include="*.js" . 2>/dev/null | head -10

# console.log kontrol et
grep -rn "console.log" --include="*.ts" --include="*.tsx" src/ 2>/dev/null | head -10
```

### 阶段 6：Diff 审查 (Diff İncelemesi)
```bash
# Neyin değiştiğini göster
git diff --stat
git diff HEAD~1 --name-only
```

检查每个变更过的文件，关注：
- 非预期的更改
- 缺失的错误处理
- 潜在的边缘情况 (Edge Case)

## 输出格式 (Çıktı Formatı)

运行所有阶段后，生成一份验证报告：

```
DOĞRULAMA RAPORU
==================

Build:     [PASS/FAIL]
Tipler:    [PASS/FAIL] (X hata)
Lint:      [PASS/FAIL] (X uyarı)
Testler:   [PASS/FAIL] (X/Y geçti, %Z coverage)
Güvenlik:  [PASS/FAIL] (X sorun)
Diff:      [X dosya değişti]

Genel:     PR için [HAZIR/HAZIR DEĞİL]

Düzeltilmesi Gereken Sorunlar:
1. ...
2. ...
```

## 持续模式 (Sürekli Mod)

对于长时间会话，每 15 分钟或在重大变更之后运行验证：

```markdown
Mental kontrol noktası belirle:
- Her fonksiyonu tamamladıktan sonra
- Bir component'i bitirdikten sonra
- Sonraki göreve geçmeden önce

Çalıştır: /verify
```

## 与 Hook 的集成 (Hook'larla Entegrasyon)

本技能补充了 PostToolUse 钩子 (Hook)，但提供更深入的验证。
钩子能即时捕获问题；本技能提供全面的审查。
