---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: security.md
translated_at: 2026-06-22
---
# Perl 安全 (Perl Security)

> 本文件以 Perl 相关内容补充 [common/security.md](../common/security.md)。

## Taint 模式 (Taint Mode)

- 在所有 CGI/Web 端脚本中使用 `-T` 标志
- 在任何外部命令之前清理 `%ENV`（`$ENV{PATH}`、`$ENV{CDPATH}` 等）

## 输入验证 (Input Validation)

- 使用允许列表正则表达式进行解除污染（untainting）——绝不使用 `/(.*)/s`
- 使用显式模式验证所有用户输入：

```perl
if ($input =~ /\A([a-zA-Z0-9_-]+)\z/) {
    my $clean = $1;
}
```

## 文件 I/O (File I/O)

- **仅使用三参数 open (three-arg open)**——绝不使用两参数 open (two-arg open)
- 使用 `Cwd::realpath` 防止路径遍历：

```perl
use Cwd 'realpath';
my $safe_path = realpath($user_path);
die "Path traversal" unless $safe_path =~ m{\A/allowed/directory/};
```

## 进程执行 (Process Execution)

- 使用 **列表形式的 `system()` (list-form `system()`)**——绝不使用单字符串形式
- 使用 **IPC::Run3** 捕获输出
- 绝不使用带有变量内插的反引号

```perl
system('grep', '-r', $pattern, $directory);  # 安全
```

## SQL 注入防护 (SQL Injection Prevention)

始终使用 DBI 占位符（placeholder）——绝不将变量内插到 SQL 中：

```perl
my $sth = $dbh->prepare('SELECT * FROM users WHERE email = ?');
$sth->execute($email);
```

## 安全扫描 (Security Scanning)

使用 **perlcritic** 运行安全主题（security theme），严重级别 4+：

```bash
perlcritic --severity 4 --theme security lib/
```

## 参考 (Reference)

参见 skill：`perl-security` 获取全面的 Perl 安全模式、Taint 模式及安全 I/O 内容。
