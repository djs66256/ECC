# 规则 (Rules)

## 结构

规则由 **common** 层和 **语言专用** 目录构成：

```
rules/
├── common/          # 与语言无关的原则（始终安装）
│   ├── coding-style.md
│   ├── git-workflow.md
│   ├── testing.md
│   ├── performance.md
│   ├── patterns.md
│   ├── hooks.md
│   ├── agents.md
│   └── security.md
├── typescript/      # TypeScript/JavaScript 专用
├── python/          # Python 专用
└── golang/          # Go 专用
```

- **common/** 包含通用原则，不包含语言相关的代码示例。
- **语言目录** 使用框架专用模式、工具和代码示例对 common 规则进行扩展。每个文件引用对应的 common 文件。

## 安装

### 选项 1：安装脚本（推荐）

```bash
# 安装 common + 一个或多个语言专用规则集
./install.sh typescript
./install.sh python
./install.sh golang

# 一次性安装多种语言
./install.sh typescript python
```

### 选项 2：手动安装

> **重要：** 请复制整个目录，不要使用 `/*` 将其扁平化。
> Common 和语言专用目录包含同名文件。
> 将它们扁平化到同一目录后，语言专用文件会覆盖 common 规则，
> 同时语言专用文件使用的相对路径 `../common/` 引用也会失效。

```bash
# 安装 common 规则（所有项目必需）
cp -r rules/common ~/.claude/rules/common

# 根据项目技术栈安装语言专用规则
cp -r rules/typescript ~/.claude/rules/typescript
cp -r rules/python ~/.claude/rules/python
cp -r rules/golang ~/.claude/rules/golang

# 注意！请根据实际项目需求进行配置。此处配置仅供参考。
```

## 规则 vs 技能 (Rules vs Skills)

- **规则** 定义广泛适用的标准、约定和检查清单（例如："80% 测试覆盖率"、"禁止硬编码密钥"）。
- **技能**（`skills/` 目录）针对特定任务提供详细的可执行参考（例如：`python-patterns`、`golang-testing`）。

语言专用的规则文件会根据需要引用相关技能。规则说明 *做什么*，技能说明 *怎么做*。

## 添加新语言

要添加新语言（例如 `rust/`）的支持，请执行以下步骤：

1. 创建 `rules/rust/` 目录
2. 添加扩展 common 规则的文件：
   - `coding-style.md` — 格式化工具、惯用写法、错误处理模式
   - `testing.md` — 测试框架、覆盖率工具、测试配置
   - `patterns.md` — 语言专用的设计模式
   - `hooks.md` — 用于格式化工具、代码检查工具、类型检查器的 PostToolUse 钩子
   - `security.md` — 密钥管理、安全扫描工具
3. 每个文件的开头应如下所示：
   ```
   > 此文件使用 <语言> 专用内容对 [common/xxx.md](../common/xxx.md) 进行扩展。
   ```
4. 引用现有可用技能，或在 `skills/` 下创建新技能。
