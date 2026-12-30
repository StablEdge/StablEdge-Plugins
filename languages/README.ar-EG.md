# أمثلة إضافات StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <b>العربية</b> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge): أمثلة عامة وقوالب بداية للإضافات، بالإضافة إلى ملف Skill (plugin-creator) المستخدم في StablEdge لكتابة الإضافات. يمكنك تعديلها وبناء إضافاتك الخاصة منها. الترخيص: Apache-2.0.

## ما الموجود هنا

| المجلد | المحتوى |
|---|---|
| `skills/plugin-creator/` | ملف Skill لإنشاء الإضافات: `SKILL.md` و14 كتيبًا تشرح البيان والنوافذ وWorker والتخزين والشبكة وتكامل Agent والتجميع واستكشاف الأخطاء |
| `templates/` | ثلاثة قوالب بداية: لوحة مساحة العمل، نافذة مستقلة، Worker في الخلفية |
| `examples/` | ثمانية أمثلة صغيرة، كل واحد يعرض قدرة أو قدرتين فقط |
| `plugins/` | ثلاثة إضافات رسمية كاملة |
| `sdk/` | أنواع الواجهات (TypeScript) للـ APIs التي يمكن لصفحات الإضافات وWorker استدعاؤها |
| `protocol/` | مخططات البيان وسجلات البروتوكول؛ تتبع الإضافات الجديدة `protocol/v3/manifest.schema.json` |

**الأمثلة**

| المثال | ما يعرضه |
|---|---|
| `workspace-example` | أصغر لوحة لمساحة العمل، مع Skill يتيح لـ Agent قراءتها وتعديلها |
| `idea-board` | ملاحظات الأفكار: لوحة مساحة العمل + Agent Skill |
| `task-board` | لوحة المهام: لوحة مساحة العمل + Agent Skill |
| `worker-ocr` | إضافة بها Worker خاص يستدعي خدمة OCR، مع بديل بسيط مدمج في الإضافة عند غياب الخدمة |
| `global-ocr-worker` | خدمة Worker عامة (Python) مشتركة بين عدة إضافات |
| `window-demo` | نوافذ الإضافة، والنوافذ العائمة، والصفحات من المستوى الأول، وأشرطة المعلومات، وتعريفات المحرر |
| `float-agent-demo` | استدعاء Agent من نافذة عائمة، واستقبال الأحداث المتدفقة، وعرض الرصيد والاستخدام |
| `starter-cards-demo` | بطاقات مثال في صفحة المحادثة الجديدة وشرائح المحادثة |

**الإضافات الكاملة**

| الإضافة | الوصف |
|---|---|
| `perf-monitor` | أداة في الشريط العلوي تعرض استخدام CPU والذاكرة وGPU محليًا في الوقت الفعلي |
| `obsidian-notes` | مكتبة ملاحظات Markdown محلية مع Worker؛ يستطيع Agent قراءة الملاحظات وكتابتها |
| `desk-pet` | رفيق سطح المكتب: شخصية في نافذة عائمة ترمش وتغفو، ويمكنها سؤال Agent نيابة عنك |

## طريقة الاستخدام

- **اطلب من Agent الكتابة**: ملف plugin-creator مدمج بالفعل في StablEdge. يكفي أن تقول في المحادثة ما الإضافة التي تريدها. بعد أن يكتبها Agent، يحزمها بـ `plugin_pack` في ملف `.seplugin`؛ انقر نقرًا مزدوجًا على حزمة التثبيت، ثم اختر «تثبيت وتفعيل» في صفحة التأكيد.
- **عدّل انطلاقًا من مثال**: سلّم مجلد المثال إلى Agent واطلب منه إجراء التعديلات وحزمه بـ `plugin_pack`. يعيد `plugin_pack` حساب الهاشات وفق الملفات الفعلية ويوقّع بتوقيع المنشئ المحلي لديك. تحتوي بعض بيانات الأمثلة على حقلي `publisher_key_id` و`signature` القديمين، وسيتم استبدالهما عند الحزم، فلا حاجة لكتابتهما عند إنشاء إضافة جديدة.
- **اقرأ Skill بشكل منفصل**: `skills/plugin-creator/` هو نفس النسخة المدمجة في StablEdge. المسارات `plugin/sdk/…` و`plugin/protocol/…` المذكورة في الكتيبات تقابل `sdk/` و`protocol/` في جذر هذا المستودع؛ أما المستندات تحت `docs/` فهي في [مستودع StablEdge الرئيسي](https://github.com/StablEdge/StablEdge).
- **الاختبارات**: `plugins/*/tests/` مكتوبة باستخدام vitest وjsdom.

محتوى هذا المستودع مأخوذ من الشيفرة المصدرية لـ StablEdge Me 0.4.6 ويُحدَّث مع إصدارات StablEdge الجديدة.

## الترخيص

[Apache-2.0](../LICENSE). تُرخَّص هذه الملفات في مستودع StablEdge الرئيسي بموجب FSL-1.1-ALv2؛ أما النسخ في هذا المستودع فتُرخَّص بموجب Apache-2.0. تحتفظ ملفات الطرف الثالث بتراخيصها الخاصة؛ انظر القائمة في [NOTICE](../NOTICE).

«StablEdge» و«StablEdge Me» و«稳定岛» وشعارات StablEdge علامات تجارية ولا يغطيها ترخيص Apache-2.0. يمكنك كتابة أن إضافتك «من أجل StablEdge»، لكن لا تصفها بأنها إضافة رسمية.

## المساهمة

نرحب بـ Issue وPull Request، كما نرحب بمشاركة الإضافات التي تنشئها. المساهمات المرسلة تُرخَّص بموجب Apache-2.0.
