---
description: "从会话中提取可复用的模式，在保存前进行自我质量评估，并确定正确的记录位置（全局 vs 项目）。"
translated_from: learn-eval.md
translated_at: 2026-06-22
---

# /learn-eval - 提取、评估、再保存

在编写任何 skill 文件之前，通过质量控制、记录位置决策和知识布局意识来扩展 `/learn`。

## 应提取什么

寻找以下内容：

1. **错误解决模式 (Error Resolution Patterns)** — 根因 + 修复 + 可复用性
2. **调试技巧 (Debugging Techniques)** — 非显而易见的步骤、工具组合
3. **临时解决方法 (Workarounds)** — 库的怪异行为、API 限制、版本特定修复
4. **项目特定模式 (Project-Specific Patterns)** — 规则、架构决策、集成模式

## 流程

1. 检查会话以查找可提取的模式
2. 确定最有价值/可复用的洞察

3. **确定记录位置：**
   - 提问："这个模式在其他项目中会有用吗？"
   - **全局 (Global)** (`~/.claude/skills/learned/`): 可在 2 个及以上项目中使用的通用模式（bash 兼容性、LLM API 行为、调试技巧等）
   - **项目 (Project)** (当前项目中的 `.claude/skills/learned/`): 项目特定知识（特定配置文件的怪异之处、项目特定架构决策等）
   - 如果不确定，选择全局 (Global)（从全局移到项目比反向操作更容易）

4. 使用以下格式起草 skill 文件：

```markdown
---
name: desen-adi
description: "130 karakterin altında"
user-invocable: false
origin: auto-extracted
---

# [Açıklayıcı Desen Adı]

**Çıkarıldı:** [Tarih]
**Bağlam:** [Bunun ne zaman geçerli olduğunun kısa açıklaması]

## Sorun
[Bunun çözdüğü sorun - spesifik olun]

## Çözüm
[Desen/teknik/geçici çözüm - kod örnekleriyle]

## Ne Zaman Kullanılır
[Tetikleyici koşullar]
```

5. **质量控制 — 检查清单 + 综合决策**

   ### 5a. 必要的检查清单（通过实际阅读文件来验证）

   在评估草稿前，**全部**执行：

   - [ ] 使用关键词通过 Grep 搜索 `~/.claude/skills/` 和相关项目 `.claude/skills/` 文件以检查内容重叠
   - [ ] 检查 MEMORY.md 是否存在重叠（包括项目和全局）
   - [ ] 考虑是否只需添加到现有 skill 即可
   - [ ] 确认这是一个可复用的模式，而非一次性修复

   ### 5b. 综合决策

   综合检查清单结果和草稿质量，然后选择以下**其中之一**：

   | 决策 | 含义 | 下一步操作 |
   |---------|---------|-------------|
   | **保存 (Kaydet)** | 独特、具体、覆盖全面 | 转到第 6 步 |
   | **改进后保存 (İyileştir sonra Kaydet)** | 有价值但需改进 | 列出改进 → 修订 → 重新评估（一次） |
   | **添加到 [X] ([X]'e Ekle)** | 应添加到现有 skill | 显示目标 skill 和新增内容 → 转到第 6 步 |
   | **放弃 (Düşür)** | 琐碎、不必要或过于抽象 | 解释理由并停止 |

   **指导维度**（用于决策，不评分）：

   - **具体性和可操作性 (Specificity & Actionability)**：包含可直接使用的代码示例或命令
   - **范围一致性 (Scope Alignment)**：名称、触发条件和内容保持一致，聚焦于单一模式
   - **独特性 (Uniqueness)**：提供现有 skill 未覆盖的价值（依据检查清单结果）
   - **可复用性 (Reusability)**：未来会话中存在现实的触发场景

6. **决策特定的确认流程**

   - **改进后保存 (İyileştir sonra Kaydet)**：展示必要的改进 + 修订后的草稿 + 重新评估后的更新检查清单/决策；如果修订后的决策为**保存 (Kaydet)**，则在用户确认后保存，否则遵循新决策
   - **保存 (Kaydet)**：展示记录路径 + 检查清单结果 + 1 行决策理由 + 完整草稿 → 用户确认后保存
   - **添加到 [X] ([X]'e Ekle)**：展示目标路径 + 新增内容（diff 格式）+ 检查清单结果 + 决策理由 → 用户确认后添加
   - **放弃 (Düşür)**：仅展示检查清单结果 + 理由（无需确认）

7. 保存/添加到确定的位置

## 第 5 步的输出格式

```
### Kontrol Listesi
- [x] skills/ grep: örtüşme yok (veya: örtüşme bulundu → detaylar)
- [x] MEMORY.md: örtüşme yok (veya: örtüşme bulundu → detaylar)
- [x] Mevcut skill'e ekleme: yeni dosya uygun (veya: [X]'e eklenmeli)
- [x] Yeniden kullanılabilirlik: onaylandı (veya: tek seferlik → Düşür)

### Karar: Kaydet / İyileştir sonra Kaydet / [X]'e Ekle / Düşür

**Gerekçe:** (Kararı açıklayan 1-2 cümle)
```

## 设计理由

此版本将之前基于 5 维数字评分体系（具体性、可操作性、范围一致性、非冗余性、覆盖度，各维度 1-5 分评分）替换为基于检查清单的综合决策系统。现代前沿模型 (Opus 4.6+) 具有强大的上下文判断能力 — 将丰富的定性信号强行压缩为数字评分会损失细微差别并可能产生误导性总分。综合方法允许模型自然地权衡所有因素，从而产生更准确的保存/放弃决策，同时明确的检查清单确保不会遗漏任何关键检查项。

## 备注

- 不要提取微不足道的修复（拼写错误、简单语法错误）
- 不要提取一次性问题（特定 API 中断等）
- 专注于那些能在未来会话中节省时间的模式
- 保持 skill 聚焦 — 每个 skill 一个模式
- 当决策为添加 (Ekle) 时，将其添加到现有 skill，而非创建新文件
