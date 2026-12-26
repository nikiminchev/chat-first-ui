# Chat-first UI — v0.1.0

2026. gada 25. decembris | Dibinājuma dokumentu kopa | © Eiropas Savienība (2026)

**Chat-first UI** ir [AI-OS](https://github.com/nikiminchev/AI-OS) lietotāja saskarnes projekts — atsevišķs projekts, kas izstrādāts saskaņā ar to pašu arhitektūru un noteikumiem, bet neatkarīgi: viena atvērta specifikācija, konkurējošas implementācijas (ARM princips), tostarp neatkarīgas saskarnes implementācijas.

Tā vadības princips ir **„Chat-first, not UI-first"**: ja MI to var nodarīt sarunā, nekāda cita saskarne nav vajadzīga. Primārā saskarne ir saruna; grafiskā saskarne tiek būvēta tikai tam, ko saruna nespēj apstrādāt.

Šī pakete ir publicēšanas kandidāts, nevis sertificēta implementācija.

Valodas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principi

Skatiet [principus](PRINCIPLES.md). Īsi:

- **Chat-first, not UI-first.** Saruna ir primārā saskarne.
- **Viens ekrāns, viens uzdevums.** Vajadzība → rezultāti → izvēle, nevis visa katalogs.
- **Progresīva atklāšana.** Vienkāršākais ceļš ir noklusējums un redzams; viss cits atveras pēc pieprasījuma.
- **Slāņi, ne viendabība.** Lietotāju slānis, integratoru slānis, implementētāju slānis.
- **Pievienošanas birokrātija.** Jaunai funkcijai jābūt atrodamai bez apmācības.
- **UX ir implementācija, ne standarts.** Specifikācija nosaka, ko lietotājam jāvar darīt; implementācijas konkurē izskatā.
- **Universāla pieejamība.** Kopā ar [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — neatkarība no OS, grafiskās vides, ierīcēm, maņu spējām, atrašanās vietas un protokoliem.
- **Lietojumprogrammu bloķēšana.** Lietojumprogrammas var bloķēt un atbloķēt; noteikums ir stingri aditīvs un neatceļ nevienu citu noteikumu. Pēc noklusējuma tas notiek sarunā un iziet AI-OS verifikācijas vārtus kā jebkurš priekšlikums.

## Saistītie projekti

- [AI-OS](https://github.com/nikiminchev/AI-OS) — MI operētājsistēma, kurai šis projekts nodrošina saskarni.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — saistīts neatkarīgs projekts par universālu, pieejamu, drošu un kļūdu toleranta interakciju.

## Autorība

Projekta autors un iniciators: Nikolay Marinov Minchev.
Izstrādāts ar Vibe (Mistral AI, GLM) palīdzību. Skatiet [AUTHORS.md](AUTHORS.md).

## Licences un tiesības

Dokumentācija: CC BY-SA 4.0. Veltīts Eiropas Savienībai — © Eiropas Savienība (2026), ar obligātu atsauci uz autoru. Skatiet [LICENSE.md](LICENSE.md).

**Ja ne es, tad kas? Ja ne šodien, tad kad?**
