---
name: data-scraper-agent
description: 为任意公共数据源（招聘板、价格、新闻、GitHub、体育等）构建完全自动化的AI驱动数据采集代理。按计划抓取，使用免费LLM（Gemini Flash）丰富数据，将结果保存至Notion/Sheets/Supabase，并从用户反馈中学习。基于GitHub Actions完全免费运行。适用于用户希望自动监控、采集或追踪公共数据的场景。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 数据抓取代理 (Data Scraper Agent)

为任意公共数据源构建生产级、AI驱动的数据采集代理。
按计划运行，使用免费LLM丰富结果，存入数据库，并随时间不断改进。

**技术栈：Python · Gemini Flash（免费） · GitHub Actions（免费） · Notion / Sheets / Supabase**

## 激活时机

- 用户希望抓取或监控任意公共网站或API时
- 用户提到"构建一个检查机器人""监控X""收集数据"
- 用户希望追踪职位、价格、新闻、仓库、体育比分、活动、列表
- 用户询问如何在不支付托管费用的情况下自动化数据采集
- 用户希望代理能根据反馈随时间变得更智能

## 核心概念

### 三层架构

所有数据抓取代理均包含三个层次：

```
COLLECT → ENRICH → STORE
  │           │        │
Scraper    AI (LLM)  Database
runs on    scores/   Notion /
schedule   summarises Sheets /
           & classifies Supabase
```

### 免费技术栈

| 层 (Layer) | 工具 (Tool) | 原因 (Why) |
|---|---|---|
| COLLECT | Playwright/BeautifulSoup | 免费开源抓取 |
| ENRICH | Gemini Flash | 免费且快速的LLM |
| STORE | Supabase / Sheets | 免费数据库与电子表格 |
| SCHEDULE | GitHub Actions | 免费定时任务 |

## 工作流程

1. **定义数据源** - 从何处抓取，提取什么内容
2. **构建抓取器** - 基于 BeautifulSoup 或 Playwright 的采集器
3. **配置LLM** - 使用 Gemini Flash 对文本进行评分/总结/分类
4. **设置存储** - Notion、Sheets、Supabase 三选一
5. **配置 GitHub Actions** - 设定每日/每周执行的定时任务
6. **添加反馈循环** - 从用户判断中学习

## 示例

- 招聘板监控：新的公开发布
