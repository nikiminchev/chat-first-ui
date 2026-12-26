# المبادئ — Chat-first UI

اللغات: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

الإصدار 0.2.0 — 25 ديسمبر 2026. مرشَّح للنشر؛ كل مبدأ أدناه يحمل أصله وهو مفتوح للدحض المستقل.

## 1. الدردشة أولاً، لا الواجهة أولاً

إذا كان بإمكان الذكاء الاصطناعي تقديمه في المحادثة، فلا حاجة إلى أي واجهة أخرى. الواجهة الأساسية هي المحادثة؛ واجهة رسومية تُبنى فقط لما لا تستطيع المحادثة معالجته. اختبار البقاء: إذا أمكن بعد عام وصف المدخل الرئيسي بجملة واحدة بلغة طبيعية، نجا المبدأ.

## 2. شاشة واحدة، مهمة واحدة

يأتي المستخدم بحاجة؛ تجيب الواجهة بتدفق حاجة ← نتائج ← اختيار، لا بفهرس لكل شيء. لا تُعرض أبداً خيارات „على كل حال".

## 3. كشف تدريجي

المسار الأبسط هو الافتراضي والمرئي؛ وكل شيء آخر يُفتح فقط عند الطلب. الوظائف المتقدمة لا تبدأ الرحلة أبداً.

## 4. طبقات، لا تماثل

- طبقة المستخدم: اختيار بسيط.
- طبقة المُكامِل: واجهة برمجية وإعدادات.
- طبقة المُنفِّذ: مواصفة.

## 5. بيروقراطية الإضافة

كل ميزة جديدة يجب أن تجتاز اختبار „هل يكتشفها المستخدم دون تدريب؟" الميزات التي تتطلب تدريباً لا تدخل الشاشة الرئيسية.

## 6. تجربة المستخدم تنفيذ، لا معيار

كما في ARM: المواصفة تحدد ما يجب أن يستطيعه المستخدم؛ التنفيذات المتنافسة تقرر كيف يبدو. المنافسة هي الانتقاء الطبيعي لتجربة مستخدم جيدة. المخرج مفتوح دائماً.

## 7. وصول شامل (مع UII)

يُحمَل معاً مع [UII](https://github.com/nikiminchev/universal-interaction-interoperability): استقلال عن أنظمة التشغيل، البيئات الرسومية، الأجهزة، القدرات الحسية، الموقع الفيزيائي وبروتوكولات الاتصال. الشمول افتراضياً، لا بترتيب صريح.

## 8. قفل التطبيقات

يمكن قفل التطبيقات وفتحها. القاعدة إضافية تماماً: لا تلغي أي قاعدة أخرى في AI-OS أو Chat-first UI (بوابة التحقق، مرور طبقة القيم، بوابة الخروج ودلالة fail-closed كلها باقية؛ التطبيق المقفل ليس تطبيقاً معفياً).

الدلالة:

- القفل/الفتح يحدث افتراضياً في المحادثة (المبدأ 1)؛ عنصر تحكم رسومي يُبنى فقط إذا لم تستطع المحادثة معالجته.
- أمر في المحادثة بالقفل أو الفتح اقتراح كأي اقتراح آخر ويمر عبر بوابة التحقق في AI-OS.
- الغموض = رفض الإجراء (fail-closed)، كما في كل مكان في AI-OS.

أسئلة مفتوحة: شروط فتح القفل لكل تطبيق؛ تفاعل حالات القفل مع بوابة التحقق ومع الوضع المتدهور.

## 9. قفل أماكن العمل

إذا كانت للواجهة أماكن عمل (سياقات مهام دائمة)، يمكن قفل أماكن عمل محددة — فرادى أو عدة معاً. القاعدة إضافية تماماً: لا تلغي أي قاعدة أخرى في AI-OS أو Chat-first UI (بوابة التحقق، مرور طبقة القيم، بوابة الخروج ودلالة fail-closed كلها باقية؛ مكان العمل المقفل ليس مكاناً معفى).

الدلالة:

- **الغرض الأساسي: الحماية من التغيير.** مكان العمل المقفل يرفض التعديل؛ تُلتقط حالته في مخزن القطع الأثرية بسلسلة التجزئة في AI-OS، فالقفل تجميد قابل للتحقق، لا وعد.
- **الغرض الثانوي: الوصول الحصري.** مكان العمل المقفل قد يعني أيضاً مشغلاً واحداً في كل مرة؛ المعنيان قائمان، والحماية من التغيير هي الأساسية.
- **الوراثة تنساب إلى الأسفل فقط:** قفل تطبيق يقفل كل أماكن العمل فيه؛ قفل مكان عمل لا يقفل التطبيق (دلالة مقترحة افتراضياً، قابلة للدحض).
- القفل/الفتح يحدث افتراضياً في المحادثة (المبدأ 1)؛ عنصر تحكم رسومي يُبنى فقط إذا لم تستطع المحادثة معالجته.
- أمر في المحادثة اقتراح كأي اقتراح آخر ويمر عبر بوابة التحقق في AI-OS.
- الغموض = رفض الإجراء (fail-closed)، كما في كل مكان في AI-OS.
- ترتبط الأقفال بالقطع الأثرية لا بالبكسلات. العنصر البصري عرض، لا جوهر: يُقفل فقط ما له هوية وقابلية تحقق — قطعة أثرية في المخزن بسلسلة التجزئة. „اقفل هذا" في المحادثة تترجمه الواجهة إلى القطعة الأثرية المعروضة خلفه الآن؛ الحاجة مغطاة بقفل مكان العمل/القطعة الأثرية، ولا تُضاف قاعدة منفصلة للعناصر البصرية (وفق بيروقراطية الإضافة). إعدادات الواجهة التي يريد المستخدم حفظها تُلتقط أيضاً كقطعة أثرية وتدخل المخزن نفسه. هيكل الواجهة (الأزرار، اللوحات، التخطيط) تنفيذ لا معيار (المبدأ 6)، وليس أبداً هدفاً للقفل في المواصفة.

أسئلة مفتوحة: دقة القفل دون مكان العمل؛ شروط فتح القفل لكل مكان؛ تفاعل حالات قفل أماكن العمل مع بوابة التحقق ومع الوضع المتدهور.

## العلاقة مع AI-OS

Chat-first UI مشروع منفصل، يُطوَّر تحت نفس البنية والقواعد مثل [AI-OS](https://github.com/nikiminchev/AI-OS)، لكنه مستقل: مواصفة مفتوحة واحدة، تنفيذات متنافسة، المخرج مفتوح دائماً. لا شيء في هذا الوثيقة يلغي أي قاعدة من قواعد AI-OS.
