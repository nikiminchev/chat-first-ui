# Chat-first UI — v0.1.0

25. decembra 2026 | Zakladajúca sada dokumentov | © Európska únia (2026)

**Chat-first UI** je projekt používateľského rozhrania systému [AI-OS](https://github.com/nikiminchev/AI-OS) — samostatný projekt, vyvíjaný podľa rovnakej architektúry a pravidiel, ale nezávisle: jedna otvorená špecifikácia, konkurenčné implementácie (princíp ARM), vrátane nezávislých implementácií rozhrania.

Jeho hlavným princípom je **„Chat-first, not UI-first"**: ak to AI dokáže dodať v rozhovore, žiadne iné rozhranie nie je potrebné. Primárnym rozhraním je rozhovor; grafické rozhranie sa stavá len pre to, s čím rozhovor nevie poradiť.

Tento balík je kandidát na publikáciu, nie certifikovaná implementácia.

Jazyky: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Princípy

Pozri [princípy](PRINCIPLES.md). Stručne:

- **Chat-first, not UI-first.** Rozhovor je primárnym rozhraním.
- **Jedna obrazovka, jedna úloha.** Potreba → výsledky → voľba, nie katalóg všetkého.
- **Progresívne odhaľovanie.** Najjednoduchšia cesta je predvolená a viditeľná; všetko ostatné sa otvára na požiadanie.
- **Vrstvy, nie uniformita.** Používateľská vrstva, integrátorská vrstva, implementačná vrstva.
- **Byrokracia pridávania.** Nová funkcia musí byť objaviteľná bez školenia.
- **UX je implementácia, nie štandard.** Špecifikácia určuje, čo musí používateľ vedieť; implementácie súťažia vzhľadom.
- **Univerzálna prístupnosť.** Spolu s [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — nezávislosť od OS, grafického prostredia, zariadení, zmyslových schopností, miesta a protokolov.
- **Uzatváranie aplikácií.** Aplikácie sa dajú zamknúť a odomknúť; pravidlo je prísne aditívne a neruší žiadne iné pravidlo. Predvolene sa to deje v rozhovore a prechádza verifikačnou bránou AI-OS ako každý návrh.

## Súvisiace projekty

- [AI-OS](https://github.com/nikiminchev/AI-OS) — operačný systém AI, ktorému tento projekt poskytuje rozhranie.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — súvisiaci nezávislý projekt o univerzálnej, prístupnej, bezpečnej interakcii odolnej voči chybám.

## Autorstvo

Autor a iniciátor projektu: Nikolay Marinov Minchev.
Vyvinuté s asistenciou Vibe (Mistral AI, GLM). Pozri [AUTHORS.md](AUTHORS.md).

## Licencie a práva

Dokumentácia: CC BY-SA 4.0. Venované Európskej únií — © Európska únia (2026), s povinným uvedením autora. Pozri [LICENSE.md](LICENSE.md).

**Ak nie ja, kto? Ak nie dnes, kedy?**
