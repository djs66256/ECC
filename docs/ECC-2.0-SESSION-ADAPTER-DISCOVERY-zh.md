---
translated_from: ECC-2.0-SESSION-ADAPTER-DISCOVERY.md
translated_at: 2026-06-21
---

# ECC 2.0 Session Adapter Discovery（会话适配器发现）

## 目的（Purpose）

本文档将 3 月 11 日的 ECC 2.0 控制面方向转化为具体的适配器（adapter）和快照（snapshot）设计，并立足于本仓库已有的编排代码。

## 当前已实现的基础设施（Current Implemented Substrate）

本仓库已具备一个真实的首轮编排基础设施：

- `scripts/lib/tmux-worktree-orchestrator.js` —— 提供 tmux 面板及隔离的 git 工作树（worktree）
- `scripts/orchestrate-worktrees.js` —— 当前的会话启动器
- `scripts/lib/orchestration-session.js` —— 收集机器可读的会话快照
- `scripts/orchestration-status.js` —— 根据会话名称或计划文件导出这些快照
- `commands/sessions.md` —— 已暴露相邻的会话历史概念，数据来源于 Claude 的本地存储
- `scripts/lib/session-adapters/canonical-session.js` —— 定义了规范化的 `ecc.session.v1` 归一化层
- `scripts/lib/session-adapters/dmux-tmux.js` —— 将当前的编排快照收集器封装为 `dmux-tmux` 适配器
- `scripts/lib/session-adapters/claude-history.js` —— 将 Claude 本地会话历史归一化为第二个适配器
- `scripts/lib/session-adapters/registry.js` —— 根据显式目标和目标类型选择适配器
- `scripts/session-inspect.js` —— 通过适配器注册表输出规范化的只读会话快照

在实践中，ECC 已经能够回答以下问题：

- tmux 编排的会话中存在哪些工作进程（worker）
- 每个工作进程附加到哪个面板
- 每个工作进程的任务、状态和交接文件分别是什么
- 会话是否活跃，以及有多少面板/工作进程
- 最近的 Claude 本地会话在执行编排会话相同的规范化快照结构中是什么样子

这些已足以证明基础设施的价值，但还不足以作为通用的 ECC 2.0 控制面。

## 当前快照实际建模的内容（What The Current Snapshot Actually Models）

`scripts/lib/orchestration-session.js` 产出的当前快照模型包含以下有效字段：

```json
{
  "sessionName": "workflow-visual-proof",
  "coordinationDir": ".../.claude/orchestration/workflow-visual-proof",
  "repoRoot": "...",
  "targetType": "plan",
  "sessionActive": true,
  "paneCount": 2,
  "workerCount": 2,
  "workerStates": {
    "running": 1,
    "completed": 1
  },
  "panes": [
    {
      "paneId": "%95",
      "windowIndex": 1,
      "paneIndex": 0,
      "title": "seed-check",
      "currentCommand": "codex",
      "currentPath": "/tmp/worktree",
      "active": false,
      "dead": false,
      "pid": 1234
    }
  ],
  "workers": [
    {
      "workerSlug": "seed-check",
      "workerDir": ".../seed-check",
      "status": {
        "state": "running",
        "updated": "...",
        "branch": "...",
        "worktree": "...",
        "taskFile": "...",
        "handoffFile": "..."
      },
      "task": {
        "objective": "...",
        "seedPaths": ["scripts/orchestrate-worktrees.js"]
      },
      "handoff": {
        "summary": [],
        "validation": [],
        "remainingRisks": []
      },
      "files": {
        "status": ".../status.md",
        "task": ".../task.md",
        "handoff": ".../handoff.md"
      },
      "pane": {
        "paneId": "%95",
        "title": "seed-check"
      }
    }
  ]
}
```

这已经是一个有用的运维负载。其主要局限性在于它隐式地绑定了一种执行风格：

- tmux 面板标识
- 工作进程 slug 等于面板标题
- Markdown 协调文件
- 计划文件或会话名称查找规则

## ECC 1.x 与 ECC 2.0 之间的差距（Gap Between ECC 1.x And ECC 2.0）

ECC 1.x 目前有两个不同的"会话"层面：

1. Claude 本地会话历史
2. 编排运行时/会话快照

这些层面相互相邻但尚未统一。

ECC 2.0 缺少的是一层与运行环境无关的会话适配器边界，能够归一化：

- tmux 编排的工作进程
- 普通 Claude 会话
- Codex 工作树会话
- OpenCode 会话
- 未来的 GitHub/App 或远程控制会话

没有这一适配器层，任何未来的运维 UI 都将被迫直接读取 tmux 特定的细节和协调 Markdown。

## 适配器边界（Adapter Boundary）

ECC 2.0 应引入一个规范化的会话适配器契约。

建议的最小接口：

```ts
type SessionAdapter = {
  id: string;
  canOpen(target: SessionTarget): boolean;
  open(target: SessionTarget): Promise<AdapterHandle>;
};

type AdapterHandle = {
  getSnapshot(): Promise<CanonicalSessionSnapshot>;
  streamEvents?(onEvent: (event: SessionEvent) => void): Promise<() => void>;
  runAction?(action: SessionAction): Promise<ActionResult>;
};
```

### 规范化快照结构（Canonical Snapshot Shape）

建议的首轮规范化负载：

```json
{
  "schemaVersion": "ecc.session.v1",
  "adapterId": "dmux-tmux",
  "session": {
    "id": "workflow-visual-proof",
    "kind": "orchestrated",
    "state": "active",
    "repoRoot": "...",
    "sourceTarget": {
      "type": "plan",
      "value": ".claude/plan/workflow-visual-proof.json"
    }
  },
  "workers": [
    {
      "id": "seed-check",
      "label": "seed-check",
      "state": "running",
      "branch": "...",
      "worktree": "...",
      "runtime": {
        "kind": "tmux-pane",
        "command": "codex",
        "pid": 1234,
        "active": false,
        "dead": false
      },
      "intent": {
        "objective": "...",
        "seedPaths": ["scripts/orchestrate-worktrees.js"]
      },
      "outputs": {
        "summary": [],
        "validation": [],
        "remainingRisks": []
      },
      "artifacts": {
        "statusFile": "...",
        "taskFile": "...",
        "handoffFile": "..."
      }
    }
  ],
  "aggregates": {
    "workerCount": 2,
    "states": {
      "running": 1,
      "completed": 1
    }
  }
}
```

这在保留已有有效信号的同时，将 tmux 特定的细节从控制面契约中剥离。

## 首批需要支持的适配器（First Adapters To Support）

### 1. `dmux-tmux`

封装已存在于 `scripts/lib/orchestration-session.js` 中的逻辑。

这是最容易的首个适配器，因为基础设施已真实存在。

### 2. `claude-history`

归一化 `commands/sessions.md` 和现有会话管理器工具已暴露的数据：

- 会话 id / 别名
- 分支（branch）
- 工作树（worktree）
- 项目路径
- 新旧程度 / 文件大小 / 条目数量

这为 ECC 2.0 提供了一个非编排的基础参考。

### 3. `codex-worktree`

使用相同的规范化结构，但在可用时基于 Codex 原生执行元数据而非 tmux 假设。

### 4. `opencode`

一旦 OpenCode 会话元数据足够稳定以进行归一化，就使用相同的适配器边界。

## 不应纳入适配器层的内容（What Should Stay Out Of The Adapter Layer）

适配器层不应拥有：

- 合并排序的业务逻辑
- 运维 UI 布局
- 定价或变现决策
- 安装配置选择
- tmux 生命周期编排本身

它的职责范围更窄：

- 检测会话目标
- 加载规范化快照
- 可选地流式传输运行时事件
- 可选地暴露安全操作

## 当前文件布局（Current File Layout）

适配器层现在位于：

```text
scripts/lib/session-adapters/
  canonical-session.js
  dmux-tmux.js
  claude-history.js
  registry.js
scripts/session-inspect.js
tests/lib/session-adapters.test.js
tests/scripts/session-inspect.test.js
```

当前的编排快照解析器现在被作为适配器实现来使用，而非作为唯一的产品契约。

## 接下来的即时步骤（Immediate Next Steps）

1. 添加第三个适配器，很可能是 `codex-worktree`，使抽象层超越 tmux 加 Claude-history 的范畴。
2. 决定规范化快照是否需要独立的 `state` 和 `health` 字段，然后再开始 UI 工作。
3. 决定事件流式传输是否纳入 v1，还是等到快照层得到充分验证之后再考虑。
4. 仅基于适配器注册表构建面向运维的面板，而不是直接读取编排内部细节。

## 待解决的问题（Open Questions）

1. 工作进程标识应该使用 worker slug、分支名还是稳定的 UUID？
2. 规范化层是否需要独立的 `state` 和 `health` 字段？
3. 事件流式传输是否应该作为 v1 的一部分，还是 ECC 2.0 应首先仅支持快照？
4. 在快照离开本地机器之前，应编辑掉多少路径信息？
5. 适配器注册表长期来看应放在本仓库内，还是在接口稳定后迁移到最终的 ECC 2.0 控制面应用中？

## 建议（Recommendation）

将当前的 tmux/工作树实现视为适配器 `0`，而非最终的产品表面。

通往 ECC 2.0 的最短路径是：

1. 保留当前的编排基础设施
2. 将其封装在规范化会话适配器契约中
3. 添加一个非 tmux 适配器
4. 在此之后才着手构建运维面板
