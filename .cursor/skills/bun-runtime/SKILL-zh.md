---
name: bun-runtime
description: Bun 作为运行时、包管理器、打包器和测试运行器。何时选择 Bun 而非 Node（Node.js），迁移说明及 Vercel 支持。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Bun 运行时 (Bun Runtime)

Bun（邦）是一个快速的全能 JavaScript 运行时和工具集：包含运行时、包管理器、打包器和测试运行器。

## 何时使用 (When to Use)

- **优先使用 Bun** 的场景：新 JS/TS 项目、对安装/运行速度有要求的脚本、使用 Bun 运行时的 Vercel 部署，以及需要单一工具链（运行 + 安装 + 测试 + 构建）时。
- **优先使用 Node** 的场景：追求最大生态兼容性、依赖 Node 的遗留工具，或某个依赖已知在 Bun 下有兼容问题。

以下情况使用本技能：采用 Bun、从 Node 迁移、编写或调试 Bun 脚本/测试、在 Vercel 或其他平台上配置 Bun。

## 工作原理 (How It Works)

- **运行时**：可替代 Node 的兼容运行时（基于 JavaScriptCore，使用 Zig 实现）。
- **包管理器**：`bun install` 显著快于 npm/yarn。当前版本的 Bun 默认锁定文件为 `bun.lock`（文本格式）；旧版使用 `bun.lockb`（二进制格式）。
- **打包器**：内置打包器和转译器，适用于应用和库。
- **测试运行器**：内置 `bun test`，提供类 Jest API。

**从 Node 迁移**：将 `node script.js` 替换为 `bun run script.js` 或 `bun script.js`。用 `bun install` 替代 `npm install`；大多数包可直接使用。用 `bun run` 运行 npm 脚本；用 `bun x` 执行一次性命令（类似 npx）。Node 内置模块均受支持；为获得更佳性能，建议优先使用 Bun 的 API。

**Vercel 环境**：在项目设置中将运行时设为 Bun。构建命令：`bun run build` 或 `bun build ./src/index.ts --outdir=dist`。安装命令：使用 `bun install --frozen-lockfile` 确保可复现部署。

## 示例 (Examples)

### 运行与安装 (Run and install)

```bash
# 安装依赖（创建/更新 bun.lock 或 bun.lockb）
bun install

# 运行脚本或文件
bun run dev
bun run src/index.ts
bun src/index.ts
```

### 脚本与环境变量 (Scripts and env)

```bash
bun run --env-file=.env dev
FOO=bar bun run script.ts
```

### 测试 (Testing)

```bash
bun test
bun test --watch
```

```typescript
// test/example.test.ts
import { expect, test } from "bun:test";

test("add", () => {
  expect(1 + 2).toBe(3);
});
```

### 运行时 API (Runtime API)

```typescript
const file = Bun.file("package.json");
const json = await file.json();

Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response("Hello");
  },
});
```

## 最佳实践 (Best Practices)

- 提交锁定文件（`bun.lock` 或 `bun.lockb`）以确保可复现安装。
- 优先使用 `bun run` 运行脚本。对于 TypeScript，Bun 原生支持运行 `.ts` 文件。
- 保持依赖更新；Bun 及其生态系统演进迅速。
