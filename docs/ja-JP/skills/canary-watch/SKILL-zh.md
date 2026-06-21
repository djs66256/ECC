---
name: canary-watch
description: 使用此技能在部署、合并或依赖项升级后监控已部署 URL 的回归。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Canary Watch — 部署后监控

## 适用场景

- 部署至生产或预发布环境后
- 合并高风险 PR 后
- 需要确认修复是否真正生效时
- 上线窗口期间的持续监控
- 依赖项升级后

## 工作方式

监控已部署 URL 的回归。在停止运行或监控窗口到期之前，将持续循环执行。

### 监控内容

```
1. HTTP 状态 — 页面是否返回 200？
2. 控制台错误 — 是否出现之前不存在的错误？
3. 网络故障 — API 调用失败、5xx 响应？
4. 性能 — LCP/CLS/INP 相对于基线是否存在回归？
5. 内容 — 关键元素是否丢失？（h1、nav、footer、CTA）
6. API 健康状态 — 关键端点在 SLA 范围内响应吗？
```

### 监控模式

**快速检查**（默认）：单次执行，报告结果
```
/canary-watch https://myapp.com
```

**持续监控**：每 N 分钟检查一次，持续 M 小时
```
/canary-watch https://myapp.com --interval 5m --duration 2h
```

**差异模式**：对比预发布与生产环境
```
/canary-watch --compare https://staging.myapp.com https://myapp.com
```

### 告警阈值

```yaml
critical:  # 立即告警
  - HTTP 状态 != 200
  - 控制台错误数 > 5（仅新出现的错误）
  - LCP > 4s
  - API 端点返回 5xx

warning:   # 在报告中报告
  - LCP 较基线增加 > 500ms
  - CLS > 0.1
  - 新的控制台警告
  - 响应时间 > 2 倍基线

info:      # 仅记录日志
  - 轻微性能波动
  - 新的网络请求（是否新增了第三方脚本？）
```

### 通知

超过严重阈值时：
- 桌面通知（macOS / Linux）
- 可选：Slack / Discord Webhook
- 记录日志至 `~/.claude/canary-watch.log`

## 输出

```markdown
## Canary Report — myapp.com — 2026-03-23 03:15 PST

### Status
- ✓ HTTP 200
- ✓ No critical errors
- ✓ LCP within SLA (1.8s)

### Diffs from Baseline
- CLS: 0.08 (↓ 0.02)
- Response: 245ms (↑ 12ms, OK)
- Network: 42 requests (↑ 3, investigate third-party?)
```

## 集成

- 与 `/benchmark` 配对进行性能对比
- 与 `/browser-qa` 配对完成完整的 UI 测试
- 嵌入 CI/CD 流水线以实现自动化监控
