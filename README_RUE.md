# Chat-first UI — v0.1.0

25. децембра 2026 | Засноўны документ | © Европейська унія (2026)

**Chat-first UI** — гэта проєкт інтерфейсу для [AI-OS](https://github.com/nikiminchev/AI-OS), які розвивається як окремий, але під тією самою архітектурою і правилами, незалежний: одна відкрита специфікація, конкуруючі реалізації (принцип ARM), включно з незалежними реалізаціями інтерфейсу.

Керівний принцип — **Chat-first, not UI-first**: якщо штучний інтелект може це надати у чаті, інший інтерфейс не потрібен. Основним інтерфейсом є розмова; графічний інтерфейс будується лише для того, що чат не може обробити.
Цей пакунок є кандидатом на публікацію, а не сертифікованою реалізацією.

## Принципи

Дивіться [principles](PRINCIPLES.md). Коротко:

- **Chat-first, not UI-first.** Розмова — основний інтерфейс.
- **Один екран — одна задача.** Потреба → результат → вибір, а не каталог усього.
- **Поступове розкриття.** Найпростіший шлях за замовчуванням і видимий; усе інше відкривається за потреби.
- **Шари, а не уніфікація.** Користувацький шар, шар інтегратора, шар реалізатора.
- **Бюрократія додавання.** Нова функція має бути відкритою без навчання.
- **UX — це реалізація, а не стандарт.** Специфікація визначає, що користувач має вміти робити; реалізації конкурують за те, як це виглядає.
- **Універсальна доступність.** Реалізується разом із [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — незалежність від ОС, графічного середовища, пристроїв, сенсорних можливостей, місця розташування та протоколів.
- **Блокування застосунків.** Застосунки можуть блокуватися та розблокуватися; правило суто додаткове і не скасовує інших правил. За замовчуванням це відбувається у чаті і проходить перевірку AI-OS, як і будь-яка інша пропозиція.

## Пов’язані проєкти

- [AI-OS](https://github.com/nikiminchev/AI-OS) — операційна система штучного інтелекту, для якої цей проєкт надає інтерфейс.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — пов’язаний незалежний проєкт з універсальною, доступною, захищеною, помилково-стійкою взаємодією.

## Авторство

Автор і засновник проєкту: Николай Маринов Минчев.
Розроблено за підтримки Vibe (Mistral AI, GLM). Дивіться [AUTHORS.md](AUTHORS.md).

## Ліцензування та права

Документація: CC BY-SA 4.0. Присвячено Європейській унії — © Європейська унія (2026), з обов’язковим зазначенням джерела. Дивіться [LICENSE.md](LICENSE.md).

Мовы: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Історія змін: [CHANGELOG.md](CHANGELOG.md).

**Коли не я, то хто? Коли не сьогодні, то коли?**