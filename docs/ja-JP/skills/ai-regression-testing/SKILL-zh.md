---
name: ai-regression-testing
description: AI 辅助开发的回归测试策略。无数据库依赖的沙盒模式 API 测试、自动化缺陷检查工作流、以及捕捉同一模型既编写代码又进行审查时的 AI 盲点的模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# AI 回归测试

专为 AI 辅助开发设计的测试模式。当同一模型既编写代码又进行审查时，会产生系统性盲点，只有自动化测试才能捕捉到这些问题。

## 触发时机

- AI 代理（Claude Code、Cursor、Codex）修改了 API 路由或后端逻辑时
- 发现并修复了缺陷 — 需要防止再次发生
- 项目具有可用于无数据库测试的沙盒/模拟模式
- 代码变更后运行 `/bug-check` 或类似的审查命令时
- 存在多个代码路径时（沙盒 vs 生产、功能标志等）

## 核心问题

当 AI 编写代码然后审查自己的工作时，两个步骤带有相同的前提假设。这导致了可预测的故障模式：

```
AI 编写修复 → AI 审查修复 → AI 认为"看起来没问题" → 缺陷仍然存在
```

**实际案例**（在生产环境中观察到）：

```
修复 1: 在 API 响应中添加 notification_settings
  → 忘记添加到 SELECT 查询中
  → AI 审查时遗漏了（相同的盲点）

修复 2: 添加到 SELECT 查询
  → TypeScript 构建错误（生成的类型缺少该列）
  → AI 审查了修复 1 但未能捕捉到 SELECT 问题

修复 3: 改为 SELECT *
  → 修复了生产路径，忘记沙盒路径
  → AI 审查再次遗漏（第 4 次出现）

修复 4: 测试在首次执行时立即捕捉到 PASS:
```

模式：**沙盒/生产路径不一致**是 AI 引入回归问题的首要原因。

## 沙盒模式 API 测试

大多数具有 AI 友好架构的项目都有沙盒/模拟模式。这是实现快速无数据库 API 测试的关键。

### 设置（Vitest + Next.js App Router）

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";
import path from "path";

export default defineConfig({
  test: {
    environment: "node",
    globals: true,
    include: ["__tests__/**/*.test.ts"],
    setupFiles: ["__tests__/setup.ts"],
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "."),
    },
  },
});
```

```typescript
// __tests__/setup.ts
// 强制沙盒模式 — 无需数据库
process.env.SANDBOX_MODE = "true";
process.env.NEXT_PUBLIC_SUPABASE_URL = "";
process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY = "";
```

### Next.js API 路由测试辅助函数

```typescript
// __tests__/helpers.ts
import { NextRequest } from "next/server";

export function createTestRequest(
  url: string,
  options?: {
    method?: string;
    body?: Record<string, unknown>;
    headers?: Record<string, string>;
    sandboxUserId?: string;
  },
): NextRequest {
  const { method = "GET", body, headers = {}, sandboxUserId } = options || {};
  const fullUrl = url.startsWith("http") ? url : `http://localhost:3000${url}`;
  const reqHeaders: Record<string, string> = { ...headers };

  if (sandboxUserId) {
    reqHeaders["x-sandbox-user-id"] = sandboxUserId;
  }

  const init: { method: string; headers: Record<string, string>; body?: string } = {
    method,
    headers: reqHeaders,
  };

  if (body) {
    init.body = JSON.stringify(body);
    reqHeaders["content-type"] = "application/json";
  }

  return new NextRequest(fullUrl, init);
}

export async function parseResponse(response: Response) {
  const json = await response.json();
  return { status: response.status, json };
}
```

### 创建回归测试

重要原则：**不要为能正常工作的代码编写测试，要为发现过的缺陷编写测试**。

```typescript
// __tests__/api/user/profile.test.ts
import { describe, it, expect } from "vitest";
import { createTestRequest, parseResponse } from "../../helpers";
import { GET, PATCH } from "@/app/api/user/profile/route";

// 定义契约 — 响应中必须始终存在的字段
const REQUIRED_FIELDS = [
  "id",
  "email",
  "full_name",
  "phone",
  "role",
  "created_at",
  "avatar_url",
  "notification_settings",  // ← 发现缺陷缺失后添加
];

describe("GET /api/user/profile", () => {
  it("返回所有必需字段", async () => {
    const req = createTestRequest("/api/user/profile");
    const res = await GET(req);
    const { status, json } = await parseResponse(res);

    expect(status).toBe(200);
    for (const field of REQUIRED_FIELDS) {
      expect(json.data).toHaveProperty(field);
    }
  });

  // 回归测试 — 这个确切的缺陷被 AI 引入了 4 次
  it("notification_settings 不为 undefined（BUG-R1 回归）", async () => {
    const req = createTestRequest("/api/user/profile");
    const res = await GET(req);
    const { json } = await parseResponse(res);

    expect("notification_settings" in json.data).toBe(true);
    const ns = json.data.notification_settings;
    expect(ns === null || typeof ns === "object").toBe(true);
  });
});
```

### 沙盒/生产对等性测试

最常见的 AI 回归问题：修复了生产路径但忘记了沙盒路径（或反之）。

```typescript
// 测试沙盒响应是否符合预期的契约
describe("GET /api/user/messages（对话列表）", () => {
  it("沙盒模式下包含 partner_name", async () => {
    const req = createTestRequest("/api/user/messages", {
      sandboxUserId: "user-001",
    });
    const res = await GET(req);
    const { json } = await parseResponse(res);

    // 这捕捉到了一个缺陷：partner_name 被添加到生产路径
    // 但未添加到沙盒路径
    if (json.data.length > 0) {
      for (const conv of json.data) {
        expect("partner_name" in conv).toBe(true);
      }
    }
  });
});
```

## 将测试集成到缺陷检查工作流

### 自定义命令定义

```markdown
<!-- .claude/commands/bug-check.md -->
# 缺陷检查

## 步骤 1: 自动测试（必需，不可跳过）

在进行代码审查之前，务必先执行这些命令：

    npm run test       # Vitest 测试套件
    npm run build      # TypeScript 类型检查 + 构建

- 如果测试失败 → 作为最高优先级缺陷报告
- 如果构建失败 → 将类型错误作为最高优先级报告
- 两者均通过后才进入步骤 2

## 步骤 2: 代码审查（AI 审查）

1. 沙盒/生产路径的一致性
2. API 响应形状是否与前端期望一致
3. SELECT 子句的完整性
4. 带回滚的错误处理
5. 乐观更新的竞态条件

## 步骤 3: 为每个修复的缺陷建议回归测试
```

### 工作流

```
用户: "执行缺陷检查" (或 "/bug-check")
  │
  ├─ 步骤 1: npm run test
  │   ├─ FAIL → 缺陷被机械地发现（无需 AI 判断）
  │   └─ PASS → 继续
  │
  ├─ 步骤 2: npm run build
  │   ├─ FAIL → 类型错误被机械地发现
  │   └─ PASS → 继续
  │
  ├─ 步骤 3: AI 代码审查（关注已知的盲点）
  │   └─ 报告发现的问题
  │
  └─ 步骤 4: 为每个修复编写回归测试
      └─ 下一次缺陷检查将检测修复是否被破坏
```

## 常见的 AI 回归模式

### 模式 1: 沙盒/生产路径不一致

**频率**: 最常见（每 4 个回归中观察到 3 个）

```typescript
// 失败: AI 仅向生产路径添加字段
if (isSandboxMode()) {
  return { data: { id, email, name } };  // 缺少新字段
}
// 生产路径
return { data: { id, email, name, notification_settings } };

// 成功: 两个路径应返回相同的数据形状
if (isSandboxMode()) {
  return { data: { id, email, name, notification_settings: null } };
}
return { data: { id, email, name, notification_settings } };
```

**用于捕捉的测试**：

```typescript
it("沙盒和生产返回相同字段", async () => {
  // 在测试环境中，沙盒模式被强制开启
  const res = await GET(createTestRequest("/api/user/profile"));
  const { json } = await parseResponse(res);

  for (const field of REQUIRED_FIELDS) {
    expect(json.data).toHaveProperty(field);
  }
});
```

### 模式 2: SELECT 子句遗漏

**频率**: 在添加新列时，使用 Supabase/Prisma 时很常见

```typescript
// 失败: 新列已添加到响应但未包含在 SELECT 中
const { data } = await supabase
  .from("users")
  .select("id, email, name")  // notification_settings 不在此处
  .single();

return { data: { ...data, notification_settings: data.notification_settings } };
// → notification_settings 始终为 undefined

// 成功: 使用 SELECT * 或显式包含新列
const { data } = await supabase
  .from("users")
  .select("*")
  .single();
```

### 模式 3: 错误状态泄漏

**频率**: 在向现有组件添加错误处理时中等频率

```typescript
// 失败: 设置了错误状态但旧数据未被清除
catch (err) {
  setError("Failed to load");
  // reservations 仍在显示上一标签页的数据！
}

// 成功: 出错时清除相关状态
catch (err) {
  setReservations([]);  // 清除旧数据
  setError("Failed to load");
}
```

### 模式 4: 无适当回滚的乐观更新

```typescript
// 失败: 失败时没有回滚
const handleRemove = async (id: string) => {
  setItems(prev => prev.filter(i => i.id !== id));
  await fetch(`/api/items/${id}`, { method: "DELETE" });
  // 如果 API 失败，条目从 UI 消失但仍在数据库中
};

// 成功: 捕获之前的状态，失败时回滚
const handleRemove = async (id: string) => {
  const prevItems = [...items];
  setItems(prev => prev.filter(i => i.id !== id));
  try {
    const res = await fetch(`/api/items/${id}`, { method: "DELETE" });
    if (!res.ok) throw new Error("API error");
  } catch {
    setItems(prevItems);  // 回滚
    alert("删除失败");
  }
};
```

## 策略: 在发现缺陷的地方编写测试

不要追求 100% 覆盖率。取而代之的是：

```
在 /api/user/profile 发现缺陷  → 编写 Profile API 的测试
在 /api/user/messages 发现缺陷 → 编写 Messages API 的测试
在 /api/user/favorites 发现缺陷 → 编写 Favorites API 的测试
在 /api/user/notifications 未发现缺陷 → 暂不编写测试
```

**这在 AI 开发中有效的原因：**

1. AI 倾向于重复**相同类别的错误**
2. 缺陷聚集在复杂领域（认证、多路径逻辑、状态管理）
3. 一旦经过测试，该确切的回归问题**不会再发生**
4. 测试数量随着缺陷修复而有机增长 — 没有无效努力

## 快速参考

| AI 回归模式 | 测试策略 | 优先级 |
|---|---|---|
| 沙盒/生产不一致 | 在沙盒模式下断言相同的响应形状 | 高 |
| SELECT 子句遗漏 | 断言响应中的所有必需字段 | 高 |
| 错误状态泄漏 | 断言出错时状态被清理 | 中 |
| 缺少回滚 | 断言 API 失败时状态被恢复 | 中 |
| 类型转换掩盖 null | 断言字段不为 undefined | 中 |

## 要做 / 不要做

**要做：**
- 发现缺陷后立即编写测试（如果可能，在修复之前）
- 测试 API 响应形状而非实现细节
- 将测试作为每次缺陷检查的第一步来执行
- 保持测试快速运行（沙盒模式下总计不超过 1 秒）
- 以防堵的缺陷命名测试（例如："BUG-R1 回归"）

**不要做：**
- 为从未出现过缺陷的代码编写测试
- 依赖 AI 自我审查作为自动化测试的替代
- 因为"只是模拟数据"而跳过沙盒路径测试
- 在单元测试就足够时编写集成测试
- 追求覆盖率百分比 — 追求回归预防
