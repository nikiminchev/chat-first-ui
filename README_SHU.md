# واجهة الدردشة أولاً — الإصدار 0.1.0

25 ديسمبر 2026 | مجموعة الوثائق التأسيسية | © الاتحاد الأوروبي (2026)

**واجهة الدردشة أولاً** هو مشروع واجهة المستخدم الخاص بــ [AI-OS](https://github.com/nikiminchev/AI-OS) — مشروع منفصل، تم تطويره تحت نفس البنية والقواعد، لكنه مستقل: مواصفات مفتوحة واحدة، وتنفيذات متنافسة (مبدأ ARM)، بما في ذلك تنفيذات واجهة مستقلة بذاتها.

المبدأ التوجيهي له هو **الدردشة أولاً، وليس واجهة المستخدم أولاً**: إذا تمكنت الذكاء الاصطناعي من تقديمه في الدردشة، فلا حاجة إلى أي واجهة أخرى. الواجهة الأساسية هي المحادثة؛ يتم بناء واجهة رسومية فقط لما لا يمكن للدردشة التعامل معه.
هذا الحزمة هو مرشح للنشر، وليس تنفيذًا معتمدًا.

## المبادئ

انظر [المبادئ](PRINCIPLES.md). باختصار:

- **الدردشة أولاً، وليس واجهة المستخدم أولاً.** المحادثة هي الواجهة الأساسية.
- **شاشة واحدة، مهمة واحدة.** الحاجة → النتائج → الاختيار، وليس كتالوج لكل شيء.
- **الإفصاح التدريجي.** المسار الأبسط هو الافتراضي والمرئي؛ كل شيء آخر يفتح عند الطلب.
- **الطبقات، وليس التجانس.** طبقة المستخدم، طبقة الدمج، طبقة التنفيذ.
- **بيروقراطية الإضافة.** يجب أن تكون الميزة الجديدة قابلة للاكتشاف دون تدريب.
- **تجربة المستخدم هي التنفيذ، وليس المعيار.** المواصفات تحدد ما يجب أن يتمكن المستخدم من فعله؛ تتنافس التنفيذات على المظهر.
- **إمكانية وصول عالمية.** تُحمل جنبًا إلى جنب مع [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — الاستقلال عن نظام التشغيل، والبيئة الرسومية، والأجهزة، والقدرات الحسية، والموقع، والبروتوكولات.
- **قفل التطبيقات.** يمكن قفل التطبيقات وفتحها؛ القاعدة صارمة للإضافة ولا تلغي أي قاعدة أخرى. افتراضيًا، يحدث هذا في الدردشة، ويمر عبر بوابة التحقق AI-OS مثل أي اقتراح آخر.

## المشاريع ذات الصلة

- [AI-OS](https://github.com/nikiminchev/AI-OS) — نظام التشغيل للذكاء الاصطناعي الذي توفر هذه الواجهة واجهة له.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — مشروع مستقل ذو صلة حول التفاعل العالمي، القابلية للوصول، الآمن، المتسامح مع الأخطاء.

## التأليف

المؤلف ومبادر المشروع: نيكولاي مارينوف مينتشيف.
تم التطوير بمساعدة Vibe (Mistral AI, GLM). انظر [AUTHORS.md](AUTHORS.md).

## الترخيص والحقوق

التوثيق: CC BY-SA 4.0. مكرسة للاتحاد الأوروبي — © الاتحاد الأوروبي (2026)، مع وجوب الإسناد. انظر [LICENSE.md](LICENSE.md).

اللغات: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

تاريخ التغييرات: [CHANGELOG.md](CHANGELOG.md).

**إذا لم أكن، فمن؟ إذا لم يكن اليوم، فمتى؟**
