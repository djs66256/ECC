---
description: 重新表达需求、评估风险并创建逐步实施计划。在触及任何代码之前，等待用户确认。
translated_from: plan.md
translated_at: 2026-06-22
---

# Plan 命令

此命令在编写任何代码之前调用 **planner** agent（规划器代理），以创建全面的实施计划。

## 此命令的作用

1. **重新表达需求** - 明确需要构建什么
2. **识别风险** - 发现潜在问题和障碍
3. **创建分步计划** - 将实施划分为多个阶段
4. **等待确认** - 在继续之前必须获得用户确认

## 何时使用

在以下情况下使用 `/plan` 命令：
- 开始新功能时
- 进行重大架构变更时
- 处理复杂的重构 (refactoring) 时
- 涉及多个文件/组件 (component) 时
- 需求不明确或模糊时

## 工作原理

Planner agent（规划器代理）将执行以下操作：

1. **分析**请求并清晰重新表达需求
2. **划分阶段**，提供具体、可执行的步骤
3. **定义组件间的依赖关系**
4. **评估风险**并识别潜在的障碍
5. **预估复杂度**（高/中/低）
6. **呈现计划**并等待您的明确确认

## 使用示例

```
Kullanıcı: /plan Piyasalar çözüldüğünde gerçek zamanlı bildirimler eklemeye ihtiyacım var

Agent (planner):
# Uygulama Planı: Gerçek Zamanlı Piyasa Çözüm Bildirimleri

## Gereksinim Yeniden İfadesi
- Kullanıcılar takip ettikleri piyasalar çözüldüğünde bildirim alsın
- Birden fazla bildirim kanalını destekle (uygulama içi, e-posta, webhook)
- Bildirimlerin güvenilir bir şekilde iletilmesini sağla
- Piyasa sonucunu ve kullanıcının pozisyon sonucunu içer

## Uygulama Fazları

### Faz 1: Database Şeması
- Kolonlarla bildirimler tablosu ekle: id, user_id, market_id, type, status, created_at
- Kanal tercihleri için user_notification_preferences tablosu ekle
- Performans için user_id ve market_id üzerinde indexler oluştur

### Faz 2: Bildirim Servisi
- lib/notifications.ts'de bildirim servisi oluştur
- BullMQ/Redis kullanarak bildirim kuyruğu uygula
- Başarısız teslimatlar için yeniden deneme mantığı ekle
- Bildirim şablonları oluştur

### Faz 3: Entegrasyon Noktaları
- Piyasa çözüm mantığına bağlan (durum "resolved" olduğunda)
- Piyasada pozisyonu olan tüm kullanıcıları sorgula
- Her kullanıcı için bildirimleri kuyruğa ekle

### Faz 4: Frontend Componentleri
- Header'da NotificationBell componenti oluştur
- NotificationList modal'ı ekle
- Supabase subscriptions ile gerçek zamanlı güncellemeler uygula
- Bildirim tercihleri sayfası ekle

## Bağımlılıklar
- Redis (kuyruk için)
- E-posta servisi (SendGrid/Resend)
- Supabase real-time subscriptions

## Riskler
- YÜKSEK: E-posta teslimatı (SPF/DKIM gerekli)
- ORTA: Piyasa başına 1000+ kullanıcı ile performans
- ORTA: Piyasalar sık çözülürse bildirim spam'i
- DÜŞÜK: Real-time subscription yükü

## Tahmini Karmaşıklık: ORTA
- Backend: 4-6 saat
- Frontend: 3-4 saat
- Test: 2-3 saat
- Toplam: 9-13 saat

**ONAY BEKLENİYOR**: Bu planla ilerleyelim mi? (evet/hayır/değiştir)
```

## 重要说明

**关键**：Planner agent（规划器代理）在您明确同意计划（回复"evet" / "是"或"ilerle" / "继续"或类似肯定回应）之前，**不会编写**任何代码。

如果您需要更改，请按以下方式回复：
- "değiştir: [değişiklikleriniz]"
- "farklı yaklaşım: [alternatif]"
- "faz 2'yi atla ve önce faz 3'ü yap"

## 与其他命令的集成

规划完成后：
- 使用 `/tdd` 通过测试驱动开发 (TDD) 进行实施
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查完成的实施

## 相关 Agent

此命令调用由 ECC 提供的 `planner` agent（规划器代理）。

对于手动安装，源文件位于：
`agents/planner.md`
