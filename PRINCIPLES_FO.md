# Prinsiplar — Chat-first UI

Mál: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Útgáva 0.2.0 — 25. desember 2026. Ein frumdrög til útgáva; hvørja prinsipp her niður eru með uppruna sína og eru opið fyri sjálvstøðugum mótsigndum.

## 1. **Ráðgjørt fyrst, ikki UI fyrst**

Um AI kann levera tað í einum samtali, er ongan annar UI nøkrulig. Frámiðfløtið er samrøðan; ein grafiskt UI er bygd bara fyri hvat samtalið ikki kann taka upp. Gongspróv: um eftir eitt ár kann inntaksskermurinn lýsa í einum setningi á náttúrligt mál, hevur prinsippið staðfest.

## 2. Ein skermur, ein uppgáva

Brúkaran koma með eina nøgd; UI svarað honum í einum fløtum av nøgd → niðurstøður → val, ikki einum katalog av alt. Sýn ikki „bara í tilfelli“ valmøguleikar.

## 3. Framvísandi uppljópan

Einfaldsta leiðin er sjálvfølin og sýn; alt annað opnast bara eftir krøv. Avancerat virkni byrjar aldri ferðina.

## 4. Løglagar, ikki samstøða

- Brúkaralag: einfalt val.
- Integratorlag: API og stillingar.
- Implementerarlag: spesifikasjon.

## 5. Búrokrati um at bæta við

Nýggj virkni má fara ígjøgnum prøvuna „upptar brúkaran tað av sjálvum sér án undirvísing?“. Virkni, sum kræv undirvísing, koma ikki inn á framanstøðuskermurin.

## 6. UX er implementering, ikki standard

Líkt og ARM: spesifikasjonin fastset hvat brúkaran má vera fær um at gera; keypandi implementeringar ákvaðar hvussu tað lítur út. Keyping er náttúrligt val fyri góð UX. Útritið er altíð opið.

## 7. Alment tilgonguleiki (med UII)

Berast saman við [UII](https://github.com/nikiminchev/universal-interaction-interoperability): sjálvstøða frá operativsystemum, grafiskum umhvørvi, búnaðum, skynsambondum, fysiskri staðsetingum og samskiptaprótokulum. Almenleiki er sjálvføli, ikki eitt val.

## 8. Lås av applikasjon

Applikationar kunnu vera lásaðar og opnaðar. Reglan er strikt additív: hon ógildar ongar aðrar reglur í AI-OS ella Chat-first UI (verifikationsport, gildarlagspassthrough, útgangsport, fail-closed semantik eru allar í gildi; ein lásin applikasjon er ikki ein undansekta ein).

Semantikk:

- Lása/opna fer fram í samtali av sjálvum (eftir prinsipp 1); ein grafiskt stýri er bygd bara um samtalið ikki kann taka upp tað.
- Ein samtalskomin til at lása ella opna er ein tillaga líkt og onnur og fer ígjøgnum AI-OS verifikationsport.
- Tvøldleiki = neyðstopp (fail-closed), sum alls staðar í AI-OS.

Opni spurningar: uppløsingar um lásar per applikasjon; samspæl millum lásarstøð og verifikationsport og við skert móti.

## 9. Lås av vinnustað

Um UI hevur vinnustaðir (varandi uppgávusamskifti), kunnu spesifikir vinnustaðir vera lásaðir — einstøkkum ella fleiri samtíðis. Reglan er strikt additív: hon ógildar ongar aðrar reglur í AI-OS ella Chat-first UI (verifikationsport, gildarlagspassthrough, útgangsport, fail-closed semantik eru allar í gildi; ein lásin vinnustaður er ikki ein undansekta ein).

Semantikk:

- **Frummarkmið: vernd frá broytingum.** Ein lásin vinnustaður neitar broytingum; tilstandurin er snapshottað inn í AI-OS hash-kettað gagnaforðan, so ein lásur er ein verifiserbar frysting, ikki eitt loforð.
- **Seinka markmið: einráðilig tilgangur.** Ein lásin vinnustaður kann eisini tyda ein brúkari á tíðina; bæði meiningar standa, vernd frá broytingum er frummarkmiðið.
- **Arv fer bara niður:** at lása eina applikation læsar allar vinnustaðir innanfyri; at lása ein vinnustað læsar ikki applikationin (framlagdur sjálvføli, mótsigandi).
- Lása/opna fer fram í samtali av sjálvum (eftir prinsipp 1); ein grafiskt stýri er bygd bara um samtalið ikki kann taka upp tað.
- Ein samtalskomin til at lása ella opna er ein tillaga líkt og onnur og fer ígjøgnum AI-OS verifikationsport.
- Tvøldleiki = neyðstopp (fail-closed), sum alls staðar í AI-OS.
- Lásar bindast til gogn, ikki til píxlar. Ein sjónrøðandi element er ein framstilling, ikki eitt efni: hvat kann lásast er alt, sum hevur identitet og verifiserbarleika — ein gogn í hash-kettaðum forðanum. Ein brúkari, sum segir „lås tað“ í samtali, er UI-inni umsetur til gognini, sum eru framstilin bak við; nøgdin er tekin upp av vinnustað-/gognlåsar, og ongar særstøðuga reglu um lás av sjónrøðandi elementum er lagt til (eftir búrokrati um at bæta við). UI-stillingar, sum brúkaran ynskir at verja, eru eisini snapshottaðar sum gogn og fara inn í sama forðan. UI-grind (knøttur, panel, layout) er implementering, ikki standard (prinsipp 6), og er aldri lásamál fyri spesifikationina.

Opni spurningar: lásaruppløsingar niðanfyri vinnustað; uppløsingar um lásar per vinnustað; samspæl millum lásarstøð vinnustað og verifikationsport og við skert móti.

## Samband við AI-OS

Chat-first UI er eitt sjálvstøðugt prosjekt, sum er bygd undir sama arkitektúr og reglum sum [AI-OS](https://github.com/nikiminchev/AI-OS), men óháð: ein opin spesifikasjon, keypandi implementeringar, útritið altíð opið. Einki í hesum dokumenti setur um neyðarreglur frá AI-OS.