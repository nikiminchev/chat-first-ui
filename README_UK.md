# Chat-first UI — v0.1.0

25 грудня 2026 | Комплект установчих документів | © Європейський Союз (2026)

**Chat-first UI** — проєкт інтерфейсу користувача для [AI-OS](https://github.com/nikiminchev/AI-OS): окремий проєкт, що розвивається під тією ж архітектурою і правилами, але незалежно: одна відкрита специфікація, конкуруючі реалізації (принцип ARM), включно з незалежними реалізаціями інтерфейсу користувача.

Керівний принцип — **спершу чат, не спершу інтерфейс**: якщо ШІ може надати це в розмові, інший інтерфейс не потрібен. Первинний інтерфейс — це бесіда; графічний інтерфейс будується лише для того, з чим чат не справляється.

Мови: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Цей пакет є кандидатом до публікації, а не сертифікованою реалізацією.

## Принципи

Див. [принципи](PRINCIPLES_UK.md). Стисло:

- **Спершу чат, не спершу інтерфейс.** Розмова — первинний інтерфейс.
- **Один екран, одне завдання.** Потреба → результати → вибір, не каталог усього.
- **Поступове розкриття.** Найпростіший шлях — типовий і видимий; усе інше відкривається на вимогу.
- **Шари, не однорідність.** Шар користувача, шар інтегратора, шар реалізатора.
- **Бюрократія додавання.** Нова функція має бути відкривною без навчання.
- **UX — це реалізація, не стандарт.** Специфікація визначає, що користувач має вміти; реалізації конкурують виглядом.
- **Універсальна доступність.** Носиться разом із [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — незалежність від ОС, графічного середовища, пристроїв, сенсорних здібностей, розташування і протоколів.
- **Блокування застосунків.** Застосунки можна блокувати й розблоковувати; правило суто адитивне і не скасовує жодного іншого. Типово це відбувається в чаті й проходить через верифікаційну браму AI-OS, як будь-яка інша пропозиція.

## Пов’язані проєкти

- [AI-OS](https://github.com/nikiminchev/AI-OS) — операційна система зі ШІ, для якої цей проєкт надає інтерфейс.
- [UII — універсальна взаємодія та інтероперабельність](https://github.com/nikiminchev/universal-interaction-interoperability) — пов’язаний, незалежний проєкт про універсальну, доступну, безпечну, стійку до помилок взаємодію.

## Авторство

Автор та ініціатор проєкту: Микола Маринов Мінчев.
Розроблено за сприяння Vibe (Mistral AI, GLM). Див. [AUTHORS.md](AUTHORS.md).

## Ліцензування та права

Документація: CC BY-SA 4.0. Присвячено Європейському Союзу — © Європейський Союз (2026), з обов’язковим зазначенням авторства. Див. [LICENSE.md](LICENSE.md).

Історія змін: [CHANGELOG.md](CHANGELOG.md).

Блокування (суто адитивне): застосунки; робочі простори — головна мета захист від змін (перевірюване заморожування в хеш-ланцюжку); блокування прив’язуються до артефактів, не до пікселів. Див. принципи: [PRINCIPLES_UK.md](PRINCIPLES_UK.md).

**Якщо не я, то хто? Якщо не сьогодні, то коли?**
