---
name: flox-environments
description: "使用 Flox 创建可复现的跨平台开发环境 — 基于 Nix 的声明式环境管理器。请在以下情况下务必使用此技能：配置具有系统级依赖项（编译器、数据库、openssl、libvips、BLAS、LAPACK 等原生库）的项目时；配置 Python、Node.js、Rust、Go、C/C++、Java、Ruby、Elixir、PHP 及其他语言的可复现工具链时；管理在 macOS 和 Linux 之间行为一致的环境时；为团队固定精确的软件包版本时；在开发工具之外并行运行本地服务（PostgreSQL、Redis、Kafka）时；通过单个命令引导新开发者时；或解决「在我机器上能跑」的问题时。对 AI 辅助和 vibe coding（氛围编码）尤其有价值 — Flox 允许代理在无需 sudo、不污染系统、无沙箱限制的情况下将工具安装到项目作用域的环境中，且生成的环境可提交到仓库，任何人都能立即复现。即使使用者未提及 Flox，但只要描述需要可复现、声明式、跨平台的开发环境和系统包，就应使用此技能。此外，使用者提及 .flox/、manifest.toml、flox activate 或 FloxHub 时也应使用此技能。"
origin: Flox
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Flox 环境

Flox 通过单个 TOML 清单（manifest）创建可复现的开发环境。团队中的所有开发者都能获得相同的包、工具和配置 —— 无需容器或虚拟机，在 macOS 和 Linux 之间完全一致。它构建在 Nix 之上，可访问超过 150,000 个包。

## 何时激活

当使用者遇到环境管理问题时，即使未提及 Flox，也应使用此技能。Flox 是合适工具的典型场景：

- 项目需要**系统级包**（编译器、数据库、CLI 工具）以及语言特定的依赖项
- **可复现性至关重要** —— 在团队成员的机器、CI 环境或新笔记本电脑上都能一致运行
- 使用者需要**多个工具共存** —— 例如在同一个环境中使用 Python 3.11 + PostgreSQL 16 + Redis + Node.js
- 需要**跨平台支持**（同一配置适用于 macOS 和 Linux）
- **AI 代理需要安装工具** —— Flox 允许代理在无需 sudo、不污染系统、无沙箱限制的情况下将包添加到项目作用域的环境

如果使用者只需要没有系统依赖项的单一语言运行时，标准工具（nvm、pyenv、rustup 等单独使用）可能就足够了。如果需要完整的操作系统级隔离，容器可能更合适。Flox 介于两者之间：提供声明式、可复现的环境，而无需容器的开销。

**前提条件：** 首先需要安装 Flox — macOS、Linux 和 Docker 请参阅 [flox.dev/docs](https://flox.dev/docs/install-flox/install/)。

## 核心概念

Flox 环境通过 `.flox/env/manifest.toml` 定义，并使用 `flox activate` 激活。清单声明了包、环境变量、设置钩子（hook）和 shell 配置 —— 在任何地方复现环境所需的一切。

**关键路径：**
- `.flox/env/manifest.toml` — 环境定义（需提交）
- `$FLOX_ENV` — 已安装包的运行时路径（类似于 `/usr` — 包含 `bin/`、`lib/`、`include/`）
- `$FLOX_ENV_CACHE` — 缓存、venv、数据的持久本地存储（重建后仍然存在）
- `$FLOX_ENV_PROJECT` — 项目的根目录（`.flox/` 所在位置）

## 必需命令

```bash
flox init                       # 创建新环境
flox search <package> [--all]   # 搜索包
flox show <package>             # 显示可用版本
flox install <package>          # 添加包
flox list                       # 列出已安装的包
flox activate                   # 进入环境
flox activate -- <cmd>          # 在环境内执行命令（无需子 shell）
flox edit                       # 交互式编辑清单
```

## 清单结构

```toml
# .flox/env/manifest.toml

[install]
# 要安装的包 — 环境的核心
ripgrep.pkg-path = "ripgrep"
jq.pkg-path = "jq"

[vars]
# 静态环境变量
DATABASE_URL = "postgres://localhost:5432/myapp"

[hook]
# 非交互式设置脚本（每次激活时执行）
on-activate = """
  echo "Environment ready"
"""

[profile]
# shell 函数和别名（在交互式 shell 中可用）
common = """
  alias dev="npm run dev"
"""

[options]
# 支持的平台
systems = ["x86_64-linux", "aarch64-linux", "x86_64-darwin", "aarch64-darwin"]
```

## 包安装模式

### 基本安装

```toml
[install]
nodejs.pkg-path = "nodejs"
python.pkg-path = "python311"
rustup.pkg-path = "rustup"
```

### 版本固定

```toml
[install]
nodejs.pkg-path = "nodejs"
nodejs.version = "^20.0"          # semver 范围：最新的 20.x

postgres.pkg-path = "postgresql"
postgres.version = "16.2"         # 精确版本
```

### 平台特定包

```toml
[install]
# 仅 Linux 工具
valgrind.pkg-path = "valgrind"
valgrind.systems = ["x86_64-linux", "aarch64-linux"]

# macOS 框架
Security.pkg-path = "darwin.apple_sdk.frameworks.Security"
Security.systems = ["x86_64-darwin", "aarch64-darwin"]

# macOS 上的 GNU 工具（当 BSD 默认工具不同时）
coreutils.pkg-path = "coreutils"
coreutils.systems = ["x86_64-darwin", "aarch64-darwin"]
```

### 解决包冲突

当两个包安装相同的二进制文件时，使用 `priority`（数值越低优先级越高）：

```toml
[install]
gcc.pkg-path = "gcc12"
gcc.priority = 3

clang.pkg-path = "clang_18"
clang.priority = 5               # gcc 在文件冲突中胜出
```

使用 `pkg-group` 将需要一起解决版本的包分组：

```toml
[install]
python.pkg-path = "python311"
python.pkg-group = "python-stack"

pip.pkg-path = "python311Packages.pip"
pip.pkg-group = "python-stack"    # 与 python 一起解决
```

## 语言特定配方

### 使用 uv 的 Python

```toml
[install]
python.pkg-path = "python311"
uv.pkg-path = "uv"

[vars]
UV_CACHE_DIR = "$FLOX_ENV_CACHE/uv-cache"
PIP_CACHE_DIR = "$FLOX_ENV_CACHE/pip-cache"

[hook]
on-activate = """
  venv="$FLOX_ENV_CACHE/venv"
  if [ ! -d "$venv" ]; then
    uv venv "$venv" --python python3
  fi
  if [ -f "$venv/bin/activate" ]; then
    source "$venv/bin/activate"
  fi

  if [ -f requirements.txt ] && [ ! -f "$FLOX_ENV_CACHE/.deps_installed" ]; then
    uv pip install --python "$venv/bin/python" -r requirements.txt --quiet
    touch "$FLOX_ENV_CACHE/.deps_installed"
  fi
"""
```

### Node.js

```toml
[install]
nodejs.pkg-path = "nodejs"
nodejs.version = "^20.0"

[hook]
on-activate = """
  if [ -f package.json ] && [ ! -d node_modules ]; then
    npm install --silent
  fi
"""
```

### Rust

```toml
[install]
rustup.pkg-path = "rustup"
pkg-config.pkg-path = "pkg-config"
openssl.pkg-path = "openssl"

[vars]
RUSTUP_HOME = "$FLOX_ENV_CACHE/rustup"
CARGO_HOME = "$FLOX_ENV_CACHE/cargo"

[profile]
common = """
  export PATH="$CARGO_HOME/bin:$PATH"
"""
```

### Go

```toml
[install]
go.pkg-path = "go"
gopls.pkg-path = "gopls"
delve.pkg-path = "delve"

[vars]
GOPATH = "$FLOX_ENV_CACHE/go"
GOBIN = "$FLOX_ENV_CACHE/go/bin"

[profile]
common = """
  export PATH="$GOBIN:$PATH"
"""
```

### C/C++

```toml
[install]
gcc.pkg-path = "gcc13"
gcc.pkg-group = "compilers"

# 重要：仅 gcc 不会暴露 libstdc++ 头文件 — 需要 gcc-unwrapped
gcc-unwrapped.pkg-path = "gcc-unwrapped"
gcc-unwrapped.pkg-group = "libraries"

cmake.pkg-path = "cmake"
cmake.pkg-group = "build"

gnumake.pkg-path = "gnumake"
gnumake.pkg-group = "build"

gdb.pkg-path = "gdb"
gdb.systems = ["x86_64-linux", "aarch64-linux"]
```

## 钩子与配置文件

### 钩子 — 非交互式设置

钩子在每次激活时执行。应保持快速且幂等。原则是：**应自动执行的内容放入 `[hook]`；用户可交互的内容放入 `[profile]`。**

```toml
[hook]
on-activate = """
  setup_database() {
    if [ ! -d "$FLOX_ENV_CACHE/pgdata" ]; then
      initdb -D "$FLOX_ENV_CACHE/pgdata" --no-locale --encoding=UTF8
    fi
  }
  setup_database
"""
```

### 配置文件 — 交互式 shell 设置

配置文件代码在使用者的 shell 会话中可用。

```toml
[profile]
common = """
  dev() { npm run dev; }
  test() { npm run test -- "$@"; }
"""
```

## 反模式

### 绝对路径

```toml
# 错误示例 — 在其他机器上会出错
[vars]
PROJECT_DIR = "/home/alice/projects/myapp"

# 正确示例 — 使用 Flox 环境变量
[vars]
PROJECT_DIR = "$FLOX_ENV_PROJECT"
```

### 在钩子中使用 exit

```toml
# 错误示例 — 会退出 shell
[hook]
on-activate = """
  if [ ! -f config.json ]; then
    echo "Missing config"
    exit 1
  fi
"""

# 正确示例 — 使用 return 而不是 exit
[hook]
on-activate = """
  if [ ! -f config.json ]; then
    echo "Missing config — run setup first"
    return 1
  fi
"""
```

### 将密钥保存在清单中

```toml
# 错误示例 — 清单会提交到 git
[vars]
API_KEY = "<set-at-runtime>"

# 正确示例 — 引用外部配置或在运行时传入
# 使用方法：API_KEY="<your-api-key>" flox activate
[vars]
API_KEY = "${API_KEY:-}"
```

### 没有幂等性保护的慢速钩子

```toml
# 错误示例 — 每次激活都重新安装
[hook]
on-activate = """
  pip install -r requirements.txt
"""

# 正确示例 — 已安装时跳过
[hook]
on-activate = """
  if [ ! -f "$FLOX_ENV_CACHE/.deps_installed" ]; then
    uv pip install -r requirements.txt --quiet
    touch "$FLOX_ENV_CACHE/.deps_installed"
  fi
"""
```

### 将用户命令放在钩子中

```toml
# 错误示例 — 钩子函数在交互式 shell 中不可用
[hook]
on-activate = """
  deploy() { kubectl apply -f k8s/; }
"""

# 正确示例 — 用户可调用的函数使用 [profile]
[profile]
common = """
  deploy() { kubectl apply -f k8s/; }
"""
```

## 全栈示例

使用 PostgreSQL 的 Python API 的完整环境：

```toml
[install]
python.pkg-path = "python311"
uv.pkg-path = "uv"
postgresql.pkg-path = "postgresql_16"
redis.pkg-path = "redis"
jq.pkg-path = "jq"
curl.pkg-path = "curl"

[vars]
UV_CACHE_DIR = "$FLOX_ENV_CACHE/uv-cache"
DATABASE_URL = "postgres://localhost:5432/myapp"
REDIS_URL = "redis://localhost:6379"

[hook]
on-activate = """
  if [ ! -d "$FLOX_ENV_CACHE/pgdata" ]; then
    initdb -D "$FLOX_ENV_CACHE/pgdata" --no-locale --encoding=UTF8
  fi

  venv="$FLOX_ENV_CACHE/venv"
  if [ ! -d "$venv" ]; then
    uv venv "$venv" --python python3
  fi
  if [ -f "$venv/bin/activate" ]; then
    source "$venv/bin/activate"
  fi

  if [ -f requirements.txt ] && [ ! -f "$FLOX_ENV_CACHE/.deps_installed" ]; then
    uv pip install --python "$venv/bin/python" -r requirements.txt --quiet
    touch "$FLOX_ENV_CACHE/.deps_installed"
  fi
"""

[profile]
common = """
  serve() { uvicorn app.main:app --reload --host 0.0.0.0 --port 8000; }
  migrate() { alembic upgrade head; }
"""

[services]
postgres.command = "postgres -D $FLOX_ENV_CACHE/pgdata -k $FLOX_ENV_CACHE"
redis.command = "redis-server --port 6379 --daemonize no"

[options]
systems = ["x86_64-linux", "aarch64-linux", "x86_64-darwin", "aarch64-darwin"]
```

使用服务激活：`flox activate --start-services`

## 共享环境

Flox 环境与 git 原生集成。提交 `.flox/` 目录后，所有协作者都能获得相同的环境：

```bash
git add .flox/
git commit -m "Add Flox environment"
# 团队成员只需执行：
git clone <repo> && cd <repo> && flox activate
```

对于项目间可复用的基础环境，推送到 FloxHub：

```bash
flox push                         # 将环境推送到 FloxHub
flox activate -r owner/env-name   # 在任何地方激活远程环境
```

通过 `[include]` 组合环境：

```toml
[include]
base.floxhub = "myorg/python-base"

[install]
# 在基础环境之上添加项目特定的内容
fastapi.pkg-path = "python311Packages.fastapi"
```

## AI 辅助与 Vibe Coding

Flox 非常适合 AI 辅助开发和 vibe coding（氛围编码）工作流程。当 AI 代理需要使用当前环境中不可用的工具（编译器、数据库、linter、CLI 工具）时，可以在无需 sudo 访问、不污染系统包、无沙箱限制的情况下，将其添加到项目的 Flox 清单中。

**这对代理而言为什么重要：**
- **无需 sudo** — `flox install` 完全在用户空间运行，因此代理可以在没有提权的情况下添加包
- **项目作用域** — 包只会安装到项目环境中，而非全局，因此不同项目可以拥有不同版本而不会冲突
- **沙箱友好** — 在沙箱或受限环境中运行的代理也可以通过 Flox 安装所需工具
- **可撤销** — 所有更改都记录在 `manifest.toml` 中，因此不需要的包可以干净地移除，不留系统残留
- **可复现** — 代理设置好环境后，精确的配置会提交到 git，任何人都可以使用

**代理的工作流模式：**

```bash
# 代理发现需要某个工具（例如：JSON 处理需要 jq）
flox search jq                    # 确认包存在
flox install jq                   # 安装到项目环境中

# 或者为了更精细的操控，直接编辑清单
tmp_manifest="$(mktemp)"
flox list -c > "$tmp_manifest"
# 在 [install] 部分添加包并应用
flox edit -f "$tmp_manifest"

# 使工具可用并执行命令
flox activate -- jq '.results[]' data.json
```

这使得 Flox 自然地适用于 Claude Code 或其他 AI 代理需要即时引导项目工具的工作流。

## 调试

```bash
flox list -c                      # 显示原始清单
flox activate -- which python     # 确认哪个二进制文件被解析
flox activate -- env | grep FLOX  # 检查 Flox 环境变量
flox search <package> --all       # 更广泛的包搜索（区分大小写）
```

**常见问题：**
- **包未找到：** 搜索区分大小写 — 尝试 `flox search --all`
- **包之间的文件冲突：** 为应优先的包添加 `priority`
- **钩子失败：** 使用 `return` 而非 `exit`；使用 `${FLOX_ENV_CACHE:-}` 进行保护
- **过时的依赖：** 删除 `$FLOX_ENV_CACHE/.deps_installed` 标记文件

## 相关技能

以下技能作为 [Flox Claude Code 插件](https://github.com/flox/flox-agentic) 的一部分提供，可实现更深入的集成：

- **flox-services** — 服务管理、数据库设置、后台进程
- **flox-builds** — 使用 Flox 进行可复现的构建和打包
- **flox-containers** — 从 Flox 环境创建 Docker/OCI 容器
- **flox-sharing** — 环境组合、远程环境、团队模式
- **flox-cuda** — CUDA 与 GPU 开发环境

详细信息与安装请访问 [flox.dev/docs](https://flox.dev/docs/install-flox/install/)。
