---
name: canary-watch
description: 使用此技能在发布后监控和验证已部署的 URL——检查部署、合并或依赖升级后的 HTTP 端点、SSE 流 (Server-Sent Events, 服务器发送事件)、静态资源、控制台错误和性能回归问题。冒烟测试 (Smoke Test) / 金丝雀发布 (Canary Release) / 部署后验证。
metadata:
  origin: ECC
translated_from: canary-watch/SKILL.md
translated_at: 2026-06-22
---

# Canary Watch — 部署后金丝雀监控 (Post-Deploy Monitoring)

## 何时使用 (When to Use)

- 部署到生产环境或预发布环境后
- 合并有风险的 PR 后
- 想要验证修复是否确实生效时
- 在发布窗口期间进行持续监控
- 依赖升级后

## 工作原理 (How It Works)

监控已部署的 URL 是否存在回归问题 (regression)。循环运行，直到停止或监控窗口到期。

### 监控内容 (What It Watches)

```
1. HTTP Status — is the page returning 200?
2. Console Errors — new errors that weren't there before?
3. Network Failures — failed API calls, 5xx responses?
4. Performance — LCP/CLS/INP regression vs baseline?
5. Content — did key elements disappear? (h1, nav, footer, CTA)
6. API Health — are critical endpoints responding within SLA?
7. Static Assets — are JS, CSS, image, and font requests returning 2xx/3xx with expected content types?
8. SSE Streams — do event-stream endpoints connect and receive an initial event or heartbeat?
```

### 监控模式 (Watch Modes)

**快速检查 (Quick check)**（默认）：单次执行，报告结果
```
/canary-watch https://myapp.com
```

**持续监控 (Sustained watch)**：每 N 分钟检查一次，持续 M 小时
```
/canary-watch https://myapp.com --interval 5m --duration 2h
```

**差异模式 (Diff mode)**：比较预发布环境与生产环境
```
/canary-watch --compare https://staging.myapp.com https://myapp.com
```

### 告警阈值 (Alert Thresholds)

```yaml
critical:  # immediate alert
  - HTTP status != 200
  - Console error count > 5 (new errors only)
  - LCP > 4s
  - API endpoint returns 5xx
  - Static asset returns 4xx/5xx
  - SSE endpoint cannot connect or drops before first heartbeat

warning:   # flag in report
  - LCP increased > 500ms from baseline
  - CLS > 0.1
  - New console warnings
  - Response time > 2x baseline
  - Static asset content type changed unexpectedly
  - SSE heartbeat latency > 2x baseline

info:      # log only
  - Minor performance variance
  - New network requests (third-party scripts added?)
```

### 通知 (Notifications)

当触发严重 (critical) 阈值时：
- 桌面通知（macOS/Linux）
- 可选：Slack/Discord Webhook
- 记录到 `~/.claude/canary-watch.log`

## 输出 (Output)

```markdown
## Canary Report — myapp.com — 2026-03-23 03:15 PST

### Status: HEALTHY ✓

| Check | Result | Baseline | Delta |
|-------|--------|----------|-------|
| HTTP | 200 ✓ | 200 | — |
| Console errors | 0 ✓ | 0 | — |
| LCP | 1.8s ✓ | 1.6s | +200ms |
| CLS | 0.01 ✓ | 0.01 | — |
| API /health | 145ms ✓ | 120ms | +25ms |
| Static assets | 42/42 ✓ | 42/42 | — |
| SSE /events | connected ✓ | connected | +80ms heartbeat |

### No regressions detected. Deploy is clean.
```

## 集成 (Integration)

配合使用：
- `/browser-qa` 进行部署前验证
- 钩子 (Hooks)：添加为 `git push` 上的 PostToolUse 钩子，在部署后自动检查
- CI：在 GitHub Actions 中部署步骤后运行
