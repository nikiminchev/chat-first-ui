# Chat-first UI — v0.1.0

25 декември 2026 | Учредителен пакет документи | © Европейски съюз (2026)

**Chat-first UI** е проектът за потребителски интерфейс на [AI-OS](https://github.com/nikiminchev/AI-OS) — отделен проект, разработван при същата архитектура и правила, но независим: една отворена спецификация, конкуриращи се имплементации (принципът ARM), включително независими имплементации на интерфейса.

Ръководният му принцип е **„Chat-first, not UI-first"** (първо разговорът, не интерфейсът): ако ИИ може да го достави в разговора, никой друг интерфейс не е нужен. Основният интерфейс е разговорът; графичен интерфейс се строи само за това, което разговорът не може да поеме.

Този пакет е кандидат за публикуване, а не сертифицирана имплементация.

## Принципи

Виж [принципи](PRINCIPLES.md). Накратко:

- **Chat-first, not UI-first.** Разговорът е основният интерфейс.
- **Един екран, една задача.** Нужда → резултати → избор, не каталог от всичко.
- **Прогресивно разкриване.** Най-простият път е подразбиращ се и видим; всичко останало се отваря при нужда.
- **Пластове, не еднообразие.** Потребителски пласт, интеграторски пласт, имплементаторски пласт.
- **Бюрокрация на добавянето.** Нова функционалност трябва да се открива без обучение.
- **UX е имплементация, не стандарт.** Спецификацията определя какво трябва да може потребителят; имплементациите се съревновават как изглежда.
- **Универсална достъпност.** Заедно с [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — независимост от ОС, графична среда, устройства, сетивни способности, местоположение и протоколи.
- **Заключване на приложения.** Приложенията могат да се заключват и отключват; правилото е строго добавъчно и не отменя никое друго правило. По подразбиране това става в разговора и минава през верификационната гейта на AI-OS като всяко друго предложение.

## Свързани проекти

- [AI-OS](https://github.com/nikiminchev/AI-OS) — ИИ операционната система, за която този проект осигурява интерфейса.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — свързан, независим проект за универсална, достъпна, сигурна и толерантна към грешки интеракция.

## Авторство

Автор и инициатор на проекта: Николай Маринов Минчев.
Разработено с асистенцията на Vibe (Mistral AI, GLM). Виж [AUTHORS.md](AUTHORS.md).

## Лицензи и права

Документация: CC BY-SA 4.0. Посветено на Европейския съюз — © Европейски съюз (2026), с задължително посочване на автора. Виж [LICENSE.md](LICENSE.md).

Езици: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

История на промените: [CHANGELOG.md](CHANGELOG.md).

**Ако не аз, то кой? Ако не днес, то кога?**
