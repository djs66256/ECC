---
description: "TypeScript 测试规则，扩展通用规则"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
translated_from: typescript-testing.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 测试

> 本文件扩展了通用测试规则，增加了 TypeScript/JavaScript 相关的内容。

## E2E 测试

对关键用户流程，使用 **Playwright** 作为 E2E 测试框架。

## 代理支持

- **e2e-runner** —— Playwright E2E 测试专家代理
