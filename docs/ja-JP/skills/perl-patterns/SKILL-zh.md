---
name: perl-patterns
description: 用于构建健壮且可维护的 Perl 应用程序的 Modern Perl 5.36+ 惯用法、最佳实践和约定。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 现代 Perl 开发模式

用于构建健壮且可维护的应用程序的惯用 Perl 5.36+ 模式与最佳实践。

## 何时激活

- 编写新的 Perl 代码或模块时
- 审查 Perl 代码以确保符合惯用法时
- 将遗留 Perl 重构为现代标准时
- 设计 Perl 模块架构时
- 将 5.36 之前的代码迁移到现代 Perl 时

## 工作原理

将这些模式作为 Modern Perl 5.36+ 默认方式的偏好来应用：签名（signature）、显式模块、集中式错误处理、可测试的边界。以下示例旨在作为起点进行复制，并根据实际应用、依赖栈和部署模型进行调整。

## 核心原则

### 1. 使用 `v5.36` pragma

单个 `use v5.36` 取代了旧的模板代码，启用了 strict、warnings 和子例程签名。

```perl
# Good: 现代前导
use v5.36;

sub greet($name) {
    say "Hello, $name!";
}

# Bad: 遗留模板代码
use strict;
use warnings;
use feature 'say', 'signatures';
no warnings 'experimental::signatures';

sub greet {
    my ($name) = @_;
    say "Hello, $name!";
}
```

### 2. 子例程签名（Subroutine Signatures）

为清晰性和自动参数数量检查使用签名。

```perl
use v5.36;

# Good: 带默认值的签名
sub connect_db($host, $port = 5432, $timeout = 30) {
    # $host 为必需参数，其他有默认值
    return DBI->connect("dbi:Pg:host=$host;port=$port", undef, undef, {
        RaiseError => 1,
        PrintError => 0,
    });
}

# Good: 变长参数的 Slurpy 参数
sub log_message($level, @details) {
    say "[$level] " . join(' ', @details);
}

# Bad: 手动参数解包
sub connect_db {
    my ($host, $port, $timeout) = @_;
    $port    //= 5432;
    $timeout //= 30;
    # ...
}
```

### 3. 上下文敏感性（Context Sensitivity）

理解标量 vs 列表上下文 — Perl 的核心概念。

```perl
use v5.36;

my @items = (1, 2, 3, 4, 5);

my @copy  = @items;            # 列表上下文：所有元素
my $count = @items;            # 标量上下文：计数 (5)
say "Items: " . scalar @items; # 强制标量上下文
```

### 4. 后置解引用（Postfix Dereferencing）

在嵌套结构中为可读性使用后置解引用语法。

```perl
use v5.36;

my $data = {
    users => [
        { name => 'Alice', roles => ['admin', 'user'] },
        { name => 'Bob',   roles => ['user'] },
    ],
};

# Good: 后置解引用
my @users = $data->{users}->@*;
my @roles = $data->{users}[0]{roles}->@*;
my %first = $data->{users}[0]->%*;

# Bad: 前置解引用（链式调用时可读性差）
my @users = @{ $data->{users} };
my @roles = @{ $data->{users}[0]{roles} };
```

### 5. `isa` 运算符（5.32+）

中缀类型检查 — 替换 `blessed($o) && $o->isa('X')`。

```perl
use v5.36;
if ($obj isa 'My::Class') { $obj->do_something }
```

## 错误处理

### eval/die 模式

```perl
use v5.36;

sub parse_config($path) {
    my $content = eval { path($path)->slurp_utf8 };
    die "Config error: $@" if $@;
    return decode_json($content);
}
```

### Try::Tiny（可靠的异常处理）

```perl
use v5.36;
use Try::Tiny;

sub fetch_user($id) {
    my $user = try {
        $db->resultset('User')->find($id)
            // die "User $id not found\n";
    }
    catch {
        warn "Failed to fetch user $id: $_";
        undef;
    };
    return $user;
}
```

### 原生 try/catch（5.40+）

```perl
use v5.40;

sub divide($x, $y) {
    try {
        die "Division by zero" if $y == 0;
        return $x / $y;
    }
    catch ($e) {
        warn "Error: $e";
        return;
    }
}
```

## 基于 Moo 的现代 OO

对于轻量级现代 OO 优先使用 Moo。仅在需要元协议（metaprotocol）时使用 Moose。

```perl
# Good: Moo 类
package User;
use Moo;
use Types::Standard qw(Str Int ArrayRef);
use namespace::autoclean;

has name  => (is => 'ro', isa => Str, required => 1);
has email => (is => 'ro', isa => Str, required => 1);
has age   => (is => 'ro', isa => Int, default  => sub { 0 });
has roles => (is => 'ro', isa => ArrayRef[Str], default => sub { [] });

sub is_admin($self) {
    return grep { $_ eq 'admin' } $self->roles->@*;
}

sub greet($self) {
    return "Hello, I'm " . $self->name;
}

1;

# 用法
my $user = User->new(
    name  => 'Alice',
    email => 'alice@example.com',
    roles => ['admin', 'user'],
);

# Bad: 受祝福的 hashref（无验证、无访问器）
package User;
sub new {
    my ($class, %args) = @_;
    return bless \%args, $class;
}
sub name { return $_[0]->{name} }
1;
```

### Moo 角色（Roles）

```perl
package Role::Serializable;
use Moo::Role;
use JSON::MaybeXS qw(encode_json);
requires 'TO_HASH';
sub to_json($self) { encode_json($self->TO_HASH) }
1;

package User;
use Moo;
with 'Role::Serializable';
has name  => (is => 'ro', required => 1);
has email => (is => 'ro', required => 1);
sub TO_HASH($self) { { name => $self->name, email => $self->email } }
1;
```

### 原生 `class` 关键字（5.38+，Corinna）

```perl
use v5.38;
use feature 'class';
no warnings 'experimental::class';

class Point {
    field $x :param;
    field $y :param;
    method magnitude() { sqrt($x**2 + $y**2) }
}

my $p = Point->new(x => 3, y => 4);
say $p->magnitude;  # 5
```

## 正则表达式

### 命名捕获和 `/x` 标志

```perl
use v5.36;

# Good: 使用 /x 的命名捕获以提高可读性
my $log_re = qr{
    ^ (?<timestamp> \d{4}-\d{2}-\d{2} \s \d{2}:\d{2}:\d{2} )
    \s+ \[ (?<level> \w+ ) \]
    \s+ (?<message> .+ ) $
}x;

if ($line =~ $log_re) {
    say "Time: $+{timestamp}, Level: $+{level}";
    say "Message: $+{message}";
}

# Bad: 位置捕获（难以维护）
if ($line =~ /^(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\s+\[(\w+)\]\s+(.+)$/) {
    say "Time: $1, Level: $2";
}
```

### 预编译模式（Precompiled Patterns）

```perl
use v5.36;

# Good: 一次编译，多次使用
my $email_re = qr/^[A-Za-z0-9._%+-]+\@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;

sub validate_emails(@emails) {
    return grep { $_ =~ $email_re } @emails;
}
```

## 数据结构

### 引用和安全深层访问

```perl
use v5.36;

# 哈希和数组引用
my $config = {
    database => {
        host => 'localhost',
        port => 5432,
        options => ['utf8', 'sslmode=require'],
    },
};

# 安全深层访问（任何层级缺失时返回 undef）
my $port = $config->{database}{port};           # 5432
my $missing = $config->{cache}{host};           # undef，无错误

# 哈希切片
my %subset;
@subset{qw(host port)} = @{$config->{database}}{qw(host port)};

# 数组切片
my @first_two = $config->{database}{options}->@[0, 1];

# 多变量 for 循环（5.36 实验性，5.40 稳定）
use feature 'for_list';
no warnings 'experimental::for_list';
for my ($key, $val) (%$config) {
    say "$key => $val";
}
```

## 文件 I/O

### 三参数 open

```perl
use v5.36;

# Good: 使用 autodie 的三参数 open（核心模块，消除 'or die'）
use autodie;

sub read_file($path) {
    open my $fh, '<:encoding(UTF-8)', $path;
    local $/;
    my $content = <$fh>;
    close $fh;
    return $content;
}

# Bad: 两参数 open（Shell 注入风险，参见 perl-security）
open FH, $path;            # 绝对不要这样做
open FH, "< $path";        # 仍然不好 — 模式字符串中的用户数据
```

### 使用 Path::Tiny 进行文件操作

```perl
use v5.36;
use Path::Tiny;

my $file = path('config', 'app.json');
my $content = $file->slurp_utf8;
$file->spew_utf8($new_content);

# 遍历目录
for my $child (path('src')->children(qr/\.pl$/)) {
    say $child->basename;
}
```

## 模块组织

### 标准项目布局

```text
MyApp/
├── lib/
│   └── MyApp/
│       ├── App.pm           # 主模块
│       ├── Config.pm        # 配置
│       ├── DB.pm            # 数据库层
│       └── Util.pm          # 工具
├── bin/
│   └── myapp                # 入口脚本
├── t/
│   ├── 00-load.t            # 编译测试
│   ├── unit/                # 单元测试
│   └── integration/         # 集成测试
├── cpanfile                 # 依赖
├── Makefile.PL              # 构建系统
└── .perlcriticrc            # 代码检查配置
```

### 导出器模式（Exporter Pattern）

```perl
package MyApp::Util;
use v5.36;
use Exporter 'import';

our @EXPORT_OK   = qw(trim);
our %EXPORT_TAGS = (all => \@EXPORT_OK);

sub trim($str) { $str =~ s/^\s+|\s+$//gr }

1;
```

## 工具配置

### perltidy 配置（.perltidyrc）

```text
-i=4        # 4 空格缩进
-l=100      # 100 字符行宽
-ci=4       # 连续缩进
-ce         # cuddled else
-bar        # 开括号在同一行
-nolq       # 不长字符串退格
```

### perlcritic 配置（.perlcriticrc）

```ini
severity = 3
theme = core + pbp + security

[InputOutput::RequireCheckedSyscalls]
functions = :builtins
exclude_functions = say print

[Subroutines::ProhibitExplicitReturnUndef]
severity = 4

[ValuesAndExpressions::ProhibitMagicNumbers]
allowed_values = 0 1 2 -1
```

### 依赖管理（cpanfile + carton）

```bash
cpanm App::cpanminus Carton   # 安装工具
carton install                 # 从 cpanfile 安装依赖
carton exec -- perl bin/myapp  # 使用本地依赖运行
```

```perl
# cpanfile
requires 'Moo', '>= 2.005';
requires 'Path::Tiny';
requires 'JSON::MaybeXS';
requires 'Try::Tiny';

on test => sub {
    requires 'Test2::V0';
    requires 'Test::MockModule';
};
```

## 快速参考：现代 Perl 惯用法

| 遗留模式 | 现代替代 |
|---|---|
| `use strict; use warnings;` | `use v5.36;` |
| `my ($x, $y) = @_;` | `sub foo($x, $y) { ... }` |
| `@{ $ref }` | `$ref->@*` |
| `%{ $ref }` | `$ref->%*` |
| `open FH, "< $file"` | `open my $fh, '<:encoding(UTF-8)', $file` |
| 受祝福的 hashref | 带类型的 `Moo` 类 |
| `$1, $2, $3` | `$+{name}`（命名捕获） |
| `eval { }; if ($@)` | `Try::Tiny` 或原生 `try/catch`（5.40+） |
| `BEGIN { require Exporter; }` | `use Exporter 'import';` |
| 手动文件操作 | `Path::Tiny` |
| `blessed($o) && $o->isa('X')` | `$o isa 'X'`（5.32+） |
| `builtin::true / false` | `use builtin 'true', 'false';`（5.36+，实验性） |

## 反模式

```perl
# 1. 两参数 open（安全风险）
open FH, $filename;                     # 绝对不要这样做

# 2. 间接对象语法（解析歧义）
my $obj = new Foo(bar => 1);            # Bad
my $obj = Foo->new(bar => 1);           # Good

# 3. 过度依赖 $_
map { process($_) } grep { validate($_) } @items;  # 难以追踪
my @valid = grep { validate($_) } @items;           # 更好：拆分
my @results = map { process($_) } @valid;

# 4. 禁用 strict refs
no strict 'refs';                        # 几乎总是错误的
${"My::Package::$var"} = $value;         # 改用 hash

# 5. 使用全局变量作为配置
our $TIMEOUT = 30;                       # Bad: 可变全局变量
use constant TIMEOUT => 30;              # Better: 常量
# Best: 带默认值的 Moo 属性

# 6. 使用字符串 eval 加载模块
eval "require $module";                  # Bad: 代码注入风险
eval "use $module";                      # Bad
use Module::Runtime 'require_module';    # Good: 安全的模块加载
require_module($module);
```

**不要忘记**：现代 Perl 是干净、可读且安全的。让 `use v5.36` 处理模板代码，使用 Moo 处理对象，优先选择 CPAN 上久经考验的模块而非自制的解决方案。
