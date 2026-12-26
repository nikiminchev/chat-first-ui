# Chat-first UI — v0.1.0

25. desember 2026 | Stofnskjalasafn | © Evrópusambandið (2026)

**Chat-first UI** er notendaviðmótsverkefnið fyrir [AI-OS](https://github.com/nikiminchev/AI-OS) — aðskilið verkefni sem er þróað samkvæmt sömu arkitektúr og reglum en er sjálfstætt: ein opin skrá fyrir tiltekna skilgreiningu, með samkeppnishæfum útfærslum (ARM meginreglan), þar með talin sjálfstæðar útfærslur á viðmóti.

Leiðarljós verkefnisins er **„Samræðuaðferð, ekki viðmótssinni“**: ef gervigreindin getur framkvæmt það í samræðu, þarf ekki annað viðmót. Aðalviðmót er samtal; grafískt viðmót er byggt aðeins fyrir það sem samræða getur ekki meðhöndlað.
Þetta pakki er frumútgáfa til útgáfu, ekki staðfest útfærsla.

## Meginreglur

Sjá [meginreglur](PRINCIPLES.md). Í stuttu máli:

- **„Samræðuaðferð, ekki viðmótssinni.“** Samræða er aðalviðmót.
- **Eitt skjámynd, ein verkefni.** Þörf → niðurstaða → val, ekki yfirlit yfir allt.
- **Stigvaxandi uppljóstrun.** Einfaldasta leiðin er sjálfgefin og sýnileg; allt annað opnast eftir þörfum.
- **Lög, ekki einsleitni.** Notendahlutinn, tengiliðurinn, útfærðandinn.
- **Skriffinnska viðbótar.** Ný eiginleiki verður að vera uppgötvanlegur án þjálfunar.
- **Notendaupplifun er útfærsla, ekki staðall.** Skilgreiningin segir til um það sem notandinn verður að geta gert; útfærslur keppast um hvernig það lítur út.
- **Almenn aðgengi.** Fylgir með [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — óháð stýrikerfi, grafísku umhverfi, tækjum, skynjunarhæfileikum, staðsetningu og samskiptastaðli.
- **Læsing forrita.** Forrit geta verið læst og opnuð; reglurnar eru aðeins viðbótar og ógilda ekki aðrar reglur. Sjálfgefið gerist þetta í samræðu og fer framhjá gáttarskilmerkjum AI-OS eins og aðrar tillögur.

## Tengd verkefni

- [AI-OS](https://github.com/nikiminchev/AI-OS) — gervigreindar stýrikerfið sem þetta verkefni veitir viðmót fyrir.
- [UII — Almenn samskiptaaðgengi og samvirkni](https://github.com/nikiminchev/universal-interaction-interoperability) — tengt, sjálfstætt verkefni um almennt, aðgengilegt, öruggt og villuþolandi samskipti.

## Höfundaréttur

Höfundur og verkefnisstjóri: Nikolay Marinov Minchev.
Þróað með aðstoð Vibe (Mistral AI, GLM). Sjá [AUTHORS.md](AUTHORS.md).

## Leyfi og réttindi

Skjölun: CC BY-SA 4.0. Tileinkað Evrópusambandinu — © Evrópusambandið (2026), með heimildarskráningu. Sjá [LICENSE.md](LICENSE.md).

Tungumál: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Breytingasaga: [CHANGELOG.md](CHANGELOG.md).

**Ef ekki ég, hver? Ef ekki í dag, hvenær?**