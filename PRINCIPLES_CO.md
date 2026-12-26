# Principii — Chat-first UI

Lingue: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versione 0.2.0 — 25 d'Avutu 2026. Un candidat à a publicazione; ogni principiu quì sottu porta a so origine è hè apertu à a rifutazione indipendente.

## 1. **Chat-first, micca UI-first**

S'ellu l'IA pò furnisce in chat, nisuna altra UI hè bisognosa. L'interfaccia primariu hè a cunsultazione; una UI grafica hè custruita solu per ciò chì a chat ùn pò micca gestisce. Cuntrollu di successu: s'ellu in un annu u modu d'accessu pò esse descrittu in una sola frasa in lingua naturale, u principiu hà superatu.

## 2. Una sola schermata, un sol compitu

L'utilizatore vene cù un bisognu; a UI risponde attraversu un flussu bisognu → risultati → scelta, micca una lista di tutte e pussibilità. Mai mustrà opzioni "sulu in casu".

## 3. Divulgazione prugressiva

U caminu più simplice hè u default è hè visibile; tuttu l'altru si apre solu à dumanda. E funziunalità avanzate ùn principianu mai u viaghju.

## 4. Strati, micca uniformità

- Stratu di l'utilizatore: scelta simplice.
- Stratu di l'integratore: API è cumpunimentu.
- Stratu di l'implementatore: specificazione.

## 5. Burocrazia di a dizione

Una nova funzione deve superà u test "l'utilizatore a scuperta senza furmazione?". E funziunalità chì richiedenu furmazione ùn entranu micca in a schermata principale.

## 6. L'UX hè implementazione, micca standard

Cumu ARM: a specificazione definisce ciò chì l'utilizatore deve pudè fà; e implementazioni cumpetenti decidenu cumu si mustra. A cumpetizione hè a selezzione naturale per una bona UX. L'esciuta hè sempre aperta.

## 7. Accessibilità universale (cù UII)

Purtatu inseme cù [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendenza da i sistemi operativi, ambienti grafichi, dispositivi, capacità sensoriali, locu fisicu è prutocolli di cunnessione. Universalità di default, micca per furnimentu esplicitu.

## 8. Bloccaggio di l'applicazione

E applicazioni ponu esse bloccate è sbloccate. A regula hè strettamente additiva: ùn annulla nisuna altra regula di AI-OS o di Chat-first UI (porta di verificazione, passaghju di u stratu di valori, porta d'esciuta, semantiche fail-closed restanu in vigore; un'applicazione bloccata ùn hè micca una esente).

Semantiche:

- U bloccaggio/sbloccaggio si face di default in chat (secunnu u principiu 1); un cuntrollu graficu hè custruitu solu s'ella chat ùn pò micca gestisce.
- Un cumandimu in chat per bloccà o sbloccà hè una pruposta cum'è qualsiasi altra è passa a porta di verificazione di AI-OS.
- Ambiguità = azzione rifiutata (fail-closed), cum'è dappertuttu in AI-OS.

Questioni aperte: cundizioni di sbloccaggio per applicazione; interazzione di i stati di bloccu cù a porta di verificazione è cù u modu degradatu.

## 9. Bloccaggio di u locu di travagliu

S'ella UI hà i lochi di travagliu (contesti di compitu persistenti), lochi specifici ponu esse bloccati — individualmente o parechji à u stessu tempu. A regula hè strettamente additiva: ùn annulla nisuna altra regula di AI-OS o di Chat-first UI (porta di verificazione, passaghju di u stratu di valori, porta d'esciuta, semantiche fail-closed restanu in vigore; un locu di travagliu bloccatu ùn hè micca un esentatu).

Semantiche:

- **Scopu primariu: prutezzione da cambiamentu.** Un locu di travagliu bloccatu rifiuta ogni mudificazione; u so statu hè registratu in u magazzinu di l'artifatti hash-chained di AI-OS, cusì un bloccu hè un cungelamentu verificabile, micca una prumessa.
- **Scopu secundariu: accessu esclusivu.** Un locu di travagliu bloccatu pò ancu significà un solu opeartore à u tempu; i dui sensi restanu, a prutezzione da cambiamentu hè u primariu.
- **L'eredità scorre solu in ghjù:** bloccà un'applicazione blocca tutti i lochi di travagliu chì si trovanu dintra; bloccà un locu di travagliu ùn blocca micca l'applicazione (default prupostu, rifutabile).
- U bloccaggio/sbloccaggio si face di default in chat (secunnu u principiu 1); un cuntrollu graficu hè custruitu solu s'ella chat ùn pò micca gestisce.
- Un cumandimu in chat per bloccà o sbloccà hè una pruposta cum'è qualsiasi altra è passa a porta di verificazione di AI-OS.
- Ambiguità = azzione rifiutata (fail-closed), cum'è dappertuttu in AI-OS.
- I blocchi si leganu à l'artifatti, micca à i pixel. Un elementu visuale hè una resa, micca una sustanza: ciò chì pò esse bloccatu hè tuttu ciò chì hà identità è verificabilità — un artifattu in u magazzinu hash-chained. Un utilizatore chì dice "blocca quì" in chat hè traduttu da a UI in l'artifattu attualmente resu daretu; u bisognu hè copertu da u bloccaggio di u locu di travagliu/artifattu, è nisuna regula separata di bloccaggio di l'elementu visuale hè aghjunta (secunnu a burocrazia di a dizione). A cumpunimentazione di a UI chì l'utilizatore vuleia preservà hè parimenti registrata cum'è un artifattu è entra in u stessu magazzinu. U chrome di l'interfaccia (buttuni, pannelli, layout) hè implementazione, micca standard (principiu 6), è ùn hè mai un scopu di bloccaggio di a specificazione.

Questioni aperte: granularità di u bloccu sottu à u locu di travagliu; cundizioni di sbloccaggio per locu di travagliu; interazzione di i stati di bloccu di u locu di travagliu cù a porta di verificazione è cù u modu degradatu.

## Rilazione cù AI-OS

Chat-first UI hè un prughjettu separat, sviluppatu sottu a listessa architettura è e listesse regule di [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendente: una specificazione aperta, implementazioni cumpetenti, esciuta sempre aperta. Nunda in stu documentu overrideghja una regula di AI-OS.