# Principi — Chat-first UI

Lingue: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versione 0.2.0 — 25 dicembre 2026. Candidato alla pubblicazione; ogni principio che segue porta la propria origine ed è aperto a confutazione indipendente.

## 1. Chat prima, UI dopo

Se l’AI può offrirlo nella conversazione, non serve nessun’altra interfaccia. L’interfaccia primaria è la conversazione; un’interfaccia grafica si costruisce solo per ciò che la chat non può gestire. Prova di sopravvivenza: se tra un anno l’ingresso principale si può descrivere in una frase in linguaggio naturale, il principio è sopravvissuto.

## 2. Uno schermo, un compito

L’utente arriva con un bisogno; la UI risponde con un flusso bisogno → risultati → scelta, non con un catalogo di tutto. Non mostrare mai opzioni „nel caso in cui".

## 3. Rivelazione progressiva

Il percorso più semplice è predefinito e visibile; tutto il resto si apre solo su richiesta. La funzionalità avanzata non inizia mai il viaggio.

## 4. Strati, non uniformità

- Strato utente: scelta semplice.
- Strato integratore: API e configurazione.
- Strato implementatore: specifica.

## 5. Burocrazia dell’addizione

Una nuova funzione deve superare la prova „l’utente la scopre senza formazione?" Le funzioni che richiedono formazione non entrano nella schermata principale.

## 6. La UX è implementazione, non standard

Come ARM: la specifica definisce cosa l’utente deve poter fare; le implementazioni concorrenti decidono come appare. La concorrenza è la selezione naturale per una buona UX. L’uscita è sempre aperta.

## 7. Accessibilità universale (con UII)

Portato insieme a [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendenza da sistemi operativi, ambienti grafici, dispositivi, capacità sensoriali, luogo fisico e protocolli di comunicazione. Universalità per default, non per disposizione esplicita.

## 8. Blocco delle applicazioni

Le applicazioni possono essere bloccate e sbloccate. La regola è strettamente additiva: non annulla nessun’altra regola di AI-OS o di Chat-first UI (porta di verifica, passaggio dello strato dei valori, porta di uscita e semantica fail-closed restano in vigore; un’applicazione bloccata non è un’applicazione esentata).

Semantica:

- Blocco/sblocco avviene per default nella conversazione (principio 1); un controllo grafico si costruisce solo se la chat non può gestirlo.
- Un comando in conversazione di blocco o sblocco è una proposta come un’altra e passa la porta di verifica di AI-OS.
- Ambiguità = azione negata (fail-closed), come ovunque in AI-OS.

Questioni aperte: condizioni di sblocco per applicazione; interazione degli stati di blocco con la porta di verifica e con la modalità degradata.

## 9. Blocco dei luoghi di lavoro

Se la UI ha luoghi di lavoro (contesti di attività persistenti), luoghi di lavoro specifici possono essere bloccati — singolarmente o più insieme. La regola è strettamente additiva: non annulla nessun’altra regola di AI-OS o di Chat-first UI (porta di verifica, passaggio dello strato dei valori, porta di uscita e semantica fail-closed restano in vigore; un luogo bloccato non è un luogo esentato).

Semantica:

- **Scopo primario: protezione dal cambiamento.** Un luogo di lavoro bloccato rifiuta le modifiche; il suo stato viene istantaneato nel deposito artefatti a catena hash di AI-OS, così un blocco è un congelamento verificabile, non una promessa.
- **Scopo secondario: accesso esclusivo.** Un luogo bloccato può anche significare un operatore alla volta; entrambi i significati valgono, la protezione dal cambiamento è il principale.
- **L’eredità fluisce solo verso il basso:** bloccare un’applicazione blocca tutti i suoi luoghi di lavoro; bloccare un luogo di lavoro non blocca l’applicazione (semantica proposta per default, confutabile).
- Blocco/sblocco avviene per default nella conversazione (principio 1); un controllo grafico si costruisce solo se la chat non può gestirlo.
- Un comando in conversazione è una proposta come un’altra e passa la porta di verifica di AI-OS.
- Ambiguità = azione negata (fail-closed), come ovunque in AI-OS.
- I blocchi si legano agli artefatti, non ai pixel. Un elemento visivo è un rendering, non una sostanza: può essere bloccato solo ciò che ha identità e verificabilità — un artefatto nel deposito a catena hash. „Blocca questo" nella conversazione viene tradotto dalla UI all’artefatto attualmente renderizzato dietro di esso; il bisogno è coperto dal blocco di luogo di lavoro/artefatto, e non si aggiunge una regola separata per gli elementi visivi (per la burocrazia dell’addizione). Una configurazione della UI che l’utente vuole conservare viene egualmente istantaneata come artefatto ed entra nello stesso deposito. Il chrome dell’interfaccia (pulsanti, pannelli, disposizione) è implementazione, non standard (principio 6), e non è mai un obiettivo di blocco della specifica.

Questioni aperte: granularità del blocco sotto il luogo di lavoro; condizioni di sblocco per luogo; interazione degli stati di blocco con la porta di verifica e con la modalità degradata.

## Rapporto con AI-OS

Chat-first UI è un progetto separato, sviluppato sotto la stessa architettura e le stesse regole di [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendente: una specifica aperta, implementazioni concorrenti, l’uscita sempre aperta. Nulla in questo documento annulla nessuna regola di AI-OS.
