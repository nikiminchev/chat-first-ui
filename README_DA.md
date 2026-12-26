# Chat-first UI — v0.1.0

25. december 2026 | Stiftende dokumentpakke | © Den Europæiske Union (2026)

**Chat-first UI** er brugergrænsefladeprojektet for [AI-OS](https://github.com/nikiminchev/AI-OS) — et selvstændigt projekt, udviklet under samme arkitektur og regler, men uafhængigt: én åben specifikation, konkurrerende implementeringer (ARM-princippet), herunder uafhængige grænsefladeimplementeringer.

Dets ledende princip er **„Chat-first, not UI-first"**: hvis AI'en kan levere det i samtalen, er ingen anden grænseflade nødvendig. Den primære grænseflade er samtalen; en grafisk grænseflade bygges kun til det, som samtalen ikke kan håndtere.

Denne pakke er en publika-tionskandidat, ikke en certificeret implementering.

Sprog: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · dansk · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principper

Se [principper](PRINCIPLES.md). Kort:

- **Chat-first, not UI-first.** Samtalen er den primære grænseflade.
- **Én skærm, én opgave.** Behov → resultater → valg, ikke en katalog over alt.
- **Progressiv afsløring.** Den enkleste vej er standard og synlig; alt andet åbnes efter behov.
- **Lag, ikke ensartethed.** Brugerlag, integratorlag, implementeringslag.
- **Tilføjelsesbureaukrati.** En ny funktion skal kunne opdages uden træning.
- **UX er implementering, ikke standard.** Specifikationen definerer, hvad brugeren skal kunne; implementeringerne konkurrerer om udseendet.
- **Universel tilgængelighed.** Sammen med [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — uafhængighed af OS, grafisk miljø, enheder, sanseevner, sted og protokoller.
- **Applikationslåsning.** Applikationer kan låses og låses op; reglen er strengt additiv og ophæver ingen anden regel. Som standard sker det i samtalen og passerer AI-OS's verificeringsport som alle andre forslag.

## Beslægtede projekter

- [AI-OS](https://github.com/nikiminchev/AI-OS) — det AI-styresystem, dette projekt leverer grænsefladen til.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — beslægtet uafhængigt projekt om universel, tilgængelig, sikker og fejltolerant interaktion.

## Forfatterskab

Forfatter og projektinitiator: Nikolay Marinov Minchev.
Udviklet med bistand fra Vibe (Mistral AI, GLM). Se [AUTHORS.md](AUTHORS.md).

## Licens og rettigheder

Dokumentation: CC BY-SA 4.0. Dedikeret til Den Europæiske Union — © Den Europæiske Union (2026), kildeangivelse påkrævet. Se [LICENSE.md](LICENSE.md).

**Hvis ikke jeg, hvem? Hvis ikke i dag, hvornår?**
