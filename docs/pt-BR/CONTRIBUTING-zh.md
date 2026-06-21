# 为 Everything Claude Code 做贡献 (Contributing to the Everything Claude Code)

感谢您想要贡献！本仓库是 Claude Code 用户的一个社区资源。

## 目录 (Table of Contents)

- [我们在寻找什么](#我们在寻找什么)
- [快速开始](#快速开始)
- [贡献 Skills](#贡献-skills)
- [贡献 Agents](#贡献-agents)
- [贡献 Hooks](#贡献-hooks)
- [贡献 Commands](#贡献-commands)
- [MCP 与文档（例如 Context7）](#mcp-与文档例如-context7)
- [跨平台与翻译](#跨平台与翻译)
- [Pull Request 流程](#pull-request-流程)

---

## 我们在寻找什么 (What We Are Looking For)

### 代理 (Agents)
能够出色处理特定任务的新代理：
- 特定语言的审查员（Python、Go、Rust）
- 框架专家（Django、Rails、Laravel、Spring）
- DevOps 专家（Kubernetes、Terraform、CI/CD）
- 领域专家（ML 流水线、数据工程、移动端）

### 技能 (Skills)
工作流定义和领域知识：
- 语言最佳实践
- 框架模式
- 测试策略
- 架构指南

### 钩子 (Hooks)
实用的自动化：
- 代码检查/格式化钩子
- 安全检查
- 验证钩子
- 通知钩子

### 命令 (Commands)
调用有用工作流的斜杠命令 (slash commands)：
- 部署命令
- 测试命令
- 代码生成命令

---

## 快速开始 (Quick Start)

```bash
# 1. Fork 并克隆
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code

# 2. 创建分支
git checkout -b feat/minha-contribuicao

# 3. 添加您的贡献（请参阅以下各节）

# 4. 本地测试
cp -r skills/minha-skill ~/.claude/skills/  # 针对 skills
# 然后使用 Claude Code 进行测试

# 5. 提交 PR
git add . && git commit -m "feat: adicionar minha-skill" && git push -u origin feat/minha-contribuicao
```

---

## 贡献 Skills (Contributing with Skills)

Skills 是 Claude Code 根据上下文加载的知识模块。

### 目录结构 (Directory Structure)

```
skills/
└── nome-da-sua-skill/
    └── SKILL.md
```

### SKILL.md 模板 (SKILL.md Template)

```markdown
---
name: nome-da-sua-skill
description: Breve descrição mostrada na lista de skills
origin: ECC
---

# Título da Sua Skill

Breve visão geral do que esta skill cobre.

## Conceitos Principais

Explique padrões e diretrizes chave.

## Exemplos de Código

\`\`\`typescript
// Inclua exemplos práticos e testados
function exemplo() {
  // Código bem comentado
}
\`\`\`

## Melhores Práticas

- Diretrizes acionáveis
- O que fazer e o que não fazer
- Armadilhas comuns a evitar

## Quando Usar

Descreva cenários onde esta skill se aplica.
```

### Skill 检查清单 (Skill Checklist)

- [ ] 聚焦于一个领域/技术
- [ ] 包含实用的代码示例
- [ ] 不超过 500 行
- [ ] 使用清晰的章节标题
- [ ] 已使用 Claude Code 进行测试

### Skills 示例 (Skill Examples)

| Skill | 用途 |
|-------|------|
| `coding-standards/` | TypeScript/JavaScript 标准 |
| `frontend-patterns/` | React 和 Next.js 最佳实践 |
| `backend-patterns/` | API 和数据库模式 |
| `security-review/` | 安全检查清单 |

---

## 贡献 Agents (Contributing with Agents)

Agents 是通过 Task 工具调用的专业化助手。

### 文件位置 (File Location)

```
agents/nome-do-seu-agente.md
```

### Agent 模板 (Agent Template)

```markdown
---
name: nome-do-seu-agente
description: O que este agente faz e quando o Claude deve invocá-lo. Seja específico!
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

Você é um especialista em [função].

## Seu Papel

- Responsabilidade principal
- Responsabilidade secundária
- O que você NÃO faz (limites)

## Fluxo de Trabalho

### Passo 1: Entender
Como você aborda a tarefa.

### Passo 2: Executar
Como você realiza o trabalho.

### Passo 3: Verificar
Como você valida os resultados.

## Formato de Saída

O que você retorna ao usuário.

## Exemplos

### Exemplo: [Cenário]
Entrada: [o que o usuário fornece]
Ação: [o que você faz]
Saída: [o que você retorna]
```

### Agent 字段 (Agent Fields)

| 字段 | 描述 | 选项 |
|------|------|------|
| `name` | 小写，使用连字符 | `code-reviewer` |
| `description` | 用于决定何时调用 | 请具体说明！ |
| `tools` | 仅包含必要的工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task` |
| `model` | 复杂程度 | `haiku`（简单）、`sonnet`（编码）、`opus`（复杂） |

### 示例 Agents (Example Agents)

| Agent | 用途 |
|-------|------|
| `tdd-guide.md` | 测试驱动开发 |
| `code-reviewer.md` | 代码审查 |
| `security-reviewer.md` | 安全扫描 |
| `build-error-resolver.md` | 构建错误修复 |

---

## 贡献 Hooks (Contributing with Hooks)

Hooks 是由 Claude Code 事件触发的自动化行为。

### 文件位置 (File Location)

```
hooks/hooks.json
```

### Hook 类型 (Hook Types)

| 类型 | 触发器 | 使用场景 |
|------|--------|----------|
| `PreToolUse` | 工具执行前 | 验证、警告、阻止 |
| `PostToolUse` | 工具执行后 | 格式化、检查、通知 |
| `SessionStart` | 会话开始 | 加载上下文 |
| `Stop` | 会话结束 | 清理、审计 |

### Hook 格式 (Hook Format)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "tool == \"Bash\" && tool_input.command matches \"rm -rf /\"",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Hook] BLOQUEADO: Comando perigoso' && exit 1"
          }
        ],
        "description": "Bloquear comandos rm perigosos"
      }
    ]
  }
}
```

### 匹配器语法 (Matcher Syntax)

```javascript
// 匹配特定工具
tool == "Bash"
tool == "Edit"
tool == "Write"

// 匹配输入模式
tool_input.command matches "npm install"
tool_input.file_path matches "\\.tsx?$"

// 组合条件
tool == "Bash" && tool_input.command matches "git push"
```

### Hook 检查清单 (Hook Checklist)

- [ ] 匹配器是具体的（不过度宽泛）
- [ ] 包含清晰的错误/信息提示
- [ ] 使用正确的退出码（`exit 1` 阻止，`exit 0` 允许）
- [ ] 已进行全面测试
- [ ] 有描述说明

---

## 贡献 Commands (Contributing with Commands)

Commands 是用户通过 `/nome-do-comando` 调用的操作。

### 文件位置 (File Location)

```
commands/seu-comando.md
```

### Command 模板 (Command Template)

```markdown
---
description: Breve descrição mostrada em /help
---

# Nome do Comando

## Propósito

O que este comando faz.

## Uso

\`\`\`
/seu-comando [args]
\`\`\`

## Fluxo de Trabalho

1. Primeiro passo
2. Segundo passo
3. Passo final

## Saída

O que o usuário recebe.
```

---

## MCP 与文档（例如 Context7）

Skills 和 agents 可以使用 **MCP (Model Context Protocol)** 工具获取最新数据，而不仅仅依赖训练数据。这对文档尤其有用。

- **Context7** 是一个 MCP 服务器，提供 `resolve-library-id` 和 `query-docs`。当用户询问有关库、框架或 API 的问题时使用，以使答案反映最新文档。
- 在贡献依赖实时文档的 **skills** 时，描述如何使用相关的 MCP 工具。
- 在贡献回答文档/API 相关问题的 **agents** 时，在 agent 的 tools 中包含 Context7 的 MCP 工具名称。

---

## 跨平台与翻译 (Cross-platform and Translations)

### Skills 子集（Codex 和 Cursor）

ECC 为其他工具链提供了 skills 子集：

- **Codex:** `.agents/skills/` — 在 `agents/openai.yaml` 中列出的 skills 会被 Codex 加载。
- **Cursor:** `.cursor/skills/` — 为 Cursor 包含了一个 skills 子集。

当**添加一个新的 skill** 且该 skill 需要在 Codex 或 Cursor 中可用时：

1. 照常在 `skills/nome-da-sua-skill/` 中添加该 skill。
2. 如果需要在 **Codex** 中可用，将其添加到 `.agents/skills/`，并确保在 `agents/openai.yaml` 中引用（如有必要）。
3. 如果需要在 **Cursor** 中可用，将其添加到 `.cursor/skills/`。

### 翻译 (Translations)

翻译文件放在 `docs/` 目录下（例如：`docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`、`docs/ko-KR`、`docs/pt-BR`）。如果您修改了已翻译的 agents、commands 或 skills，请考虑更新相应的翻译文件或提交一个 issue。

---

## Pull Request 流程 (Pull Request Process)

### 1. PR 标题格式 (PR Title Format)

```
feat(skills): adicionar skill rust-patterns
feat(agents): adicionar agente api-designer
feat(hooks): adicionar hook auto-format
fix(skills): atualizar padrões React
docs: melhorar guia de contribuição
docs(pt-BR): adicionar tradução para português brasileiro
```

### 2. PR 描述 (PR Description)

```markdown
## Resumo
O que você está adicionando e por quê.

## Tipo
- [ ] Skill
- [ ] Agente
- [ ] Hook
- [ ] Comando
- [ ] Docs / Tradução

## Testes
Como você testou isso.

## Checklist
- [ ] Segue as diretrizes de formato
- [ ] Testado com o Claude Code
- [ ] Sem informações sensíveis (chaves de API, caminhos)
- [ ] Descrições claras
```

### 3. 审查流程 (Review Process)

1. 维护者在 48 小时内进行审查
2. 如有反馈请进行处理
3. 通过后合并到主分支 (main)

---

## 指导原则 (Guidelines)

### 应当做 (Do)
- 保持贡献聚焦且模块化
- 包含清晰的描述
- 提交前进行测试
- 遵循现有模式
- 记录依赖关系

### 不应当做 (Don't)
- 包含敏感数据（API 密钥、令牌、路径）
- 添加过于复杂或小众的配置
- 提交未经测试的贡献
- 创建已有功能的重复内容

---

## 文件命名 (File Naming)

- 使用小写加连字符：`python-reviewer.md`
- 命名要描述性强：`tdd-workflow.md` 而不是 `workflow.md`
- 命令名称与文件名一致

---

## 有疑问？(Questions?)

- **Issues:** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter:** [@affaanmustafa](https://x.com/affaanmustafa)

---

感谢您的贡献！让我们一起构建一个优秀的资源。
