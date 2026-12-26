# Prinçipis — Chat-first UI

Lenghe: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 di Dicembar 2026. Un candidat di publicazion; ogni prinçipi sot è dotât de sô origjin e al è vierz ae refutazion indipendente.

## 1. **Chat-fûrst, no UI-fûrst**

Se la IA al pues fornîlu in chat, nissune altre UI al è bisugne. La interfacie principâl al è la conversazion; une interfacie grafiche si fâs dome par dut ce che la chat nol pues gjestî. Verifiche dal sucès: se in un an la vore principâl al pues jessi descrite in une uniche frase in lenghe naturâl, al prinçipi al è stât superât.

## 2. Une schirie, un lavôr

L’utent al rive cun un bisugne; la UI al rispuint dome par un flus di bisugne → risultâts → sielte, no par un cataloc di dut ce che al è “par ogni eventualitât”.

## 3. Disclûsion progresive

La via plui sempliçhe al è la defolt e visibil; dut ce che al è plui avanzât si vierçs dome se si domande. La funzionalitât avanzade no la comence mai il percors.

## 4. Layers, no uniforimitât

- Layer utent: sielte sempliçhe.
- Layer integradôr: API e configurazion.
- Layer implementadôr: specificazion.

## 5. Burocratiche de zonte

Une gnove carateristiche al à di passâ la verifiche “al discuviertil l’utent dome se no si à di formâsi?”. Carateristichis che a domandin formâzion no rivin sul schirm principâl.

## 6. La UX al è implementazion, no standard

Come il ARM: la specificazion definìs ce che l’utent al à di podê fâ; lis implementazions competitivis a decidin come si presentin. La competizion al è la selezion naturâl par une buine UX. La sielte di fuîr al è sempre vierç.

## 7. Acessibilitât universâl (cun UII)

Portade insiemi ae [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendence dai sistems operatîfs, dai ambientis grafics, dai dispositîfs, des capacitâts sensoriâls, de locazion fisiche e dai protocui di comunicazion. Universalitât di defolt, no dome par esplicitizazion.

## 8. Bloc di aplicazions

Lis aplicazions a puedin jessi blocade e sblocade. La regule al è strictement aditive: no cence nissune altre regule di AI-OS o di Chat-first UI (gate di verifiche, passât dai valôrs, gate di sielte, semantichis di fail-closed a restin in vore; une aplicazion blocade no je une aplicazion esentade).

Semantichis:

- Il bloc/sbloc al sucêt di defolt in chat (come al prinçipi 1); un control grafich al è fât dome se la chat nol pues gjestîlu.
- Un comant di chat par blocâ o sblocâ al è une proposte come cualsisei altre e al passa la gate di verifiche di AI-OS.
- Ambiguitât = azion refudade (fail-closed), come in dut AI-OS.

Domandis aperti: condizions di sbloc par aplicazion; interazion dai stâts di bloc cun la gate di verifiche e cun il mode degradât.

## 9. Bloc dai ambientis di lavôr

Se la UI al à ambientis di lavôr (contests di lavôr persistents), ambientis specifics a puedin jessi blocâts — un a un o plui a un timp. La regule al è strictement aditive: no cence nissune altre regule di AI-OS o di Chat-first UI (gate di verifiche, passât dai valôrs, gate di sielte, semantichis di fail-closed a restin in vore; un ambient di lavôr blocât no je un ambient esentât).

Semantichis:

- **Scop principâl: protezion dal cambiament.** Un ambient di lavôr blocât al refude cualsisei modifiche; il so stât al è salvât tal depositari di artifacts hash-cadenâts di AI-OS, par cui un bloc al è un congelament verificabil, no une promese.
- **Scop secondari: acès esclusive.** Un ambient di lavôr blocât al pues significâ dome un operadôr a un timp; ducj doi significâts a restin, ma la protezion dal cambiament al è il prin.
- **Ereditarietât dome in gjô:** blocâ une aplicazion al blocis ducj i ambientis di lavôr che si àn dentri; blocâ un ambient di lavôr no blocis l’aplicazion (defolt propost, refudabil).
- Il bloc/sbloc al sucêt di defolt in chat (come al prinçipi 1); un control grafich al è fât dome se la chat nol pues gjestîlu.
- Un comant di chat par blocâ o sblocâ al è une proposte come cualsisei altre e al passa la gate di verifiche di AI-OS.
- Ambiguitât = azion refudade (fail-closed), come in dut AI-OS.
- I blocs si leghin a artifacts, no a pixels. Un element visîf al è une renderizazion, no une sostance: ce che si pues blocâ al è dome cualsisei rob che à identitât e verificabilitât — un artifact tal depositari hash-cadenât. Un utent che al dis “blocje chest” in chat al è tradût de UI tal artifact che al è renderizât soredut; il bisugne al è cjapât di bloc ambient/artifact, e nissune regule separade par bloc visîf al è zontade (come la burocratiche de zonte). La configurazion de UI che l’utent al vol salvâ al è salvade come artifact e va dentri dal stes depositari. Il chrome de interfacie (botons, paneli, layout) al è implementazion, no standard (prinçipi 6), e no je mai un ogjet di bloc de specificazion.

Domandis aperti: granularitât dai blocs sot dal ambient di lavôr; condizions di sbloc par ambient di lavôr; interazion dai stâts di bloc dai ambientis di lavôr cun la gate di verifiche e cun il mode degradât.

## Relazion cun AI-OS

Chat-first UI al è un projet separât, svilupât sot de stesse architeture e lis stesse regulis come [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendent: une specificazion vierze, implementazions competitivis, sielte di fuîr sempre vierze. Nissune robe in chest document al soredut di cualsisei regule di AI-OS.