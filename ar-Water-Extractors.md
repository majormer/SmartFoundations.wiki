[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> تعرض لقطات الشاشة المشتركة الواجهة باللغة الإنجليزية.

# مستخرجات المياه

تدعم مستخرجات المياه شبكات Smart الأفقية والتمديد والاستعادة. يجب أن تبقى وجهاتها مواضع مياه صالحة.

## تحجيم صف أو تمديده

حدد مستخرج مياه واستخدم أعداد شبكة X/Y وتباعدها لتخطيط أفقي. للتمديد احمل المستخرج المطابق وصوّب إلى آخر موجود، ثم افحص النسخة واتصالات الأنابيب المدعومة قبل البناء. انظر [التمديد](ar-Extend) للاتجاه وعناصر الوحدة الملتقطة.

تستخدم كل نسخة اختبارات العمق والتضاريس نفسها المطبقة في تحجيم Smart. صلاحية المستخرج الأول لا تجعل بقية المواضع صالحة. نقل الصف إلى مياه ضحلة أو تضاريس قد يبطله.

![معاينة Smart أفقية لمستخرجي مياه بجانب عناصر التحجيم، مع تعطيل التكرار العمودي.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

تكرر هذه المعاينة **2×1×1** مستخرجي مياه أفقيًا داخل مياه فعلية. اجتاز الموضعان التحقق؛ وعُطّل **Z للشبكة** و**تباعد Z**. المعاينات الزرقاء غير مبنية، ولا يظهر أي مجمع أنابيب. تسلسل الطاقة مفعّل في هذا المثال.

## توصيل المخارج

بعد وضع شبكة المستخرجات الأفقية، حاذِ صفًا مطابقًا من وصلات خط الأنابيب مع مخارجها. مع تفعيل التوصيل التلقائي للأنابيب، افحص الفروع القصيرة وخط الأنابيب المشترك قبل البناء. أبقِ المسار بأكمله بعيدًا عن الشاطئ والصخور. تسري قواعد الوضع وتكاليف المواد المعتادة.

![مستخرجا مياه مكرران أفقيًا، مع فروع قصيرة من التوصيل التلقائي تصب في خط أنابيب مشترك.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

مستخرجا مياه مكرران أفقيًا، مع فروع قصيرة من التوصيل التلقائي تصب في خط أنابيب مشترك.

يوضح هذا المثال الترتيب المتصل. وفّر الطاقة لتشغيل المستخرجات.

## اختيار عناصر التحكم

للشبكة الأفقية افتح **K → التحجيم** وأدخل **شبكة X/Y** و**تباعد X/Y**، أو استخدم [عناصر التحجيم بالعجلة ولوحة الأرقام](ar-Controls). يعرض HUD الشبكة والتباعد النشط بينما توضح المعاينة موضع كل مستخرج. لا تتيح عناصر الشبكة العمودية طبقة مياه أخرى.

للتمديد، صوّب إلى مستخرج موجود متوافق مع تجهيز الوصفة المطابقة، ثم اضبط الصف الملتقط باللوحة أو عناصر العالم. للوحدة المحفوظة، استخدم الاستعادة أدناه. في كل حالة افحص كل موضع وتوجيه أنابيبه قبل إطلاق مسدس البناء.

## استعادة ترتيب محفوظ

التقط تخطيط التمديد المدعوم كوحدة، ثم استخدم **K → استعادة → الوحدات → تحميل الوحدة** لمعاينته مجددًا. أعد فحص كل موضع والتكلفة الكاملة؛ لا تزال الاستعادة تتحقق من مواضع المياه.

تبقى مستخرجات المياه أفقية: تُستثنى الشبكات العمودية وطبقات التمديد/الاستعادة العمودية. لا تكتسب مستخرجات الموارد الأخرى تحجيم وضع حر من هذا الدعم. يمكن للحفارات بدلًا من ذلك استخدام [ترقية Smart](ar-Smart-Upgrade) على عقد مواردها الأصلية.

---

_آخر تحديث: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (مسودة الإصدار)_

---

<!-- localized-navigation -->

**Smart!**

[الرئيسية](ar-Home) · [البدء السريع](ar-Quick-Start) · [الفيديوهات والشروحات](ar-Videos-and-Tutorials) · [عناصر التحكم](ar-Controls) · [وحدة التحكم وSteam Deck](ar-Controller-and-Steam-Deck) · [لوحة Smart وHUD](ar-Smart-Panel-and-HUD) · [الأسئلة الشائعة](ar-FAQ) · [معرض الميزات](ar-Feature-Gallery) · [معرض المباني](ar-Buildable-Gallery)

**الميزات**

[مساعدة Smart](ar-Smart-Assistance) · [تحجيم الشبكة](ar-Grid-Scaling) · [التحويلات](ar-Transforms) · [التوصيل التلقائي](ar-Auto-Connect) · [التوصيل التلقائي بمساعدة رافعات السير](ar-Lift-Assisted-Auto-Connect) · [شبكات رافعات السير الناقل](ar-Conveyor-Lift-Grids) · [مستخرجات المياه](ar-Water-Extractors) · [المخططات](ar-Blueprints) · [التمديد](ar-Extend) · [المشي باستخدام Smart](ar-Smart-Walking) · [استعادة Smart](ar-Smart-Restore) · [ترقية Smart](ar-Smart-Upgrade) · [تفكيك Smart](ar-Smart-Dismantle) · [Smart Camera](ar-Smart-Camera) · [دمج الكاميرا لمؤلفي التعديلات](ar-Smart-Camera-Integration)

**المراجع**

[المصطلحات](ar-Glossary) · [المباني المدعومة](ar-Supported-Buildings) · [مرجع الإعدادات](ar-Settings-Reference) · [التوافق واللعب الجماعي](ar-Compatibility-and-Multiplayer) · [الأسئلة الشائعة](ar-FAQ) · [التاريخ والشكر](ar-History-and-Credits) · [دعم التطوير](ar-Support-Development) · [استكشاف المشكلات](ar-Troubleshooting) · [قائمة لقطات الشاشة](ar-Screenshot-Checklist)
