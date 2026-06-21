---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: patterns.md
translated_at: 2026-06-21
---
# Perl 模式

> 此文件通过 Perl 特定内容扩展了 [common/patterns.md](../common/patterns.md)。

## 仓库模式

使用 **DBI** 或 **DBIx::Class** 并在接口背后进行封装:

```perl
package MyApp::Repo::User;
use Moo;

has dbh => (is => 'ro', required => 1);

sub find_by_id ($self, $id) {
    my $sth = $self->dbh->prepare('SELECT * FROM users WHERE id = ?');
    $sth->execute($id);
    return $sth->fetchrow_hashref;
}
```

## DTO / 值对象

使用 **Moo** 类和 **Types::Standard**（相当于 Python 的 dataclass）:

```perl
package MyApp::DTO::User;
use Moo;
use Types::Standard qw(Str Int);

has name  => (is => 'ro', isa => Str, required => 1);
has email => (is => 'ro', isa => Str, required => 1);
has age   => (is => 'ro', isa => Int);
```

## 资源管理

- 始终使用带 `autodie` 的 **3参数 open**
- 文件操作使用 **Path::Tiny**

```perl
use autodie;
use Path::Tiny;

my $content = path('config.json')->slurp_utf8;
```

## 模块接口

使用 `Exporter 'import'` 和 `@EXPORT_OK` — 不使用 `@EXPORT`:

```perl
use Exporter 'import';
our @EXPORT_OK = qw(parse_config validate_input);
```

## 依赖管理

使用 **cpanfile** + **carton** 实现可重现的安装:

```bash
carton install
carton exec prove -lr t/
```

## 参考

技能：有关全面的现代 Perl 模式和惯用用法，请参阅 `perl-patterns`。
