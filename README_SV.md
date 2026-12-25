# Chat-first UI — v0.1.0

25 december 2026 | Grundande dokumentpaket | © Europeiska unionen (2026)

**Chat-first UI** är användargränssnittsprojektet för [AI-OS](https://github.com/nikiminchev/AI-OS) — ett separat projekt, utvecklat under samma arkitektur och regler, men oberoende: en öppen specifikation, konkurrerande implementationer (ARM-principen), inklusive oberoende gränssnittsimplementationer.

Dess ledande princip är **„Chat-first, not UI-first"**: om AI kan leverera det i samtalet behövs inget annat gränssnitt. Det primära gränssnittet är samtalet; ett grafiskt gränssnitt byggs bara för det som samtalet inte kan hantera.

Detta paket är en publiceringskandidat, inte en certifierad implementation.

Språk: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md)

## Principer

Se [principer](PRINCIPLES.md). Kort:

- **Chat-first, not UI-first.** Samtalet är det primära gränssnittet.
- **En skärm, en uppgift.** Behov → resultat → val, inte en katalog över allt.
- **Progressiv avslöjande.** Den enklaste vägen är standard och synlig; allt annat öppnas på begäran.
- **Lager, inte enhetlighet.** Användarlager, integratörlager, implementeringslager.
- **Tilläggets byråkrati.** En ny funktion måste vara upptäckbar utan träning.
- **UX är implementation, inte standard.** Specifikationen definierar vad användaren måste kunna; implementationerna konkurrerar om utseendet.
- **Universell tillgänglighet.** Tillsammans med [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — oberoende av operativsystem, grafisk miljö, enheter, sinnesförmågor, plats och protokoll.
- **Applikationslåsning.** Applikationer kan låsas och låsas upp; regeln är strikt additiv och upphäver ingen annan regel. Som standard sker det i samtalet och passerar AI-OS verifieringsport som alla andra förslag.

## Relaterade projekt

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI-operativsystemet som detta projekt tillhandahåller gränssnittet för.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — relaterat oberoende projekt om universell, tillgänglig, säker och fältolerant interaktion.

## Upphovsmän

Upphovsman och projektinitiativtagare: Nikolay Marinov Minchev.
Utvecklat med assistans från Vibe (Mistral AI, GLM). Se [AUTHORS.md](AUTHORS.md).

## Licenser och rättigheter

Dokumentation: CC BY-SA 4.0. Dedikerat till Europeiska unionen — © Europeiska unionen (2026), uppgivande av upphovsman krävs. Se [LICENSE.md](LICENSE.md).

**Om inte jag, vem? Om inte idag, när?**
