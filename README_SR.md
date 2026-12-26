# Chat-first UI — v0.1.0

25. децембар 2026. | Основни документ | © Европска унија (2026)

**Chat-first UI** је пројекат корисничког интерфејса за [AI-OS](https://github.com/nikiminchev/AI-OS) — засебан пројекат који је развијен у оквиру исте архитектуре и правила, али је независан: једна отворена спецификација, такмичарске имплементације (ARM принцип), укључујући и независне имплементације UI.

Његов водећи принцип је **„Прво ћаскање, а не први UI”**: ако вештачка интелигенција може да то пружи кроз ћаскање, није потребан ниједан други UI. Примарни интерфејс је разговор; графички UI се гради само за оно што ћаскање не може да обради.
Овај пакет је кандидат за објављивање, а не сертификована имплементација.

## Принципи

Погледајте [принципе](PRINCIPLES.md). У кратким цртама:

- **„Прво ћаскање, а не први UI”.** Разговор је примарни интерфејс.
- **Један екран, један задатак.** Потреба → резултати → избор, а не каталог свега.
- **Прогресивна откривања.** Најједноставнији пут је подразумеван и видљив; све остало се отвара по потреби.
- **Слојеви, а не униформност.** Кориснички слој, слој интегратора, слој имплементатора.
- **Бирократија додавања.** Нова функционалност мора бити откриваема без претходног обучавања.
- **UX је имплементација, а не стандард.** Спецификација дефинише шта корисник мора моћи да уради; имплементације се такмиче у томе како то изгледа.
- **Универзална приступачност.** Ношена заједно са [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — независност од оперативног система, графичког окружења, уређаја, сензорних способности, локације и протокола.
- **Закључавање апликација.** Апликације могу бити закључане и откључане; правило је строго адитивно и не поништава друга правила. Подразумевано се ово дешава у ћаскању и пролази кроз AI-OS проверавајућу капију као и свака друга предлога.

## Повезани пројекти

- [AI-OS](https://github.com/nikiminchev/AI-OS) — оперативни систем вештачке интелигенције за који овај пројекат обезбеђује UI.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — повезани, независни пројекат о универзалној, приступачној, безбедној и толерантној на грешке интеракцији.

## Ауторство

Аутор и иницијатор пројекта: Николай Маринов Минчев.
Развијено уз помоћ Vibe (Mistral AI, GLM). Погледајте [AUTHORS.md](AUTHORS.md).

## Лиценцирање и права

Документација: CC BY-SA 4.0. Посвећено Европској унији — © Европска унија (2026), уз обавезно навођење извора. Погледајте [LICENSE.md](LICENSE.md).

Језици: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Историја измена: [CHANGELOG.md](CHANGELOG.md).

**Ако не ја, ко? Ако не данас, када?**