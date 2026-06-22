# 规则 (Rules)

## 结构 (Structure)

规则组织为**公共**层加**特定语言**目录：

```
rules/
├── common/          # 语言无关的原则（始终安装）
│   ├── coding-style.md
│   ├── git-workflow.md
│   ├── testing.md
│   ├── performance.md
│   ├── patterns.md
│   ├── hooks.md
│   ├── agents.md
│   └── security.md
├── typescript/      # TypeScript/JavaScript 特定
├── angular/         # Angular 特定
├── vue/             # Vue 3 特定
├── nuxt/            # Nuxt 4 特定
├── python/          # Python 特定
├── golang/          # Go 特定
├── web/             # Web 和前端特定
├── swift/           # Swift 特定
├── php/             # PHP 特定
├── ruby/            # Ruby / Rails 特定
└── arkts/           # HarmonyOS / ArkTS 特定
```

- **common/** 包含通用原则——不包含特定于语言的代码示例。
- **语言目录**通过框架特定的模式、工具和代码示例来扩展公共规则。每个文件都引用其对应的公共规则文件。

## 安装 (Installation)

### 方式一：安装脚本（推荐）

```bash
# Install common + one or more language-specific rule sets
./install.sh typescript
./install.sh angular
./install.sh vue
./install.sh nuxt
./install.sh python
./install.sh golang
./install.sh web
./install.sh swift
./install.sh php
./install.sh ruby
./install.sh arkts

# Install multiple languages at once
./install.sh typescript python
```

### 方式二：手动安装

> **重要：** 请复制整个目录——不要使用 `/*` 展平。
> 公共目录和特定语言目录包含同名的文件。
> 将它们展平到同一个目录会导致特定语言文件覆盖公共规则，
> 并破坏特定语言文件中使用的相对路径 `../common/` 引用。
>
> 对于用户级别的 Claude 安装，请使用下面的 ECC 自有命名空间。扁平化的包级目标可能与非 ECC 规则包冲突，
> 且与主 README 的指引不一致。

```bash
# Create the ECC rule namespace once.
mkdir -p ~/.claude/rules/ecc

# Install common rules (required for all projects)
cp -r rules/common ~/.claude/rules/ecc/

# Install language-specific rules based on your project's tech stack
cp -r rules/typescript ~/.claude/rules/ecc/
cp -r rules/angular ~/.claude/rules/ecc/
cp -r rules/vue ~/.claude/rules/ecc/
cp -r rules/nuxt ~/.claude/rules/ecc/
cp -r rules/python ~/.claude/rules/ecc/
cp -r rules/golang ~/.claude/rules/ecc/
cp -r rules/web ~/.claude/rules/ecc/
cp -r rules/swift ~/.claude/rules/ecc/
cp -r rules/php ~/.claude/rules/ecc/
cp -r rules/ruby ~/.claude/rules/ecc/
cp -r rules/arkts ~/.claude/rules/ecc/

# Attention ! ! ! Configure according to your actual project requirements; the configuration here is for reference only.
```

对于项目本地规则，在项目根目录下使用相同的命名空间：

```bash
mkdir -p .claude/rules/ecc
cp -r rules/common .claude/rules/ecc/
cp -r rules/typescript .claude/rules/ecc/
```

## 规则与技能 (Rules vs Skills)

- **规则 (Rules)** 定义广泛适用的标准、约定和检查清单（例如，"80% 测试覆盖率"、"无硬编码密钥"）。
- **技能 (Skills)**（`skills/` 目录）为特定任务提供深入、可操作的参考材料（例如 `python-patterns`、`golang-testing`）。

特定语言规则文件会在适当时引用相关的技能。规则告诉你**做什么**；技能告诉你**怎么做**。

## 添加新语言 (Adding a New Language)

要添加对新语言的支持（例如 `rust/`）：

1. 创建 `rules/rust/` 目录
2. 添加扩展公共规则的文件：
   - `coding-style.md` —— 格式化工具、惯用法、错误处理模式
   - `testing.md` —— 测试框架、覆盖率工具、测试组织方式
   - `patterns.md` —— 特定语言的设计模式
   - `hooks.md` —— 用于格式化工具、代码检查器、类型检查器的 PostToolUse 钩子
   - `security.md` —— 密钥管理、安全扫描工具
3. 每个文件应以如下内容开头：
   ```
   > This file extends [common/xxx.md](../common/xxx.md) with <Language> specific content.
   ```
4. 如果存在相关技能则引用它们，或者在 `skills/` 下创建新技能。

对于像 `web/` 这样的非语言领域，当有足够可复用的领域特定指导来支撑一个独立的规则集时，遵循相同的分层模式。

## 规则优先级 (Rule Priority)

当特定语言规则与公共规则发生冲突时，**特定语言规则优先**（具体覆盖通用）。这遵循标准的分层配置模式（类似于 CSS 优先级或 `.gitignore` 优先级）。

- `rules/common/` 定义了适用于所有项目的通用默认值。
- `rules/golang/`、`rules/python/`、`rules/swift/`、`rules/php/`、`rules/typescript/` 等在这些语言惯用法不同的地方覆盖默认值。

### 示例 (Example)

`common/coding-style.md` 推荐将不可变性作为默认原则。特定语言的 `golang/coding-style.md` 可以覆盖这一点：

> Idomatic Go uses pointer receivers for struct mutation — see [common/coding-style.md](../common/coding-style.md) for the general principle, but Go-idiomatic mutation is preferred here.

### 带有覆盖说明的公共规则

`rules/common/` 中可能被特定语言文件覆盖的规则会标记为：

> **Language note**: This rule may be overridden by language-specific rules for languages where this pattern is not idiomatic.
