---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: security.md
translated_at: 2026-06-21
---
# Perl 安全性

> 此文件使用 Perl 特定的内容扩展了 [common/security.md](../common/security.md)。

## 污染模式

- 在所有 CGI/Web 脚本中使用 `-T` 标志
- 在执行外部命令前清理 `%ENV`（`$ENV{PATH}`、`$ENV{CDPATH}` 等）

## 输入验证

- 使用允许列表正则表达式进行反污染 — 绝不使用 `/(.*)/s`
- 使用显式模式验证所有用户输入：

```perl
if ($input =~ /\A([a-zA-Z0-9_-]+)\z/) {
    my $clean = $1;
}
```

## 文件 I/O

- **仅使用三参数 open** — 不要使用双参数 open
- 使用 `Cwd::realpath` 防止路径遍历：

```perl
use Cwd 'realpath';
my $safe_path = realpath($user_path);
die "Path traversal" unless $safe_path =~ m{\A/allowed/directory/};
```

## 进程执行

- **使用列表形式的 `system()`** — 不要使用单字符串形式
- 使用 **IPC::Run3** 捕获输出
- 不要使用带变量插值的反引号

```perl
system('grep', '-r', $pattern, $directory);  # 安全
```

## SQL 注入防护

始终使用 DBI 占位符 — 不要插值到 SQL：

```perl
my $sth = $dbh->prepare('SELECT * FROM users WHERE email = ?');
$sth->execute($email);
```

## 安全扫描

使用安全主题以严重级别 4 以上运行 **perlcritic**：

```bash
perlcritic --severity 4 --theme security lib/
```

## 参考

请参阅技能 `perl-security` 以了解全面的 Perl 安全模式、污染模式和安全 I/O。
