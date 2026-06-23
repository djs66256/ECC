# 签证文档翻译器 (Visa Document Translator)

自动将签证申请文档从图片转换为专业英文 PDF。

## 功能特性

- **自动 OCR (Automatic OCR)**：尝试多种 OCR 方法（macOS Vision、EasyOCR、Tesseract）
- **双语 PDF (Bilingual PDF)**：原始图片 + 专业英文翻译
- **多语言支持 (Multi-language)**：支持中文及其他语言
- **专业格式 (Professional Format)**：适用于官方签证申请
- **全自动化 (Fully Automated)**：无需人工干预

## 支持的文档类型

- 银行存款证明 (Bank deposit certificates)
- 在职证明 (Employment certificates)
- 退休证明 (Retirement certificates)
- 收入证明 (Income certificates)
- 房产证明 (Property certificates)
- 营业执照 (Business licenses)
- 身份证和护照 (ID cards and passports)

## 使用方法

```bash
/visa-doc-translate <image-file>
```

### 示例

```bash
/visa-doc-translate RetirementCertificate.PNG
/visa-doc-translate BankStatement.HEIC
/visa-doc-translate EmploymentLetter.jpg
```

## 输出

生成包含以下内容的 `<filename>_Translated.pdf`：
- **第 1 页**：原始文档图片（居中，A4 尺寸）
- **第 2 页**：专业英文翻译

## 环境要求

### Python 库

```bash
pip install pillow reportlab
```

### OCR（任选其一）

**macOS（推荐）**：
```bash
pip install pyobjc-framework-Vision pyobjc-framework-Quartz
```

**跨平台**：
```bash
pip install easyocr
```

**Tesseract**：
```bash
brew install tesseract tesseract-lang
pip install pytesseract
```

## 工作原理

1. 如有需要，将 HEIC 转换为 PNG
2. 检查并应用 EXIF 旋转
3. 使用可用的 OCR 方法提取文本
4. 翻译为专业英文
5. 生成双语 PDF

## 适用场景

- 澳大利亚签证申请 (Australia visa applications)
- 美国签证申请 (USA visa applications)
- 加拿大签证申请 (Canada visa applications)
- 英国签证申请 (UK visa applications)
- 欧盟签证申请 (EU visa applications)

## 许可证

MIT
