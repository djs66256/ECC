---
name: iterative-retrieval
description: 逐步精炼上下文检索以解决子代理上下文问题的模式
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 迭代检索模式 (Iterative Retrieval Pattern)

解决多代理工作流中的"上下文问题"——子代理在开始工作之前并不知道自己需要什么上下文 (context)。

## 何时激活 (When to Activate)

- 派生子代理时，它们无法预先预测所需的代码库上下文
- 构建多代理工作流时，上下文需要逐步精炼
- 在代理任务中遇到"上下文过大 (context too large)"或"缺少上下文 (missing context)"失败时
- 设计类似 RAG 的检索管道进行代码探索
- 优化代理编排中的令牌 (token) 使用

## 问题 (The Problem)

子代理 (subagent) 在有限的上下文 (context) 下被派生。它们不知道：
- 哪些文件包含相关代码
- 代码库中存在哪些模式
- 项目使用了什么术语

标准方法均失败：
- **发送所有内容 (Send everything)**：超出上下文限制
- **不发送任何内容 (Send nothing)**：代理缺少关键信息
- **猜测所需内容 (Guess what's needed)**：通常出错

## 解决方案：迭代检索 (Iterative Retrieval)

一个 4 阶段循环，逐步精炼上下文：

```
┌─────────────────────────────────────────────┐
│                                             │
│   ┌──────────┐      ┌──────────┐            │
│   │ DISPATCH │─────│ EVALUATE │            │
│   └──────────┘      └──────────┘            │
│        ▲                  │                 │
│        │                  ▼                 │
│   ┌──────────┐      ┌──────────┐            │
│   │   LOOP   │─────│  REFINE  │            │
│   └──────────┘      └──────────┘            │
│                                             │
│        Max 3 cycles, then proceed           │
└─────────────────────────────────────────────┘
```

### 阶段 1：发送 (DISPATCH)

初始广泛查询，收集候选文件：

```javascript
// Start with high-level intent
const initialQuery = {
  patterns: ['src/**/*.ts', 'lib/**/*.ts'],
  keywords: ['authentication', 'user', 'session'],
  excludes: ['*.test.ts', '*.spec.ts']
};

// Dispatch to retrieval agent
const candidates = await retrieveFiles(initialQuery);
```

### 阶段 2：评估 (EVALUATE)

评估检索到的内容的相关性：

```javascript
function evaluateRelevance(files, task) {
  return files.map(file => ({
    path: file.path,
    relevance: scoreRelevance(file.content, task),
    reason: explainRelevance(file.content, task),
    missingContext: identifyGaps(file.content, task)
  }));
}
```

评分标准：
- **高 (High) (0.8-1.0)**：直接实现目标功能
- **中 (Medium) (0.5-0.7)**：包含相关模式或类型
- **低 (Low) (0.2-0.4)**：间接相关
- **无 (None) (0-0.2)**：不相关，排除

### 阶段 3：精炼 (REFINE)

基于评估结果更新搜索条件：

```javascript
function refineQuery(evaluation, previousQuery) {
  return {
    // Add new patterns discovered in high-relevance files
    patterns: [...previousQuery.patterns, ...extractPatterns(evaluation)],

    // Add terminology found in codebase
    keywords: [...previousQuery.keywords, ...extractKeywords(evaluation)],

    // Exclude confirmed irrelevant paths
    excludes: [...previousQuery.excludes, ...evaluation
      .filter(e => e.relevance < 0.2)
      .map(e => e.path)
    ],

    // Target specific gaps
    focusAreas: evaluation
      .flatMap(e => e.missingContext)
      .filter(unique)
  };
}
```

### 阶段 4：循环 (LOOP)

使用精炼后的条件重复执行（最多 3 个循环）：

```javascript
async function iterativeRetrieve(task, maxCycles = 3) {
  let query = createInitialQuery(task);
  let bestContext = [];

  for (let cycle = 0; cycle < maxCycles; cycle++) {
    const candidates = await retrieveFiles(query);
    const evaluation = evaluateRelevance(candidates, task);

    // Check if we have sufficient context
    const highRelevance = evaluation.filter(e => e.relevance >= 0.7);
    if (highRelevance.length >= 3 && !hasCriticalGaps(evaluation)) {
      return highRelevance;
    }

    // Refine and continue
    query = refineQuery(evaluation, query);
    bestContext = mergeContext(bestContext, highRelevance);
  }

  return bestContext;
}
```

## 实际示例 (Practical Examples)

### 示例 1：Bug 修复上下文

```
Task: "Fix the authentication token expiry bug"

Cycle 1:
  DISPATCH: Search for "token", "auth", "expiry" in src/**
  EVALUATE: Found auth.ts (0.9), tokens.ts (0.8), user.ts (0.3)
  REFINE: Add "refresh", "jwt" keywords; exclude user.ts

Cycle 2:
  DISPATCH: Search refined terms
  EVALUATE: Found session-manager.ts (0.95), jwt-utils.ts (0.85)
  REFINE: Sufficient context (2 high-relevance files)

Result: auth.ts, tokens.ts, session-manager.ts, jwt-utils.ts
```

### 示例 2：功能实现

```
Task: "Add rate limiting to API endpoints"

Cycle 1:
  DISPATCH: Search "rate", "limit", "api" in routes/**
  EVALUATE: No matches - codebase uses "throttle" terminology
  REFINE: Add "throttle", "middleware" keywords

Cycle 2:
  DISPATCH: Search refined terms
  EVALUATE: Found throttle.ts (0.9), middleware/index.ts (0.7)
  REFINE: Need router patterns

Cycle 3:
  DISPATCH: Search "router", "express" patterns
  EVALUATE: Found router-setup.ts (0.8)
  REFINE: Sufficient context

Result: throttle.ts, middleware/index.ts, router-setup.ts
```

## 与代理的集成 (Integration with Agents)

在代理提示 (prompt) 中使用：

```markdown
When retrieving context for this task:
1. Start with broad keyword search
2. Evaluate each file's relevance (0-1 scale)
3. Identify what context is still missing
4. Refine search criteria and repeat (max 3 cycles)
5. Return files with relevance >= 0.7
```

## 最佳实践 (Best Practices)

1. **从宽泛开始，逐步缩小范围 (Start broad, narrow progressively)** - 不要过度指定初始查询
2. **学习代码库术语 (Learn codebase terminology)** - 第一个循环通常会揭示命名约定
3. **追踪缺失内容 (Track what's missing)** - 明确的缺口识别推动精炼
4. **达到"足够好"就停止 (Stop at "good enough")** - 3 个高相关文件胜过 10 个平庸文件
5. **自信地排除 (Exclude confidently)** - 低相关文件不会变得相关

## 相关链接 (Related)

- [长篇指南 (The Longform Guide)](https://x.com/affaanmustafa/status/2014040193557471352) - 子代理编排章节
- `continuous-learning` 技能 - 用于随时间改进的模式
- 与 ECC 捆绑的代理定义（手动安装路径：`agents/`）
