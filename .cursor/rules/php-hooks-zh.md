---
description: "扩展通用规则的 PHP 钩子"
globs: ["**/*.php", "**/composer.json", "**/phpstan.neon", "**/phpstan.neon.dist", "**/psalm.xml"]
alwaysApply: false
translated_from: php-hooks.md
translated_at: 2026-06-21
---
# PHP 钩子 (PHP Hooks)

> 此文件使用 PHP 特定内容扩展了通用钩子规则。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **Pint / PHP-CS-Fixer**：自动格式化已编辑的 `.php` 文件。
- **PHPStan / Psalm**：在类型化代码库中编辑 PHP 后运行静态分析。
- **PHPUnit / Pest**：当编辑影响行为时，对关联文件或模块运行针对性测试。

## 警告 (Warnings)

- 警告编辑后的文件中遗留的 `var_dump`、`dd`、`dump` 或 `die()`。
- 警告编辑后的 PHP 文件添加了原始 SQL 或禁用了 CSRF/会话保护。
