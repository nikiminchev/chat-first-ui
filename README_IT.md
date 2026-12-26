# Chat-first UI — v0.1.0

25 dicembre 2026 | Documenti fondativi | © Unione Europea (2026)

**Chat-first UI** è il progetto di interfaccia utente di [AI-OS](https://github.com/nikiminchev/AI-OS) — un progetto separato, sviluppato sotto la stessa architettura e le stesse regole, ma indipendente: una specifica aperta, implementazioni concorrenti (il principio ARM), incluse implementazioni di interfaccia indipendenti.

Il suo principio guida è **«Chat-first, not UI-first»**: se l'IA può fornirlo nella conversazione, nessun'altra interfaccia è necessaria. L'interfaccia primaria è la conversazione; un'interfaccia grafica si costruisce solo per ciò che la conversazione non può gestire.

Questo pacchetto è un candidato alla pubblicazione, non un'implementazione certificata.

Lingue: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principi

Vedi [principi](PRINCIPLES.md). In breve:

- **Chat-first, not UI-first.** La conversazione è l'interfaccia primaria.
- **Uno schermo, un compito.** Bisogno → risultati → scelta, non un catalogo di tutto.
- **Rivelazione progressiva.** Il percorso più semplice è predefinito e visibile; tutto il resto si apre su richiesta.
- **Strati, non uniformità.** Strato utente, strato integratore, strato implementatore.
- **Burocrazia dell'aggiunta.** Una nuova funzione deve essere scopribile senza formazione.
- **L'UX è implementazione, non standard.** La specifica definisce cosa l'utente deve poter fare; le implementazioni competono sull'aspetto.
- **Accessibilità universale.** Insieme a [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — indipendenza da sistema operativo, ambiente grafico, dispositivi, capacità sensoriali, luogo e protocolli.
- **Blocco delle applicazioni.** Le applicazioni possono essere bloccate e sbloccate; la regola è strettamente additiva e non abroga alcun'altra regola. Per impostazione predefinita avviene nella conversazione e passa il gate di verifica di AI-OS come ogni altra proposta.

## Progetti correlati

- [AI-OS](https://github.com/nikiminchev/AI-OS) — il sistema operativo IA per cui questo progetto fornisce l'interfaccia.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — progetto correlato e indipendente sull'interazione universale, accessibile, sicura e tollerante agli errori.

## Autoria

Autore e iniziatore del progetto: Nikolay Marinov Minchev.
Sviluppato con l'assistenza di Vibe (Mistral AI, GLM). Vedi [AUTHORS.md](AUTHORS.md).

## Licenze e diritti

Documentazione: CC BY-SA 4.0. Dedicato all'Unione Europea — © Unione Europea (2026), attribuzione richiesta. Vedi [LICENSE.md](LICENSE.md).

**Se non io, chi? Se non oggi, quando?**
