# Chat-first UI — v0.1.0

25. desember 2026 | Grunnleggende dokumentasjon | © Den europeiske union (2026)

**Chat-first UI** er brukergrensesnittprosjektet til [AI-OS](https://github.com/nikiminchev/AI-OS) — et eget prosjekt, utviklet under samme arkitektur og regler, men uavhengig: én åpen spesifikasjon, konkurrerende implementeringer (ARM-prinsippet), inkludert uavhengige grensesnittimplementeringer.

Dets ledende prinsipp er **Samtale først, ikke grensesnitt først**: hvis AI-en kan levere det i samtale, trengs ingen annen grensesnitt. Det primære grensesnittet er samtale; et grafisk grensesnitt bygges kun for det samtalen ikke kan håndtere.
Dette pakket er en publiseringskandidat, ikke en sertifisert implementering.

## Prinsipper

Se [prinsipper](PRINCIPLES.md). Kort oppsummert:

- **Samtale først, ikke grensesnitt først.** Samtale er det primære grensesnittet.
- **Én skjerm, én oppgave.** Behov → resultater → valg, ikke en katalog over alt.
- **Gradvis avdekking.** Den enkleste veien er standard og synlig; alt annet åpnes etter behov.
- **Lag, ikke ensartethet.** Brukerlag, integratorlag, implementeringslag.
- **Byråkratisk tilleggsprosess.** En ny funksjon må være oppdagbar uten opplæring.
- **Brukervennlighet er implementering, ikke standard.** Spesifikasjonen definerer hva brukeren må kunne gjøre; implementeringer konkurrerer om hvordan det ser ut.
- **Universell tilgjengelighet.** Bært sammen med [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — uavhengighet av operativsystem, grafisk miljø, enheter, sansemessige evner, plassering og protokoller.
- **Applikasjonslås.** Applikasjoner kan låses og låses opp; regelen er strengt tilleggsbasert og opphever ingen andre regler. Som standard skjer dette i samtale, og passerer AI-OS-verifiseringsporten som ethvert annet forslag.

## Relaterte prosjekter

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI-operativsystemet dette prosjektet leverer grensesnittet for.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — relatert, uavhengig prosjekt om universell, tilgjengelig, sikker og feiltolerant interaksjon.

## Opphavsrett og bidragsytere

Opphavsmann og prosjektstarter: Nikolay Marinov Minchev.
Utviklet med assistanse fra Vibe (Mistral AI, GLM). Se [AUTHORS.md](AUTHORS.md).

## Lisensiering og rettigheter

Dokumentasjon: CC BY-SA 4.0. Tilegnet Den europeiske union — © Den europeiske union (2026), med krav om kildehenvisning. Se [LICENSE.md](LICENSE.md).

Språk: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Endringshistorikk: [CHANGELOG.md](CHANGELOG.md).

**Hvis ikke meg, hvem da? Hvis ikke nå, når?**