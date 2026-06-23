---
name: inherit-legacy-style
description: 遗留项目风格继承技能。当用户输入 /inherit-legacy-style，或当将 AI 编码代理接入（onboarding）到手写遗留项目并需要防止"风格漂移 (style drift)"（模型将其预训练的主流惯用风格强加于项目）时使用。语言和框架无关——它仅对齐元架构 (meta-architecture)，而非语法。一旦运行，它将作为所有后续编码任务的行为约束。请勿用于纯研究或与代码风格对齐无关的一次性问题。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
allowed-tools: Read, Glob, Grep, Bash, Edit, Write, AskUserQuestion
---

# 继承遗留项目风格 (Inherit Legacy Style)

通过在代码库中扫描 4 个元架构 (meta-architecture) 维度的隐式约定，一次一个地与用户解决冲突，并将共识凝结为可执行的 `.ai-style-rules.md`，防止 AI 在遗留项目中的代码风格漂移 (style drift)。完全语言和框架无关。

## 何时激活 (When to Activate)

- 用户输入 `/inherit-legacy-style`
- 用户提及将 AI 接入 (onboarding) 到手写遗留项目
- 用户担心 AI 生成的代码与现有项目约定产生"漂移 (drifting)"
- 用户想要提取并编纂其项目的隐式编码规则

## 何时使用 (When to Use)

当你需要保留遗留项目风格并防止 AI 导致的风格漂移时使用此技能。触发条件见上方**何时激活 (When to Activate)**。

## 前置条件 (Prerequisites)

- Git（推荐；非 Git 项目回退到文件时间戳用于增量模式）
- 项目根目录的读/写权限（生成 `.ai-style-rules.md` 和可选的 `CLAUDE.md`）

## 工作流 (Workflow)

### 步骤 0 — 自动检测模式 (Auto-Detect Mode)

静默检查项目根目录是否存在 `.ai-style-rules.md`：

| 文件是否存在？ | 模式 |
|---|---|
| 否 | **分支 A — 首次全量扫描 (First-time Full-Scan)** |
| 是 | **分支 B — 增量嗅探 (Incremental Sniff)** |

一行宣布模式，然后继续——绝不让用户选择。

### 分支 A — 首次全量扫描 (First-time Full-Scan)

**1. 衡量规模，选择扫描层级 (Measure scale, pick a scanning tier)**

```bash
git ls-files | grep -cE '\.(js|ts|jsx|tsx|vue|py|go|rs|java|kt|rb|php|cs|swift|c|cpp|h)$'
```

| 层级 | 源文件数 | 策略 |
|---|---|---|
| 小 (Small) | ≤ 50 | 逐源码完整精读 |
| 中 (Medium) | 50–500 | 基础设施层完整读取；业务层每个维度采样 2–3 个 |
| 大 (Large) | ≥ 500 | 严格采样 + 预算上限；先 `--stat` 摘要，再进行定向读取 |

**2. 沿 4 个维度扫描 (Scan along 4 dimensions)**

1. **文件结构 (File Anatomy)** — 文件内声明顺序（imports → types → main logic → helpers → export）
2. **状态与控制流 (State & Control Flow)** — 异步状态、分页、标志位的命名约定
3. **基础设施 (Infrastructure)** — 横切工具类的位置（拦截器、格式化器、中间件）
4. **错误处理 (Error Handling)** — try/catch 与全局拦截器与 Result 返回值；空值检查习惯

**3. 应用信号阈值降噪 (Apply signal-threshold noise reduction)**

在打断用户之前，评估信号强度：

- **弱信号 (Weak signal)** → 自动抑制：少数派 <5% 且数量 <10 → 多数派胜出，少数派放入 DONTs
- **强信号 (Strong signal)** → 深入追问：接近五五开，或在核心维度上存在语义分歧
- **小项目例外 (Small-project exception)**：源文件 ≤50，"3 vs 2"不是多数派 → 深入追问

**4. 一次一个地解决冲突（追问协议 (Grilling Protocol)）**

对于每个强信号冲突，呈现恰好一个问题，附带 4 个选项：

> 证据 (Evidence)：`pathA` 使用风格 X，`pathB` 使用风格 Y
> 警告 (WARNING)：风险：混合两者会破坏项目风格
> 选择 (Choose)：`1` 遵循 X  `2` 遵循 Y  `3` 这是演进，更新规则  `4` 我有新规则

暂停直到用户回答，然后继续处理下一个冲突。绝不堆叠问题。

**5. 生成 `.ai-style-rules.md`**，包含三个必需部分：
- **[金标文件 (Golden Files)]** — 真实示例路径，附有它们展示的内容说明
- **[命名与状态控制规则 (Naming & State-Control Rules)]** — 具体、可检查的约定
- **[禁止项 (DONTs)]** — 不得传播的反模式

**6. 安装持久钩子 (Install the persistent hook)**

询问用户执行强度（使用 `AskUserQuestion`）：

| 选项 | 机制 |
|---|---|
| **1** 软钩子 (Soft hook)（推荐） | 将 `@.ai-style-rules.md` 引用写入项目 `CLAUDE.md` |
| **2** 硬钩子 (Hard hook) | 软钩子 + `settings.json` 中的 `PreToolUse[Write|Edit|MultiEdit]` 钩子 |
| **3** 无钩子 (No hook) | 保留规则文件；用户手动引用 |

### 分支 B — 增量嗅探 (Incremental Sniff)

1. 读取现有的 `.ai-style-rules.md`；如果有提交指纹，`git diff <last_hash> HEAD --stat` 定位差异
2. 读取最近的 Git 变更（`git log -3 --stat` → 按需检查可疑文件）
3. 对于过大的差异（数百个文件）：仅 `--stat` 摘要 + 采样最大的变更
4. 将新代码与已记录规则比较 → 冲突进入追问协议 (Grilling Protocol)
5. 在 `.ai-style-rules.md` 末尾追加演进日志（绝不覆盖旧规则）

### 每轮执行 (Per-Turn Enforcement)

当 `.ai-style-rules.md` 在上下文中（通过 CLAUDE.md 加载）时，每个编写代码的任务必须在推理链中以**合规声明 (compliance declaration)** 开头，指明正在遵循的示例和正在避免的禁止项 (DONTs)。

## 工作原理 (How It Works)

此技能通过 `.ai-style-rules.md` 的存在自动检测是首次运行还是增量运行：

- **首次运行（分支 A）** — 衡量项目规模，在 4 个元架构 (meta-architecture) 维度（文件结构、状态与控制流、基础设施、错误处理）扫描代码库，应用信号阈值降噪以抑制弱冲突，一次一个地与用户解决强信号冲突，生成包含金标文件 (Golden Files) / 命名规则 (Naming Rules) / 禁止项 (DONTs) 的 `.ai-style-rules.md`，并提供可选的执行钩子。
- **增量运行（分支 B）** — 读取现有规则，检查最近的 Git 差异以发现新的或冲突的模式，对发现的任何冲突运行相同的一次一个追问协议，并追加演进日志而不覆盖现有规则。
- **每轮执行 (Per-Turn Enforcement)** — 当通过 `CLAUDE.md` 钩接时，每个编写代码的任务以合规声明开头，指明正在遵循的示例和正在避免的禁止项 (DONTs)。

## 输出规范 (Output Specification)

- 项目根目录下的 `.ai-style-rules.md`（头部包含提交指纹 + 规模层级）
- 可选的 `CLAUDE.md`，包含 `@.ai-style-rules.md` 引用
- 演进日志以 `### [YYYY-MM-DD] 风格演进日志 (Style Evolution Log)` 条目追加

## 反模式 (Anti-Patterns)

- 失败：不要跳过规模衡量步骤——对 30 个文件的项目进行采样会"饿死"它；对 5,000 个文件的仓库进行全量扫描会爆炸
- 失败：不要同时堆叠多个冲突问题——追问严格一次一个
- 失败：不要在增量模式下覆盖旧规则——始终追加演进日志
- 失败：不要未经询问就默认使用"硬钩子"——执行强度由用户决定
- 失败：不要评判语法或技术栈质量——此技能仅对齐元架构 (meta-architecture)
- 失败：不要从示例文件中复制 bug——重用结构，标记缺陷

## 最佳实践 (Best Practices)

- 在扫描前用一行宣布检测到的模式（首次 vs 增量）和规模层级
- 对于大型项目，先读取 `--stat` 摘要，然后对可疑文件进行定向 `Read`
- 让信号阈值处理噪音——843 vs 8 的命名分歧应自动解决，无需用户干预
- 当对信号强度不确定时，倾向于询问
- CLAUDE.md 软钩子 (`@.ai-style-rules.md`) 通常足够；只有当用户想要机械执行时才使用硬钩子

## 相关技能 (Related Skills)

- `init` — 使用代码库文档初始化新的 CLAUDE.md
- `code-review` — 审查差异的正确性和风格问题
- `simplify` — 审查代码的重用和简化机会

## 示例 (Examples)

1. **首次接入 (First-time onboarding)**
   - 用户："帮我将 AI 接入这个较旧的代码库，不改变其风格。"
   - 操作：运行分支 A 全量扫描 → 衡量规模 → 扫描 4 个维度 → 追问冲突 → 生成 `.ai-style-rules.md` → 提供钩子强度（软/硬/无）。

2. **团队变更后的增量更新 (Incremental update after team changes)**
   - 用户："我们添加了一个新模块；保持现有风格规则不变。"
   - 操作：运行分支 B 增量嗅探 → 将 Git 变更与已记录规则比较 → 追问任何新冲突 → 追加演进日志，不覆盖。

3. **通过 CLAUDE.md 执行禁止项 (Enforcing DONTs via CLAUDE.md)**
   - 用户："确保所有新代码与项目规则保持一致。"
   - 操作：安装软钩子 → `.ai-style-rules.md` 每次会话自动加载 → 每个编写代码的任务以合规声明开头，重用示例模式并避免禁止项 (DONTs)。
