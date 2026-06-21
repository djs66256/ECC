---
paths:
  - "**/*.php"
  - "**/composer.json"
  - "**/phpstan.neon"
  - "**/phpstan.neon.dist"
  - "**/psalm.xml"
translated_from: hooks.md
translated_at: 2026-06-21
---
# PHP 钩子

> 此文件以 PHP 特定内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **Pint / PHP-CS-Fixer**：自动格式化已编辑的 `.php` 文件。
- **PHPStan / Psalm**：在类型化代码库中，在 PHP 编辑后执行静态分析。
- **PHPUnit / Pest**：在编辑影响行为时，运行目标文件或模块的测试。

## 警告

- 警告已编辑文件中遗留的 `var_dump`、`dd`、`dump`、`die()`。
- 在已编辑的 PHP 文件添加了原始 SQL 或禁用了 CSRF/会话保护时发出警告。
