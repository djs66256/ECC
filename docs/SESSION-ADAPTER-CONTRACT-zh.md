# Session Adapter Contract（会话适配器契约）

本文档定义了 ECC 会话快照的规范契约，版本为 `ecc.session.v1`。

该契约在 `scripts/lib/session-adapters/canonical-session.js` 中实现。本文档是适配器和消费者的规范性规范（normative specification）。

## 目的（Purpose）

ECC 有多个会话来源：

- tmux 编排的工作树（worktree）会话
- Claude 本地会话历史
- 未来的 harness 和控制平面后端

适配器将这些来源归一化为一种控制平面安全的快照形态，使检查、持久化和未来的 UI 层不依赖于特定 harness 的文件或运行时细节。

## 规范快照（Canonical Snapshot）

每个适配器 MUST 返回一个 JSON 可序列化对象，其顶层结构如下：

```json
{
  "schemaVersion": "ecc.session.v1",
  "adapterId": "dmux-tmux",
  "session": {
    "id": "workflow-visual-proof",
    "kind": "orchestrated",
    "state": "active",
    "repoRoot": "/tmp/repo",
    "sourceTarget": {
      "type": "session",
      "value": "workflow-visual-proof"
    }
  },
  "workers": [
    {
      "id": "seed-check",
      "label": "seed-check",
      "state": "running",
      "health": "healthy",
      "branch": "feature/seed-check",
      "worktree": "/tmp/worktree",
      "runtime": {
        "kind": "tmux-pane",
        "command": "codex",
        "pid": 1234,
        "active": false,
        "dead": false
      },
      "intent": {
        "objective": "Inspect seeded files.",
        "seedPaths": ["scripts/orchestrate-worktrees.js"]
      },
      "outputs": {
        "summary": [],
        "validation": [],
        "remainingRisks": []
      },
      "artifacts": {
        "statusFile": "/tmp/status.md",
        "taskFile": "/tmp/task.md",
        "handoffFile": "/tmp/handoff.md"
      }
    }
  ],
  "aggregates": {
    "workerCount": 1,
    "states": {
      "running": 1
    },
    "healths": {
      "healthy": 1
    }
  }
}
```

## 必填字段（Required Fields）

### 顶层（Top level）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `schemaVersion` | string | 对本契约 MUST 精确为 `ecc.session.v1` |
| `adapterId` | string | 稳定的适配器标识符，例如 `dmux-tmux` 或 `claude-history` |
| `session` | object | 规范会话元数据 |
| `workers` | array | 规范工作记录；可为空 |
| `aggregates` | object | 派生的工作进程计数 |

### `session`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 适配器域内的稳定标识符 |
| `kind` | string | 高层会话类别，例如 `orchestrated` 或 `history` |
| `state` | string | 规范会话状态 |
| `sourceTarget` | object | 打开会话的目标来源信息 |

### `session.sourceTarget`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `type` | string | 查找类别，例如 `plan`、`session`、`claude-history`、`claude-alias` 或 `session-file` |
| `value` | string | 原始目标值或解析后的路径 |

### `workers[]`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 适配器范围内稳定的工作进程标识符 |
| `label` | string | 面向操作员的标签 |
| `state` | string | 规范工作进程状态（生命周期） |
| `health` | string | 规范工作进程健康状态（运行状况） |
| `runtime` | object | 执行/运行时元数据 |
| `intent` | object | 该工作进程/会话存在的原因 |
| `outputs` | object | 结构化输出和检查结果 |
| `artifacts` | object | 适配器拥有的文件/路径引用 |

### `workers[].runtime`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `kind` | string | 运行时类别，例如 `tmux-pane` 或 `claude-session` |
| `active` | boolean | 运行时当前是否活跃 |
| `dead` | boolean | 运行时是否已知已结束/死亡 |

### `workers[].intent`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `objective` | string | 主要目标或标题 |
| `seedPaths` | string[] | 与该工作进程/会话关联的种子或上下文路径 |

### `workers[].outputs`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `summary` | string[] | 已完成的输出或摘要项 |
| `validation` | string[] | 验证证据或检查结果 |
| `remainingRisks` | string[] | 未解决的风险、后续事项或备注 |

### `aggregates`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `workerCount` | integer | MUST 等于 `workers.length` |
| `states` | object | 从 `workers[].state` 派生的计数映射 |
| `healths` | object | 从 `workers[].health` 派生的计数映射 |

## 可选字段（Optional Fields）

可选字段 MAY 被省略，但如果存在，MUST 保持文档中规定的类型：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `session.repoRoot` | `string \| null` | 已知时的仓库/工作树根路径 |
| `workers[].branch` | `string \| null` | 已知时的分支名称 |
| `workers[].worktree` | `string \| null` | 已知时的工作树路径 |
| `workers[].runtime.command` | `string \| null` | 已知时的活跃命令 |
| `workers[].runtime.pid` | `number \| null` | 已知时的进程 ID |
| `workers[].artifacts.*` | 适配器自定义 | 适配器拥有的文件路径或结构化引用 |

适配器特定的可选字段应放在 `runtime`、`artifacts` 或其他已记录的嵌套对象内。适配器 MUST NOT 在未更新本契约的情况下发明新的顶层字段。

## 状态语义（State Semantics）

该契约有意使 `session.state` 和 `workers[].state` 保持足够的灵活性以支持多种 harness，但当前适配器使用以下值：

- `dmux-tmux`
  - 会话状态：`active`、`completed`、`failed`、`idle`、`missing`
  - 工作进程状态：从工作进程状态文件派生，例如 `running` 或 `completed`
- `claude-history`
  - 会话状态：`recorded`
  - 工作进程状态：`recorded`

消费者 MUST 将未知的状态字符串视为有效的适配器特定值，并优雅降级处理。

## 版本控制策略（Versioning Strategy）

`schemaVersion` 是唯一的兼容性网关。消费者 MUST 基于它进行分支判断。

### `ecc.session.v1` 中允许的操作

- 添加新的可选嵌套字段
- 添加新的适配器 ID
- 添加新的状态字符串值
- 添加新的健康状态字符串值
- 在 `workers[].artifacts` 内添加新的 artifact 键

### 需要新的 schema 版本

- 移除必填字段
- 重命名字段
- 更改字段类型
- 以不兼容的方式更改现有字段的含义
- 在保持相同版本字符串的同时将数据从一个字段移动到另一个字段

如果发生上述任一情况，生产者 MUST 发出新的版本字符串，例如 `ecc.session.v2`。

## 适配器合规要求（Adapter Compliance Requirements）

每个 ECC 会话适配器 MUST：

1. 精确发出 `schemaVersion: "ecc.session.v1"`。
2. 返回满足所有必填字段和类型的快照。
3. 对未知的可选标量值使用 `null`，对未知的列表值使用空数组。
4. 将适配器特定的详细信息嵌套在 `runtime`、`artifacts` 或其他已记录的嵌套对象下。
5. 确保 `aggregates.workerCount === workers.length`。
6. 确保 `aggregates.states` 与发出的工作进程状态匹配。
7. 确保 `aggregates.healths` 与发出的工作进程健康值匹配。
7. 仅生成纯 JSON 可序列化的值。
8. 在持久化或下游使用之前验证规范形态。
9. 通过会话记录 shim（session recording shim）持久化归一化后的规范快照。在本仓库中，该 shim 首先尝试 `scripts/lib/state-store`，当状态存储模块尚不可用时，回退到 JSON 记录文件。

## 消费者期望（Consumer Expectations）

消费者 SHOULD：

- 仅依赖 `ecc.session.v1` 的文档化字段
- 忽略未知的可选字段
- 将 `adapterId`、`session.kind` 和 `runtime.kind` 视为路由提示（routing hints），而非穷举枚举
- 预期 `workers[].artifacts` 中存在适配器特定的 artifact 键

消费者 MUST NOT：

- 从未文档化的字段推断 harness 特定行为
- 假设所有适配器都有 tmux 窗格、git 工作树或 markdown 协调文件
- 仅因状态字符串不熟悉而拒绝快照

## 当前适配器映射（Current Adapter Mappings）

### `dmux-tmux`

- 来源：`scripts/lib/orchestration-session.js`
- 会话 ID：编排会话名称
- 会话类别（kind）：`orchestrated`
- 会话源目标（source target）：计划路径或会话名称
- 工作进程运行时类别：`tmux-pane`
- Artifacts：`statusFile`、`taskFile`、`handoffFile`

### `claude-history`

- 来源：`scripts/lib/session-manager.js`
- 会话 ID：Claude 短 ID（存在时），否则为会话文件名派生的 ID
- 会话类别（kind）：`history`
- 会话源目标（source target）：显式历史目标、别名或 `.tmp` 会话文件
- 工作进程运行时类别：`claude-session`
- Intent 种子路径：从 `### Context to Load` 解析
- Artifacts：`sessionFile`、`context`

## 验证参考（Validation Reference）

仓库实现验证以下内容：

- 必填对象结构
- 必填字符串字段
- 布尔运行时标志
- 字符串数组输出和种子路径
- 聚合计数一致性

适配器应将验证失败视为契约缺陷（contract bugs），而非用户输入错误。

## 记录回退行为（Recording Fallback Behavior）

JSON 回退记录器是一个临时兼容性 shim，用于专用状态存储（state store）落地之前的过渡期。其行为如下：

- 最新快照始终原地替换
- 历史记录仅保留不同的快照主体
- 对于相同快照的重复不变读取，不会追加重复的历史条目

这可以防止 `session-inspect` 及其他轮询式读取操作因相同的未变会话快照而无限增长历史记录。
