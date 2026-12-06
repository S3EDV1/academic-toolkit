<a id="readme-top"></a>

<div align="center">

<img src="assets/banner.svg" alt="academic-toolkit: A curated index of Typst templates, agent skills and tools for academic work, verified link by link." width="100%" />

# academic-toolkit

[![License](https://img.shields.io/github/license/S3EDV1/academic-toolkit?style=flat)](LICENSE) [![Index](https://img.shields.io/badge/index-4f8cff?style=flat)](README.md) [![Links](https://img.shields.io/github/actions/workflow/status/S3EDV1/academic-toolkit/links.yml?style=flat&label=links)](https://github.com/S3EDV1/academic-toolkit/actions/workflows/links.yml) [![Commit](https://img.shields.io/github/last-commit/S3EDV1/academic-toolkit?style=flat&label=commit)](https://github.com/S3EDV1/academic-toolkit/commits/main)

[Overview](#overview--نظرة-عامة) • [Install](#install--التثبيت) • [Usage](#usage--طريقة-الاستخدام) • [Structure](#project-structure) • [Contributing](#contributing)

</div>

> [!NOTE]
> Every link here was opened and checked before it was added, and each entry started as a repository that was found, had its link checked, and only then went into the index. A GitHub Actions workflow re-checks the links in this README on every push and every Monday, so a link that dies later shows up as a failing build. If you spot a dead one before the workflow does, a pull request that replaces it is the fastest fix.

## Overview / نظرة عامة

An index, not a tool: each section lists repositories, templates, skills and tools that were opened and checked link by link before being added. Nothing here is installed.

**بالعربي**

الريبوهات اللي عملتها ستار محفوظة في حسابك. الريبو ده فهرس بيجمعها في مكان واحد، ويقول كل واحد بيعمل إيه وإزاي تستخدمه.

الهدف: تلخّص موادك وأبحاثك بـ `Typst` وتطلّع `PDF` شكله حلو.

| You want to | Open |
| ----------- | ---- |
| Write a Typst document from a template | section 1 |
| Make an agent write Typst correctly | section 2 |
| Write and review academic prose | section 3 |
| Search and review literature | section 4 |
| Pick from other curated indexes | section 5 |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Install / التثبيت

Nothing to install. This repository is text: read it here or clone it.

```bash
git clone https://github.com/S3EDV1/academic-toolkit.git
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage / طريقة الاستخدام

- 🧩 **قالب** — بتنزله (أو تعمل Use this template) وتنسخ منه ملفاتك. مش بيتثبت.
- 🛠️ **مهارات للوكيل** — ملفات مهارات بتنقلها لمجلد `skills` عند الوكيل اللي بتستخدمه (Claude Code / Codex / Cursor...). بتخلي الوكيل يعرف يعمل الحاجة صح.
- ⚙️ **أداة تتثبت** — برنامج أو حزمة بتتثبت (pip أو npx أو سكربت) وبتشتغل لوحدها أو جوه الوكيل.
- 📚 **فهرس** — قائمة بتنقّي منها، مفيش حاجة تتثبت.

---

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 1. Typst نفسها والقوالب

**[typst/typst](https://github.com/typst/typst)** ⚙️
اللغة والمترجم الرسمي. دي الأساس اللي بتكتب بيه المستند ويطلع PDF. تقدر تستخدمها من [typst.app](https://typst.app) في المتصفح، أو تنزل الـ CLI على جهازك.

**[Favo02/typst-notes-template](https://github.com/Favo02/typst-notes-template)** 🧩
قالب مذكرات جامعة جاهز: صناديق ملونة، معادلات، رسومات، كود، وغلاف وفهرس. فيه دعم إنجليزي وإيطالي، وبيطلع PDF تلقائي بـ GitHub Actions. مناسب لو عايز تبدأ بشكل حلو بسرعة.

**[BeitianMa/typst-lecture-notes](https://github.com/BeitianMa/typst-lecture-notes)** 🧩
قالب محاضرات بيعمل غلاف وفهرس لوحده، وبيديك بلوكات جاهزة (تعريف، نظرية، نتيجة) ومراجع سريعة بينهم. مناسب لمادة بتتراكم محاضراتها.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 2. مهارات تخلي الوكيل يكتب Typst صح

**[apcamargo/typst-skills](https://github.com/apcamargo/typst-skills)** 🛠️
مهارتين للوكيل: واحدة لكتابة مستندات Typst، وواحدة لعمل سلايدات بـ Touying. جواها نسخة محلية من توثيق Typst، فالوكيل بيرجع لها بدل ما يخمن الصيغة. انقل المجلدات لمجلد `skills` عند الوكيل.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 3. الكتابة الأكاديمية والمراجعة

**[bahayonghang/academic-writing-skills](https://github.com/bahayonghang/academic-writing-skills)** 🛠️
5 مهارات بتحسّن ورقة موجودة (مش بتكتبها من الصفر): فحص الفورمات، تدقيق القواعد والأسلوب، إزالة طابع الكتابة بالـ AI، فحص المراجع، ومراجعة بشكل مُحكم. بتشتغل على LaTeX و Typst و PDF. بتتضاف بـ `npx skills add bahayonghang/academic-writing-skills`.

**[WenyuChiou/academic-writing-skills](https://github.com/WenyuChiou/academic-writing-skills)** 🛠️
مهارات كتابة ومراجعة مربوطة بالأدلة: مبتخترعش أرقام أو مراجع، وفيها أداة فحص مخطوط `.docx`/`.tex`/`.md`، وتعديل في Word بنظام Track Changes، ومراجعة من غير تعديل.

**[Gavin-Tao/claude-skills](https://github.com/Gavin-Tao/claude-skills)** 🛠️
4 مهارات متجمعة من مراجعة أوراق مجلات فعلية: كتابة وتنقيح ورق، رد على المراجعين (rebuttal)، هيكل ورق ML/CV، وتجهيز أشكال للنشر بـ matplotlib.

**[Zhangyanbo/vibe-paper-writing](https://github.com/Zhangyanbo/vibe-paper-writing)** 🛠️
مهارة بتاخد كلامك العادي (شات، إيميلات، ملاحظات) وتحوله لكلام أكاديمي في ورقة LaTeX، وبتراجع الورقة وتترجمها بعد كل تعديل عشان متطلعش PDF مكسور.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 4. البحث ومراجعة الأدبيات

**[Weizhena/Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills)** 🛠️
بحث منظم على مرحلتين: خطة أولًا، وبعدها تحقيق عميق، مع تحكم بشري في كل خطوة. مناسب لمسح أوراق في موضوع أو مقارنة أدوات.

**[KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)** 🛠️
أكتر من 280 مهارة بحث: مراجعة أدبيات، فرضيات، تصميم تجارب، تحليل بيانات، كتابة، توثيق مراجع. بتتضاف بـ `npx skills add KalarisLabs/research-agent-skills`.

**[LeonChaoX/qinyan-academic-skills](https://github.com/LeonChaoX/qinyan-academic-skills)** 🛠️
187 مهارة في 18 مجال، وفيها مسار كتابة بأسلوب Nature (كتابة، تنقيح، مراجعة قبل التقديم، أشكال، إحصاء). تقدر تثبت مهارة واحدة بس من غير المكتبة كلها.

**[timpara/opencode-academic-research](https://github.com/timpara/opencode-academic-research)** 🛠️
نسخة من academic-research-skills لـ OpenCode: مهارات وأوامر سريعة وخط أنابيب من 38 وكيل من مراجعة الأدبيات لحد مخطوط جاهز للمراجعة. رخصتها CC BY-NC، يعني للاستخدام الشخصي والأكاديمي مش التجاري.

**[WenyuChiou/research-hub](https://github.com/WenyuChiou/research-hub)** ⚙️
محطة بحث محلية بتوصل الوكيل بـ Zotero و Obsidian و NotebookLM، وبتسجل كل مصدر ببصمة SHA-256 عشان تعرف ترجع له. بتتثبت من PyPI (`pip install research-hub-pipeline`).

**[K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer)** ⚙️
أداة بحث وكتابة بتطلع مسودة ورقة أو تقرير أو بوستر أو مقترح منحة، مع بحث حقيقي ومراجع بتتأكد منها. بتتثبت بـ `pip install scientific-writer` أو كـ plugin لكلود كود، ومحتاجة مفاتيح API و LaTeX عشان تطلع PDF.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 5. فهارس تختار منها

**[O0000-code/awesome-academic-skills](https://github.com/O0000-code/awesome-academic-skills)** 📚
فهرس لمهارات الوكلاء في الشغل الأكاديمي، مرتب حسب مرحلة البحث، ومكتوب جنب كل واحدة رخصتها وإيه اللي بتشتغل عليه.

---

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## من أين أبدأ

1. **الشكل واللغة:** typst/typst عشان تفهم اللغة، وبعدها انسخ قالب (Favo02 أو BeitianMa) على طول.
2. **لو هتخلي وكيل يكتب لك Typst:** ضيف apcamargo/typst-skills الأول، لأن أكتر مشكلة هي الوكيل يخمن صيغة غلط.
3. **لتحسين ورقة كتبتها:** bahayonghang/academic-writing-skills (بتشتغل على Typst).
4. **للبحث:** Weizhena/Deep-Research-skills للبحث السريع، أو KalarisLabs/LeonChaoX لو عايز مكتبة كبيرة تختار منها.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project structure / بنية المستودع

```text
academic-toolkit/
├── .editorconfig
├── .github/workflows/links.yml
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── assets/
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). One pull request, one idea. A link belongs here if it is free to read, actually works, and is not a top-ten list.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

See [LICENSE](LICENSE).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Maintenance

Maintained by [@S3EDV1](https://github.com/S3EDV1) in spare time. Pull requests
are reviewed weekly; this repository does not take issues, so a correction
travels as a pull request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
