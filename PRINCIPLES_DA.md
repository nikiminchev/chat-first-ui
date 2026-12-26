# Principper — Chat-first UI

Sprog: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25. december 2026. Publiceringskandidat; hvert princip nedenfor bærer sin oprindelse og er åbent for uafhængig tilbagevisning.

## 1. Chat først, ikke UI først

Hvis AI kan levere det i samtalen, er ingen anden brugerflade nødvendig. Den primære flade er samtalen; en grafisk flade bygges kun til det, samtalen ikke kan håndtere. Overlevelsestest: hvis hovedindgangen om et år kan beskrives i én sætning på naturligt sprog, overlevede princippet.

## 2. Én skærm, én opgave

Brugeren kommer med et behov; UI'en svarer med et flow behov → resultater → valg, ikke med et katalog over alt. Vis aldrig „for en sikkerheds skyld"-valgmuligheder.

## 3. Progressiv afsløring

Den enkleste vej er standard og synlig; alt andet åbnes kun på forespørgsel. Avanceret funktionalitet begynder aldrig rejsen.

## 4. Lag, ikke ensartethed

- Brugerlag: enkelt valg.
- Integratorlag: API og konfiguration.
- Implementatorlag: specifikation.

## 5. Tilføjelsens bureaukrati

En ny funktion skal bestå testen „opdager brugeren den uden træning?" Funktioner der kræver træning, kommer ikke ind på hovedskærmen.

## 6. UX er implementering, ikke standard

Som ARM: specifikationen definerer, hvad brugeren skal kunne; konkurrerende implementeringer beslutter, hvordan det ser ud. Konkurrencen er den naturlige udvælgelse for god UX. Udgangen er altid åben.

## 7. Universel tilgængelighed (med UII)

Båret sammen med [UII](https://github.com/nikiminchev/universal-interaction-interoperability): uafhængighed af operativsystemer, grafiske miljøer, enheder, sanseevner, fysisk placering og kommunikationsprotokoller. Universalitet som standard, ikke ved udtrykkelig bestemmelse.

## 8. Låsning af applikationer

Applikationer kan låses og låses op. Reglen er strengt additiv: den ophæver ingen anden regel i AI-OS eller Chat-first UI (verifikationsporten, værdilagets gennemgang, udgangsporten og fail-closed-semantikken består; en låst applikation er ikke en undtaget applikation).

Semantik:

- Låsning/oplåsning sker som standard i samtalen (princip 1); en grafisk kontrol bygges kun, hvis samtalen ikke kan håndtere det.
- En kommando i samtalen om at låse eller låse op er et forslag som ethvert andet og passerer AI-OS' verifikationsport.
- Tvil = handling nægtet (fail-closed), som overalt i AI-OS.

Åbne spørgsmål: oplåsningsbetingelser pr. applikation; låsetilstandenes samspil med verifikationsporten og med degraderet tilstand.

## 9. Låsning af arbejdspladser

Hvis UI'en har arbejdspladser (vedvarende opgavekontekster), kan specifikke arbejdspladser låses — enkeltvis eller flere på én gang. Reglen er strengt additiv: den ophæver ingen anden regel i AI-OS eller Chat-first UI (verifikationsporten, værdilagets gennemgang, udgangsporten og fail-closed-semantikken består; en låst arbejdsplads er ikke en undtaget arbejdsplads).

Semantik:

- **Primære formål: beskyttelse mod ændring.** En låst arbejdsplads nægter ændringer; dens tilstand gemmes som øjebliksbillede i AI-OS' hash-kædede artefaktlager, så en lås er en verificerbar frysning, ikke et løfte.
- **Sekundære formål: eksklusiv adgang.** En låst arbejdsplads kan også betyde én operatør ad gangen; begge betydninger gælder, beskyttelsen mod ændring er den primære.
- **Arv flyder kun nedad:** at låse en applikation låser alle dens arbejdspladser; at låse en arbejdsplads låser ikke applikationen (forslagen standardssemantik, tilbagevisningsbar).
- Låsning/oplåsning sker som standard i samtalen (princip 1); en grafisk kontrol bygges kun, hvis samtalen ikke kan håndtere det.
- En kommando i samtalen er et forslag som ethvert andet og passerer AI-OS' verifikationsport.
- Tvil = handling nægtet (fail-closed), som overalt i AI-OS.
- Låse bindes til artefakter, ikke til pixels. Et visuelt element er en rendering, ikke en substans: låst kan kun det, der har identitet og verificerbarhed — en artefakt i det hash-kædede lager. „Lås dette" i samtalen oversættes af UI'en til den artefakt, der i øjeblikket renderes bag den; behovet dækkes af låsning af arbejdsplads/artefakt, og ingen separat regel for visuelle elementer tilføjes (i henhold til tilføjelsens bureaukrati). En UI-konfiguration, som brugeren vil bevare, gemmes også som artefakt og går ind i samme lager. Fladens chrome (knapper, paneler, layout) er implementering, ikke standard (princip 6), og er aldrig specifikationens låsmål.

Åbne spørgsmål: låsgranularitet under arbejdspladsen; oplåsningsbetingelser pr. plads; låsetilstandenes samspil med verifikationsporten og med degraderet tilstand.

## Forhold til AI-OS

Chat-first UI er et separat projekt, udviklet under samme arkitektur og regler som [AI-OS](https://github.com/nikiminchev/AI-OS), men uafhængigt: én åben specifikation, konkurrerende implementeringer, udgangen altid åben. Intet i dette dokument ophæver nogen AI-OS-regel.
