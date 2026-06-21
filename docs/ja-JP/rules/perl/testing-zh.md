---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: testing.md
translated_at: 2026-06-21
---
# Perl 测试

> 本文件在 [common/testing.md](../common/testing.md) 的基础上扩展了 Perl 特有的内容。

## 框架

新项目应使用 **Test2::V0**（而非 Test::More）：

```perl
use Test2::V0;

is($result, 42, 'answer is correct');

done_testing;
```

## 运行器

```bash
prove -l t/              # 将 lib/ 添加到 @INC
prove -lr -j8 t/         # 递归、8 个并行任务
```

请始终使用 `-l`，以确保 `lib/` 被包含在 `@INC` 中。

## 覆盖率

使用 **Devel::Cover** — 目标为 80% 以上：

```bash
cover -test
```

## 模拟

- **Test::MockModule** — 模拟现有模块的方法
- **Test::MockObject** — 从零创建测试替身

## 注意事项

- 测试文件始终以 `done_testing` 结尾
- 使用 `prove` 时不要忘记 `-l` 标志

## 参考

请查看技能 `perl-testing`，了解使用 Test2::V0、prove 和 Devel::Cover 进行详细 Perl TDD 模式。 
