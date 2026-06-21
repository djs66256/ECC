---
name: iterative-retrieval
description: 解决子智能体上下文问题的渐进式上下文检索改进模式
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 迭代检索模式 (Iterative Retrieval Pattern)

解决多智能体工作流中"上下文问题"——子智能体在开始工作之前无法知晓所需上下文。

## 触发时机

- 创建需要无法预先预测的代码库上下文的子智能体时
- 构建上下文逐步改进的多智能体工作流时
- 智能体工作中遇到"上下文超出"或"上下文缺失"失败时
- 设计用于代码探索的类 RAG 检索流水线时
- 优化智能体编排中的 Token 用量时

## 问题

子智能体在有限的上下文中创建。它们无法知晓：
- 包含相关代码的文件
- 代码库中存在的模式
- 项目中使用的术语

标准方法的失败：
- **发送所有内容**：超出上下文限制
- **不发送任何内容**：智能体缺乏关键信息
- **猜测所需内容**：常常出错

## 解决方案：迭代检索

通过 4 步循环逐步改进上下文：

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
│       最多 3 个循环，然后继续                │
└─────────────────────────────────────────────┘
```

### 步骤 1：DISPATCH（调度）

为收集候选文件而进行的初始广泛查询：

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

### 步骤 2：EVALUATE（评估）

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
- **高 (0.8-1.0)**：直接实现目标功能
- **中 (0.5-0.7)**：包含相关模式或类型
- **低 (0.2-0.4)**：间接相关
- **无 (0-0.2)**：不相关，排除

### 步骤 3：REFINE（优化）

基于评估结果更新检索标准：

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

### 步骤 4：LOOP（循环）

使用优化后的标准进行迭代（最多 3 次）：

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

## 实际示例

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

## 与智能体集成

在智能体提示中使用：

```markdown
When retrieving context for this task:
1. Start with broad keyword search
2. Evaluate each file's relevance (0-1 scale)
3. Identify what context is still missing
4. Refine search criteria and repeat (max 3 cycles)
5. Return files with relevance >= 0.7
```

## 最佳实践

1. **广泛开始，逐步收窄** - 不要过早过度限定初始查询
2. **学习代码库术语** - 第一个循环往往会揭示命名约定
3. **追踪缺失内容** - 明确识别差距推动改进
4. **在"足够好"时停止** - 3 个高相关文件优于 10 个一般文件
5. **果断排除** - 低相关文件不会变得高相关

## 相关链接

- The Longform Guide (https://x.com/affaanmustafa/status/2014040193557471352) - 子智能体编排部分
- `continuous-learning` 技能 (Continuous Learning Skill) - 随时间不断改进的模式
- `~/.claude/agents/` 中的智能体定义
