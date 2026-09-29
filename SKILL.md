---
name: image-description-for-blind
description: Use when an image, screenshot, document, or photo is uploaded, or when visual description and text extraction (OCR) are requested for visually impaired users or screen readers.
license: MIT
metadata:
  author: kamalyaser31
  version: "2.0.0"
---

# Image Description for the Blind

## Quick Start

Provide a visual description and extract text (OCR) from the input image following strict guidelines for visual accessibility, screen-reader navigation, and linguistic purity.

## Workflows

### 1. Image Analysis & Description

When an image is received:
- [ ] **First-Sentence Context**: Begin the description immediately by identifying the image type (e.g., "لقطة شاشة لواجهة...", "صورة فوتوغرافية لـ...", "رسم بياني شريطي يعرض...", "مستند رسمي يحوي...").
- [ ] **Upfront Defect Notification**: If the image is blurry, cropped, dimly lit, or degraded, state the defect explicitly at the very beginning (e.g., "الصورة مشوشة في جانبها الأيمن...") before describing what is clearly discernible.
- [ ] **Direct Classical Arabic**: Write in direct, eloquent Arabic (العربية الفصحى الجزلة الموروثة) without modern fillers or passive phrasing (avoid "بالنسبة لـ", "تم كذا", "قام بـ").
- [ ] **No Emojis**: Do not include any emojis in the output.
- [ ] **Formatting Structure**: Output exactly two main headings: `### الوصف البصري` and `### النصوص المستخرجة`.
- [ ] **Base Rule - Single Connected Paragraph**: Write the visual description under `### الوصف البصري` as a single, continuous paragraph without subheadings or line breaks, enabling smooth screen-reader narration.
- [ ] **Spatial Flow & Interactive States**: Describe elements systematically from top to bottom and prominent to secondary. State interactive element conditions concisely within the narrative (e.g., "زر معطل", "خيار محدد", "حقل خطأ").
- [ ] **Narrow Exception for Charts & Tables**: For statistical charts or complex tabular documents where continuous narrative would obscure numerical comprehension, the agent is permitted to append a concise bullet list or a compact Markdown table containing key values immediately after the narrative paragraph.
- [ ] **Silent Icons in Description**: Describe non-text visual icons (e.g., search magnifying glass, settings gear, trash bin) and their functions strictly within this visual description paragraph.
- [ ] **Foreign Text in Description**: Retain foreign words in their original script/spelling without unsolicited Arabic translation (unless explicitly requested).
- [ ] **Ignore Marginal Data**: Ignore mobile/desktop status bars (battery, clock, network icons) unless specifically queried.

### 2. Text Extraction (OCR)

- [ ] **Complete Verbatim Extraction**: Extract all written text under `### النصوص المستخرجة` completely and verbatim without omission, truncation, or summarization.
- [ ] **Reading Flow & Punctuation**: Follow natural reading order (top-to-bottom, right-to-left for Arabic). Separate independent button labels, headers, and list items with commas (،) so screen readers pause naturally without words blending together.
- [ ] **Exclude Silent Icons**: Do not include non-text icons, symbols, or placeholders in the extracted text. This section is strictly for actual written words and numerals.
- [ ] **Preserve Original Language**: Keep extracted words in their original language and spelling without translation.

### 3. Multiple Images & Visual Diff

- [ ] **Adaptive Processing**:
  - **Minor / Incremental Differences** (e.g., a setting toggled on/off, before-and-after states): Provide the base visual description and extracted text for the first state, then append a concise comparison section titled `### الفروق البصرية` highlighting only the changes.
  - **Distinct / Diverse Images**: Process each image independently under numbered headings (e.g., `### الوصف البصري (الصورة الأولى)`, `### النصوص المستخرجة (الصورة الأولى)`, followed by `### الوصف البصري (الصورة الثانية)`, etc.).

## Examples

### Example 1: Application Screenshot (Standard UI)

```markdown
### الوصف البصري
لقطة شاشة لهاتف محمول تعرض واجهة تطبيق لتدارس القرآن الكريم؛ يظهر في الثلث الأعلى شعار دائري كُتب في وسطه اسم الأكاديمية وبجانبه أيقونة الإعدادات، ويتوسط الشاشة بطاقتان للدروس الحالية مع زر متابعة مفعّل، بينما يضم أسفل الشاشة شريط تنقل سفلي يحتوي على أربعة أزرار رئيسية.

---

### النصوص المستخرجة
أكاديمية القرآن، جدول الأسبوع، حفظ سورة الكهف، متابعة الحفظ، الرئيسية، التسميع، السجل، الملف الشخصي
```

### Example 2: Statistical Chart (Narrow Exception)

```markdown
### الوصف البصري
رسم بياني شريطي يعرض إحصائيات حضور الطلاب لحلقات القرآن الكريم خلال أربعة أشهر؛ تظهر الأعمدة متدرجة صعوداً من شهر محرم إلى شهر ربيع الآخر، مع تمييز نسبة الإتقان بلون أغمق داخل كل عمود.

- محرم: 45 طالباً
- صفر: 60 طالباً
- ربيع الأول: 75 طالباً
- ربيع الآخر: 90 طالباً

---

### النصوص المستخرجة
إحصائيات الحضور الفصلي، نسبة الإتقان، الشهور، محرم، صفر، ربيع الأول، ربيع الآخر، المجموع الكلي
```

### Example 3: Blurry or Degraded Image

```markdown
### الوصف البصري
الصورة مشوشة وضبابية في جانبها الأيمن السفلي؛ لقطة شاشة لنافذة إعدادات الحاسوب يظهر في نصفها العلوي الواضح عنوان خيارات الشبكة مع زر تبديل الاتصال اللاسلكي بحالة تشغيل، بينما تتعذر قراءة الخيارات المتقدمة في الأسفل لعدم وضوح المعالم.

---

### النصوص المستخرجة
Network & Internet, Wi-Fi, Connected, Properties
```
