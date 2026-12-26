# Chat-first UI — v0.1.0

25 снежня 2026 г. | Заснаўніцкі дакумент | © Еўрапейскі Саюз (2026)

**Chat-first UI** — гэта праект карыстацкага інтэрфейсу для [AI-OS](https://github.com/nikiminchev/AI-OS) — самастойнага праекта, распрацаванага ў рамках той жа архітэктуры і правілаў, але незалежнага: адна адкрытая спецыфікацыя, канкуруючыя рэалізацыі (прынцып ARM), уключаючы незалежныя рэалізацыі інтэрфейсу.

Кіруючая ідэя праекта — **«Чат-пераважна, не UI-пераважна»**: калі ШІ можа даставіць гэта ў чаце, іншы інтэрфейс не патрэбен. Асноўны інтэрфейс — гэта зносіны; графічны інтэрфейс ствараецца толькі для таго, што чат не можа ажыццявіць.
Гэты пакет з’яўляецца кандыдатам на публікацыю, а не сертыфікаванай рэалізацыяй.

## Прынцыпы

Гл. [прынцыпы](PRINCIPLES.md). Каротка:

- **«Чат-пераважна, не UI-пераважна».** Зносіны — гэта асноўны інтэрфейс.
- **Адзін экран, адна задача.** Патрэба → вынік → выбар, а не каталог усёй інфармацыі.
- **Паступовае раскрыццё.** Найпрасцейшы шлях — па змаўчанні і бачны; усё астатняе адкрываецца па патрабаванні.
- **Слоі, а не аднастайнасць.** Карыстацкі слой, слой інтэгратара, слой рэалізатара.
- **Бюракратыя дадання.** Новая функцыя павінна быць знойдзена без навучання.
- **UX — гэта рэалізацыя, а не стандарт.** Спецыфікацыя вызначае, што карыстальнік павінен умець рабіць; рэалізацыі канкуруюць у тым, як гэта выглядае.
- **Усеагульная даступнасць.** Рэалізуецца разам з [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — незалежнасць ад АС, графічных асяроддзяў, прылад, сэнсарных магчымасцей, месцазнаходжання і пратаколаў.
- **Блакіроўка прыкладанняў.** Прыкладанні могуць блакавацца і разблакавацца; правіла строга дадатковае і не адмяняе іншых правілаў. Па змаўчанні гэта адбываецца ў чаце і праходзіць праверку AI-OS, як і любая іншая прапанова.

## Сумежныя праекты

- [AI-OS](https://github.com/nikiminchev/AI-OS) — аперацыйная сістэма ШІ, для якой гэты праект стварае інтэрфейс.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — сумежны незалежны праект па ўніверсальнасці, даступнасці, бяспецы і ўстойлівасці да памылак узаемадзеяння.

## Аўтарства

Аўтар і ініцыятар праекта: Мікалай Мінаў.
Распрацавана пры садзейнічанні Vibe (Mistral AI, GLM). Гл. [AUTHORS.md](AUTHORS.md).

## Ліцэнзаванне і правы

Дакументацыя: CC BY-SA 4.0. Прысвечана Еўрапейскаму Саюзу — © Еўрапейскі Саюз (2026), з абавязковым указаннем аўтарства. Гл. [LICENSE.md](LICENSE.md).

Мовы: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Гісторыя змяненняў: [CHANGELOG.md](CHANGELOG.md).

**Калі не я, то хто? Калі не сёння, то калі?**