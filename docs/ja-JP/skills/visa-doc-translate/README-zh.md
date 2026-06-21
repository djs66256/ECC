# 签证文档翻译工具

将签证申请文件从图像自动翻译为专业的英文PDF。

## 功能

* **自动OCR**：尝试多种OCR方式（macOS Vision、EasyOCR、Tesseract）
* **双语PDF**：原始图像 + 专业英文翻译
* **多语言支持**：支持中文及其他语言
* **专业格式**：符合官方签证申请要求
* **全自动化**：无需人工干预

## 支持的文件类型

* 银行存款证明
* 在职证明
* 退休证明
* 收入证明
* 房产证明
* 营业执照
* 身份证与护照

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

创建 `<filename>_Translated.pdf`，包含以下内容：

* **第1页**：原始文档图像（居中放置，A4尺寸）
* **第2页**：专业英文翻译

## 依赖要求

### Python 库

```bash
pip install pillow reportlab
```

### OCR（需要以下任意一种）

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

1. 根据需要将HEIC转换为PNG
2. 检查并应用EXIF旋转
3. 使用可用的OCR方法提取文本
4. 翻译为专业英文
5. 生成双语PDF

## 最佳适用场景

* 澳大利亚签证申请
* 美国签证申请
* 加拿大签证申请
* 英国签证申请
* 欧盟签证申请

## 许可证

MIT
