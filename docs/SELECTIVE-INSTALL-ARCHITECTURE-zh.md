# ECC 2.0 选择性安装探索 (Selective Install Discovery)

## 目的

本文档将 3 月 11 日大型计划中的选择性安装需求转化为具体的 ECC 2.0 探索设计方案。

目标不仅仅是"安装时复制更少的文件"。实际目标是构建一个能够确定性回答以下问题的安装系统：

- 请求了什么
- 解析了什么
- 复制或生成了什么
- 应用了哪些目标特定的转换
- ECC 拥有什么，以及后续可以安全移除或修复什么

这就是 ECC 1.x 安装与 ECC 2.0 控制平面之间缺失的契约。

## 当前已实现的基础

第一个选择性安装底层结构已存在于仓库中：

- `manifests/install-modules.json`
- `manifests/install-profiles.json`
- `schemas/install-modules.schema.json`
- `schemas/install-profiles.schema.json`
- `schemas/install-state.schema.json`
- `scripts/ci/validate-install-manifests.js`
- `scripts/lib/install-manifests.js`
- `scripts/lib/install/request.js`
- `scripts/lib/install/runtime.js`
- `scripts/lib/install/apply.js`
- `scripts/lib/install-targets/`
- `scripts/lib/install-state.js`
- `scripts/lib/install-executor.js`
- `scripts/lib/install-lifecycle.js`
- `scripts/ecc.js`
- `scripts/install-apply.js`
- `scripts/install-plan.js`
- `scripts/list-installed.js`
- `scripts/doctor.js`

当前能力：

- 机器可读的模块和配置文件目录
- CI 验证清单条目指向真实的仓库路径
- 依赖扩展和目标过滤
- 适配器感知的操作规划
- 针对传统模式和清单模式的规范请求规范化
- 从规范化请求到创建计划的显式运行时调度
- 传统模式和清单模式安装均写入持久的安装状态
- 在任何变更之前对安装计划进行只读检查
- 统一的 `ecc` CLI 路由安装、规划和生命周期命令
- 通过 `list-installed`、`doctor`、`repair` 和 `uninstall` 进行生命周期检查和变更

当前限制：

- 部分模块的目标特定合并/移除语义仍处于脚手架级别
- 传统 `ecc-install` 兼容性仍指向 `install.sh`
- `package.json` 中的发布面仍然宽泛

## 当前代码审查

当前的安装器栈已比最初以语言优先的 shell 安装器健康得多，但仍将过多职责集中在了少数文件中。

### 当前运行时路径

当前运行时流程如下：

1. `install.sh`
   解析真实包根目录的薄 shell 包装层
2. `scripts/install-apply.js`
   面向用户的安装器 CLI，支持传统模式和清单模式
3. `scripts/lib/install/request.js`
   CLI 解析及规范请求规范化
4. `scripts/lib/install/runtime.js`
   从规范化请求到安装计划的运行时调度
5. `scripts/lib/install-executor.js`
   参数转换、传统兼容性、操作具体化、文件系统变更及安装状态写入
6. `scripts/lib/install-manifests.js`
   模块/配置文件目录加载及依赖扩展
7. `scripts/lib/install-targets/`
   目标根目录和目标路径脚手架
8. `scripts/lib/install-state.js`
   基于 schema 的安装状态读写
9. `scripts/lib/install-lifecycle.js`
   基于存储操作的 doctor/repair/uninstall 行为

这已足够证明选择性安装底层结构，但还不足以让安装器架构感觉稳定。

### 当前优势

- 安装意图现在通过 `--profile` 和 `--modules` 显式表达
- 请求解析和请求规范化已从 CLI shell 中分离
- 目标根目录解析已适配器化
- 生命周期命令现在使用持久的安装状态，而非猜测
- 仓库已有通过 `ecc` 和 `install-apply.js` 统一的 Node 入口点

### 当前仍存在的耦合

1. `install-executor.js` 比以前小了，但仍同时承载了太多规划和具体化层。
   请求边界现已提取，但传统请求转换、清单计划扩展和操作具体化仍在一起。
2. 目标适配器仍然太薄。
   目前它们主要解析根目录和搭建目标路径。真正的安装语义仍存在于执行器分支和路径启发式逻辑中。
3. 规划器/执行器边界还不够清晰。
   `install-manifests.js` 解析模块，但最终的安装操作集仍部分由执行器特定逻辑构建。
4. 生命周期行为更多地依赖于底层记录的操作，而非稳定的模块语义。
   这对纯文件复制可行，但对于合并/生成/移除行为会变得脆弱。
5. 兼容模式直接混合在主安装器运行时中。
   传统语言安装应表现为一个请求适配器，而非并行的安装器架构。

## 提议的模块化架构变更

下一个架构步骤是将安装器分离为显式层次，每层返回稳定数据，而非立即变更文件。

### 目标状态

期望的安装流水线是：

1. CLI 表面层
2. 请求规范化
3. 模块解析
4. 目标规划
5. 操作规划
6. 执行
7. 安装状态持久化
8. 基于相同操作契约的生命周期服务

主要思路很简单：

- 清单描述内容
- 适配器描述目标特定的落位语义
- 规划器描述应该发生什么
- 执行器应用这些计划
- 生命周期命令复用相同的计划/状态模型，而非重新发明

### 提议的运行时层次

#### 1. CLI 表面层 (CLI Surface)

职责：

- 仅解析用户意图
- 路由到 install、plan、doctor、repair、uninstall
- 输出人类可读或 JSON 格式结果

不应拥有：

- 传统语言转换
- 目标特定的安装规则
- 操作构建

建议文件：

```text
scripts/ecc.js
scripts/install-apply.js
scripts/install-plan.js
scripts/doctor.js
scripts/repair.js
scripts/uninstall.js
```

这些保持为入口点，但变成围绕库模块的薄包装器。

#### 2. 请求规范化器 (Request Normalizer)

职责：

- 将原始 CLI 标志转换为规范的安装请求
- 将传统语言安装转换为兼容性请求格式
- 提前拒绝混合或模糊输入

建议的规范请求：

```json
{
  "mode": "manifest",
  "target": "cursor",
  "profile": "developer",
  "modules": [],
  "legacyLanguages": [],
  "dryRun": false
}
```

或在兼容模式下：

```json
{
  "mode": "legacy-compat",
  "target": "claude",
  "profile": null,
  "modules": [],
  "legacyLanguages": ["typescript", "python"],
  "dryRun": false
}
```

这让流水线的其余部分可以忽略请求是来自旧的还是新的 CLI 语法。

#### 3. 模块解析器 (Module Resolver)

职责：

- 加载清单目录
- 扩展依赖
- 拒绝冲突
- 按目标过滤不支持的模块
- 返回规范的解析对象

这一层应保持纯粹且只读。

它不应知道：

- 目标文件系统路径
- 合并语义
- 复制策略

当前最接近的文件：

- `scripts/lib/install-manifests.js`

建议拆分：

```text
scripts/lib/install/catalog.js
scripts/lib/install/resolve-request.js
scripts/lib/install/resolve-modules.js
```

#### 4. 目标规划器 (Target Planner)

职责：

- 选择安装目标适配器
- 解析目标根目录
- 解析安装状态路径
- 扩展模块到目标的映射规则
- 生成目标感知的操作意图

这是目标特定逻辑应存在的位置。

示例：

- Claude 可能保留 `~/.claude` 下的原生层级结构
- Cursor 可能以与规则不同的方式同步捆绑的 `.cursor` 根目录子项
- 生成的配置可能需要根据目标采用合并或替换语义

当前最接近的文件：

- `scripts/lib/install-targets/helpers.js`
- `scripts/lib/install-targets/registry.js`

建议演进方向：

```text
scripts/lib/install/targets/registry.js
scripts/lib/install/targets/claude-home.js
scripts/lib/install/targets/cursor-project.js
scripts/lib/install/targets/antigravity-project.js
```

每个适配器最终应暴露比 `resolveRoot` 更多的功能。它应为其目标家族拥有路径和策略映射。

#### 5. 操作规划器 (Operation Planner)

职责：

- 将模块解析加上适配器规则转换为类型化的操作图
- 生成一等操作，例如：
  - `copy-file`
  - `copy-tree`
  - `merge-json`
  - `render-template`
  - `remove`
- 附加所有权和验证元数据

这是当前安装器中缺失的架构衔接层。

目前，操作部分处于脚手架级别，部分由执行器特定逻辑决定。ECC 2.0 应将操作规划变为一个独立的阶段，以便：

- `plan` 成为执行的真正预览
- `doctor` 能够验证预期行为，而不仅仅是当前文件
- `repair` 能够安全地精确重建缺失的工作
- `uninstall` 能够仅撤销托管操作

#### 6. 执行引擎 (Execution Engine)

职责：

- 应用类型化的操作图
- 执行覆盖和所有权规则
- 安全地分阶段写入
- 收集最终的应用操作结果

这一层不应决定*做什么*。它只应决定*如何*安全地应用给定的操作类型。

当前最接近的文件：

- `scripts/lib/install-executor.js`

建议重构：

```text
scripts/lib/install/executor/apply-plan.js
scripts/lib/install/executor/apply-copy.js
scripts/lib/install/executor/apply-merge-json.js
scripts/lib/install/executor/apply-remove.js
```

这将执行器逻辑从一个大型分支运行时转变为一组小型操作处理器。

#### 7. 安装状态存储 (Install-State Store)

职责：

- 验证并持久化安装状态
- 记录规范请求、解析结果和应用的操作
- 支持生命周期命令，无需它们逆向工程安装过程

当前最接近的文件：

- `scripts/lib/install-state.js`

这一层已经很接近正确形态。主要剩余变更是在合并/生成语义实现后存储更丰富的操作元数据。

#### 8. 生命周期服务 (Lifecycle Services)

职责：

- `list-installed`：仅检查状态
- `doctor`：比较期望/安装状态视图与当前文件系统
- `repair`：从状态重新生成计划并重新应用安全操作
- `uninstall`：仅移除 ECC 拥有的输出

当前最接近的文件：

- `scripts/lib/install-lifecycle.js`

这一层最终应基于操作类型和所有权策略运行，而非仅基于原始的 `copy-file` 记录。

## 提议的文件布局

清晰的模块化最终状态大致如下：

```text
scripts/lib/install/
  catalog.js
  request.js
  resolve-modules.js
  plan-operations.js
  state-store.js
  targets/
    registry.js
    claude-home.js
    cursor-project.js
    antigravity-project.js
    codex-home.js
    opencode-home.js
  executor/
    apply-plan.js
    apply-copy.js
    apply-merge-json.js
    apply-render-template.js
    apply-remove.js
  lifecycle/
    discover.js
    doctor.js
    repair.js
    uninstall.js
```

这不是一个打包拆分。这是当前仓库内部的代码所有权拆分，使每层只有一个职责。

## 从当前文件的迁移映射

最低风险的迁移路径是演进的，而非重写。

### 保留

- `install.sh` 作为公共兼容性垫片
- `scripts/ecc.js` 作为统一 CLI
- `scripts/lib/install-state.js` 作为状态存储的起点
- 当前目标适配器 ID 和状态位置

### 提取

- 将请求解析和兼容性转换从 `scripts/lib/install-executor.js` 提取出来
- 将目标感知的操作规划从执行器分支中提取到目标适配器和规划器模块中
- 将生命周期特定分析从共享的生命周期单体中提取到更小的服务中

### 逐步替换

- 用类型化操作替换宽泛的路径复制启发式逻辑
- 用适配器拥有的语义替换仅做脚手架的适配器规划
- 通过将传统请求转换到相同的规划器/执行器流水线中，替换传统语言安装分支

## 下一个要做的即时架构变更

如果目标是 ECC 2.0 而非仅仅是"够用"，那么下一个模块化步骤应为：

1. 将 `install-executor.js` 拆分为请求规范化、操作规划和执行模块
2. 将目标特定策略决策迁移到适配器拥有的规划方法中
3. 使 `repair` 和 `uninstall` 基于类型化操作处理器运行，而非仅基于纯 `copy-file` 记录
4. 让清单了解安装策略和所有权，使规划器不再依赖路径启发式逻辑
5. 仅在内部模块边界稳定后，再缩小 npm 发布面

## 为什么当前模型不够

当前 ECC 仍像一个宽泛的负载复制器：

- `install.sh` 是语言优先且目标分支繁重的
- 目标部分隐含在目录布局中
- uninstall、repair 和 doctor 现已存在，但仍处于早期的生命周期命令阶段
- 仓库无法证明先前安装实际写了什么
- `package.json` 中的发布面仍然宽泛

这造成了大型计划中已指出的问题：

- 用户拉取的内容超出了其工具链或工作流的实际需要
- 支持和升级更加困难，因为安装没有被记录
- 目标行为发生漂移，因为安装逻辑在 shell 分支中重复
- 未来的目标（如 Codex 或 OpenCode）需要更多特例逻辑，而非复用一个稳定的安装契约

## ECC 2.0 设计论点

选择性安装应建模为：

1. 将请求的意图解析为规范的模块图
2. 通过目标适配器转换该图
3. 执行确定性的安装操作集
4. 将安装状态写入为持久的真实来源

这意味着 ECC 2.0 需要两个契约，而非一个：

- 内容契约
  存在哪些模块以及它们如何相互依赖
- 目标契约
  这些模块如何落地到 Claude、Cursor、Antigravity、Codex 或 OpenCode 中

当前仓库之前只有前半部分的早期形式。当前仓库现已有了第一个完整的纵向切片，但还没有完整的目标特定语义。

## 设计约束

1. 保持 `everything-claude-code` 作为规范的源代码仓库。
2. 在迁移期间保留现有的 `install.sh` 流程。
3. 从同一个规划器支持主目录范围和项目范围的目标。
4. 使 uninstall/repair/doctor 无需猜测即可工作。
5. 避免每目标复制逻辑泄漏回模块定义中。
6. 保持未来的 Codex 和 OpenCode 支持是可增量的，而非重写。

## 规范制品

### 1. 模块目录 (Module Catalog)

模块目录是规范的内容图。

当前已实现的字段：

- `id`
- `kind`
- `description`
- `paths`
- `targets`
- `dependencies`
- `defaultInstall`
- `cost`
- `stability`

ECC 2.0 仍需要的字段：

- `installStrategy`
  例如 `copy`、`flatten-rules`、`generate`、`merge-config`
- `ownership`
  ECC 是完全拥有目标路径，还是仅拥有其下的生成文件
- `pathMode`
  例如 `preserve`、`flatten`、`target-template`
- `conflicts`
  无法在一个目标上共存的模块或路径家族
- `publish`
  模块是默认打包、可选的，还是安装后生成的

建议的未来形态：

```json
{
  "id": "hooks-runtime",
  "kind": "hooks",
  "paths": ["hooks", "scripts/hooks"],
  "targets": ["claude", "cursor", "opencode"],
  "dependencies": [],
  "installStrategy": "copy",
  "pathMode": "preserve",
  "ownership": "managed",
  "defaultInstall": true,
  "cost": "medium",
  "stability": "stable"
}
```

### 2. 配置文件目录 (Profile Catalog)

配置文件保持精简。

它们应表达用户意图，而非重复目标逻辑。

当前已实现的示例：

- `core`
- `developer`
- `security`
- `research`
- `full`

仍需要的字段：

- `defaultTargets`
- `recommendedFor`
- `excludes`
- `requiresConfirmation`

这让 ECC 2.0 能够表达诸如：

- `developer` 是 Claude 和 Cursor 的推荐默认配置
- `research` 对于狭窄的本地安装可能过于庞大
- `full` 是允许的，但非默认

### 3. 目标适配器 (Target Adapters)

这是主要缺失的层次。

模块图不应知道：

- Claude 的主目录在哪里
- Cursor 如何扁平化或重新映射内容
- 哪些配置文件需要合并语义而非盲目复制

这属于目标适配器的职责。

建议的接口：

```ts
type InstallTargetAdapter = {
  id: string;
  kind: "home" | "project";
  supports(target: string): boolean;
  resolveRoot(input?: string): Promise<string>;
  planOperations(input: InstallOperationInput): Promise<InstallOperation[]>;
  validate?(input: InstallOperationInput): Promise<ValidationIssue[]>;
};
```

建议的首批适配器：

1. `claude-home`
   写入 `~/.claude/...`
2. `cursor-project`
   写入 `./.cursor/...`
3. `antigravity-project`
   写入 `./.agent/...`
4. `codex-home`
   稍后
5. `opencode-home`
   稍后

这与会话适配器探索文档中已提出的模式一致：先有规范契约，再有工具链特定适配器。

## 安装规划模型

当前的 `scripts/install-plan.js` CLI 证明了仓库可以将请求的模块解析为过滤后的模块集。

ECC 2.0 需要下一层：操作规划。

建议的阶段：

1. 输入规范化
   - 解析 `--target`
   - 解析 `--profile`
   - 解析 `--modules`
   - 可选地转换传统语言参数
2. 模块解析
   - 扩展依赖
   - 拒绝冲突
   - 按支持的目标过滤
3. 适配器规划
   - 解析目标根目录
   - 推导精确的复制或生成操作
   - 识别配置合并和目标重映射
4. 试运行输出
   - 显示选中的模块
   - 显示跳过的模块
   - 显示精确的文件操作
5. 变更
   - 执行操作计划
6. 状态写入
   - 仅在成功完成后持久化安装状态

建议的操作格式：

```json
{
  "kind": "copy",
  "moduleId": "rules-core",
  "source": "rules/common/coding-style.md",
  "destination": "/Users/example/.claude/rules/ecc/common/coding-style.md",
  "ownership": "managed",
  "overwritePolicy": "replace"
}
```

其他操作类型：

- `copy`
- `copy-tree`
- `flatten-copy`
- `render-template`
- `merge-json`
- `merge-jsonc`
- `mkdir`
- `remove`

## 安装状态契约 (Install-State Contract)

安装状态是 ECC 1.x 所缺失的持久契约。

建议的路径约定：

- Claude 目标：
  `~/.claude/ecc/install-state.json`
- Cursor 目标：
  `./.cursor/ecc-install-state.json`
- Antigravity 目标：
  `./.agent/ecc-install-state.json`
- 未来 Codex 目标：
  `~/.codex/ecc-install-state.json`

建议的负载：

```json
{
  "schemaVersion": "ecc.install.v1",
  "installedAt": "2026-03-13T00:00:00Z",
  "lastValidatedAt": "2026-03-13T00:00:00Z",
  "target": {
    "id": "claude-home",
    "root": "/Users/example/.claude"
  },
  "request": {
    "profile": "developer",
    "modules": ["orchestration"],
    "legacyLanguages": ["typescript", "python"]
  },
  "resolution": {
    "selectedModules": [
      "rules-core",
      "agents-core",
      "commands-core",
      "hooks-runtime",
      "platform-configs",
      "workflow-quality",
      "framework-language",
      "database",
      "orchestration"
    ],
    "skippedModules": []
  },
  "source": {
    "repoVersion": "2.0.0",
    "repoCommit": "git-sha",
    "manifestVersion": 1
  },
  "operations": [
    {
      "kind": "copy",
      "moduleId": "rules-core",
      "destination": "/Users/example/.claude/rules/ecc/common/coding-style.md",
      "digest": "sha256:..."
    }
  ]
}
```

状态要求：

- 足够详细，使 uninstall 能仅移除 ECC 管理的输出
- 足够详细，使 repair 能比较期望文件与实际安装文件
- 足够详细，使 doctor 能解释差异，而非猜测

## 生命周期命令

以下命令是安装状态的生命周期表面：

1. `ecc list-installed`
2. `ecc uninstall`
3. `ecc doctor`
4. `ecc repair`

当前实现状态：

- `ecc list-installed` 路由到 `node scripts/list-installed.js`
- `ecc uninstall` 路由到 `node scripts/uninstall.js`
- `ecc doctor` 路由到 `node scripts/doctor.js`
- `ecc repair` 路由到 `node scripts/repair.js`
- 在迁移期间，传统脚本入口点仍可用

### `list-installed`

职责：

- 显示目标 ID 和根目录
- 显示请求的配置文件/模块
- 显示解析后的模块
- 显示源版本和安装时间

### `uninstall`

职责：

- 加载安装状态
- 仅移除状态中记录的 ECC 管理目标
- 保留用户创作的不相关文件不受影响
- 仅在成功清理后删除安装状态

### `doctor`

职责：

- 检测缺失的托管文件
- 检测意外的配置漂移
- 检测不再存在的目标根目录
- 检测清单/版本不匹配

### `repair`

职责：

- 从安装状态重建期望的操作计划
- 重新复制缺失或发生漂移的托管文件
- 如果请求的模块在当前清单中不再存在，则拒绝修复（除非存在兼容性映射）

## 传统兼容性层

当前 `install.sh` 接受：

- `--target <claude|cursor|antigravity>`
- 一个语言名称列表

这种行为不能一次性消失，因为用户已经依赖它。

ECC 2.0 应将传统语言参数转换为兼容性请求。

建议方法：

1. 保留传统模式的现有 CLI 形式
2. 将语言名称映射到模块请求，例如：
   - `rules-core`
   - 目标兼容的规则子集
3. 即使对于传统安装也写入安装状态
4. 将请求标记为 `legacyMode: true`

示例：

```json
{
  "request": {
    "legacyMode": true,
    "legacyLanguages": ["typescript", "python"]
  }
}
```

这保留了旧行为，同时将所有安装迁移到相同的状态契约上。

## 发布边界 (Publish Boundary)

当前的 npm 包仍通过 `package.json` 发布宽泛的负载。

ECC 2.0 应谨慎地改进这一点。

推荐顺序：

1. 首先保持一个规范的 npm 包
2. 在改变发布形态之前，使用清单驱动安装时选择
3. 仅在之后考虑在安全的情况下减少打包表面

原因：

- 选择性安装可以在激进的包手术之前发布
- uninstall 和 repair 更多地依赖于安装状态而非发布变更
- 如果包源保持统一，Codex/OpenCode 支持更容易

可能的后续方向：

- 按配置文件生成的精简包
- 按目标生成的 tarball
- 重型模块的可选远程获取

这些是第三阶段或更晚的事情，不是配置文件感知安装的前提条件。

## 文件布局建议

建议的下一个文件：

```text
scripts/lib/install-targets/
  claude-home.js
  cursor-project.js
  antigravity-project.js
  registry.js
scripts/lib/install-state.js
scripts/ecc.js
scripts/install-apply.js
scripts/list-installed.js
scripts/uninstall.js
scripts/doctor.js
scripts/repair.js
tests/lib/install-targets.test.js
tests/lib/install-state.test.js
tests/lib/install-lifecycle.test.js
```

`install.sh` 在迁移期间可以保持为用户面向的入口点，但它应成为围绕基于 Node 的规划器和执行器的薄 shell，而非继续增长每目标的 shell 分支。

## 实现顺序

### 阶段一：规划器到契约 (Planner To Contract)

1. 保留当前清单 schema 和解析器
2. 在解析后的模块之上添加操作规划
3. 定义 `ecc.install.v1` 状态 schema
4. 在成功安装时写入安装状态

### 阶段二：目标适配器 (Target Adapters)

1. 将 Claude 安装行为提取到 `claude-home` 适配器中
2. 将 Cursor 安装行为提取到 `cursor-project` 适配器中
3. 将 Antigravity 安装行为提取到 `antigravity-project` 适配器中
4. 将 `install.sh` 缩减为参数解析加适配器调用

### 阶段三：生命周期 (Lifecycle)

1. 添加更强的目标特定合并/移除语义
2. 扩展 repair/uninstall 对非复制操作的覆盖范围
3. 将包交付表面缩减为模块图而非宽泛的文件夹
4. 决定何时 `ecc-install` 应成为 `ecc install` 的薄别名

### 阶段四：发布和未来目标 (Publish And Future Targets)

1. 评估安全减少 `package.json` 发布面
2. 添加 `codex-home`
3. 添加 `opencode-home`
4. 如果打包压力仍然很高，考虑生成的配置文件包

## 即时仓库本地后续步骤

本仓库中信号最强的下一步实现动作为：

1. 为类似配置的模块添加目标特定合并/移除语义
2. 将 repair 和 uninstall 扩展到简单的复制文件操作之外
3. 将包交付表面缩减为模块图而非宽泛的文件夹
4. 决定 `ecc-install` 是保持独立还是变为 `ecc install`
5. 添加锁定以下内容的测试：
   - 目标特定合并/移除行为
   - 非复制操作的 repair 和 uninstall 安全性
   - 统一 `ecc` CLI 路由和兼容性保证

## 未解决问题

1. 规则应永远以语言可寻址的 legacy 模式存在，还是仅在迁移窗口期内？
2. `platform-configs` 应始终与 `core` 一起安装，还是拆分为更小的目标特定模块？
3. 我们希望配置合并语义记录在操作级别，还是仅在适配器逻辑中？
4. 重型技能家族最终应改为按需获取，而非随包包含？
5. Codex 和 OpenCode 目标适配器应在 Claude/Cursor 生命周期命令稳定之后才交付吗？

## 建议

将当前清单解析器视为安装的适配器 `0`：

1. 保留当前的安装表面
2. 将真实的复制行为移到目标适配器后面
3. 为每次成功安装写入安装状态
4. 使 uninstall、doctor 和 repair 仅依赖安装状态
5. 仅在此之后才缩减打包或添加更多目标

这是从 ECC 1.x 安装器蔓延到 ECC 2.0 安装/控制契约（确定性、可支持、可扩展）的最短路径。
