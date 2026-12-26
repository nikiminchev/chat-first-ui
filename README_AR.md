# Chat-first UI — v0.1.0

25 ديسمبر 2026 | مجموعة الوثائق التأسيسية | © الاتحاد الأوروبي (2026)

**Chat-first UI** هو مشروع واجهة المستخدم لنظام [AI-OS](https://github.com/nikiminchev/AI-OS) — مشروع منفصل، يُطوَّر تحت نفس البنية والقواعد، لكنه مستقل: مواصفة مفتوحة واحدة، وتطبيقات متنافسة (مبدأ ARM)، بما في ذلك تطبيقات واجهة مستخدم مستقلة.

مبدأه الموجِّه هو **الدردشة أولاً، لا الواجهة أولاً**: إذا كان بإمكان الذكاء الاصطناعي تقديمه في الدردشة، فلا حاجة إلى أي واجهة أخرى. الواجهة الأساسية هي المحادثة؛ ولا تُبنى واجهة رسومية إلا لما لا تستطيع الدردشة معالجته.

اللغات: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

هذه الحزمة مرشَّح للنشر، وليست تنفيذاً معتمداً.

## المبادئ

انظر [المبادئ](PRINCIPLES_AR.md). باختصار:

- **الدردشة أولاً، لا الواجهة أولاً.** المحادثة هي الواجهة الأساسية.
- **شاشة واحدة، مهمة واحدة.** حاجة ← نتائج ← اختيار، لا فهرس لكل شيء.
- **كشف تدريجي.** المسار الأبسط هو الافتراضي والمرئي؛ وكل شيء آخر يُفتح عند الطلب.
- **طبقات، لا تماثل.** طبقة المستخدم، طبقة المُكامِل، طبقة المُنفِّذ.
- **بيروقراطية الإضافة.** كل ميزة جديدة يجب أن تكون قابلة للاكتشاف دون تدريب.
- **تجربة المستخدم تنفيذ، لا معيار.** المواصفة تحدد ما يجب أن يستطيعه المستخدم؛ والتنفيذات تتنافس على الشكل.
- **وصول شامل.** يُحمَل معاً مع [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — استقلال عن نظام التشغيل، البيئة الرسومية، الأجهزة، القدرات الحسية، الموقع والبروتوكولات.
- **قفل التطبيقات.** يمكن قفل التطبيقات وفتحها؛ القاعدة إضافية تماماً ولا تلغي أي قاعدة آخر. يتم هذا افتراضياً في الدردشة، ويمر عبر بوابة التحقق في AI-OS مثل أي اقتراح آخر.

## المشاريع ذات الصلة

- [AI-OS](https://github.com/nikiminchev/AI-OS) — نظام التشغيل بالذكاء الاصطناعي الذي يوفر هذا المشروع واجهته.
- [UII — التفاعل والتشغيل البيني الشامل](https://github.com/nikiminchev/universal-interaction-interoperability) — مشروع ذو صلة ومستقل عن التفاعل الشامل والآمن والمتسامح مع الأخطاء.

## التأليف

المؤلف ومُبادِر المشروع: نيكولاي مارينوف مينشيف.
طُوِّر بمساعدة Vibe (Mistral AI, GLM). انظر [AUTHORS.md](AUTHORS.md).

## الترخيص والحقوق

الوثائق: CC BY-SA 4.0. مُكرَّس للاتحاد الأوروبي — © الاتحاد الأوروبي (2026)، مع وجوب ذكر المصدر. انظر [LICENSE.md](LICENSE.md).

سجل التغييرات: [CHANGELOG.md](CHANGELOG.md).

القفل (إضافي تماماً): التطبيقات؛ أماكن العمل — الغرض الأساسي الحماية من التغيير (تجميد قابل للتحقق في سلسلة التجزئة)؛ ترتبط الأقفال بالقطع الأثرية لا بالبكسلات. انظر المبادئ: [PRINCIPLES_AR.md](PRINCIPLES_AR.md).

**إن لم أكن أنا، فمن؟ إن لم يكن اليوم، فمتى؟**
