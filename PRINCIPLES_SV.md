# Principer — Chat-first UI

Språk: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 december 2026. Publikationskandidat; varje princip nedan bär sitt ursprung och är öppen för oberoende vederläggning.

## 1. Chatt först, inte UI först

Om AI kan leverera det i samtalet behövs inget annat gränssnitt. Det primära gränssnittet är samtalet; ett grafiskt gränssnitt byggs bara för det som samtalet inte kan hantera. Överlevnadstest: om huvudingången om ett år kan beskrivas i en mening på naturligt språk, överlevde principen.

## 2. En skärm, en uppgift

Användaren kommer med ett behov; UI svarar med flödet behov → resultat → val, inte med en katalog av allt. Visa aldrig alternativ „ifall att".

## 3. Stegrad avslöjning

Den enklaste vägen är standard och synlig; allt annat öppnas bara på begäran. Avancerad funktionalitet inleder aldrig resan.

## 4. Lager, inte likformighet

- Användarlager: enkelt val.
- Integratörslager: API och konfiguration.
- Implementörslager: specifikation.

## 5. Tilläggens byråkrati

En ny funktion måste klara testet „upptäcker användaren den utan utbildning?" Funktioner som kräver utbildning kommer inte in på huvudskärmen.

## 6. UX är implementering, inte standard

Som ARM: specifikationen definierar vad användaren måste kunna; konkurrerande implementeringar bestämmer hur det ser ut. Konkurrensen är det naturliga urvalet för god UX. Utgången är alltid öppen.

## 7. Universell tillgänglighet (med UII)

Buren tillsammans med [UII](https://github.com/nikiminchev/universal-interaction-interoperability): oberoende av operativsystem, grafiska miljöer, enheter, sinnesförmågor, fysisk plats och kommunikationsprotokoll. Universalitet som standard, inte genom uttrycklig bestämmelse.

## 8. Applikationslåsning

Applikationer kan låsas och låsas upp. Regeln är strikt additiv: den upphäver ingen annan regel i AI-OS eller Chat-first UI (verifieringsporten, värdeskiktets passagen, utgångsporten och fail-closed-semantiken består; en låst applikation är inte en befriad applikation).

Semantik:

- Låsning/upplåsning sker som standard i samtalet (princip 1); en grafisk kontroll byggs bara om samtalet inte kan hantera det.
- Ett kommando i samtalet att låsa eller låsa upp är ett förslag som varje annat och passerar AI-OS verifieringsport.
- Tvetydighet = åtgärd nekad (fail-closed), som överallt i AI-OS.

Öppna frågor: upplåsningsvillkor per applikation; låstillståndens samspel med verifieringsporten och med degraderat läge.

## 9. Låsning av arbetsytor

Om UI:t har arbetsytor (beständiga uppgiftskontexter) kan specifika arbetsytor låsas — individuellt eller flera på en gång. Regeln är strikt additiv: den upphäver ingen annan regel i AI-OS eller Chat-first UI (verifieringsporten, värdeskiktets passagen, utgångsporten och fail-closed-semantiken består; en låst arbetsyta är inte en befriad arbetsyta).

Semantik:

- **Huvudsyfte: skydd mot förändring.** En låst arbetsyta vägrar ändringar; dess tillstånd fångas som ögonblicksbild i AI-OS hash-kedjade artefaktlager, så att ett lås är en verifierbar frysning, inte ett löfte.
- **Sekundärt syfte: exklusiv åtkomst.** En låst arbetsyta kan också betyda en operatör i taget; båda betydelserna gäller, skyddet mot förändring är det huvudsakliga.
- **Arv flyter bara nedåt:** att låsa en applikation låser alla dess arbetsytor; att låsa en arbetsyta låser inte applikationen (föreslagen standardsemantik, vederläggningsbar).
- Låsning/upplåsning sker som standard i samtalet (princip 1); en grafisk kontroll byggs bara om samtalet inte kan hantera det.
- Ett kommando i samtalet är ett förslag som varje annat och passerar AI-OS verifieringsport.
- Tvetydighet = åtgärd nekad (fail-closed), som överallt i AI-OS.
- Lås binds vid artefakter, inte vid pixlar. Ett visuellt element är en rendering, inte en substans: låsas kan bara det som har identitet och verifierbarhet — en artefakt i det hash-kedjade lagret. „Lås detta" i samtalet översätts av UI:t till artefakten som för närvarande renderas bakom det; behovet täcks av låsning av arbetsyta/artefakt, och ingen separat regel för visuella element läggs till (enligt tilläggens byråkrati). En UI-konfiguration som användaren vill bevara fångas också som artefakt och går in i samma lager. Gränssnittets chrome (knappar, paneler, layout) är implementering, inte standard (princip 6), och är aldrig specifikationens låsmål.

Öppna frågor: låsgranularitet under arbetsytan; upplåsningsvillkor per arbetsyta; låstillståndens samspel med verifieringsporten och med degraderat läge.

## Relation till AI-OS

Chat-first UI är ett separat projekt, utvecklat under samma arkitektur och regler som [AI-OS](https://github.com/nikiminchev/AI-OS), men oberoende: en öppen specifikation, konkurrerande implementeringar, utgången alltid öppen. Inget i detta dokument upphäver någon AI-OS-regel.
