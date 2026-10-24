[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> تعرض لقطات الشاشة المشتركة الواجهة باللغة الإنجليزية.

# التوصيل التلقائي بمساعدة رافعات السير

استخدم رافعات السير عندما يكون الفاصل أو المجمع أعلى اتصال الآلة أو أسفله. يستطيع Smart معالجة فرق الارتفاع برافعة وإبقاء سير اتصال الآلة أفقيًا.

| خيار اتصال المصنع | النتيجة |
|---|---|
| **السيور فقط** | توجيه سيور عادي؛ الافتراضي |
| **رافعة السير عند الموزع** | رافعة بجانب الفاصل/المجمع وسير أفقي للآلة |
| **رافعة السير عند المبنى** | رافعة بجانب المبنى وسير أفقي من الموزع |

## مثال: خط مداخل مصانع

1. ضع صف المصانع واختر فاصلًا متوافقًا.
2. افتح **K → التحجيم** وفعّل التوصيل التلقائي للسيور.
3. ضمن **اتصال المصنع** اختر موقع الرافعة.
4. استخدم أعداد الشبكة والتباعد والتداخل وتحجيم Z لترتيب الموزعات بارتفاعات ومسافات المداخل المطلوبة.
5. افحص كل رافعة وسير أفقي وسهم تدفق وتقدير المواد كاملًا قبل البناء.

تنطبق الخيارات نفسها على تخطيطات المجمعات/المخارج المتوافقة. تبقى قواعد اختيار المنافذ الحالية هي التي تحدد المنافذ المؤهلة؛ فاختيار موضع الرافعة لا يطلب الاتصال بكل منفذ آلة قريب.

تستغني نقاط الالتحام المباشر الأساسية المتطابقة عن السير غير الضروري وتكلفته. وإلا تدفع ثمن السيور والرافعات الجديدة. تبقى متطلبات الفتح وقواعد التثبيت وحدود الشكل الأساسية والموارد المتاحة سارية. المسار الذي لا يمكن بناؤه بأمان لا يسمح بتجاوز القواعد.

توجد الافتراضيات العامة ضمن التوصيل التلقائي للسيور؛ وخيارات اتصال البناء الحالي فورية في اللوحة. انظر [التوصيل التلقائي](ar-Auto-Connect) و[مرجع الإعدادات](ar-Settings-Reference) و[شبكات رافعات السير الناقل](ar-Conveyor-Lift-Grids).

## التحكم والاستجابة

اختيار موقع الرافعة خيار في اللوحة أو إعدادات التعديل، وليس وضع عجلة. استخدم **K → التحجيم → اتصال المصنع** للمعاينة الحالية، أو التوصيل التلقائي للسيور في إعدادات التعديل للافتراضي. رتّب شبكة الموزعات عبر اللوحة أو عناصر [التحجيم](ar-Grid-Scaling) و[التحويل](ar-Transforms) بالعجلة/لوحة الأرقام. يفتح `U` إعدادات الاتصال للموزعات المتوافقة.

يعرض HUD قيم الشبكة والتحويل؛ ويجب أن تُظهر معاينة العالم السيور والرافعات وأسهم التدفق المقترحة. تظهر التكلفة الكاملة قبل البناء. لا تستنتج صلاحية مسار رافعة من معاينات فواصل عائمة وحدها.

## مقارنة مواضع روافع السيور

تعرض هاتان اللقطتان الجانبيتان المتطابقتان آلتي التصنيع نفسيهما وشبكة الموزعات المرتفعة. الأجزاء السماوية هي التوصيلات المقترحة؛ أما الآلات فمبنية بالفعل.

![رافعة السير عند المبنى: روافع عمودية بجانب مداخل آلات التصنيع، مع سيور أفقية من الموزعات المرتفعة.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**رافعة السير عند المبنى:** تقع الروافع بجانب مداخل آلات التصنيع. تمتد السيور الأفقية من الموزعات المرتفعة إلى قمم الروافع.

![رافعة السير عند الموزع: روافع عمودية أسفل الموزعات، مع سيور أفقية أخفض نحو مداخل آلات التصنيع.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**رافعة السير عند الموزع:** تقع الروافع أسفل الموزعات. تمتد توصيلات الآلات الأفقية عند ارتفاع المداخل الأخفض. هذه معاينات غير مبنية؛ تحقق من إجمالي المواد المطلوبة قبل البناء.


---

_آخر تحديث: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (مسودة الإصدار)_

---

<!-- localized-navigation -->

**Smart!**

[الرئيسية](ar-Home) · [البدء السريع](ar-Quick-Start) · [الفيديوهات والشروحات](ar-Videos-and-Tutorials) · [عناصر التحكم](ar-Controls) · [وحدة التحكم وSteam Deck](ar-Controller-and-Steam-Deck) · [لوحة Smart وHUD](ar-Smart-Panel-and-HUD) · [الأسئلة الشائعة](ar-FAQ) · [معرض الميزات](ar-Feature-Gallery) · [معرض المباني](ar-Buildable-Gallery)

**الميزات**

[مساعدة Smart](ar-Smart-Assistance) · [تحجيم الشبكة](ar-Grid-Scaling) · [التحويلات](ar-Transforms) · [التوصيل التلقائي](ar-Auto-Connect) · [التوصيل التلقائي بمساعدة رافعات السير](ar-Lift-Assisted-Auto-Connect) · [شبكات رافعات السير الناقل](ar-Conveyor-Lift-Grids) · [مستخرجات المياه](ar-Water-Extractors) · [المخططات](ar-Blueprints) · [التمديد](ar-Extend) · [المشي باستخدام Smart](ar-Smart-Walking) · [استعادة Smart](ar-Smart-Restore) · [ترقية Smart](ar-Smart-Upgrade) · [تفكيك Smart](ar-Smart-Dismantle) · [Smart Camera](ar-Smart-Camera) · [دمج الكاميرا لمؤلفي التعديلات](ar-Smart-Camera-Integration)

**المراجع**

[المصطلحات](ar-Glossary) · [المباني المدعومة](ar-Supported-Buildings) · [مرجع الإعدادات](ar-Settings-Reference) · [التوافق واللعب الجماعي](ar-Compatibility-and-Multiplayer) · [الأسئلة الشائعة](ar-FAQ) · [التاريخ والشكر](ar-History-and-Credits) · [دعم التطوير](ar-Support-Development) · [استكشاف المشكلات](ar-Troubleshooting) · [قائمة لقطات الشاشة](ar-Screenshot-Checklist)
