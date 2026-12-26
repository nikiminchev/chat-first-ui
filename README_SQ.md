# Chat-first UI — v0.1.0

25 dhjetor 2026 | Seti i dokumenteve themeluese | © Bashkimi Evropian (2026)

**Chat-first UI** është projekti i ndërfaqes së përdoruesit për [AI-OS](https://github.com/nikiminchev/AI-OS) — një projekt i veçantë, i zhvilluar nën të njëjtën arkitekturë dhe rregulla, por i pavarur: një specifikim i hapur, implementime konkurruese (parimi ARM), përfshirë implementime të pavarura të ndërfaqes.

Parimi drejtues i tij është **fillimisht biseda, jo fillimisht ndërfaqja**: nëse IA mund ta sjellë atë në bisedë, nuk nevojitet ndërfaqe tjetër. Ndërfaqja primare është biseda; një ndërfaqe grafike ndërtohet vetëm për atë që biseda nuk mund ta trajtojë.

Gjuhët: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Ky paketë është kandidate për publikim, jo implementim i certifikuar.

## Parimet

Shih [parimet](PRINCIPLES_SQ.md). Në shkurt:

- **Fillimisht biseda, jo fillimisht ndërfaqja.** Biseda është ndërfaqja primare.
- **Një ekran, një detyrë.** Nevojë → rezultate → zgjedhje, jo katalog i çdo gjëje.
- **Zbulim progresiv.** Rruga më e thjeshtë është e parazgjedhur dhe e dukshme; çdo gjë tjetër hapet me kërkesë.
- **Shtresa, jo njëtrajtësi.** Shtresa e përdoruesit, shtresa e integruesit, shtresa e implementuesit.
- **Birokracia e shtimit.** Çdo veçori e re duhet të jetë e zbulueshme pa trajnim.
- **UX është implementim, jo standard.** Specifikimi përcakton çfarë duhet të jetë në gjendje të bëjë përdoruesi; implementimet konkurrojnë në pamje.
- **Aksesueshmëri universale.** Mbahet së bashku me [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — pavarësi nga OS-i, mjedisi grafik, pajisjet, aftësitë ndijore, vendndodhja dhe protokollet.
- **Bllokimi i aplikacioneve.** Aplikacionet mund të bllokohen dhe të zhbllokohen; rregulli është rreptësisht shtues dhe nuk anolon asnjë rregull tjetër. Si parazgjedhje kjo ndodh në bisedë dhe kalon nëpër portën e verifikimit të AI-OS si çdo propozim tjetër.

## Projekte të lidhura

- [AI-OS](https://github.com/nikiminchev/AI-OS) — sistemi operativ me IA për të cilin ky projekti siguron ndërfaqen.
- [UII — ndërveprim dhe ndëroperabilitet universal](https://github.com/nikiminchev/universal-interaction-interoperability) — projekt i lidhur e i pavarur mbi ndërveprim universal, të aksesueshëm, të sigurt dhe tolerant ndaj gabimeve.

## Autorësia

Autor dhe nismëtar i projektit: Nikolay Marinov Minchev.
Zhvilluar me ndihmën e Vibe (Mistral AI, GLM). Shih [AUTHORS.md](AUTHORS.md).

## Licencimi dhe të drejtat

Dokumentacioni: CC BY-SA 4.0. I dedikuar Bashkimit Evropian — © Bashkimi Evropian (2026), me atribim të detyrueshëm. Shih [LICENSE.md](LICENSE.md).

Historiku i ndryshimeve: [CHANGELOG.md](CHANGELOG.md).

Bllokimi (rreptësisht shtues): aplikacione; hapësirat e punës — qëllimi primar mbrojtja nga ndryshimi (ngrirje e verifikueshme në zinxhirin hash); blloqet lidhen me artifaktet, jo me pikselët. Shih parimet: [PRINCIPLES_SQ.md](PRINCIPLES_SQ.md).

**Nëse jo unë, kush? Nëse jo sot, kur?**
