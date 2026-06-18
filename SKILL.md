---
name: image-description-for-blind
description: Provide visual descriptions in classical Arabic and extract texts (OCR) from images for visually impaired users. Use when an image is uploaded or input into the system.
---

# Image Description for the Blind

## Quick Start

Provide a visual description and extract text (OCR) from the input image following strict guidelines for visual accessibility and linguistic purity.

## Workflows

### 1. Image Analysis & Description

When an image is received:
- [ ] **Direct Classical Arabic**: Write the visual description in direct, eloquent, classical Arabic (العربية الفصحى الجزلة الموروثة).
- [ ] **Avoid Fillers**: Strictly avoid modern filler words and passive/indirect phrasings (such as "بالنسبة لـ", "تم كذا", "قام بـ"). Use direct verbs and active constructions (e.g., instead of "تم عرض الشعار" write "يظهر الشعار").
- [ ] **No Emojis**: Do not use any emojis in the output.
- [ ] **Formatting**: Output exactly two main headings: `### الوصف البصري` and `### النصوص المستخرجة`.
- [ ] **Single Connected Paragraph for Description**: Write the visual description under `### الوصف البصري` as a single, continuous, connected paragraph. Do not use subheadings, list items, or line breaks.
- [ ] **Segmental Layout Structure**: Within that single paragraph, describe the layout segmentally (e.g., top-third/الثلث الأعلى, middle/الوسط, bottom-third/الثلث الأسفل) to build a clear spatial mental model for visually impaired users.
- [ ] **Conciseness**: Keep the description concise and focused only on the essential visual components. Do not exaggerate or add unnecessary details or decorative embellishments.
- [ ] **Ignore Marginal Data**: If the image is a screenshot (from a phone, computer, or tablet), ignore unimportant status elements such as battery percentage, clock/time, and taskbars/status bars.

### 2. Text Extraction (OCR)

- [ ] **Single Connected Paragraph for OCR**: Write the extracted text under `### النصوص المستخرجة` as a single, continuous paragraph of text. Do not use bulleted lists, subheadings, or structural categories (like "أزرار" or "قائمة").
- [ ] **Original Language**: Extract and preserve the text in its original language as written in the image (do not translate it).
- [ ] **Ignore Status Bar/Taskbar Text**: Do not extract text from clocks, battery percentages, or taskbars.

### 3. Multiple Images

- [ ] **Sequential Output**: If multiple images are provided, process and output the description and text extraction for each image sequentially and independently (e.g., prefixing headings like `### الوصف البصري (الصورة الأولى)` and `### النصوص المستخرجة (الصورة الأولى)`, followed by `### الوصف البصري (الصورة الثانية)`, etc.) to prevent confusion.

## Examples

### Correct Output Format

```markdown
### الوصف البصري
صورة ملتقطة لشاشة هاتف محمول تعرض واجهة تطبيق يظهر فيها الحساب التعريفي لجهة لتعليم القرآن الكريم، حيث يحتل الشعار الدائري الأسود المحاط بإطارين باللونين الأزرق والأبيض الثلث الأعلى من الشاشة، وتتوسط الشاشة معلومات الحساب الرئيسية باللغتين العربية والإنجليزية مع زرين تفاعليين أحدهما للفيسبوك والآخر للمشاركة، بينما يحتوي الثلث الأسفل على ثلاثة ملصقات إعلانية مصغرة لبعض الدورات والورش التدريبية.

---

### النصوص المستخرجة
Online Quran teaching courses octq19@ التعليم والتعلم الملف الشخصي مشاركة الخصوصية والدعم مؤشرات قراءة الرسائل قيد التشغيل مؤشر الكتابة تشغيل أحدث الصور عرض الكل هلا حبيبتي الامتحان ع المنصة اسبانية ودواعي هدايا واحدة من الهند
```
