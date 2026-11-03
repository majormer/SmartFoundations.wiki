[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# التوافق واللعب الجماعي

صُمم Smart! للحفاظ على توافق ملفات الحفظ. يضع مباني Satisfactory عادية ويحتسب تكاليف المواد العادية.

## إصدار اللعبة المدعوم

يستهدف Smart! 35.1.0 **Satisfactory 1.2.4 / CL 502094 أو أحدث** و **SML 3.12.x**. قم بتحديث اللعبة ومحمّل التعديلات قبل التثبيت. إصدارات اللعبة الأقدم غير مدعومة.

يجب تحديث Smart Camera 2.0 و Smart! 35.1 كزوج متوافق عندما يكون كلاهما مثبتًا. يعمل الكاميرا أيضًا بشكل منفرد؛ لا تتطلب أدوات البناء في Smart الكاميرا. تنتمي تفضيلات الكاميرا ومظهر HUD إلى كل لاعب محلي، وليس لجميع اللاعبين على الخادم.

## سلامة ملفات الحفظ

إذا أزلت Smart!، يفترض أن تبقى المباني التي وضعها مباني Satisfactory عادية. تفقد أدوات التيسير في Smart!، لكن يفترض أن يظل المصنع قابلًا للتحميل.

## التعديلات الأخرى

يعمل Smart! على أفضل وجه مع:

- مباني اللعبة الأساسية.
- مباني التعديلات التي تتصرف كمباني Satisfactory العادية.
- سلوك الموضع والهولوغرام القياسي.

قد لا تتحجم بعض المباني المعدّلة أو غير المعتادة بصورة صحيحة حتى يدعمها Smart! صراحةً.

## اللعب الجماعي

يعمل Smart! في اللعب الجماعي على الخوادم المخصصة. تعمل كل ميزات Smart! — تحجيم الشبكة والتوصيل التلقائي (السيور والأنابيب والطاقة) ومخططات Smart والتمديد وترقية Smart واستعادة Smart وتفكيك Smart — عند اللعب كعميل، بتكاليف البناء العادية. كل ما يضعه Smart! مبنى قياسي من اللعبة تتم مزامنته بالكامل: يراه اللاعبون الآخرون ويمكنهم استخدامه وتفكيكه كما لو بنيته يدويًا.

- **الخوادم المخصصة:** يتم دعم كل من Windows و Linux.
- يتم تفعيل **حد الأمان لوضع المخططات** ضمن سلوك البناء افتراضيًا. بالنسبة لعميل متعدد اللاعبين عن بُعد، يمنع شبكة مخططات تُقدر بأكثر من 2,000 مبنى، مع احتساب الأصل وجميع النسخ. يمكنك تعطيل هذا الإعداد مباشرة لمحاولة وضع أكبر، مع زيادة خطر التجمد، وانقطاع الاتصال، والفشل. لا تزال فحوصات المواد، والوضع، وحمولة البناء العادية تنطبق. قم بالبناء في أقسام أصغر إذا تم رفض الوضع.
- **لمدراء الخوادم:** قم بتثبيت نفس إصدار Smart! على الخادم وعلى كل عميل. يحافظ مدير التعديلات على تطابقها عند التحديث.
- يعمل **Smart Camera** (التعديل المرافق) أيضًا في وضع متعدد اللاعبين.

دعم اللعب الجماعي أحدث من الفردي؛ لذا إذا اختلف سلوك شيء في جلسة جماعية عنه في الفردي فهذا خلل — أبلغ عنه على GitHub أو Discord، واذكر ما كنت تبنيه وهل كنت المستضيف أم عميلًا.

يؤثر مفتاح مساعدة الجلسة لكل لاعب في أدوات بنائه فقط. يبقي التمديد/الاستعادة عن بعد معاينة المستضيف وإعداداته منفصلة عن عملية العميل.

## بلاغات معروفة ما زالت قيد التحقيق

- أعطال متقطعة مرتبطة بالمطر/التفكيك ([#514](https://github.com/majormer/SmartFoundations/issues/514))؛ تحسنت الحماية لكن السبب الأساسي لم يُحل.
لا تجري صيانة عامة لملفات تباعد مباني الأطراف الأخرى. التباعد اليدوي المتوافق حل بديل، وليس وعدًا بدعم مجموعة مباني تعديل آخر كاملة.

عند الإبلاغ، أرفق إصدارات اللعبة وSmart! وSML، وهل أنت مستضيف أم عميل، والتخطيط والإعدادات، والتعديلات الأخرى المثبتة، وملف حفظ أو مخططًا يعيد السلوك إن توفر.

## مصمم المخططات

تحتفظ المواضع الأساسية المدعومة بملكيتها للمصمم فتُلتقط عند حفظ المخطط. لا يزيل Smart قيود المصمم الأساسية: المبنى غير الصالح فيه في اللعبة الأساسية لا يصبح صالحًا عبر Smart. راجع [المباني المدعومة](ar-Supported-Buildings) لخطوات العمل المعنية.

---

_آخر تحديث: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[الرئيسية](ar-Home) · [البدء السريع](ar-Quick-Start) · [الفيديوهات والشروحات](ar-Videos-and-Tutorials) · [عناصر التحكم](ar-Controls) · [وحدة التحكم وSteam Deck](ar-Controller-and-Steam-Deck) · [لوحة Smart وHUD](ar-Smart-Panel-and-HUD) · [الأسئلة الشائعة](ar-FAQ) · [معرض الميزات](ar-Feature-Gallery) · [معرض المباني](ar-Buildable-Gallery)

**الميزات**

[مساعدة Smart](ar-Smart-Assistance) · [تحجيم الشبكة](ar-Grid-Scaling) · [التحويلات](ar-Transforms) · [التوصيل التلقائي](ar-Auto-Connect) · [التوصيل التلقائي بمساعدة رافعات السير](ar-Lift-Assisted-Auto-Connect) · [شبكات رافعات السير الناقل](ar-Conveyor-Lift-Grids) · [مستخرجات المياه](ar-Water-Extractors) · [المخططات](ar-Blueprints) · [التمديد](ar-Extend) · [المشي باستخدام Smart](ar-Smart-Walking) · [استعادة Smart](ar-Smart-Restore) · [ترقية Smart](ar-Smart-Upgrade) · [تفكيك Smart](ar-Smart-Dismantle) · [Smart Camera](ar-Smart-Camera) · [دمج الكاميرا لمؤلفي التعديلات](ar-Smart-Camera-Integration)

**المراجع**

[المصطلحات](ar-Glossary) · [المباني المدعومة](ar-Supported-Buildings) · [مرجع الإعدادات](ar-Settings-Reference) · [التوافق واللعب الجماعي](ar-Compatibility-and-Multiplayer) · [الأسئلة الشائعة](ar-FAQ) · [التاريخ والشكر](ar-History-and-Credits) · [دعم التطوير](ar-Support-Development) · [استكشاف المشكلات](ar-Troubleshooting) · [قائمة لقطات الشاشة](ar-Screenshot-Checklist)
