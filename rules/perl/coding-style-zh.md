---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Perl 编码风格

> 本文件是对 [common/coding-style.md](../common/coding-style.md) 的 Perl 专属内容扩展。

## 标准

- 始终使用 `use v5.36`（启用 `strict`、`warnings`、`say`、子例程签名）
- 使用子例程签名——绝不手动解包 `@_`
- 优先使用 `say` 而非带显式换行的 `print`

## 不可变性

- 对所有属性使用 **Moo** 配合 `is => 'ro'` 和 `Types::Standard`
- 绝不直接使用 blessed 哈希引用——始终使用 Moo/Moose 访问器
- **OO 重写说明**：带有 `builder` 或 `default` 的 Moo `has` 属性可接受用于计算型只读值

## 格式化

使用 **perltidy** 并配以下列设置：

```
-i=4    # 4 空格缩进
-l=100  # 100 字符行宽
-ce     # 紧凑的 else
-bar    # 左花括号始终右对齐
```

## 代码检查

使用 **perlcritic**，严重级别为 3，主题为：`core`、`pbp`、`security`。

```bash
perlcritic --severity 3 --theme 'core || pbp || security' lib/
```

## 参考

查看 skill：`perl-patterns` 以获取全面的现代 Perl 惯用法和最佳实践。
