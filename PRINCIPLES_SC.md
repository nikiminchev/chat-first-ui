# Principios — Chat-first UI

Lingas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Bersione 0.2.0 — 25 de nadale 2026. Un’editzione candidata a publicatzione; ogni printzipiu sighit s’origini sua e est abertu a refutatzione indipendente.

## 1. **Chat-first, no UI-first**

Si s’IA podet fagher su chi si cheret in modu de conbersatzione, nudda àtera interfàcia est necessària. Sa primària interfàcia est sa conbersatzione; una interfàcia grafica est fata solu pro chi su chat no podet manigare. Controllu de su succèssu: si in su cursu de su annu sa introduzione de su sistema podet èssere descritta in una sentèntzia de limba naturale, su printzipiu est superadu.

## 2. Una sola pantalla, una sola operatzione

S’utente arrivat cun una bisòngia; sa interfàcia rispondet cun un flussu de bisòngia → resultados → s’iscelta, no cun un catalògu de totu. Mai ammostrare opzioni “solamente in casu”.

## 3. Disclosione progressiva

Su caminu prus semplice est su deffaultu e ben visibile; totu s’àteru si disclùidet solu a domànda. Sa funzionalidade avansada no comintzat su viaggiu.

## 4. Stratos, no uniformalidade

- Stratu de s’utente: s’iscelta semplice.
- Stratu de integratzione: API e cunfiguratzione.
- Stratu de implementatzione: ispecificatzione.

## 5. Burocrazia de s’additzione

Una funzionalidade noa devet superare su controllu “s’utente la discuèit senza formatzione?”. Funzionalidades chi ant bisòngiu de formatzione no entran in sa pantalla de su sistema.

## 6. Sa UX est implementatzione, no ispecificatzione

Comente s’ARM: s’ispecificatzione deffinit chi s’utente devet podere fàghere; s’implementatzione concorrente deghinat comente si presentat. Sa concorrentzia est sa selezione naturale pro una bona UX. Sa essida est semper abertu.

## 7. Accessibilidade universale (cun UII)

Portadu in pare cun [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendentzia dae su sistema operativu, dae s’ambiente grafica, dae su dispositivu, dae sa capacità sensoriali, dae sa lìttera fizica e dae su protocolu de comunicatzione. Universalidade de su deffaultu, no de sa provisión esplicita.

## 8. Bloccadura de s’applicatzione

S’applicatziones podent èssere blocchadas e disblocchadas. Sa règula est aditiva in manera stretta: no annullat nudda de s’àteru in AI-OS o in Chat-first UI (porta de verìfica, passatziu de su layere de valores, porta de essida, semantica de fallimentu serradu totu restant in forti; una applicatzione blocchada no est una aplicatzione esenta).

Semànticas:

- Su bloccu/disbloccu si fae de su deffaultu in modu de conbersatzione (segundu su printzipiu 1); un controllu grafica est fatu solu si su chat no podet manigare.
- Un’ordiu in modu de conbersatzione pro blocchare o disblocchare est una proposta comente s’àtera e superat sa porta de verìfica de AI-OS.
- Ambiguitade = azione negada (fallimentu serradu), comente in totu AI-OS.

Domandas abertas: conditziones de disbloccu per aplicatzione; interazzione de is istados de bloccu cun sa porta de verìfica e cun su modu degradadu.

## 9. Bloccadura de su postu de traballu

Si sa interfàcia tenet postos de traballu (contestos de operatzione persistentes), postos de traballu ispecìficos podent èssere blocchados — individualmente o in pare. Sa règula est aditiva in manera stretta: no annullat nudda de s’àteru in AI-OS o in Chat-first UI (porta de verìfica, passatziu de su layere de valores, porta de essida, semantica de fallimentu serradu totu restant in forti; un postu de traballu blocchadu no est un postu esentadu).

Semànticas:

- **Fin primàriu: protezione dae modìficas.** Un postu de traballu blocchadu refudat modìficas; su so istadu est registradu in su magatzinu de artifattu a catena de hash de AI-OS, pro chi su bloccu est un congelamentu verificadu, no una promessa.
- **Fin secundàriu: accessu esclusive.** Un postu de traballu blocchadu podet significare un’operadore a su tempus; totu duus isentidos restant, sa protezione dae modìficas est su primàriu.
- **Ereditade chi fluet solu in basu:** blocchare una applicatzione blocchat totu is postos de traballu inoghe; blocchare un postu de traballu no blocchat s’applicatzione (propostu de su deffaultu, refutàbile).
- Su bloccu/disbloccu si fae de su deffaultu in modu de conbersatzione (segundu su printzipiu 1); un controllu grafica est fatu solu si su chat no podet manigare.
- Un’ordiu in modu de conbersatzione pro blocchare o disblocchare est una proposta comente s’àtera e superat sa porta de verìfica de AI-OS.
- Ambiguitade = azione negada (fallimentu serradu), comente in totu AI-OS.
- Is bloccos ligant a artifattos, no a pìxeles. Un’elementu visual est una renderitzatzione, no una sustàntzia: chi si podet blocchare est totu chi tenet identidade e verificabilidade — un artifattu in su magatzinu a catena de hash. Un’utente chi ditzit “blocca custu” in modu de conbersatzione est traducidu dae sa interfàcia in su artifattu chi est renderizadu in s’istante; sa bisòngia est cuberta dae sa blocchadura de su postu de traballu/artifattu, e nudda règula a parte de blocchadura de eìmentu visual est agiunta (segundu sa burocrazia de s’additzione). Sa cunfiguratzione de sa interfàcia chi s’utente cheret preservare est similmente registrada comente un artifattu e intra in su matessi magatzinu. Sa chìrchia de s’interfàcia (butones, pannellos, layout) est implementatzione, no ispecificatzione (printzipiu 6), e mai est un artifattu de su standard.

Domandas abertas: granularidade de su bloccu sutta su postu de traballu; conditziones de disbloccu per postu de traballu; interazzione de is istados de bloccu de su postu de traballu cun sa porta de verìfica e cun su modu degradadu.

## Relatzione cun AI-OS

Chat-first UI est un progetu separatista, disviluppadu subra de s’istessa architettura e is regolas de [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendente: una ispecificatzione abertu, implementatziones concorrentes, essida semper abertu. Nudda in custu documentu superat nudda de sa règula de AI-OS.