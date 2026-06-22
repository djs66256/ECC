---
name: configure-ecc
description: Everything Claude Code 的交互式安装程序 — 引导用户选择并将 skills 和 rules 安装到用户级或项目级目录，验证路径，并可选择优化已安装的文件。
metadata:
  origin: ECC
translated_from: configure-ecc/SKILL.md
translated_at: 2026-06-22
---

# 配置 Everything Claude Code (ECC)

一个交互式、逐步进行的 Everything Claude Code 项目安装向导。使用 `AskUserQuestion` 引导用户选择性安装 skills（技能）和 rules（规则），然后验证正确性并提供优化选项。

## 何时激活

- 用户说"configure ecc"、"install ecc"、"setup everything claude code"或类似表达
- 用户想从此项目选择性安装 skills 或 rules
- 用户想验证或修复现有的 ECC 安装
- 用户想为其项目优化已安装的 skills 或 rules

## 前置条件

此 skill 必须在激活前对 Claude Code 可访问。两种引导方式：
1. **通过插件 (Via Plugin)**：`/plugin install ecc@ecc` — 插件会自动加载此 skill
2. **手动 (Manual)**：仅将此 skill 复制到 `~/.claude/skills/configure-ecc/SKILL.md`，然后通过说"configure ecc"来激活

---

## 步骤 0：克隆 ECC 仓库

在安装之前，将最新的 ECC 源代码克隆到 `/tmp`：

```bash
rm -rf /tmp/everything-claude-code
git clone https://github.com/affaan-m/everything-claude-code.git /tmp/everything-claude-code
```

设置 `ECC_ROOT=/tmp/everything-claude-code` 作为所有后续复制操作的源目录。

如果克隆失败（网络问题等），使用 `AskUserQuestion` 询问用户提供现有 ECC 克隆的本地路径。

---

## 步骤 1：选择安装级别

使用 `AskUserQuestion` 询问用户安装位置：

```
Question: "ECC 组件应安装在哪里？"
Options:
  - "用户级 (~/.claude/)" — "应用于你所有的 Claude Code 项目"
  - "项目级 (.claude/)" — "仅应用于当前项目"
  - "两者都装" — "公共/共享内容安装到用户级，项目专属内容安装到项目级"
```

将选择结果存储为 `INSTALL_LEVEL`。设置目标目录：
- 用户级 (User-level)：`TARGET=~/.claude`
- 项目级 (Project-level)：`TARGET=.claude`（相对于当前项目根目录）
- 两者都装 (Both)：`TARGET_USER=~/.claude`，`TARGET_PROJECT=.claude`

如果目标目录不存在则创建：
```bash
mkdir -p $TARGET/skills $TARGET/rules
```

---

## 步骤 2：选择并安装 Skills

### 2a：选择范围（核心 vs 小众）

默认选择**核心版 (Core，推荐新用户使用)** — 复制 `.agents/skills/*` 及 `skills/search-first/`（适用于研究优先的工作流）。该捆绑包涵盖工程、评估、验证、安全、策略性压缩、前端设计以及 Anthropic 跨职能 skills（文章撰写、内容引擎、市场研究、前端幻灯片）。

使用 `AskUserQuestion`（单选）：
```
Question: "仅安装核心 skills，还是同时包含小众/框架包？"
Options:
  - "仅核心 (推荐)" — "tdd、e2e、evals、verification、research-first、security、frontend patterns、compacting、跨职能 Anthropic skills"
  - "核心 + 选中小众" — "核心之后添加框架/领域专属 skills"
  - "仅小众" — "跳过核心，安装特定框架/领域 skills"
Default: 仅核心
```

如果用户选择小众或核心+小众，继续下方类别选择，仅包含他们挑选的小众 skills。

### 2b：选择 Skill 类别

以下有 7 个可选的类别组。后续的详细确认列表涵盖 8 个类别共 45 个 skills，外加 1 个独立模板。使用 `AskUserQuestion` 搭配 `multiSelect: true`：

```
Question: "你想安装哪些 skill 类别？"
Options:
  - "框架与语言" — "Django、Laravel、Spring Boot、Quarkus、Go、Python、Java、前端、后端模式"
  - "数据库" — "PostgreSQL、ClickHouse、JPA/Hibernate 模式"
  - "工作流与质量" — "TDD、验证、学习、安全审查、压缩"
  - "研究与 API" — "深度研究、Exa 搜索、Claude API 模式"
  - "社交与内容分发" — "X/Twitter API、跨平台发布（配合 content-engine）"
  - "媒体生成" — "fal.ai 图像/视频/音频（配合 VideoDB）"
  - "编排" — "dmux 多 agent 工作流"
  - "所有 skills" — "安装每一个可用的 skill"
```

### 2c：确认单个 Skills

对于每个选中的类别，打印下方完整的 skills 列表，并让用户确认或取消选择特定项。如果列表超过 4 项，以文本形式打印列表，使用 `AskUserQuestion` 提供"全部安装"选项，外加"其他"供用户粘贴具体名称。

**类别：框架与语言 (25 个 skills)**

| Skill | 描述 |
|-------|------|
| `backend-patterns` | 后端架构、API 设计、Node.js/Express/Next.js 的服务器端最佳实践 |
| `coding-standards` | TypeScript、JavaScript、React、Node.js 的通用编码标准 |
| `django-patterns` | Django 架构、DRF REST API、ORM、缓存、信号、中间件 |
| `django-security` | Django 安全：认证、CSRF、SQL 注入、XSS 防护 |
| `django-tdd` | 使用 pytest-django、factory_boy、mocking、coverage 进行 Django 测试 |
| `django-verification` | Django 验证循环：迁移、代码检查、测试、安全扫描 |
| `laravel-patterns` | Laravel 架构模式：路由、控制器、Eloquent、队列、缓存 |
| `laravel-security` | Laravel 安全：认证、策略、CSRF、批量赋值、速率限制 |
| `laravel-tdd` | 使用 PHPUnit 和 Pest、factories、fakes、coverage 进行 Laravel 测试 |
| `laravel-verification` | Laravel 验证：代码检查、静态分析、测试、安全扫描 |
| `frontend-patterns` | React、Next.js、状态管理、性能、UI 模式 |
| `frontend-slides` | 零依赖 HTML 演示文稿、样式预览及 PPTX 转网页 |
| `golang-patterns` | 地道的 Go 模式，构建健壮 Go 应用的约定 |
| `golang-testing` | Go 测试：表格驱动测试、子测试、基准测试、模糊测试 |
| `java-coding-standards` | Spring Boot 和 Quarkus 的 Java 编码标准：命名、不可变性、Optional、流式 API、CDI |
| `python-patterns` | Pythonic 惯用法、PEP 8、类型提示、最佳实践 |
| `python-testing` | 使用 pytest、TDD、fixtures、mocking、参数化进行 Python 测试 |
| `quarkus-patterns` | Quarkus 架构、Camel 消息传递、CDI 服务、Panache 数据访问 |
| `quarkus-security` | Quarkus 安全：JWT/OIDC、RBAC、输入验证、密钥管理 |
| `quarkus-tdd` | 使用 JUnit 5、Mockito、REST Assured、Camel 测试进行 Quarkus TDD |
| `quarkus-verification` | Quarkus 验证：构建、静态分析、测试、原生编译 |
| `springboot-patterns` | Spring Boot 架构、REST API、分层服务、缓存、异步 |
| `springboot-security` | Spring Security：认证/授权、验证、CSRF、密钥、速率限制 |
| `springboot-tdd` | 使用 JUnit 5、Mockito、MockMvc、Testcontainers 进行 Spring Boot TDD |
| `springboot-verification` | Spring Boot 验证：构建、静态分析、测试、安全扫描 |

**类别：数据库 (3 个 skills)**

| Skill | 描述 |
|-------|------|
| `clickhouse-io` | ClickHouse 模式、查询优化、分析、数据工程 |
| `jpa-patterns` | JPA/Hibernate 实体设计、关系映射、查询优化、事务 |
| `postgres-patterns` | PostgreSQL 查询优化、模式设计、索引、安全 |

**类别：工作流与质量 (8 个 skills)**

| Skill | 描述 |
|-------|------|
| `continuous-learning` | 旧版 v1 Stop-hook 会话模式提取；新安装建议使用 `continuous-learning-v2` |
| `continuous-learning-v2` | 基于本能的学习，带有置信度评分，可演变为 skills、agents 以及可选的旧版命令垫片 (legacy command shims) |
| `eval-harness` | 用于评估驱动开发 (EDD) 的正式评估框架 |
| `iterative-retrieval` | 针对子 agent (subagent) 上下文问题的渐进式上下文优化 |
| `security-review` | 安全清单：认证、输入、密钥、API、支付功能 |
| `strategic-compact` | 在逻辑间隔处建议手动上下文压缩 |
| `tdd-workflow` | 强制执行 TDD，覆盖率 80%+：单元测试、集成测试、端到端测试 |
| `verification-loop` | 验证和质量循环模式 |

**类别：商业与内容 (5 个 skills)**

| Skill | 描述 |
|-------|------|
| `article-writing` | 使用提供的语调，基于笔记、示例或源文档进行长文写作 |
| `content-engine` | 多平台社交内容、脚本和内容再利用工作流 |
| `market-research` | 注明来源的市场、竞争对手、基金和技术研究 |
| `investor-materials` | 融资演示文稿、一页概览、投资者备忘录和财务模型 |
| `investor-outreach` | 个性化的投资者冷邮件、温暖引荐和跟进 |

**类别：研究与 API (2 个 skills)**

| Skill | 描述 |
|-------|------|
| `deep-research` | 使用 firecrawl 和 exa MCP 进行多来源深度研究，生成附有引用的报告 |
| `exa-search` | 通过 Exa MCP 进行神经搜索，用于网页、代码、公司和人员研究 |

`claude-api` 是 Anthropic 的规范 skill。当你需要官方 Claude API 工作流而非 ECC 捆绑版本时，从 [`anthropics/skills`](https://github.com/anthropics/skills) 安装。

**类别：社交与内容分发 (2 个 skills)**

| Skill | 描述 |
|-------|------|
| `x-api` | X/Twitter API 集成，用于发文、话题串、搜索和分析 |
| `crosspost` | 多平台内容分发，适配各平台原生格式 |

**类别：媒体生成 (2 个 skills)**

| Skill | 描述 |
|-------|------|
| `fal-ai-media` | 通过 fal.ai MCP 的统一 AI 媒体生成（图像、视频、音频） |
| `video-editing` | AI 辅助视频编辑，用于剪辑、组织和增强真实素材 |

**类别：编排 (1 个 skill)**

| Skill | 描述 |
|-------|------|
| `dmux-workflows` | 使用 dmux 进行多 agent 编排，支持并行 agent 会话 |

**独立模板**

| Skill | 描述 |
|-------|------|
| `docs/examples/project-guidelines-template.md` | 用于创建项目专属 skills 的模板 |

### 2d：执行安装

对于每个选中的 skill，从正确的源根目录复制整个 skill 目录：

```bash
# 核心 skills 位于 .agents/skills/ 下
cp -R "$ECC_ROOT/.agents/skills/<skill-name>" "$TARGET/skills/"

# 小众 skills 位于 skills/ 下
cp -R "$ECC_ROOT/skills/<skill-name>" "$TARGET/skills/"
```

遍历通配符来源目录时，切勿将带有尾部斜杠的源路径直接传给 `cp`。应明确使用目录路径作为目标名称：

```bash
cp -R "${src%/}" "$TARGET/skills/$(basename "${src%/}")"
```

注意：`continuous-learning` 和 `continuous-learning-v2` 有额外文件（config.json、hooks、scripts）— 确保复制整个目录，而不仅仅是 SKILL.md。

---

## 步骤 3：选择并安装 Rules

使用 `AskUserQuestion` 搭配 `multiSelect: true`：

```
Question: "你想安装哪些规则集？"
Options:
  - "通用规则 (推荐)" — "与语言无关的原则：编码风格、git 工作流、测试、安全等（8 个文件）"
  - "TypeScript/JavaScript" — "TS/JS 模式、钩子、使用 Playwright 进行测试（5 个文件）"
  - "Python" — "Python 模式、pytest、black/ruff 格式化（5 个文件）"
  - "Go" — "Go 模式、表格驱动测试、gofmt/staticcheck（5 个文件）"
```

执行安装：
```bash
# 通用规则
cp -r $ECC_ROOT/rules/common $TARGET/rules/common

# 语言特定规则（保留按语言划分的目录结构）
cp -r $ECC_ROOT/rules/typescript $TARGET/rules/typescript   # 如选中
cp -r $ECC_ROOT/rules/python $TARGET/rules/python            # 如选中
cp -r $ECC_ROOT/rules/golang $TARGET/rules/golang            # 如选中
```

**重要**：如果用户选中了语言特定规则但未选中通用规则，请警告他们：
> "语言特定规则是对通用规则的扩展。未安装通用规则可能导致覆盖不完整。是否也安装通用规则？"

---

## 步骤 4：安装后验证

安装后，执行以下自动化检查：

### 4a：验证文件存在性

列出所有已安装的文件，确认它们存在于目标位置：
```bash
ls -la $TARGET/skills/
ls -la $TARGET/rules/
```

### 4b：检查路径引用

扫描所有已安装的 `.md` 文件中的路径引用：
```bash
grep -rn "~/.claude/" $TARGET/skills/ $TARGET/rules/
grep -rn "../common/" $TARGET/rules/
grep -rn "skills/" $TARGET/skills/
```

**对于项目级安装**，标记任何引用 `~/.claude/` 路径的情况：
- 如果某个 skill 引用了 `~/.claude/settings.json` — 这通常没问题（设置始终是用户级的）
- 如果某个 skill 引用了 `~/.claude/skills/` 或 `~/.claude/rules/` — 如果仅安装在项目级，这可能会出现问题
- 如果某个 skill 按名称引用了另一个 skill — 检查被引用的 skill 是否也已安装

### 4c：检查 Skill 之间的交叉引用

有些 skills 会引用其他 skills。验证这些依赖关系：
- `django-tdd` 可能引用 `django-patterns`
- `laravel-tdd` 可能引用 `laravel-patterns`
- `quarkus-tdd` 可能引用 `quarkus-patterns`
- `springboot-tdd` 可能引用 `springboot-patterns`
- `continuous-learning-v2` 引用 `~/.claude/homunculus/` 目录
- `python-testing` 可能引用 `python-patterns`
- `golang-testing` 可能引用 `golang-patterns`
- `crosspost` 引用 `content-engine` 和 `x-api`
- `deep-research` 引用 `exa-search`（互补的 MCP 工具）
- `fal-ai-media` 引用 `videodb`（互补的媒体 skill）
- `x-api` 引用 `content-engine` 和 `crosspost`
- 语言特定规则引用 `common/` 对应规则

### 4d：报告问题

对于发现的每个问题，报告：
1. **文件 (File)**：包含问题引用的文件
2. **行号 (Line)**：行号
3. **问题 (Issue)**：具体问题描述（例如"引用了 ~/.claude/skills/python-patterns，但 python-patterns 未安装"）
4. **建议修复 (Suggested fix)**：建议的操作（例如"安装 python-patterns skill"或"将路径更新为 .claude/skills/"）

---

## 步骤 5：优化已安装文件（可选）

使用 `AskUserQuestion`：

```
Question: "你是否想针对你的项目优化已安装的文件？"
Options:
  - "优化 skills" — "移除不相关章节、调整路径、适配你的技术栈"
  - "优化 rules" — "调整覆盖率目标、添加项目特定模式、自定义工具配置"
  - "两者都优化" — "对所有已安装文件进行全面优化"
  - "跳过" — "保持所有文件原样"
```

### 如果优化 skills：
1. 读取每个已安装的 SKILL.md
2. 询问用户项目的技术栈（如果尚不清楚）
3. 对每个 skill，建议移除不相关的章节
4. 在安装目标处原地编辑 SKILL.md 文件（非源仓库）
5. 修复步骤 4 中发现的路径问题

### 如果优化 rules：
1. 读取每个已安装的规则 .md 文件
2. 询问用户的偏好：
   - 测试覆盖率目标（默认 80%）
   - 偏好的格式化工具
   - Git 工作流约定
   - 安全需求
3. 在安装目标处原地编辑规则文件

**关键**：仅修改安装目标 (`$TARGET/`) 中的文件，**绝不**修改源 ECC 仓库 (`$ECC_ROOT/`) 中的文件。

---

## 步骤 6：安装总结

清理从 `/tmp` 克隆的仓库：

```bash
rm -rf /tmp/everything-claude-code
```

然后打印总结报告：

```
## ECC 安装完成

### 安装目标
- 级别： [用户级 / 项目级 / 两者]
- 路径： [目标路径]

### 已安装 Skills（[数量]）
- skill-1, skill-2, skill-3, ...

### 已安装 Rules（[数量]）
- common（8 个文件）
- typescript（5 个文件）
- ...

### 验证结果
- 发现 [数量] 个问题，已修复 [数量] 个
- [列出任何剩余问题]

### 已应用的优化
- [列出所做的更改，或"无"]
```

---

## 故障排除

### "Skills 未被 Claude Code 识别"
- 确认 skill 目录中包含 `SKILL.md` 文件（而非仅松散 .md 文件）
- 对于用户级：检查 `~/.claude/skills/<skill-name>/SKILL.md` 是否存在
- 对于项目级：检查 `.claude/skills/<skill-name>/SKILL.md` 是否存在

### "Rules 未生效"
- Rules 是扁平文件，不在子目录中：`$TARGET/rules/coding-style.md`（正确）vs `$TARGET/rules/common/coding-style.md`（扁平安装时错误）
- 安装 rules 后重启 Claude Code

### "项目级安装后出现路径引用错误"
- 某些 skills 假定使用 `~/.claude/` 路径。运行步骤 4 的验证来查找并修复这些问题。
- 对于 `continuous-learning-v2`，`~/.claude/homunculus/` 目录始终是用户级的 — 这是预期行为，并非错误。
