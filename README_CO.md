# Chat-first UI — v0.1.0

25 di dicembri 2026 | Documenti fundatori | © Unione Europea (2026)

**Interfaccia à a Chjatta** hè u prughjettu d’interfaccia d’utilizatore di [AI-OS](https://github.com/nikiminchev/AI-OS) — un prughjettu separat, sviluppatu sott’à a listessa architettura è e listesse regule, ma indipindente : una spezzificazione aperta, implementazioni in cumpetizione (u principiu ARM), chì includenu implementazioni d’interfaccia indipindenti.

U so principiu dirittore hè **Chat-first, not UI-first** : s’ellu l’IA pò furnisce in chjatta, nisuna altra interfaccia hè necessaria. L’interfaccia primariu hè a cunsultazione ; una interfaccia grafica hè custruita solu per ciò chì a chjatta ùn pò micca gestisce.
Stu pacchettu hè un candidatu à a publicazione, micca un’implementazione certificata.

## Principii

Vedi [principii](PRINCIPLES.md). In breve :

- **Chat-first, not UI-first.** A cunsultazione hè l’interfaccia primariu.
- **Una sola schermata, un solu compitu.** Bisognu → risultati → scelta, micca un catalugu di tuttu.
- **Rivelazione prugressiva.** U caminu u più simplice hè u predefinitu è visibile ; tuttu u restu si apre à dumanda.
- **Livelli, micca uniformità.** Livellu d’utilizatore, livellu d’integratore, livellu d’implementatore.
- **Burocrazia di a ddetta.** Una nova funzione deve esse scuperta senza furmazione.
- **L’UX hè implementazione, micca standard.** A spezzificazione definisce ciò chì l’utilizatore deve pudè fà ; e implementazioni sò in cumpetizione nantu à l’aspettu.
- **Accessibilità universale.** Purtatu inseme cù [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — indipendenza da u sistema operativu, l’ambiente graficu, i dispositi, e capacità sensoriali, a pusizione è i prutocolli.
- **Bloccaggio di l’applicazione.** E applicazioni ponu esse bloccate è sbloccate ; a regula hè strettamente additiva è ùn annulla nisuna altra regula. Di default, questu si face in chjatta, è passa a porta di verifica di AI-OS cum’è qualsiasi altra pruposta.

## Prughjetti ligati

- [AI-OS](https://github.com/nikiminchev/AI-OS) — u sistema operativu d’IA per u quale stu prughjettu furnisce l’interfaccia.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — prughjettu ligatu, indipindente, nantu à l’interazzione universale, accessibile, sicura è tollerante à l’errore.

## Autori

Autore è iniziatore di u prughjettu : Nikolay Marinov Minchev.
Sviluppatu cù l’assistenza di Vibe (Mistral AI, GLM). Vedi [AUTHORS.md](AUTHORS.md).

## Licenza è diritti

Documentazione : CC BY-SA 4.0. Dedicata à l’Unione Europea — © Unione Europea (2026), cù attribuzione necessaria. Vedi [LICENSE.md](LICENSE.md).

Lingue: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Cambiamenti : [CHANGELOG.md](CHANGELOG.md).

**S’ellu ùn hè micca mè, chì ? S’ellu ùn hè micca oghje, quandu ?**