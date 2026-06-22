---
name: continuous-learning
description: Claude Code 会话中自动提取可复用的模式，并将其保存为习得的 skill 以供将来使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 持续学习 Skill (Sürekli Öğrenme Skill'i)

在 Claude Code 会话结束时自动评估，并从会话中提取可复用的模式，将其保存为习得的 skill (learned skill)。

## 何时启用 (Ne Zaman Aktifleştirmelisiniz)

- 配置从 Claude Code 会话中自动提取模式时
- 为会话评估配置 Stop hook (Stop 钩子) 时
- 检查或编辑 `~/.claude/skills/learned/` 中习得的 skill 时
- 调整提取阈值或模式类别时
- 比较 v1（当前版本）与 v2（基于 instinct 的方法）时

## 工作原理 (Nasıl Çalışır)

该 skill 在每次会话结束时作为 **Stop hook** 运行：

1. **会话评估 (Oturum Değerlendirmesi)**：检查会话是否拥有足够数量的消息（默认：10+ 条）
2. **模式检测 (Kalıp Tespiti)**：识别可从会话中提取的模式
3. **Skill 提取 (Skill Çıkarma)**：将有价值的模式保存到 `~/.claude/skills/learned/` 目录

## 配置 (Konfigürasyon)

编辑 `config.json` 文件以进行自定义：

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/",
  "patterns_to_detect": [
    "error_resolution",
    "user_corrections",
    "workarounds",
    "debugging_techniques",
    "project_specific"
  ],
  "ignore_patterns": [
    "simple_typos",
    "one_time_fixes",
    "external_api_issues"
  ]
}
```

## 模式类型 (Kalıp Tipleri)

| 模式 (Kalıp) | 描述 (Açıklama) |
|---------|-------------|
| `error_resolution` | 特定错误的解决方法 |
| `user_corrections` | 从用户修正中提取的模式 |
| `workarounds` | 框架/库异常问题的解决方案 |
| `debugging_techniques` | 高效的调试方法 |
| `project_specific` | 项目特定的规则 |

## Hook 设置 (Hook Kurulumu)

添加到你的 `~/.claude/settings.json` 文件中：

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
      }]
    }]
  }
}
```

## 为什么选择 Stop Hook (Neden Stop Hook?)

- **轻量 (Hafif)**：仅在会话结束时运行一次
- **非阻塞 (Bloke Etmeyen)**：不会给每条消息增加延迟
- **完整上下文 (Tam Bağlam)**：可访问完整的会话记录

## 相关资源 (İlgili)

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习章节
- `/learn` 命令 - 会话中途手动提取模式

---

## 比较说明 (Karşılaştırma Notları — 研究时间：2025 年 1 月)

### 与 Homunculus 对比 (vs Homunculus)

Homunculus v2 采用了更复杂的方法：

| 特性 (Özellik) | 我们的方法 (Bizim Yaklaşım) | Homunculus v2 |
|---------|--------------|---------------|
| 观察 (Gözlem) | Stop hook（会话结束时） | PreToolUse/PostToolUse hooks（100% 可靠） |
| 分析 (Analiz) | 主上下文 | 后台 agent（Haiku） |
| 粒度 (Granülerlik) | 完整 skill | 原子化的 "instinct" |
| 置信度 (Güven) | 无 | 权重 0.3-0.9 |
| 演化 (Evrim) | 直接生成 skill | Instinct → 聚类 → skill/command/agent |
| 共享 (Paylaşım) | 无 | 导入/导出 instinct |

**来自 Homunculus 的核心洞察：**
> "v1 依赖 skill 进行观察。Skill 是概率性的——大约在 50-80% 的时间内会被触发。v2 使用 hook 进行观察（100% 可靠），并以 instinct 作为习得行为的原子单位。"

### 潜在的 v2 改进 (Potansiyel v2 İyileştirmeleri)

1. **基于 Instinct 的学习 (Instinct tabanlı öğrenme)** — 带置信度评分的更小、更原子的行为单元
2. **后台观察者 (Arka plan gözlemcisi)** — 运行 Haiku agent 进行并行分析
3. **置信度衰减 (Güven azalması)** — 若出现矛盾，instinct 的置信度会下降
4. **领域标签 (Alan etiketleme)** — code-style, testing, git, debugging 等
5. **演化路径 (Evrim yolu)** — 将相关的 instinct 聚类为 skill/command

参见：完整 spec 请阅 `docs/continuous-learning-v2-spec.md`。
