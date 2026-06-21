# ECC 选择性安装设计 (ECC Selective Install Design)

## 目的 (Purpose)

本文档定义了 ECC 面向用户的选择性安装设计。

它是对 `docs/SELECTIVE-INSTALL-ARCHITECTURE.md` 的补充，后者侧重于内部运行时架构和代码边界。

本文档首先回答产品和运维人员的问题：

- 用户如何选择 ECC 组件
- CLI 应该带来怎样的体验
- 应该存在什么样的配置文件
- 安装在不同 harness 目标上应如何表现
- 该设计如何映射到当前的 ECC 代码库，且无需重写

## 问题 (Problem)

尽管仓库现在已具备初步的 manifest 和生命周期支持，但如今的 ECC 仍然感觉像一个大型的载荷安装器。

用户需要一个更简单的心理模型：

- 安装基础基线
- 添加他们实际使用的语言包
- 添加他们实际想要的框架配置
- 添加可选的能力包，如安全、研究或编排

选择性安装系统应该让 ECC 感觉可组合，而非全有或全无。

在当前的基底中，面向用户的组件仍是一个覆盖在较粗粒度内部安装模块之上的别名层。这意味着在模块选择层面，包含/排除已经很有用，但在底层模块图被更精细地拆分之前，一些文件级别的边界仍然不够完善。

## 目标 (Goals)

1. 让用户能够快速安装一个较小的默认 ECC 占用。
2. 让用户能够从可复用的组件族中组合安装：
   - 核心规则
   - 语言包
   - 框架包
   - 能力包
   - 目标/平台配置
3. 在 Claude、Cursor、Antigravity、Codex 和 OpenCode 之间保持一致的用户体验。
4. 让安装保持可检查、可修复和可卸载。
5. 在推广期间保持与当前 `ecc-install typescript` 风格的向后兼容。

## 非目标 (Non-Goals)

- 第一阶段不将 ECC 打包成多个 npm 包
- 不构建远程市场
- 同一阶段不构建完整的控制面板 UI
- 在选择性安装上线前不解决所有技能分类问题

## 用户体验原则 (User Experience Principles)

### 1. 从小开始 (Start Small)

用户应该能够通过一条命令完成一个有用的 ECC 安装：

```bash
ecc install --target claude --profile core
```

默认体验不应假定用户需要所有技能族和所有框架。

### 2. 按意图构建 (Build Up By Intent)

用户应该以以下方式思考：

- "我需要开发者基线"
- "我需要 TypeScript 和 Python"
- "我想要 Next.js 和 Django"
- "我想要安全包"

用户不应该需要了解原始的内部仓库路径。

### 3. 变更前预览 (Preview Before Mutation)

每条安装路径都应支持 dry-run 计划：

```bash
ecc install --target cursor --profile developer --with lang:typescript --with framework:nextjs --dry-run
```

计划应清晰地展示：

- 选中的组件
- 跳过的组件
- 目标根目录
- 受管路径
- 预期的 install-state 位置

### 4. 本地配置应是一等公民 (Local Configuration Should Be First-Class)

团队应该能够提交项目级别的安装配置并使用：

```bash
ecc install --config ecc-install.json
```

这使得安装在不同贡献者和 CI 之间具有确定性。

## 组件模型 (Component Model)

当前的 manifest 已经使用了安装模块和 profile。面向用户的设计应保持该内部结构，但将其呈现为四个主要组件族。

近期实现说明：某些面向用户的组件 ID 仍然解析到共享的内部模块，尤其是在语言/框架层。catalog 能够立即改善用户体验，同时为后续阶段实现更细粒度的模块划分保留清晰的路径。

### 1. 基线 (Baseline)

这些是 ECC 的默认构建块：

- 核心规则
- 基线 agents
- 核心 commands
- 运行时 hooks
- 平台配置
- 工作流质量原语

当前内部模块示例：

- `rules-core`
- `agents-core`
- `commands-core`
- `hooks-runtime`
- `platform-configs`
- `workflow-quality`

### 2. 语言包 (Language Packs)

语言包将规则、指南和工作流按照语言生态系统进行分组。

示例：

- `lang:typescript`
- `lang:python`
- `lang:go`
- `lang:java`
- `lang:rust`

每个语言包应解析为一个或多个内部模块加上特定目标的资源。

### 3. 框架包 (Framework Packs)

框架包位于语言包之上，引入特定框架的规则、技能和可选设置。

示例：

- `framework:react`
- `framework:nextjs`
- `framework:django`
- `framework:springboot`
- `framework:laravel`

框架包应适当地依赖正确的语言包或基线原语。

### 4. 能力包 (Capability Packs)

能力包是跨领域的 ECC 功能集合。

示例：

- `capability:security`
- `capability:research`
- `capability:orchestration`
- `capability:media`
- `capability:content`

这些应映射到当前已在 manifest 中引入的模块族。

## 配置文件 (Profiles)

配置文件仍然是最快的入门方式。

推荐的面向用户的 profile：

- `core`
  最小基线，适合大多数尝试 ECC 用户的安全默认值
- `developer`
  活跃软件工程工作的最佳默认值
- `security`
  基线加上安全强化指南
- `research`
  基线加上研究/内容/调查工具
- `full`
  所有已分类且当前支持的内容

配置文件应与额外的 `--with` 和 `--without` 标志组合使用。

示例：

```bash
ecc install --target claude --profile developer --with lang:typescript --with framework:nextjs --without capability:orchestration
```

## 建议的 CLI 设计 (Proposed CLI Design)

### 主要命令 (Primary Commands)

```bash
ecc install
ecc plan
ecc list-installed
ecc doctor
ecc repair
ecc uninstall
ecc catalog
```

### Install CLI

建议的形式：

```bash
ecc install [--target <target>] [--profile <name>] [--with <component>]... [--without <component>]... [--config <path>] [--dry-run] [--json]
```

示例：

```bash
ecc install --target claude --profile core
ecc install --target cursor --profile developer --with lang:typescript --with framework:nextjs
ecc install --target antigravity --with capability:security --with lang:python
ecc install --config ecc-install.json
```

### Plan CLI

建议的形式：

```bash
ecc plan [same selection flags as install]
```

目的：

- 生成预览而不实际变更
- 作为选择性安装的规范调试界面

### Catalog CLI

建议的形式：

```bash
ecc catalog profiles
ecc catalog components
ecc catalog components --family language
ecc catalog show framework:nextjs
```

目的：

- 让用户无需阅读文档即可发现有效的组件名称
- 让配置文件编写更加平易近人

### 兼容性 CLI (Compatibility CLI)

以下传统流程在迁移期间应仍然有效：

```bash
ecc-install typescript
ecc-install --target cursor typescript
ecc typescript
```

在内部，这些应归一化到新的请求模型，并以与现代安装相同的方式写入 install-state。

## 建议的配置文件 (Proposed Config File)

### 文件名 (Filename)

推荐的默认值：

- `ecc-install.json`

可选的未来支持：

- `.ecc/install.json`

### 配置结构 (Config Shape)

```json
{
  "$schema": "./schemas/ecc-install-config.schema.json",
  "version": 1,
  "target": "cursor",
  "profile": "developer",
  "include": [
    "lang:typescript",
    "lang:python",
    "framework:nextjs",
    "capability:security"
  ],
  "exclude": [
    "capability:media"
  ],
  "options": {
    "hooksProfile": "standard",
    "mcpCatalog": "baseline",
    "includeExamples": false
  }
}
```

### 字段语义 (Field Semantics)

- `target`
  选定的 harness 目标，如 `claude`、`cursor` 或 `antigravity`
- `profile`
  起始的基础 profile
- `include`
  要添加的额外组件
- `exclude`
  从 profile 结果中减去的组件
- `options`
  目标/运行时调优标志，不改变组件身份

### 优先级规则 (Precedence Rules)

1. CLI 参数覆盖配置文件的值。
2. 配置文件覆盖 profile 的默认值。
3. Profile 的默认值覆盖内部模块的默认值。

这保证了行为可预测且易于解释。

## 模块化安装流程 (Modular Installation Flow)

面向用户的流程应为：

1. 加载配置文件（如果提供或自动检测到）
2. 将 CLI 意图合并到配置意图之上
3. 将请求归一化为规范选择
4. 将 profile 展开为基础组件
5. 添加 `include` 组件
6. 减去 `exclude` 组件
7. 解析依赖关系和目标兼容性
8. 生成计划
9. 如果不是 dry-run 模式，执行操作
10. 写入 install-state

重要的用户体验属性是，完全相同的流程驱动着：

- `install`
- `plan`
- `repair`
- `uninstall`

这些命令的区别在于操作方式，而不在于 ECC 如何理解选定的安装。

## 目标行为 (Target Behavior)

选择性安装应在所有目标上保持相同的概念组件图，同时允许目标适配器决定内容如何落地。

### Claude

最适合：

- 主目录范围的 ECC 基线
- commands、agents、rules、hooks、platform config、orchestration

### Cursor

最适合：

- 项目范围的安装
- 规则加项目本地自动化和配置

### Antigravity

最适合：

- 项目范围的 agent/rule/workflow 安装

### Codex / OpenCode

应保持为附加目标，而非安装器的特殊分支。

选择性安装设计应使这些仅成为新的适配器加上新的目标特定映射规则，而非新的安装器架构。

## 技术可行性 (Technical Feasibility)

该设计是可行的，因为仓库已经具备：

- 安装模块和 profile manifest
- 带有 install-state 路径的目标适配器
- 计划检查
- install-state 记录
- 生命周期命令
- 统一的 `ecc` CLI 界面

缺少的工作不是概念上的创新，而是将当前基底产品化为更清晰的面向用户组件模型。

### 第一阶段可行 (Feasible In Phase 1)

- profile + include/exclude 选择
- `ecc-install.json` 配置文件解析
- catalog/发现命令
- 从面向用户组件 ID 到内部模块集合的别名映射
- dry-run 和 JSON 计划

### 第二阶段可行 (Feasible In Phase 2)

- 更丰富的目标适配器语义
- 针对配置类资源的合并感知操作
- 对非复制操作的更强 repair/uninstall 行为

### 后期 (Later)

- 缩减发布面
- 生成的精简包
- 远程组件获取

## 映射到当前 ECC Manifest (Mapping To Current ECC Manifests)

当前的 manifest 尚未公开一个真正的面向用户 `lang:*` / `framework:*` / `capability:*` 分类体系。这应作为现有模块之上的表示层引入，而非作为第二个安装器引擎。

推荐方法：

- 保留 `install-modules.json` 作为内部解析 catalog
- 添加一个面向用户的组件 catalog，将友好的组件 ID 映射到一个或多个内部模块
- 在迁移窗口期间，让 profile 既可以引用内部模块，也可以引用面向用户的组件 ID

这可以在改善用户体验的同时避免破坏当前的选择性安装基底。

## 建议的推广计划 (Suggested Rollout)

### 第一阶段：设计与发现 (Phase 1: Design And Discovery)

- 确定面向用户的组件分类体系
- 添加配置 schema
- 添加 CLI 设计和优先级规则

### 第二阶段：面向用户的解析层 (Phase 2: User-Facing Resolution Layer)

- 实现组件别名
- 实现配置文件解析
- 实现 `include` / `exclude`
- 实现 `catalog`

### 第三阶段：更强的目标语义 (Phase 3: Stronger Target Semantics)

- 将更多逻辑移入目标拥有的计划中
- 干净地支持 merge/generate 操作
- 提高 repair/uninstall 的保真度

### 第四阶段：打包优化 (Phase 4: Packaging Optimization)

- 缩小发布面
- 评估生成的包

## 建议 (Recommendation)

下一步的实现工作不应该是"重写安装器"。

而应该是：

1. 保留当前的 manifest/运行时基底
2. 添加面向用户的组件 catalog 和配置文件
3. 添加 `include` / `exclude` 选择和 catalog 发现
4. 让现有的计划器和生命周期栈消费该模型

这是从当前 ECC 代码库通往真正选择性安装体验的最短路径，让它感觉像 ECC 2.0 而非一个庞大的旧式安装器。
