# Chat-first UI — v0.1.0

25 Dekembri 2026 | Fondacija dokumenti | © European Union (2026)

**Chat-first UI** si projeqtura e interfejsit te përdoruesit të [AI-OS](https://github.com/nikiminchev/AI-OS) — një projekt i veçantë, i zhvilluar nën të njëjtën arkitetkurë dhe rregulla, por i pavarur: një specifikim i hapur, implementime konkurruese (principi ARM), duke përfshirë edhe implementime të pavarura të UI.

Parim kryesor i tij është **Chat-first, not UI-first**: nëse AI mund ta bëjë atë në bisedë, asnjë UI tjetër nuk është e nevojshme. Interfejsi primar është biseda; një UI grafik ndërtohet vetëm për atë që biseda nuk mund ta trajtojë.
Ky paketë është një kandidat për publikim, jo një implementim i certifikuar.

## Parimet

Shihni [parimet](PRINCIPLES.md). Në përmbledhje:

- **Chat-first, not UI-first.** Biseda është interfejs primar.
- **Një ekran, një detyrë.** Nevojë → rezultate → zgjedhje, jo një katalog të gjithçkaje.
- **Zbulim progresiv.** Rruga më e thjeshtë është parazgjedhja dhe e dukshme; gjithçka tjetër hapet sipas kërkesës.
- **Shtresa, jo uniformitet.** Shtresa e përdoruesit, shtresa e integruesit, shtresa e implementuesit.
- **Burokracia e shtimit.** Një veçori e re duhet të jetë e zbulueshme pa trajnim.
- **UX është implementim, jo standard.** Specifikimi përcakton atë që përdoruesi duhet të jetë në gjendje të bëjë; implementimet konkurojnë në atë si duket.
- **Qasshmëri universale.** Mbështetur së bashku me [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — pavarësi nga OS, mjedisi grafik, pajisjet, aftësitë ndijore, vendndodhja dhe protokollet.
- **Kyçja e aplikacioneve.** Aplikacionet mund të kyçen dhe të çkyçen; rregulli është plotësisht shtues dhe nuk anulon asnjë rregull tjetër. Në mënyrë parazgjedhje kyçja bëhet në bisedë, dhe kalon portën e verifikimit të AI-OS si çdo propozim tjetër.

## Projekti të ndërlidhur

- [AI-OS](https://github.com/nikiminchev/AI-OS) — sistemi operativ i AI për të cilin ky projekt ofron UI.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projekt i pavarur, i ndërlidhur, mbi ndërveprimin universale, të aksesueshëm, të sigurt, tolerant ndaj gabimeve.

## Autorsia

Autor dhe iniciator i projektit: Nikolay Marinov Minchev.
Zhvilluar me ndihmën e Vibe (Mistral AI, GLM). Shihni [AUTHORS.md](AUTHORS.md).

## Licencimi dhe të drejtat

Dokumentacioni: CC BY-SA 4.0. Dedikuar Bashkimit Evropian — © European Union (2026), me detyrim të përmendjes së autorit. Shihni [LICENSE.md](LICENSE.md).

Chibenca: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Historia e ndryshimeve: [CHANGELOG.md](CHANGELOG.md).

**Nese jo une, kush? Nëse jo sot, kur?**