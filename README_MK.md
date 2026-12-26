# Chat-first UI — v0.1.0

25 декември 2026 | Комплект основачки документи | © Европската унија (2026)

**Chat-first UI** е проектот за кориснички интерфејс на [AI-OS](https://github.com/nikiminchev/AI-OS) — посебен проект, развиен под истата архитектура и правила, но независен: една отворена спецификација, конкурентни имплементации (принципот ARM), вклучувајќи независни имплементации на интерфејсот.

Неговиот водечки принцип е **прво разговорот, не прво интерфејсот**: ако ВИ може да го достави во разговорот, не е потребен друг интерфејс. Примарниот интерфејс е разговорот; графички интерфејс се гради само за она со што разговорот не може да се справи.

Јазици: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Овој пакет е кандидат за објавување, а не сертифицирана имплементација.

## Принципи

Види [принципи](PRINCIPLES_MK.md). Накратко:

- **Прво разговорот, не прво интерфејсот.** Разговорот е примарен интерфејс.
- **Еден екран, една задача.** Потреба → резултати → избор, не каталог на сè.
- **Постепено откривање.** Наједноставниот пат е стандарден и видлив; сè останато се отвора на барање.
- **Слоеви, не рамномерност.** Слој корисник, слој интегратор, слој имплементатор.
- **Бирократија на додавањето.** Секоја нова функција мора да се открие без обука.
- **UX е имплементација, не стандард.** Спецификацијата дефинира што мора да може корисникот; имплементациите се натпреваруваат во изгледот.
- **Универзална пристапливост.** Се носи заедно со [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — независност од ОС, графичка средина, уреди, сетилни способности, локација и протоколи.
- **Заклучување апликации.** Апликациите можат да се заклучуваат и отклучуваат; правилото е строго адитивно и не поништува ниедно друго правило. Стандардно тоа се случува во разговорот и поминува низ портата за верификација на AI-OS како секој друг предлог.

## Поврзани проекти

- [AI-OS](https://github.com/nikiminchev/AI-OS) — оперативниот систем со ВИ за кој овој проект обезбедува интерфејс.
- [UII — универзална интеракција и интероперабилност](https://github.com/nikiminchev/universal-interaction-interoperability) — поврзан, независен проект за универална, пристапна, безбедна, толерантна на грешки интеракција.

## Авторство

Автор и иницијатор на проектот: Николај Маринов Минчев.
Развиено со помош на Vibe (Mistral AI, GLM). Види [AUTHORS.md](AUTHORS.md).

## Лиценцирање и права

Документација: CC BY-SA 4.0. Посветено на Европската унија — © Европската унија (2026), со задолжително наведување на авторот. Види [LICENSE.md](LICENSE.md).

Историја на промени: [CHANGELOG.md](CHANGELOG.md).

Заклучување (строго адитивно): апликации; работни простории — примарна цел заштита од промена (проверливо замрзнување во hash-веригата); заклучките се врзуваат за артефакти, не за пиксели. Види принципите: [PRINCIPLES_MK.md](PRINCIPLES_MK.md).

**Ако не јас, тогаш кој? Ако не денес, тогаш кога?**
