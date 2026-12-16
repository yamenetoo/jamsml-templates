# JAMSML manuscript templates · قوالب المقالات · قالب مقالات

| Language · اللغة · زبان | Word | LaTeX source | PDF preview |
|---|---|---|---|
| English | [docx](word/jamsml-template.docx) | [tex](latex/jamsml-template.tex) | [PDF](latex/jamsml-template.pdf) |
| العربية | [docx](word/jamsml-template-ar.docx) | [tex](latex/jamsml-template-ar.tex) | [PDF](latex/jamsml-template-ar.pdf) |
| فارسی | [docx](word/jamsml-template-fa.docx) | [tex](latex/jamsml-template-fa.tex) | [PDF](latex/jamsml-template-fa.pdf) |

LaTeX sources for all three languages: [`jamsml-latex-template.zip`](jamsml-latex-template.zip) · Logo: [`logo/`](logo/)

## English
Author templates for the **Journal of Applied Mathematics, Statistics and Machine Learning**, in the two-column IEEE journal layout.
Compile the English LaTeX file with pdfLaTeX (plus BibTeX) and the Arabic and Persian files with **LuaLaTeX** (Amiri font, included in TeX Live and Overleaf).
This journal is not affiliated with or endorsed by IEEE.

### Build the English template locally

Download the complete source archive or clone the repository. Keep the bibliography and logo files alongside the template.

```bash
cd latex
pdflatex jamsml-template.tex
bibtex jamsml-template
pdflatex jamsml-template.tex
pdflatex jamsml-template.tex
```

For Arabic and Persian, select LuaLaTeX and the corresponding source file. Replace sample author details, manuscript dates, references and results with your own information. The templates do not imply journal indexing or acceptance.

## العربية
<div dir="rtl">

قوالب المؤلفين في **مجلة الرياضيات التطبيقية والإحصاء وتعلم الآلة** بتنسيق مجلات IEEE ذي العمودين.
يُترجم ملف LaTeX العربي باستخدام **LuaLaTeX**. المجلة غير تابعة لمنظمة IEEE.

</div>

## فارسی
<div dir="rtl">

قالب‌های نویسندگان **مجله ریاضیات کاربردی، آمار و یادگیری ماشین** با صفحه‌آرایی دوستونی مجلات IEEE.
فایل LaTeX فارسی را با **LuaLaTeX** کامپایل کنید. این نشریه وابسته به IEEE نیست.

</div>

## Feedback on the templates

If these Word or LaTeX templates are useful, star this repository to bookmark the resources. Report compilation or formatting issues through [GitHub Issues](https://github.com/yamenetoo/jamsml-templates/issues), including the template language, compiler and a minimal example.
