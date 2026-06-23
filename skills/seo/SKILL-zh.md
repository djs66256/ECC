---
name: seo
description: 审计、规划并实施 SEO 改进，涵盖技术 SEO、页面优化、结构化数据、Core Web Vitals（核心网页指标）和内容策略。当用户希望提升搜索可见性、进行 SEO 修复、编写 Schema 标记、处理 sitemap/robots 或进行关键词映射时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# SEO

通过技术正确性、性能和内容相关性来提升搜索可见性，而非依赖花招。

## 何时使用

在以下情况下使用本技能：
- 审计爬取性（crawlability）、可索引性（indexability）、Canonical 标签或重定向
- 改进标题标签、Meta 描述和标题结构
- 添加或验证结构化数据（structured data）
- 改进 Core Web Vitals（核心网页指标）
- 进行关键词研究，并将关键词映射到 URL
- 规划内部链接或 sitemap / robots 更改

## 工作原理

### 原则

1. 先修复技术阻塞点，再进行内容优化。
2. 每个页面应有明确的主要搜索意图。
3. 优先采用长期质量信号，而非操纵性模式。
4. 移动优先假设至关重要，因为索引采用移动优先（mobile-first）方式。
5. 建议应针对特定页面且可执行。

### 技术 SEO 检查清单

#### 爬取性（Crawlability）

- `robots.txt` 应允许重要页面访问，并屏蔽低价值页面
- 重要页面不应意外地被设置为 `noindex`
- 重要页面应能在较浅的点击深度内被访问
- 避免超过两次跳转的重定向链（redirect chain）
- Canonical 标签应自洽且无循环

#### 可索引性（Indexability）

- 首选 URL 格式应保持一致
- 多语言页面（如果使用）需要正确的 hreflang
- Sitemap（站点地图）应反映预期的公开页面范围
- 不应有无 Canonical 控制的重复 URL 相互竞争

#### 性能

- LCP < 2.5s
- INP < 200ms
- CLS < 0.1
- 常见修复方法：预加载首屏资源、减少渲染阻塞工作、预留布局空间、精简繁重的 JS

#### 结构化数据（Structured Data）

- 首页：在适当情况下使用组织或商业 Schema
- 编辑页面：`Article` / `BlogPosting`
- 产品页面：`Product` 和 `Offer`
- 内部页面：`BreadcrumbList`
- 问答部分：仅当内容确实匹配时才使用 `FAQPage`

### 页面优化规则

#### 标题标签

- 目标长度约为 50-60 个字符
- 将主要关键词或概念放在靠前位置
- 标题应对人类可读，而非为爬虫堆砌关键词

#### Meta 描述

- 目标长度约为 120-160 个字符
- 如实描述页面内容
- 自然地包含主要主题

#### 标题结构

- 一个清晰的 `H1`
- `H2` 和 `H3` 应反映实际的内容层级
- 不要为了视觉样式而跳过结构层级

### 关键词映射

1. 确定搜索意图（search intent）
2. 收集合理的关键词变体
3. 按意图匹配度、潜在价值和竞争程度进行优先级排序
4. 将一个主要关键词/主题映射到一个 URL
5. 检测并避免关键词自相残杀（cannibalization）

### 内部链接

- 从权重较高的页面链接到希望排名的页面
- 使用描述性锚文本（anchor text）
- 在可以使用更具体的锚文本时，避免使用通用锚文本
- 从新页面反向补充链接到相关的现有页面

## 示例

### 标题公式

```text
Primary Topic - Specific Modifier | Brand
```

### Meta 描述公式

```text
Action + topic + value proposition + one supporting detail
```

### JSON-LD 示例

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Page Title Here",
  "author": {
    "@type": "Person",
    "name": "Author Name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Brand Name"
  }
}
```

### 审计输出格式

```text
[HIGH] Duplicate title tags on product pages
Location: src/routes/products/[slug].tsx
Issue: Dynamic titles collapse to the same default string, which weakens relevance and creates duplicate signals.
Fix: Generate a unique title per product using the product name and primary category.
```

## 反模式

| 反模式 | 修复方法 |
| --- | --- |
| 关键词堆砌（keyword stuffing） | 首先为用户撰写内容 |
| 内容单薄的近似重复页面 | 合并或差异化处理 |
| 为实际不存在的内容编写 Schema | 使 Schema 与现实匹配 |
| 不检查实际页面就给出内容建议 | 先阅读真实页面 |
| 泛泛的"改进 SEO"输出 | 将每条建议与具体的页面或资产绑定 |

## 相关技能

- `seo-specialist`
- `frontend-patterns`
- `brand-voice`
- `market-research`
