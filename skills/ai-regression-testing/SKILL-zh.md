---
name: ai-regression-testing
description: AI辅助开发中的回归测试策略。无需数据库依赖的沙箱模式API测试、自动化bug检查工作流，以及捕捉AI盲点（同一模型既写代码又审查代码时产生的系统性盲区）的模式。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# AI 回归测试 (AI Regression Testing)

为 AI 辅助开发量身定制的测试模式，解决同一模型既写代码又审查代码所产生的系统性盲区——只有自动化测试才能捕捉到这些问题。

## 何时启用

- AI 代理（Claude Code、Cursor、Codex）已修改 API 路由或后端逻辑
- 已发现并修复了一个 bug——需要防止再次引入
- 项目拥有可供利用的沙箱/模拟模式，从而实现无需数据库的测试
- 在代码变更后运行 `/bug-check` 或类似的审查命令
- 存在多条代码路径（沙箱 vs 生产、功能开关等）

## 核心问题

当 AI 编写代码然后审查自己的代码时，它会将相同的假设带入两个步骤。这会产生一个可预测的错误模式：

```
AI 编写修复 → AI 审查修复 → AI 说"看起来正确" → Bug 仍然存在
```

**真实案例**（在生产环境中观察到）：

```
修复 1：向 API 响应添加了 notification_settings
  → 忘记将其添加到 SELECT 查询中
  → AI 审查后未发现（相同的盲区）

修复 2：将其添加到 SELECT 查询中
  → TypeScript 构建错误（列不在生成类型中）
  → AI 审查了修复 1 但未发现 SELECT 问题

修复 3：改为 SELECT *
  → 修复了生产路径，忘记了沙箱路径
  → AI 再次审查时仍未发现（第 4 次出现）

修复 4：测试在首次运行时立即捕捉到了 PASS：
```

规律：**沙箱/生产路径不一致**是 AI 引入的第一大回归问题。

## 沙箱模式 API 测试

大多数具有 AI 友好架构的项目都有沙箱/模拟模式。这是实现快速、无需数据库 API 测试的关键。

### 配置（Vitest + Next.js App Router）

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
// 强制沙箱模式 — 无需数据库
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

### 编写回归测试

核心原则：**为发现过的 bug 写测试，而不是为能正常工作的代码写测试**。

```typescript
// __tests__/api/user/profile.test.ts
import { describe, it, expect } from "vitest";
import { createTestRequest, parseResponse } from "../../helpers";
import { GET, PATCH } from "@/app/api/user/profile/route";

// 定义契约 — 响应中必须包含哪些字段
const REQUIRED_FIELDS = [
  "id",
  "email",
  "full_name",
  "phone",
  "role",
  "created_at",
  "avatar_url",
  "notification_settings",  // ← 发现缺失后添加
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

  // 回归测试 — 这个确切的 bug 被 AI 引入了 4 次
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

### 测试沙箱/生产环境的一致性

最常见的 AI 回归问题：修复了生产路径但忘记了沙箱路径（反之亦然）。

```typescript
// 测试沙箱响应是否符合预期契约
describe("GET /api/user/messages（会话列表）", () => {
  it("在沙箱模式下包含 partner_name", async () => {
    const req = createTestRequest("/api/user/messages", {
      sandboxUserId: "user-001",
    });
    const res = await GET(req);
    const { json } = await parseResponse(res);

    // 这捕捉到了一个 bug：partner_name 已添加到
    // 生产路径但未添加到沙箱路径
    if (json.data.length > 0) {
      for (const conv of json.data) {
        expect("partner_name" in conv).toBe(true);
      }
    }
  });
});
```

## 将测试集成到 Bug-Check 工作流

### 自定义命令定义

```markdown
<!-- .claude/commands/bug-check.md -->
# Bug Check

## 步骤 1：自动化测试（必选，不可跳过）

在进行任何代码审查之前，首先运行以下命令：

    npm run test       # Vitest 测试套件
    npm run build      # TypeScript 类型检查 + 构建

- 如果测试失败 → 作为最高优先级 bug 报告
- 如果构建失败 → 将类型错误作为最高优先级报告
- 仅当两者都通过时才继续执行步骤 2

## 步骤 2：代码审查（AI 审查）

1. 沙箱 / 生产路径一致性
2. API 响应结构是否符合前端预期
3. SELECT 子句完整性
4. 带回滚的错误处理
5. 乐观更新的竞态条件

## 步骤 3：修复每个 bug 后，建议添加一个回归测试
```

### 工作流

```
用户："バグチェックして"（或 "/bug-check"）
  │
  ├─ 步骤 1：npm run test
  │   ├─ 失败 → 自动发现 bug（无需 AI 判断）
  │   └─ 通过 → 继续
  │
  ├─ 步骤 2：npm run build
  │   ├─ 失败 → 自动发现类型错误
  │   └─ 通过 → 继续
  │
  ├─ 步骤 3：AI 代码审查（注意已知盲区）
  │   └─ 报告发现
  │
  └─ 步骤 4：为每个修复编写回归测试
      └─ 下次 bug-check 将捕捉修复是否被破坏
```

## 常见 AI 回归模式

### 模式 1：沙箱/生产路径不一致

**出现频率**：最常见（在 4 次回归中发现 3 次）

```typescript
// 失败：AI 仅在生产路径中添加字段
if (isSandboxMode()) {
  return { data: { id, email, name } };  // 缺少新字段
}
// 生产路径
return { data: { id, email, name, notification_settings } };

// 通过：两个路径必须返回相同的结构
if (isSandboxMode()) {
  return { data: { id, email, name, notification_settings: null } };
}
return { data: { id, email, name, notification_settings } };
```

**用于捕捉该问题的测试**：

```typescript
it("沙箱和生产环境返回相同字段", async () => {
  // 在测试环境中，沙箱模式被强制开启
  const res = await GET(createTestRequest("/api/user/profile"));
  const { json } = await parseResponse(res);

  for (const field of REQUIRED_FIELDS) {
    expect(json.data).toHaveProperty(field);
  }
});
```

### 模式 2：SELECT 子句遗漏

**出现频率**：使用 Supabase/Prisma 添加新列时常见

```typescript
// 失败：新列已添加到响应但未添加到 SELECT
const { data } = await supabase
  .from("users")
  .select("id, email, name")  // notification_settings 不在此处
  .single();

return { data: { ...data, notification_settings: data.notification_settings } };
// → notification_settings 始终为 undefined

// 通过：使用 SELECT * 或显式包含新列
const { data } = await supabase
  .from("users")
  .select("*")
  .single();
```

### 模式 3：错误状态泄漏

**出现频率**：中等——在现有组件中添加错误处理时

```typescript
// 失败：设置了错误状态但未清除旧数据
catch (err) {
  setError("加载失败");
  // reservations 仍然显示前一个标签页的数据！
}

// 通过：在出错时清除相关状态
catch (err) {
  setReservations([]);  // 清除过期数据
  setError("加载失败");
}
```

### 模式 4：缺少正确回滚的乐观更新

```typescript
// 失败：失败时无回滚
const handleRemove = async (id: string) => {
  setItems(prev => prev.filter(i => i.id !== id));
  await fetch(`/api/items/${id}`, { method: "DELETE" });
  // 如果 API 失败，项目从 UI 中消失但仍存在于数据库
};

// 通过：捕获先前状态，失败时回滚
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

## 策略：在发现 bug 的地方写测试

不要追求 100% 覆盖率。而是：

```
Bug 在 /api/user/profile 中发现     → 为 profile API 编写测试
Bug 在 /api/user/messages 中发现    → 为 messages API 编写测试
Bug 在 /api/user/favorites 中发现   → 为 favorites API 编写测试
Bug 在 /api/user/notifications 中未发现 → 暂时不写测试
```

**为什么这适用于 AI 开发：**

1. AI 倾向于反复犯**同一类错误**
2. Bug 集中在复杂区域（认证、多路径逻辑、状态管理）
3. 一旦测试覆盖，那个具体的回归问题**就不可能再次发生**
4. 测试数量随 bug 修复自然增长——没有浪费的精力

## 快速参考

| AI 回归模式 | 测试策略 | 优先级 |
|---|---|---|
| 沙箱/生产不一致 | 断言沙箱模式下响应结构相同 | 高 |
| SELECT 子句遗漏 | 断言响应中包含所有必需字段 | 高 |
| 错误状态泄漏 | 断言出错时状态被清除 | 中 |
| 缺少回滚 | 断言 API 失败时状态被恢复 | 中 |
| 类型转换掩盖 null | 断言字段不为 undefined | 中 |

## 应该做 / 不该做

**应该做：**
- 发现 bug 后立即编写测试（如有可能，在修复之前就写）
- 测试 API 响应结构，而非实现细节
- 将测试作为每次 bug-check 的第一步
- 保持测试快速（沙箱模式下总计 < 1 秒）
- 以防住的 bug 命名测试（例如 "BUG-R1 regression"）

**不该做：**
- 为从未出过 bug 的代码编写测试
- 相信 AI 的自我审查可以替代自动化测试
- 因为"只是模拟数据"就跳过沙箱路径测试
- 在单元测试足够时编写集成测试
- 追求覆盖百分比——目标是防止回归
