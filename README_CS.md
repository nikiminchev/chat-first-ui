# Chat-first UI — v0.1.0

25. prosince 2026 | Zakládající sada dokumentů | © Evropská unie (2026)

**Chat-first UI** je projekt uživatelského rozhraní systému [AI-OS](https://github.com/nikiminchev/AI-OS) — samostatný projekt, vyvíjený podle stejné architektury a pravidel, ale nezávislý: jedna otevřená specifikace, konkurenční implementace (princip ARM), včetně nezávislých implementací rozhraní.

Jeho vedoucím principem je **„Chat-first, not UI-first"**: pokud to AI dokáže zajistit v konverzaci, žádné jiné rozhraní není potřeba. Primárním rozhraním je rozhovor; grafické rozhraní se staví jen pro to, s čím rozhovor nedokáže pomoct.

Tento balíček je kandidát k publikaci, ne certifikovaná implementace.

Jazyky: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principy

Viz [principy](PRINCIPLES.md). Stručně:

- **Chat-first, not UI-first.** Rozhovor je primárním rozhraním.
- **Jedna obrazovka, jeden úkol.** Potřeba → výsledky → volba, ne katalog všeho.
- **Progresivní odhalování.** Nejjednodušší cesta je výchozí a viditelná; vše ostatní se otevírá na požádání.
- **Vrstvy, ne uniformita.** Uživatelská vrstva, integrační vrstva, implementační vrstva.
- **Byrokracie přidávání.** Nová funkce musí být objevitelná bez školení.
- **UX je implementace, ne standard.** Specifikace určuje, co musí uživatel moci; implementace soutěží v tom, jak to vypadá.
- **Univerzální přístupnost.** Společně s [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — nezávislost na OS, grafickém prostředí, zařízeních, smyslových schopnostech, místě a protokolech.
- **Zamykání aplikací.** Aplikace lze uzamknout a odemknout; pravidlo je striktně aditivní a neruší žádné jiné pravidlo. Ve výchozím nastavení probíhá v konverzaci a prochází verifikační branou AI-OS jako každý jiný návrh.

## Související projekty

- [AI-OS](https://github.com/nikiminchev/AI-OS) — operační systém AI, jemuž tento projekt poskytuje rozhraní.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — související nezávislý projekt o univerzální, přístupné, bezpečné interakci tolerantní k chybám.

## Autorství

Autor a iniciátor projektu: Nikolay Marinov Minchev.
Vyvinuto s asistencí Vibe (Mistral AI, GLM). Viz [AUTHORS.md](AUTHORS.md).

## Licencování a práva

Dokumentace: CC BY-SA 4.0. Věnováno Evropské unii — © Evropská unie (2026), s požadovaným uvedením autora. Viz [LICENSE.md](LICENSE.md).

**Pokud ne já, kdo? Pokud ne dnes, kdy?**
