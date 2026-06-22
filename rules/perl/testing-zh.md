---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: testing.md
translated_at: 2026-06-22
---

# Perl 测试

> 本文档使用 Perl 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

新项目请使用 **Test2::V0**（而非 Test::More）：

```perl
use Test2::V0;

is($result, 42, 'answer is correct');

done_testing;
```

## 运行器

```bash
prove -l t/              # adds lib/ to @INC
prove -lr -j8 t/         # recursive, 8 parallel jobs
```

始终使用 `-l` 以确保 `lib/` 在 `@INC` 中。

## 覆盖率

使用 **Devel::Cover** — 目标 80% 以上：

```bash
cover -test
```

## 模拟（Mocking）

- **Test::MockModule** — 模拟现有模块上的方法
- **Test::MockObject** — 从头创建测试替身

## 注意事项

- 始终以 `done_testing` 结束测试文件
- 永远不要忘记在 `prove` 中使用 `-l` 标志

## 参考资料

查看 skill：`perl-testing` 以了解使用 Test2::V0、prove 和 Devel::Cover 的详细 Perl TDD 模式。
