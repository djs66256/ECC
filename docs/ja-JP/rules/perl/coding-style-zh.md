---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Perl 编码风格

> 此文件使用 [common/coding-style.md](../common/coding-style.md) 及 Perl 特定内容进行扩展。

## 标准

- 始终使用 `use v5.36`（启用 `strict`、`warnings`、`say`、子例程签名）
- 使用子例程签名 — 不要手动展开 `@_`
- 优先使用 `say` 而非带显式换行的 `print`

## 不可变性

- 对所有属性使用带有 `is => 'ro'` 的 **Moo** 和 **Types::Standard**
- 不要直接使用 blessed 哈希引用 — 始终使用 Moo/Moose 访问器
- **OO 覆盖说明**: 带有 `builder` 或 `default` 的 Moo 的 `has` 属性允许作为计算后的只读值

## 格式

使用 **perltidy** 并采用以下设置:

```
-i=4    # 4 空格缩进
-l=100  # 100 字符行长
-ce     # cuddled else
-bar    # 左花括号始终右对齐
```

## 代码检查

使用 **perlcritic**，主题为 `core`、`pbp`、`security`，严重级别为 3。

```bash
perlcritic --severity 3 --theme 'core || pbp || security' lib/
```

## 参考

技能: 请参阅 `perl-patterns` 以了解全面的现代 Perl 惯用法和最佳实践。
