---
paths:
  - "**/*.php"
  - "**/composer.json"
  - "**/phpstan.neon"
  - "**/phpstan.neon.dist"
  - "**/psalm.xml"
translated_from: hooks.md
translated_at: 2026-06-22
---
# PHP 钩子 (PHP Hooks)

> 本文是对 [common/hooks.md](../common/hooks.md) 的扩展，包含 PHP 专属内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **Pint / PHP-CS-Fixer**：自动格式化已编辑的 `.php` 文件。
- **PHPStan / Psalm**：在类型化代码库中对 PHP 编辑后运行静态分析。
- **PHPUnit / Pest**：当编辑影响行为时，对受影响的文件或模块运行有针对性的测试。

## 警告

- 对编辑后文件中遗留的 `var_dump`、`dd`、`dump` 或 `die()` 发出警告。
- 对编辑后的 PHP 文件中添加裸 SQL 或禁用 CSRF/会话保护的行为发出警告。
