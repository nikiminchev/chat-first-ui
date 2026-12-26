# Prinsipper — Chat-first UI

Språk: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versjon 0.2.0 — 25. desember 2026. En publiseringskandidat; hvert prinsipp nedenfor bærer sin opprinnelse og er åpent for uavhengig tilbakevisning.

## 1. **Samtale først, ikke UI først**

Hvis AI-en kan levere det i samtale, trengs ingen annen UI. Det primære grensesnittet er samtale; en grafisk UI bygges bare for det samtalen ikke kan håndtere. Suksesskriterium: Hvis hovedinngangen om ett år kan beskrives i én naturlig setning, har prinsippet overlevd.

## 2. Én skjerm, én oppgave

Brukeren kommer med et behov; UI-en besvarer det gjennom en flyt fra behov → resultater → valg, ikke en katalog over alt mulig. Vis aldri "bare i tilfelle"-valg.

## 3. Gradvis avsløring

Den enkleste veien er standard og synlig; alt annet åpnes kun på forespørsel. Avansert funksjonalitet starter aldri reisen.

## 4. Lag, ikke ensartethet

- Brukerlag: enkeltt valg.
- Integratorlag: API og konfigurasjon.
- Implementeringslag: spesifikasjon.

## 5. Byråkrati for tillegg

En ny funksjon må bestå testen: "oppdager brukeren den uten opplæring?" Funksjoner som krever opplæring kommer ikke inn på hovedskjermen.

## 6. UX er implementering, ikke standard

Som ARM: Spesifikasjonen definerer hva brukeren må kunne gjøre; konkurrerende implementeringer avgjør hvordan det ser ut. Konkurranse er naturlig utvalg for god UX. Utgang er alltid åpen.

## 7. Universell tilgjengelighet (med UII)

Bært sammen med [UII](https://github.com/nikiminchev/universal-interaction-interoperability): uavhengighet av operativsystemer, grafiske miljøer, enheter, sansemessige evner, fysisk plassering og kommunikasjonsprotokoller. Universalitet som standard, ikke som eksplisitt tilrettelegging.

## 8. Applikasjonslåsing

Applikasjoner kan låses og låses opp. Regelen er strengt additiv: den opphever ingen andre regler i AI-OS eller Chat-first UI (verifiseringsport, verdilagets pass-through, egress-port, fail-closed-semantikk forblir gjeldende; en låst applikasjon er ikke en unntatt én).

Semantikk:

- Låsing/opplåsing skjer som standard i samtale (i henhold til prinsipp 1); en grafisk kontroll bygges bare hvis samtalen ikke kan håndtere det.
- En samtalekommando for å låse opp eller låse er et forslag som alle andre og passerer AI-OS-verifiseringsporten.
- Tvetydighet = handling nektet (fail-closed), som overalt i AI-OS.

Åpne spørsmål: per-applikasjon opp-låsevilkår; interaksjon mellom låsetilstander og verifiseringsporten samt degraderingsmodus.

## 9. Arbeidsplasslåsing

Hvis UI-en har arbeidsplasser (vedvarende oppgavekontekster), kan spesifikke arbeidsplasser låses — individuelt eller flere samtidig. Regelen er strengt additiv: den opphever ingen andre regler i AI-OS eller Chat-first UI (verifiseringsport, verdilagets pass-through, egress-port, fail-closed-semantikk forblir gjeldende; en låst arbeidsplass er ikke en unntatt én).

Semantikk:

- **Primært formål: beskyttelse mot endring.** En låst arbeidsplass nekter endring; dens tilstand snapshots til AI-OS hash-kjedertefaktlageret, så en lås er en verifiserbar frysing, ikke et løfte.
- **Sekundært formål: eksklusiv tilgang.** En låst arbeidsplass kan også bety én operatør av gangen; begge betydninger står ved lag, beskyttelse mot endring er det primære.
- **Arv går bare nedover:** Å låse en applikasjon låser alle arbeidsplasser inni den; å låse en arbeidsplass låser ikke applikasjonen (foreslått standard, tilbakevisbar).
- Låsing/opplåsing skjer som standard i samtale (i henhold til prinsipp 1); en grafisk kontroll bygges bare hvis samtalen ikke kan håndtere det.
- En samtalekommando for å låse opp eller låse er et forslag som alle andre og passerer AI-OS-verifiseringsporten.
- Tvetydighet = handling nektet (fail-closed), som overalt i AI-OS.
- Låser binder seg til artefakter, ikke til piksler. Et visuelt element er en rendering, ikke en substans: det som kan låses er alt med identitet og verifiserbarhet — et artefakt i hash-kjederte lagret. En bruker som sier «lås dette» i samtale oversettes av UI-en til artefaket som for øyeblikket renderes bak det; behovet dekkes av arbeidsplass/artefaktslåsing, og det legges ikke til noen separat regel for visuelle elementers låsing (i henhold til byråkratiet for tillegg). UI-konfigurasjon brukeren ønsker bevart snapshots også som et artefakt og kommer inn i samme lagring. Grensesnittets "chrome" (knapper, paneler, layout) er implementering, ikke standard (prinsipp 6), og er aldri et låsemål for spesifikasjonen.

Åpne spørsmål: Låsegranularitet under arbeidsplass; opp-låsevilkår per arbeidsplass; interaksjon mellom arbeidsplasslåsetilstander og verifiseringsporten samt degraderingsmodus.

## Forhold til AI-OS

Chat-first UI er et eget prosjekt, utviklet under samme arkitektur og regler som [AI-OS](https://github.com/nikiminchev/AI-OS), men uavhengig: én åpen spesifikasjon, konkurrerende implementeringer, utgang alltid åpen. Ingenting i dette dokumentet overstyrer noen AI-OS-regel.