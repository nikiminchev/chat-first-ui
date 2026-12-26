# Parimet — Chat-first UI

Gjuhët: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versioni 0.2.0 — 25 dhjetor 2026. Kandidate për publikim; çdo parim më poshtë mban origjinën e tij dhe është i hapur për hedhjen poshtë të pavarur.

## 1. Fillimisht biseda, jo fillimisht ndërfaqja

Nëse IA mund ta sjellë atë në bisedë, nuk nevojitet ndërfaqe tjetër. Ndërfaqja primare është biseda; një ndërfaqe grafike ndërtohet vetëm për atë që biseda nuk mund ta trajtojë. Testi i mbijetimit: nëse brenda një viti hyrja kryesore mund të përshkruhet me një fjali në gjuhë natyrale, parimi mbijetoi.

## 2. Një ekran, një detyrë

Përdoruesi vjen me një nevojë; UI përgjigjet me rrjedhën nevojë → rezultate → zgjedhje, jo me katalogun e çdo gjëje. Mos shfaq kurrë mundësi „nga frika".

## 3. Zbulim progresiv

Rruga më e thjeshtë është e parazgjedhur dhe e dukshme; çdo gjë tjetër hapet vetëm me kërkesë. Funksionaliteti i avancuar kurrë nuk e fillon udhëtimin.

## 4. Shtresa, jo njëtrajtësi

- Shtresa e përdoruesit: zgjedhje e thjeshtë.
- Shtresa e integruesit: API dhe konfigurim.
- Shtresa e implementuesit: specifikim.

## 5. Birokracia e shtimit

Një veçori e re duhet të kalojë testin „a e zbulon përdoruesi pa trajnim?" Veçoritë që kërkojnë trajnim nuk hyjnë në ekranin kryesor.

## 6. UX është implementim, jo standard

Si ARM: specifikimi përcakton çfarë duhet të jetë në gjendje të bëjë përdoruesi; implementimet konkurruese vendosin si duket. Konkurrenca është përzgjedhja natyrale për një UX të mirë. Dalja është gjithmonë e hapur.

## 7. Aksesueshmëri universale (me UII)

Mbahet së bashku me [UII](https://github.com/nikiminchev/universal-interaction-interoperability): pavarësi nga sistemet operative, mjediset grafike, pajisjet, aftësitë ndijore, vendndodhja fizike dhe protokollet e komunikimit. Universaliteti si parazgjedhje, jo me dispozitë të shprehur.

## 8. Bllokimi i aplikacioneve

Aplikacionet mund të bllokohen dhe të zhbllokohen. Rregulli është rreptësisht shtues: nuk anolon asnjë rregull tjetër të AI-OS ose të Chat-first UI (portën e verifikimit, kalimin e shtresës së vlerave, portën e daljes dhe semantikën fail-closed mbeten në fuqi; një aplikacion i bllokuar nuk është aplikacion i përjashtuar).

Semantika:

- Bllokimi/zhbllokimi si parazgjedhje ndodh në bisedë (parimi 1); një kontroll grafik ndërtohet vetëm nëse biseda nuk mund ta trajtojë.
- Një komandë në bisedë për të bllokuar ose zhbllokuar është propozim si çdo tjetër dhe kalon nëpër portën e verifikimit të AI-OS.
- Dykuptimësia = veprim i refuzuar (fail-closed), si kudo në AI-OS.

Pyetje të hapura: kushtet e zhbllokimit për aplikacion; ndërveprimi i gjendjeve të bllokimit me portën e verifikimit dhe me modalitetin e degraduar.

## 9. Bllokimi i hapësirave të punës

Nëse UI ka hapësira pune (kontekste detyrash të qëndrueshme), hapësira pune specifike mund të bllokohen — individuale ose disa njëherësh. Rregulli është rreptësisht shtues: nuk anolon asnjë rregull tjetër të AI-OS ose të Chat-first UI (portën e verifikimit, kalimin e shtresës së vlerave, portën e daljes dhe semantikën fail-closed mbeten në fuqi; një hapësirë e bllokuar nuk është hapësirë e përjashtuar).

Semantika:

- **Qëllimi primar: mbrojtja nga ndryshimi.** Hapësira e punës e bllokuar refuzon modifikime; gjendja e saj fotografohet në depozitën e artifakteve me zinxhir hash të AI-OS, kështu që blloku është ngrirje e verifikueshme, jo premtim.
- **Qëllimi dytësor: akses ekskluziv.** Hapësira e bllokuar mund të thotë gjithashtu një operator në çdo moment; të dyja kuptimet vlejnë, mbrojtja nga ndryshimi është primare.
- **Trashëgimia rrjedh vetëm poshtë:** bllokimi i një aplikacioni bllokon të gjitha hapësirat e punës brenda tij; bllokimi i një hapësire pune nuk bllokon aplikacionin (semantikë e propozuar si parazgjedhje, e hedhshme poshtë).
- Bllokimi/zhbllokimi si parazgjedhje ndodh në bisedë (parimi 1); një kontroll grafik ndërtohet vetëm nëse biseda nuk mund ta trajtojë.
- Një komandë në bisedë është propozim si çdo tjetër dhe kalon nëpër portën e verifikimit të AI-OS.
- Dykuptimësia = veprim i refuzuar (fail-closed), si kudo në AI-OS.
- Blloqet lidhen me artifaktet, jo me pikselët. Një element vizual është një pamje e gjeneruar, jo substancë: mund të bllokohet vetëm çdo gjë që ka identitet dhe vërtetueshmëri — një artifakt në depozitën me zinxhir hash. „Blloko këtë" në bisedë përkthehet nga UI në artifaktin që po shfaqet pas tij; nevoja mbulohet nga bllokimi i hapësirës së punës/artefaktit dhe nuk shtohet rregull i veçantë për elementet vizuale (sipas birokracisë së shtimit). Një konfigurim i UI që përdoruesi dëshiron ta ruajë fotografohet gjithashtu si artifakt dhe hyn në të njëjtën depozitë. Mbjellja e ndërfaqes (butona, panele, skemë) është implementim, jo standard (parimi 6) dhe nuk është kurrë objektiv bllokimi i specifikimit.

Pyetje të hapura: granulariteti i bllokimit nën hapësirën e punës; kushtet e zhbllokimit për hapësirë; ndërveprimi i gjendjeve të bllokimit me portën e verifikimit dhe me modalitetin e degraduar.

## Marrëdhënia me AI-OS

Chat-first UI është projekt i veçantë, i zhvilluar nën të njëjtën arkitekturë dhe rregulla si [AI-OS](https://github.com/nikiminchev/AI-OS), por në mënyrë të pavarur: një specifikim i hapur, implementime konkurruese, dalja gjithmonë e hapur. Asgjë në këtë dokument nuk anolon asnjë rregull të AI-OS.
