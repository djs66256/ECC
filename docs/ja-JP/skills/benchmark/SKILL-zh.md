---
name: benchmark
description: 使用此技能测量性能基准线、检测 PR 前后的性能回归，并比较不同技术方案的性能表现。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 基准测试 (Benchmark) — 性能基准线与回归检测

## 使用时机

- PR 前后测量性能影响
- 设定项目的性能基准线
- 当用户反馈"感觉变慢了"时
- 上线前 — 确认满足性能目标
- 比较不同技术方案

## 工作原理

### 模式一：页面性能 (Page Performance)

通过浏览器 MCP 测量真实浏览器指标：

```
1. 访问每个目标 URL
2. 测量 Core Web Vitals：
   - LCP (Largest Contentful Paint) — 目标 < 2.5s
   - CLS (Cumulative Layout Shift) — 目标 < 0.1
   - INP (Interaction to Next Paint) — 目标 < 200ms
   - FCP (First Contentful Paint) — 目标 < 1.8s
   - TTFB (Time to First Byte) — 目标 < 800ms
3. 测量资源大小：
   - 页面总重量（目标 < 1MB）
   - JS 包大小（目标 < 200KB gzipped）
   - CSS 大小
   - 图片重量
   - 第三方脚本重量
4. 统计网络请求数
5. 检查渲染阻塞资源
```

### 模式二：API 性能 (API Performance)

对 API 端点进行基准测试：

```
1. 每个端点请求 100 次
2. 测量：p50、p95、p99 延迟
3. 追踪：响应大小、状态码
4. 在负载下测试：10 个并发请求
5. 与 SLA 目标对比
```

### 模式三：构建性能 (Build Performance)

测量开发反馈循环耗时：

```
1. 冷启动构建时间
2. 热重载时间（HMR）
3. 测试套件执行时间
4. TypeScript 检查时间
5. Lint 时间
6. Docker 构建时间
```

### 模式四：前后对比 (Before/After Comparison)

在修改前后分别运行以测量影响：

```
/benchmark baseline    # 保存当前指标
# ... 进行修改 ...
/benchmark compare     # 与基准线对比
```

输出结果：
```
| Metric | Before | After | Delta | Verdict |
|--------|--------|-------|-------|---------|
| LCP | 1.2s | 1.4s | +200ms | WARNING: WARN |
| Bundle | 180KB | 175KB | -5KB | ✓ BETTER |
| Build | 12s | 14s | +2s | WARNING: WARN |
```

## 输出

基准线以 JSON 格式保存在 `.ecc/benchmarks/` 目录下。由 Git 追踪，团队可共享基准线。

## 集成

- CI：在每个 PR 上运行 `/benchmark compare`
- 与 `/canary-watch` 配合实现部署后监控
- 与 `/browser-qa` 配合形成完整的发布前检查清单
