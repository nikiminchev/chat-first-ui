# Chat-first UI — v0.1.0

25 ta' Diċembru 2026 | Sett ta' dokumenti fundaturi | © l-Unjoni Ewropea (2026)

**Chat-first UI** huwa l-proġett tal-interfaċċa tal-utent ta' [AI-OS](https://github.com/nikiminchev/AI-OS) — proġett separat, żviluppat bl-istess arkitettura u regoli, iżda indipendenti: speċifikazzjoni miftuħa waħda, implimentazzjonijiet li jikkompetu (il-prinċipju ARM), inklużi implimentazzjonijiet indipendenti tal-interfaċċa.

Il-prinċipju gwida tiegħu huwa **„Chat-first, not UI-first"**: jekk l-AI tista' twassal fil-konversazzjoni, l-ebda interfaċċa oħra ma hija meħtieġa. L-interfaċċa primarja hija l-konversazzjoni; interfaċċa grafika tinbena biss għal dak li l-konversazzjoni ma tistax timmaniġġja.

Dan il-pakkett hu kandidat għall-pubblikazzjoni, mhux implimentazzjoni ċertifikata.

Lingwi: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Prinċipji

Ara [prinċipji](PRINCIPLES.md). Fil-qosor:

- **Chat-first, not UI-first.** Il-konversazzjoni hija l-interfaċċa primarja.
- **Skrin wieħed, kompitu wieħed.** Ħtieġa → riżultati → għażla, mhux katalgu ta' kollox.
- **Skopertura progressiva.** L-aktar triq sempliċi hija d-default u viżibbli; kollox ieħor jiftaħ skont il-ħtieġa.
- **Strati, mhux uniformità.** Strata tal-utent, strata tal-integratur, strata tal-implimentatur.
- **Burokratzija taż-żieda.** Karatteristika ġdida għandha tkun skopribbli mingħajr taħriġ.
- **L-UX hu implimentazzjoni, mhux standard.** L-ispeċifikazzjoni tiddefinixxi x'irid ikun jista' jagħmel l-utent; l-implimentazzjonijiet jikkompetu fuq id-dehra.
- **Aċċessibbiltà universali.** Flimkien ma' [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — indipendenza minn OS, ambjent grafiku, apparati, abilitajiet sensorji, post u protokolli.
- **Serraturi ta' applikazzjonijiet.** L-applikazzjonijiet jistgħu jisserraw u jinfetħu; ir-regola hija stretta addittiva u ma taffissax ebda regola oħra. Normalment dan jiġri fil-konversazzjoni u jgħaddi mill-gate ta' verifikazzjoni ta' AI-OS bħal kwalunkwe proposta.

## Proġetti relatati

- [AI-OS](https://github.com/nikiminchev/AI-OS) — is-sistema operattiva AI li dan il-proġett jipprovdiilha l-interfaċċa.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — proġett relatat indipendenti dwar interazzjoni universali, aċċessibbli, sigura u tolleranti għall-iżbalji.

## Awtorat

Awtur u inizjatur tal-proġett: Nikolay Marinov Minchev.
Żviluppat bl-assistenza ta' Vibe (Mistral AI, GLM). Ara [AUTHORS.md](AUTHORS.md).

## Liċenzji u drittijiet

Dokumentazzjoni: CC BY-SA 4.0. Ddedikat lill-Unjoni Ewropea — © l-Unjoni Ewropea (2026), bl-attribuzzjoni tal-awtur obbligatorja. Ara [LICENSE.md](LICENSE.md).

**Jekk jienx, min? Jekk illumx, meta?**
