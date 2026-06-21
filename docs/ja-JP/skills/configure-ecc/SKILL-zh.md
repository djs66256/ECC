---
name: configure-ecc
description: Everything Claude Code 的交互式安装器 — 引导用户选择和安装技能及规则到用户级或项目级目录，验证路径，并在必要时优化已安装的文件。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Configure Everything Claude Code (ECC)

Everything Claude Code 项目的交互式逐步安装向导。使用 `AskUserQuestion` 引导用户选择性安装技能和规则，验证准确性，并提供优化。

## 启动时机

- 用户说出 "configure ecc"、"install ecc"、"setup everything claude code" 等时
- 用户想从此项目选择性安装技能或规则时
- 用户想验证或修复现有 ECC 安装时
- 用户想为项目优化已安装的技能或规则时

## 前提条件

此技能需在启动前可通过 Claude Code 访问。有两种引导方式：
1. **通过插件**: `/plugin install ecc@ecc` — 插件会自动加载此技能
2. **手动**: 将此技能复制到 `~/.claude/skills/configure-ecc/SKILL.md`，然后说出 "configure ecc" 启动

---

## 步骤 0: 克隆 ECC 仓库

安装前，将最新的 ECC 源码克隆到 `/tmp`：

```bash
rm -rf /tmp/everything-claude-code
git clone https://github.com/affaan-m/everything-claude-code.git /tmp/everything-claude-code
```

将 `ECC_ROOT=/tmp/everything-claude-code` 设置为后续所有复制操作的源目录。

如果克隆失败（例如网络问题），使用 `AskUserQuestion` 让用户提供现有 ECC 克隆的本地路径。

---

## 步骤 1: 选择安装级别

使用 `AskUserQuestion` 询问用户安装目标：

```
Question: "将 ECC 组件安装在哪里？"
Options:
  - "User-level (~/.claude/)" — "适用于所有 Claude Code 项目"
  - "Project-level (.claude/)" — "仅适用于当前项目"
  - "Both" — "公共/共享项目安装到用户级，项目特定项目安装到项目级"
```

将选择保存为 `INSTALL_LEVEL`。设置目标目录：
- User-level: `TARGET=~/.claude`
- Project-level: `TARGET=.claude`（相对于当前项目根目录）
- Both: `TARGET_USER=~/.claude`，`TARGET_PROJECT=.claude`

如果目标目录不存在则创建：
```bash
mkdir -p $TARGET/skills $TARGET/rules
```

---

## 步骤 2: 选择并安装技能

### 2a: 选择技能类别

31 个技能分为 4 个类别。使用 `multiSelect: true` 的 `AskUserQuestion`：

```
Question: "要安装哪些技能类别？"
Options:
  - "Framework & Language" — "Django, Spring Boot, Go, Python, Java, Frontend, Backend 模式"
  - "Database" — "PostgreSQL, ClickHouse, JPA/Hibernate 模式"
  - "Workflow & Quality" — "TDD, 验证, 学习, 安全审查, 压缩"
  - "All skills" — "安装所有可用技能"
```

### 2b: 确认单个技能

对于每个选中的类别，显示以下完整技能列表，让用户确认或取消选择特定技能。如果列表超过 4 项，以文本形式显示列表，使用 `AskUserQuestion` 提供"安装全部列出的"选项，以及让用户粘贴特定名称的"其他"选项。

**类别: Framework & Language（20 个技能）**

| 技能 | 说明 |
|-------|-------------|
| `backend-patterns` | 后端架构、API 设计、Node.js/Express/Next.js 服务端最佳实践 |
| `coding-standards` | TypeScript、JavaScript、React、Node.js 通用编码标准 |
| `django-patterns` | Django 架构、DRF REST API、ORM、缓存、信号、中间件 |
| `django-security` | Django 安全：认证、CSRF、SQL 注入、XSS 防护 |
| `django-tdd` | pytest-django、factory_boy、Mock、覆盖率测试的 Django 测试 |
| `django-verification` | Django 验证循环：迁移、lint、测试、安全扫描 |
| `frontend-patterns` | React、Next.js、状态管理、性能、UI 模式 |
| `golang-patterns` | 惯用 Go 模式，健壮 Go 应用的约定 |
| `golang-testing` | Go 测试：表格驱动测试、子测试、基准测试、fuzzing |
| `java-coding-standards` | Spring Boot 的 Java 编码标准：命名、不可变性、Optional、Stream |
| `python-patterns` | Pythonic 惯用法、PEP 8、类型提示、最佳实践 |
| `python-testing` | pytest、TDD、fixture、Mock、参数化测试的 Python 测试 |
| `quarkus-patterns` | Quarkus 架构、Camel 消息、CDI 服务、Panache 数据访问 |
| `quarkus-security` | Quarkus 安全：JWT/OIDC、RBAC、输入验证、密钥管理 |
| `quarkus-tdd` | JUnit 5、Mockito、REST Assured、Camel 测试的 Quarkus TDD |
| `quarkus-verification` | Quarkus 验证：构建、静态分析、测试、原生编译 |
| `springboot-patterns` | Spring Boot 架构、REST API、分层服务、缓存、异步 |
| `springboot-security` | Spring Security：认证/授权、验证、CSRF、密钥、限流 |
| `springboot-tdd` | JUnit 5、Mockito、MockMvc、Testcontainers 的 Spring Boot TDD |
| `springboot-verification` | Spring Boot 验证：构建、静态分析、测试、安全扫描 |

**类别: Database（3 个技能）**

| 技能 | 说明 |
|-------|-------------|
| `clickhouse-io` | ClickHouse 模式、查询优化、分析、数据工程 |
| `jpa-patterns` | JPA/Hibernate 实体设计、关系映射、查询优化、事务 |
| `postgres-patterns` | PostgreSQL 查询优化、Schema 设计、索引创建、安全 |

**类别: Workflow & Quality（8 个技能）**

| 技能 | 说明 |
|-------|-------------|
| `continuous-learning` | 从会话中自动提取可复用模式为已学习的技能 |
| `continuous-learning-v2` | 带置信度评分的本能驱动学习，可进化为技能/命令/代理 |
| `eval-harness` | 评估驱动开发（EDD）的正式评估框架 |
| `iterative-retrieval` | 针对子代理上下文问题的渐进式上下文改善 |
| `security-review` | 安全检查清单：认证、输入、密钥、API、支付功能 |
| `strategic-compact` | 在逻辑间隔时建议手动上下文压缩 |
| `tdd-workflow` | 以 80% 以上覆盖率强制执行 TDD：单元、集成、E2E |
| `verification-loop` | 验证与质量循环的模式 |

**独立技能**

| 技能 | 说明 |
|-------|-------------|
| `docs/examples/project-guidelines-template.md` | 用于创建项目特定技能的模板 |

### 2c: 执行安装

对于每个选中的技能，从正确的源根目录复制整个技能目录：

```bash
# 核心技能位于 .agents/skills/ 下
cp -R "$ECC_ROOT/.agents/skills/<skill-name>" "$TARGET/skills/"

# 细分技能位于 skills/ 下
cp -R "$ECC_ROOT/skills/<skill-name>" "$TARGET/skills/"
```

当处理通配符获取的源目录时，不要将带尾部斜杠的源直接传递给 `cp`。显式指定目标目录名：

```bash
cp -R "${src%/}" "$TARGET/skills/$(basename "${src%/}")"
```

注意：`continuous-learning` 和 `continuous-learning-v2` 包含额外文件（config.json、hooks、scripts）— 请确保复制整个目录而非仅 SKILL.md。

---

## 步骤 3: 选择并安装规则

使用 `multiSelect: true` 的 `AskUserQuestion`：

```
Question: "要安装哪些规则集？"
Options:
  - "Common rules (Recommended)" — "语言无关的原则：编码风格、git 工作流、测试、安全等（8 个文件）"
  - "TypeScript/JavaScript" — "TS/JS 模式、hooks、Playwright 测试（5 个文件）"
  - "Python" — "Python 模式、pytest、black/ruff 格式化（5 个文件）"
  - "Go" — "Go 模式、表格驱动测试、gofmt/staticcheck（5 个文件）"
```

执行安装：
```bash
# 通用规则
cp -r $ECC_ROOT/rules/common $TARGET/rules/common

# 语言特定规则（保留按语言分组的目录结构）
cp -r $ECC_ROOT/rules/typescript $TARGET/rules/typescript   # 如果选中
cp -r $ECC_ROOT/rules/python $TARGET/rules/python            # 如果选中
cp -r $ECC_ROOT/rules/golang $TARGET/rules/golang            # 如果选中
```

**重要**: 如果用户选择了语言特定规则但未选择通用规则，发出警告：
> "语言特定规则是对通用规则的补充。没有通用规则的情况下安装可能导致覆盖不完整。是否也安装通用规则？"

---

## 步骤 4: 安装后验证

安装后，执行以下自动检查：

### 4a: 文件存在性检查

列出所有已安装的文件，确认它们在目标位置存在：
```bash
ls -la $TARGET/skills/
ls -la $TARGET/rules/
```

### 4b: 路径引用检查

在所有已安装的 `.md` 文件中扫描路径引用：
```bash
grep -rn "~/.claude/" $TARGET/skills/ $TARGET/rules/
grep -rn "../common/" $TARGET/rules/
grep -rn "skills/" $TARGET/skills/
```

**对于项目级安装**，标记引用 `~/.claude/` 路径的情况：
- 如果技能引用了 `~/.claude/settings.json` — 这通常没问题（设置始终是用户级的）
- 如果技能引用了 `~/.claude/skills/` 或 `~/.claude/rules/` — 如果仅安装到项目级，这可能是损坏的
- 如果技能按名称引用了另一个技能 — 检查被引用的技能是否也已安装

### 4c: 技能间交叉引用检查

某些技能会引用其他技能。验证这些依赖关系：
- `django-tdd` 可能引用 `django-patterns`
- `springboot-tdd` 可能引用 `springboot-patterns`
- `continuous-learning-v2` 引用 `~/.claude/homunculus/` 目录
- `python-testing` 可能引用 `python-patterns`
- `golang-testing` 可能引用 `golang-patterns`
- 语言特定规则引用 `common/` 中的对应文件

### 4d: 报告问题

对于发现的每个问题，报告：
1. **文件**: 包含问题引用的文件
2. **行**: 行号
3. **问题**: 具体问题描述（例如："引用了 ~/.claude/skills/python-patterns，但 python-patterns 未安装"）
4. **建议修复**: 应采取的措施（例如："安装 python-patterns 技能"或"将路径更新为 .claude/skills/"）

---

## 步骤 5: 优化已安装的文件（可选）

使用 `AskUserQuestion`：

```
Question: "是否为项目优化已安装的文件？"
Options:
  - "Optimize skills" — "删除无关章节、调整路径、按技术栈调整"
  - "Optimize rules" — "调整覆盖率目标、添加项目特定模式、自定义工具配置"
  - "Optimize both" — "对所有已安装文件进行全面优化"
  - "Skip" — "保持所有文件原样"
```

### 如果优化技能：
1. 读取每个已安装的 SKILL.md
2. 询问用户项目的技术栈（如果尚不清楚）
3. 为每个技能建议删除无关章节
4. 在安装目标（而非源码仓库）原地编辑 SKILL.md 文件
5. 修复步骤 4 中发现的路径问题

### 如果优化规则：
1. 读取每个已安装的规则 .md 文件
2. 询问用户配置：
   - 测试覆盖率目标（默认 80%）
   - 优先格式化工具
   - Git 工作流约定
   - 安全要求
3. 在安装目标原地编辑规则文件

**重要**: 仅修改安装目标（`$TARGET/`）中的文件，绝不修改源码 ECC 仓库（`$ECC_ROOT/`）中的文件。

---

## 步骤 6: 安装摘要

清理从 `/tmp` 克隆的仓库：

```bash
rm -rf /tmp/everything-claude-code
```

然后输出摘要报告：

```
## ECC 安装完成

### 安装位置
- 级别: [user-level / project-level / both]
- 路径: [目标路径]

### 已安装的技能（[数量]）
- skill-1, skill-2, skill-3, ...

### 已安装的规则（[数量]）
- common（8 个文件）
- typescript（5 个文件）
- ...

### 验证结果
- 发现 [数量] 个问题，已修复 [数量] 个
- [列出剩余问题]

### 已应用的优化
- [列出所做更改，或 "无"]
```

---

## 故障排除

### "技能未被 Claude Code 识别"
- 确认技能目录中包含 `SKILL.md` 文件（而非仅仅是松散的 .md 文件）
- 用户级：检查 `~/.claude/skills/<skill-name>/SKILL.md` 是否存在
- 项目级：检查 `.claude/skills/<skill-name>/SKILL.md` 是否存在

### "规则不生效"
- 规则是扁平文件，不在子目录中：`$TARGET/rules/coding-style.md`（正确） vs `$TARGET/rules/common/coding-style.md`（扁平安装下不正确）
- 安装规则后，重启 Claude Code

### "项目级安装后的路径引用错误"
- 某些技能假定 `~/.claude/` 路径。运行步骤 4 的验证来发现并修复这些问题。
- 对于 `continuous-learning-v2`，`~/.claude/homunculus/` 目录始终是用户级的 — 这是预期行为，并非错误。
