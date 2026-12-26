# Chat-first UI — v0.1.0

25ê Kanûnê 2026an | Koma belgeyên avakirinê | © Yekîtiya Ewropayê (2026)

**Chat-first UI** projeya rûyê bikarhêner a [AI-OS](https://github.com/nikiminchev/AI-OS)ê ye — projeyayeke cuda, bi heman avahî û rêbazan hatiye pêşve xistin, lê serbixwe: specîfîkeyeke vekirî, pêkanînên pêşbaz (prisîba ARM), di nav de pêkanînên rûyê bikarhêner ên serbixwe.

Rêbaza wê ya sereke **pêşî sohbet, ne pêşî rû** ye: ger AI karibe wê di sohbetê de bide, rûyê din nîne. Rûyê sereke sohbet e; rûyê grafîkî tenê ji bo tiştê ku sohbet nikare çareser bike tê çêkirin.

Ziman: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Ev pakêt endîdata weşanê ye, ne pêkanîneke serrast e.

## Prensîp

Bibîne [prensîpan](PRINCIPLES_KU.md). Bi kurten:

- **Pêşî sohbet, ne pêşî rû.** Sohbet rûyê sereke ye.
- **Dîmenderkê tek, karê tek.** Pêdivî → encam → hilbijartin, ne kataloga giştî.
- **Vekirina pêvekirî.** Rêya herî hêsan a bingehîn û xuya ye; tiştên din tenê bi daxwazê vedibin.
- **Kat, ne yekreyatî.** Kata bikarhêner, kata entegreater, kata pêkanîner.
- **Burokrasiya zêdekirinê.** Divê taybetmendiyeke nû bê perwerde were dîtin.
- **UX pêkanîn e, ne standard.** Specîfîke diyar dike bikarhêner divê karibe çi bike; pêkanîn li ser çawaniyê pêşbaz dikin.
- **Gihîştina gerdûnî.** Bi [UII](https://github.com/nikiminchev/universal-interaction-interoperability) re tê hildan — serbixwabûn ji OS, hawîrdêra grafîk, amûran, jehrên hestî, cih û protokolên.
- **Kilîtandina sepanan.** Sepan dikarin werin kilîtkirin û vekirin; rêbaz bi awayê zêdebar qet rêbazekî din nabestîne. Bi bingehîn ev di sohbetê de pêk tê û wek pêşniyarekî din ji deriya kontrolkirinê ya AI-OS derbas dibe.

## Projeyên têkildar

- [AI-OS](https://github.com/nikiminchev/AI-OS) — pergalhêna AI ya ku ev proje rûyê wê peyde dike.
- [UII — Têkiliya Gerdûnî ya Hevkariyê](https://github.com/nikiminchev/universal-interaction-interoperability) — projeyeke têkildar û serbixwe li ser têkiliya gerdûnî, ewle, êrîşberewle.

## Nivîskarî

Nivîskar û destpêkerê projeyê: Nikolay Marinov Minchev.
Bi alîkariya Vibe (Mistral AI, GLM) hatiye pêşve xistin. Bibîne [AUTHORS.md](AUTHORS.md).

## Lîsans û maf

Belgekirin: CC BY-SA 4.0. Ji Yekîtiya Ewropayê re hatiye armankirin — © Yekîtiya Ewropayê (2026), navlêdan pêwîst e. Bibîne [LICENSE.md](LICENSE.md).

Dîroka guhertinan: [CHANGELOG.md](CHANGELOG.md).

Kilît (bi awayê zêdebar): sepan; cihên kar — armanca sereke parastin ji guhertinê (dondan kontrolbar di zincîra hash de); kilît bi artefaktan ve girêdidin, ne bi pikselan. Bibîne prensîpan: [PRINCIPLES_KU.md](PRINCIPLES_KU.md).

**Ger ez nebim, kî ye? Ger îro nebe, kengî?**
