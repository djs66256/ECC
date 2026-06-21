---
name: healthcare-cdss-patterns
description: 临床决策支持系统（CDSS）模式、医学推理和基于证据的实现。
origin: Health1 Super Speciality Hospitals — contributed by Dr. Keyur Patel
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 医疗保健 CDSS 开发模式

构建可集成到电子病历（EMR, Electronic Medical Record）工作流中的临床决策支持系统（CDSS, Clinical Decision Support System）的模式。CDSS 模块关乎患者安全，对漏报（false negative）零容忍。

## 何时使用

- 实现药物相互作用检查
- 构建剂量验证引擎
- 实现临床评分系统（NEWS2、qSOFA、APACHE、GCS）
- 设计异常临床值警报系统
- 构建带安全检查的药物处方录入
- 将实验室结果解读与临床上下文集成

## 工作原理

CDSS 引擎是一个**无副作用的纯函数库（pure function library）**。输入临床数据，输出警报。这使得引擎完全可测试。

三个核心模块：

1. **`checkInteractions(newDrug, currentMeds, allergies)`** — 检查新药物与当前用药和已知过敏原的相互作用。返回按严重程度排序的 `InteractionAlert[]`。使用 `DrugInteractionPair` 数据模型。
2. **`validateDose(drug, dose, route, weight, age, renalFunction)`** — 根据基于体重、年龄调整和肾功能调整的规则验证处方剂量。返回 `DoseValidationResult`。
3. **`calculateNEWS2(vitals)`** — 根据 `NEWS2Input` 计算英国国家早期预警评分 2（NEWS2, National Early Warning Score 2）。返回 `NEWS2Result`，包含总分、风险等级和升级处理指导。

```
EMR UI
  ↓ (用户输入数据)
CDSS Engine (纯函数, 无副作用)
  ├── Drug Interaction Checker (药物相互作用检查器)
  ├── Dose Validator (剂量验证器)
  ├── Clinical Scoring (临床评分: NEWS2, qSOFA, 等)
  └── Alert Classifier (警报分类器)
  ↓ (返回警报)
EMR UI (内联显示警报, 关键警报阻止操作)
```

### 药物相互作用检查

```typescript
interface DrugInteractionPair {
  drugA: string;           // 通用名
  drugB: string;           // 通用名
  severity: 'critical' | 'major' | 'minor';
  mechanism: string;
  clinicalEffect: string;
  recommendation: string;
}

function checkInteractions(
  newDrug: string,
  currentMedications: string[],
  allergyList: string[]
): InteractionAlert[] {
  if (!newDrug) return [];
  const alerts: InteractionAlert[] = [];
  for (const current of currentMedications) {
    const interaction = findInteraction(newDrug, current);
    if (interaction) {
      alerts.push({ severity: interaction.severity, pair: [newDrug, current],
        message: interaction.clinicalEffect, recommendation: interaction.recommendation });
    }
  }
  for (const allergy of allergyList) {
    if (isCrossReactive(newDrug, allergy)) {
      alerts.push({ severity: 'critical', pair: [newDrug, allergy],
        message: `与已记录过敏原的交叉反应: ${allergy}`,
        recommendation: '未经过敏专科会诊不得处方' });
    }
  }
  return alerts.sort((a, b) => severityOrder(a.severity) - severityOrder(b.severity));
}
```

相互作用对必须是**双向的**：如果药物 A 与药物 B 相互作用，那么药物 B 也与药物 A 相互作用。

### 剂量验证

```typescript
interface DoseValidationResult {
  valid: boolean;
  message: string;
  suggestedRange: { min: number; max: number; unit: string } | null;
  factors: string[];
}

function validateDose(
  drug: string,
  dose: number,
  route: 'oral' | 'iv' | 'im' | 'sc' | 'topical',
  patientWeight?: number,
  patientAge?: number,
  renalFunction?: number
): DoseValidationResult {
  const rules = getDoseRules(drug, route);
  if (!rules) return { valid: true, message: '没有可用的验证规则', suggestedRange: null, factors: [] };
  const factors: string[] = [];

  // 安全性：如果规则需要体重但缺少体重，则阻止（不通过）
  if (rules.weightBased) {
    if (!patientWeight || patientWeight <= 0) {
      return { valid: false, message: `${drug} 需要体重信息（mg/kg 药物）`,
        suggestedRange: null, factors: ['weight_missing'] };
    }
    factors.push('weight');
    const maxDose = rules.maxPerKg * patientWeight;
    if (dose > maxDose) {
      return { valid: false, message: `剂量超过 ${patientWeight}kg 体重的最大值`,
        suggestedRange: { min: rules.minPerKg * patientWeight, max: maxDose, unit: rules.unit }, factors };
    }
  }

  // 基于年龄的调整（当规则定义了年龄区间且提供了年龄时）
  if (rules.ageAdjusted && patientAge !== undefined) {
    factors.push('age');
    const ageMax = rules.getAgeAdjustedMax(patientAge);
    if (dose > ageMax) {
      return { valid: false, message: `超过 ${patientAge}岁的年龄调整后最大值`,
        suggestedRange: { min: rules.typicalMin, max: ageMax, unit: rules.unit }, factors };
    }
  }

  // 肾功能调整（当规则定义了 eGFR 区间且提供了 eGFR 时）
  if (rules.renalAdjusted && renalFunction !== undefined) {
    factors.push('renal');
    const renalMax = rules.getRenalAdjustedMax(renalFunction);
    if (dose > renalMax) {
      return { valid: false, message: `eGFR ${renalFunction} 时超过肾功能调整后最大值`,
        suggestedRange: { min: rules.typicalMin, max: renalMax, unit: rules.unit }, factors };
    }
  }

  // 绝对最大值
  if (dose > rules.absoluteMax) {
    return { valid: false, message: `超过绝对最大值 ${rules.absoluteMax}${rules.unit}`,
      suggestedRange: { min: rules.typicalMin, max: rules.absoluteMax, unit: rules.unit },
      factors: [...factors, 'absolute_max'] };
  }
  return { valid: true, message: '在范围内',
    suggestedRange: { min: rules.typicalMin, max: rules.typicalMax, unit: rules.unit }, factors };
}
```

### 临床评分：NEWS2

```typescript
interface NEWS2Input {
  respiratoryRate: number; oxygenSaturation: number; supplementalOxygen: boolean;
  temperature: number; systolicBP: number; heartRate: number;
  consciousness: 'alert' | 'voice' | 'pain' | 'unresponsive';
}
interface NEWS2Result {
  total: number;           // 0-20
  risk: 'low' | 'low-medium' | 'medium' | 'high';
  components: Record<string, number>;
  escalation: string;
}
```

评分表必须与英国皇家医师学会（Royal College of Physicians）的规范完全一致。

### 警报严重程度与 UI 行为

| 严重程度 | UI 行为 | 临床医生需执行的操作 |
|----------|-------------|--------------------------|
| 关键 (Critical) | 阻止操作。不可关闭的模态框。红色。 | 必须记录覆盖原因才能继续 |
| 主要 (Major) | 内联警告横幅。橙色。 | 必须在继续前确认 |
| 次要 (Minor) | 内联信息提示。黄色。 | 仅需知晓，无需操作 |

关键警报**绝不能**被自动关闭或以 toast 通知形式实现。覆盖原因必须存储在审计跟踪中。

### 测试 CDSS（对漏报零容忍）

```typescript
describe('CDSS — Patient Safety', () => {
  INTERACTION_PAIRS.forEach(({ drugA, drugB, severity }) => {
    it(`检测 ${drugA} + ${drugB} (${severity})`, () => {
      const alerts = checkInteractions(drugA, [drugB], []);
      expect(alerts.length).toBeGreaterThan(0);
      expect(alerts[0].severity).toBe(severity);
    });
    it(`检测 ${drugB} + ${drugA} (反向)`, () => {
      const alerts = checkInteractions(drugB, [drugA], []);
      expect(alerts.length).toBeGreaterThan(0);
    });
  });
  it('缺少体重时阻止 mg/kg 药物', () => {
    const result = validateDose('gentamicin', 300, 'iv');
    expect(result.valid).toBe(false);
    expect(result.factors).toContain('weight_missing');
  });
  it('优雅处理格式异常的药物数据', () => {
    expect(() => checkInteractions('', [], [])).not.toThrow();
  });
});
```

通过标准：100%。单个遗漏的相互作用即为患者安全事件。

### 反模式

- 使 CDSS 检查成为可选项或可在无记录原因的情况下跳过
- 将相互作用检查实现为 toast 通知
- 对药物或临床数据使用 `any` 类型
- 硬编码相互作用对，而不是使用可维护的数据结构
- 在 CDSS 引擎中静默捕获错误（必须将失败大声暴露出来）
- 在缺少体重信息时跳过基于体重的验证（必须阻止，不得通过）

## 示例

### 示例 1：药物相互作用检查

```typescript
const alerts = checkInteractions('warfarin', ['aspirin', 'metformin'], ['penicillin']);
// [{ severity: 'critical', pair: ['warfarin', 'aspirin'],
//    message: '出血风险增加', recommendation: '避免联合使用' }]
```

### 示例 2：剂量验证

```typescript
const ok = validateDose('paracetamol', 1000, 'oral', 70, 45);
// { valid: true, suggestedRange: { min: 500, max: 4000, unit: 'mg' } }

const bad = validateDose('paracetamol', 5000, 'oral', 70, 45);
// { valid: false, message: '超过绝对最大值 4000mg' }

const noWeight = validateDose('gentamicin', 300, 'iv');
// { valid: false, factors: ['weight_missing'] }
```

### 示例 3：NEWS2 评分

```typescript
const result = calculateNEWS2({
  respiratoryRate: 24, oxygenSaturation: 93, supplementalOxygen: true,
  temperature: 38.5, systolicBP: 100, heartRate: 110, consciousness: 'voice'
});
// { total: 13, risk: 'high', escalation: '紧急临床复查。考虑 ICU。' }
```
