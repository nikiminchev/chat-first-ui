# Egwyddorion — Chat-first UI

Ieithoedd: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Fersiwn 0.2.0 — 25 Rhagfyr 2026. Cyn-gyhoeddiad; mae gan bob egwyddor isod ei tharddiad ac mae’n agored i wrthbrofi annibynnol.

## 1. **Siarad yn gyntaf, nid UI yn gyntaf**

Os gall yr AI ei ddarparu yn y siarad, nid oes angen unrhyw UI arall. Y prif ryngwyneb yw’r sgwrs; adeiladir y rhyngwyneb graffig yn unig ar gyfer pethau na ellir eu trin yn y siarad. Profiad llwyddiant: os mewn blwyddyn y gellir disgrifio’r prif fynedfa mewn un brawddeg iaith naturiol, mae’r egwyddor wedi goroesi.

## 2. Un sgrin, un dasg

Mae’r defnyddiwr yn cyrraedd gyda angen; mae’r UI yn ateb trwy lif angen → canlyniadau → dewis, nid catalog o bopeth. Peidiwch byth yn dangos opsiynau “dim ond er mwyn y cael”.

## 3. Datgelu graddol

Y llwybr symlaf yw’r rhai a welir yn ddiofyn; mae popeth arall yn agor yn unig ar gais. Ni ddechreua gweithgareddau uwch yn y daith.

## 4. Haenau, nid unffurfiaeth

- Haen y defnyddiwr: dewis syml.
- Haen y gweithredwr: API a chyfluniad.
- Haen y gweithredydd: sbesifficatio.

## 5. Gormod o bapurwaith wrth ychwanegu

Rhaid i nodwedd newydd fynd trwy’r prawf “a ddarganfydd y defnyddiwr hynny heb hyfforddiant?” Nid yw nodweddion sy’n gofyn am hyfforddiant yn cyrraedd y sgrin brif.

## 6. UX yw gweithrediad, nid safon

Fel ARM: mae’r sbesifficatio yn diffinio beth mae’n rhaid i’r defnyddiwr allu ei wneud; mae’r gweithrediadau cystadleuol yn penderfynu sut mae’n edrych. Cystadleuaeth yw’r dewis naturiol ar gyfer UX da. Mae’r allanfudiad yn agored bob amser.

## 7. Hygyrchedd cyffredinol (gyda UII)

Câi ei chludo ynghyd â [UII](https://github.com/nikiminchev/universal-interaction-interoperability): annibyniaeth oddi wrth systemau gweithredu, amgylcheddau graffeg, dyfeisiau, galluoedd synhwyro, lleoliad corfforol a phrotocolau cyfathrebu. Hygyrchedd yn ddiofyn, yn hytrach nag trwy ddarpariaeth eglur.

## 8. Cloi ap

Gellir cloi ac agor apau. Y rheol yw’n unigol yn ychwanegol: nid yw’n canslo unrhyw rheol arall o AI-OS na Chat-first UI (mae’r pŵer gwirio, pasio’r haen werthoedd, pŵer ecsbodus, a chwmpas methu’n gwbl weithredol; nid yw ap wedi’i gloi yn un heb ei eithrio).

Ystyr:

- Mae cloi/agor yn digwydd yn y siarad yn ddiofyn (yn unol â’r egwyddor 1); adeiladir rheolydd graffeg yn unig os na ellir trin y peth yn y siarad.
- Mae gorchymyn siarad i gloi neu agor yn gynnig fel unrhyw un arall ac mae’n mynd trwy bŵer gwirio AI-OS.
- Ansicrwydd = gweithred wedi ei gwahardd (chwmpas methu), fel ym mhobman yn AI-OS.

Cwestiynau agored: amodau dadgloi ap; cyd-ddealltwriaeth cyflynyddoedd clo gyda’r pŵer gwirio ac â’r modd dirywiedig.

## 9. Cloi gweithle

Os oes gan y UI weithleoedd (cyd-destunau dasg barhaus), gellir cloi gweithleoedd penodol — yn unigol neu sawl un ar y tro. Y rheol yw’n unigol yn ychwanegol: nid yw’n canslo unrhyw rheol arall o AI-OS na Chat-first UI (mae’r pŵer gwirio, pasio’r haen werthoedd, pŵer ecsbodus, a chwmpas methu’n gwbl weithredol; nid yw gweithle wedi’i gloi yn un heb ei eithrio).

Ystyr:

- **Pwrpas cynradd: amddiffyn rhag newid.** Mae gweithle wedi’i gloi yn gwrthod newidiadau; mae ei gyflwr yn cael ei sgrîncio i’r storio arteffactau cadwynog hashnod AI-OS, felly mae clo yn rhewlif gwiradwy, nid addewid.
- **Pwrpas eilaidd: mynediad eithafol.** Gellir hefyd fod gan weithle wedi’i gloi ystyr un gweithredwr ar y tro; mae’r ddau ystyr yn sefyll, mae amddiffyn rhag newid yn y pwrpas cynradd.
- **Etifeddiaeth yn llifo i lawr yn unig:** mae cloi ap yn cloi pob gweithle ynddo; nid yw cloi gweithle yn cloi’r ap (cynnig y gellir ei wrthbrofi).
- Mae cloi/agor yn digwydd yn y siarad yn ddiofyn (yn unol â’r egwyddor 1); adeiladir rheolydd graffeg yn unig os na ellir trin y peth yn y siarad.
- Mae gorchymyn siarad i gloi neu agor yn gynnig fel unrhyw un arall ac mae’n mynd trwy bŵer gwirio AI-OS.
- Ansicrwydd = gweithred wedi ei gwahardd (chwmpas methu), fel ym mhobman yn AI-OS.
- Mae cloddiau’n glynu wrth arteffactau, nid at bigmentau. Mae elfen weledol yn ddarlunio, nid sylwedd: dim ond pethau â hunaniaeth a gwiradwyedd y gellir eu cloi — arteffact yn y storio cadwynog hashnod. Pan mae defnyddiwr yn dweud “cloi hwn” yn y siarad, mae’r UI yn ei gyfieithu i’r arteffact sy’n cael ei ddarlunio ar ei ôl; mae’r angen yn cael ei gwmpasu gan gloi gweithle/arteffact, ac nid yw rheol ar wahân i gloi elfen weledol yn cael ei hychwanegu (yn unol â’r gormod o bapurwaith wrth ychwanegu). Mae cyfluniad y defnyddiwr yr hoffai ei gadw hefyd yn cael ei sgrîncio fel arteffact ac yn mynd i’r storio unigol. Nid yw cromen y rhyngwyneb (botymau, panelau, lluniad) yn safon, ond yn weithrediad (egwyddor 6), ac nid yw’n nod y clo yn y sbesifficatio.

Cwestiynau agored: maint clo islaw’r gweithle; amodau dadgloi gweithle; cyd-ddealltwriaeth cyflynyddoedd clo gweithle gyda’r pŵer gwirio ac â’r modd dirywiedig.

## Perthynas â AI-OS

Mae Chat-first UI yn brosiect ar wahân, yn cael ei ddatblygu o dan yr un pensaernïaeth a rheolau â [AI-OS](https://github.com/nikiminchev/AI-OS), ond yn annibynnol: un sbesifficatio agored, gweithrediadau cystadleuol, allanfudiad yn agored bob amser. Nid yw dim yn y ddogfen hon yn drosysgrifio unrhyw rheol AI-OS.