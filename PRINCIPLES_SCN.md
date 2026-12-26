# Principii — Chat-first UI

Lingui: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versjoni 0.2.0 — 25 Dicembri 2026. Un candidat a la pulbblikazzjoni; ogni principiu sutta porta la so origgini ed è apirtu a ripruvazzioni indipendenti.

## 1. **Chat-first, micca UI-first**

Jè si l’IA po furnirillu nnâ chatta, nenti autru UI è nicissariu. L’interfaccia principali hè a cunversazzioni; una UI grafica veni custruita sulu ppi ciò chi a chatta nun po maniggiari. Cuntrollu di successu: s’ha n’annu si po diri u modu principali nn’una sentenza naturali, lu principiu campa.

## 2. Una schermata, un compitu

L’utenti arrivanu cu na bisognu; a UI risponni cu na flussu bisognu → risulti → scigghiuta, micca un catalugu di tuttu. Mai mustrari opzziuni “sulu n casu”.

## 3. Divulgazzioni progressiva

Lu caminu cchiù sempliçi hè lu default e si viri; tuttu l’autru si sblocca sulu a dumanna. La funzionalità avanzata nun cuminza mai lu viaggiu.

## 4. Livelli, micca unifurmità

- Livellu utenti: scigghiuta semplići.
- Livellu integraturi: API e cunfigurazzioni.
- Livellu implementaturi: specificazzioni.

## 5. Burocrazzia di azzioni

Na carattiristichi nova hà a passari lu test “l’utenti a scupri senza training?”. Carattiristichi chi richiedinu training nun entranu nnâ schermata principali.

## 6. L’UX è implementazzioni, micca standard

Comu ARM: a specificazzioni definisci ciò chi l’utenti hà a putiri fari; l’implementazzioni cuncurrenti decìdinni comu si viri. A cuncorrenza hè a silizzioni naturali ppi na bona UX. L’usscita hè sempri aperta.

## 7. Accessibilità univirsali (cu UII)

Trasportata assiemi cu [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendenza di sistèmi operativi, ambinti grafici, dispositivi, abilità sensoriali, locu fisicu e prutocolli di comunicazzioni. Univirsalità di default, micca cu furnimentu esplicitu.

## 8. Bloccaggiu di l’applicazzioni

L’applicazzioni si ponnu bloccaru e sbloccari. La regola hè strictamenti addittiva: nun canci nuddu autru principiu di AI-OS o di Chat-first UI (porta di virificazzioni, passaggiu di livellu di valori, porta d’usscita, semantichi fail-closed restanu in viguri; un’applicazzioni blocca nun hè una chi hè esempta).

Semantichi:

- Bloccaggiu/sbloccaggiu si fa di default nnâ chatta (secunnu lu principiu 1); un cuntrollu grafiku veni custruitu sulu s’ha chatta nun po maniggiari.
- Un cumandu nnâ chatta ppi bloccaru o sbloccari hè na pruposta comu n’autra e passa ppi la porta di virificazzioni di AI-OS.
- Ambiguità = azzioni negata (fail-closed), comu dappertuttu nn’AI-OS.

Qustjonijiet aperti: cundizzioni di sbloccaggiu ppi ogni applicazzioni; interazzioni di stati di bloccu cu la porta di virificazzioni e cu lu modu degradatu.

## 9. Bloccaggiu di lu postu di travagghiu

S’havi lu postu di travagghiu (contesti di compitu persistenti), postijj specifici si ponnu bloccaru — unni o a gruppu. La regola hè strictamenti addittiva: nun canci nuddu autru principiu di AI-OS o di Chat-first UI (porta di virificazzioni, passaggiu di livellu di valori, porta d’usscita, semantichi fail-closed restanu in viguri; un postu di travagghiu bloccu nun hè un chi hè esemptu).

Semantichi:

- **Scopu principali: prutizzioni di canci.** Un postu di travagghiu bloccu si ni rifiuta li canci; lu so statu veni salvatu nnô magazzinu di l’artifatti a catina di hash di AI-OS, cussì lu bloccu hè un friddu virificabbili, micca na prumissa.
- **Scopu secondariu: accessu esclusivu.** Un postu di travagghiu bloccu po significari un solu utenti a lu stissu tempu; i dui significati stannu, la prutizzioni di canci hè lu scopu principali.
- **Eredità si propaga sulu versu u basciu:** bloccaru un’applicazzioni blocca tutti i posti di travagghiu dintra; bloccaru un postu di travagghiu nun blocca l’applicazzioni (default prupostu, ripruvabbili).
- Bloccaggiu/sbloccaggiu si fa di default nnâ chatta (secunnu lu principiu 1); un cuntrollu grafiku veni custruitu sulu s’ha chatta nun po maniggiari.
- Un cumandu nnâ chatta ppi bloccaru o sbloccari hè na pruposta comu n’autra e passa ppi la porta di virificazzioni di AI-OS.
- Ambiguità = azzioni negata (fail-closed), comu dappertuttu nn’AI-OS.
- Bloccaggi si liganu a l’artifatti, micca a li pìxili. Un elementu visuali hè na resenti, micca na sustanza: ciò chi si po bloccaru hè tuttu ciò chi hà identità e virificabbilità — un artifattu nnô magazzinu a catina di hash. Un utenti chi dici “blocca chistu” nnâ chatta veni tradottu dda UI nnell’artifattu chi veni mustratu darrè; lu bisognu hè copertu ppi bloccaggiu di postu di travagghiu/artifattu, e nudda regula separata ppi bloccaggiu di l’elementi visuali hè aghjunta (secunnu la burocrazzia di azzioni). A cunfigurazzioni di UI chi l’utenti voli mustrata veni parimenti salvata comu un artifattu e ntra nnô magazzinu stissu. L’interfaccia chrome (puttuni, panelli, layout) hè implementazzioni, micca standard (principiu 6), e nun hè mai un scopu di bloccu di a specificazzioni.

Qustjonijiet aperti: granularità di bloccu sutta lu postu di travagghiu; cundizzioni di sbloccaggiu ppi ogni postu; interazzioni di stati di bloccu di postu cu la porta di virificazzioni e cu lu modu degradatu.

## Rilazzioni cu AI-OS

Chat-first UI hè un prujettu separatu, sviluppatu sutta a stissa architettura e regoli comu [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendenti: una specificazzioni aperta, implementazzioni cuncurrenti, l’usscita hè sempri aperta. Nuddu nni st’artìculu surclassa nudda regula di AI-OS.