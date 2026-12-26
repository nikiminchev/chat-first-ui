# Prinċipji — Chat-first UI

Lingwi: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Verżjoni 0.2.0 — 25 ta’ Diċembru 2026. Kandidat għall-pubblikazzjoni; kull prinċipju hawn taħt iġorr l-oriġini tiegħu u hu miftuħ għal kritika indipendenti.

## 1. Iċ-chat l-ewwel, mhux l-UI l-ewwel

Jekk l-AI tista’ twasslu fiċ-chat, l-ebda interfaċċa oħra mhix meħtieġa. L-interfaċċa primarja hija konverżazzjoni; interfaċċa grafika tinbena biss għal dak liċ-chat ma tistax timmaniġġja. Prova ta’ sopravivenza: jekk f’sena d-dħul prinċipali jista’ jiġi deskritt f’sentenza waħda b’lingwa naturali, il-prinċipju baqa’ ħaj.

## 2. Skrin wieħed, kompitu wieħed

L-utent jiġi b’bżonn; l-UI twiegeb b’fluss bżonn → riżultati → għażla, mhux b’katalgu ta’ kollox. Qatt turu għażliet „skont il-każ".

## 3. Skopertura progressiva

L-aktar triq sempliċi hija d-difault u viżibbli; kollox ieħor jiftħa biss fuq talba. Funzjonalità avvanzata qatt tibda l-vjaġġ.

## 4. Strati, mhux uniformità

- Strat tal-utent: għażla sempliċi.
- Strat tal-integratur: API u konfigurazzjoni.
- Strat tal-implimentatur: speċifikazzjoni.

## 5. Burokratizzjoni tal-żieda

Funzjoni ġdida trid tgħaddi mill-prova „jidiskopritha l-utent mingħajr taħriġ?" Funzjonijiet li jeħtieġu taħriġ ma jidħlux fis-skrin prinċipali.

## 6. L-UX hu implimentazzjoni, mhux standard

Bħal ARM: l-ispeċifikazzjoni tiddefinixxi x’għandu jkun jista’ jagħmel l-utent; implimentazzjonijiet konkorrenti jiddeċiedu kif tidher. Il-kompetizzjoni hija l-għażla naturali għal UX tajjeb. L-eżitu huwa dejjem miftuħ.

## 7. Aċċessibbiltà universali (ma’ UII)

Miġbud flimkien ma’ [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendenza minn sistemi operattivi, ambjenti grafiċi, apparati, abbiltajiet sensorji, post fiżiku u protokoli ta’ komunikazzjoni. Universali bit-tip, mhux b’diżpożizzjoni espliċita.

## 8. Lockjar tal-applikazzjonijiet

L-applikazzjonijiet jistgħu jiġu mserrpa u mħelsin. Ir-regola hija stretta addittiva: ma tneħħix ebda regola oħra ta’ AI-OS jew Chat-first UI (il-bieb tal-verifika, it-trasferiment tas-saff tal-valuri, il-bieb ta’ barra u s-semantika fail-closed jibqgħu fis-seħħ; applikazzjoni mserrpa mhijiex applikazzjoni eżentata).

Semantika:

- Is-serrpil/minkebb jseħħ bit-tip fiċ-chat (prinċipju 1); kontroll grafiku jinbena biss jekk iċ-chat ma tistax timmaniġġja.
- Kmand fiċ-chat biex tisserrep jew teħles hu propost bħal kull wieħed ieħor u jgħaddi mill-bieb tal-verifika ta’ AI-OS.
- Ambigwità = azzjoni miċċūdija (fail-closed), bħal kullimkien f’AI-OS.

Mistoqsijiet miftuħa: kondizzjonijiet ta’ eħles għal kull applikazzjoni; interazzjoni tal-istati tas-serrpil mal-bieb tal-verifika u mal-modalità degradata.

## 9. Lockjar tal-postijiet tax-xogħol

Jekk l-UI għandha postijiet tax-xogħol (kontesti ta’ kompiti persistenti), postijiet tax-xogħol speċifiċi jistgħu jiġu mserrpa — individwalment jew Several fl-istess ħin. Ir-regola hija stretta addittiva: ma tneħħix ebda regola oħra ta’ AI-OS jew Chat-first UI (il-bieb tal-verifika, it-trasferiment tas-saff tal-valuri, il-bieb ta’ barra u s-semantika fail-closed jibqgħu fis-seħħ; post tax-xogħol mserrup mhux post eżentat).

Semantika:

- **Għan primarju: protezzjoni mill-bidla.** Post tax-xogħol mserrup jirrifjuta modifiki; l-istat tiegħu jittieħed bħala snapshot fil-ħażna tal-artefatti bil-katina hash ta’ AI-OS, għalhekk is-serrpil hu freezes verifikabbli, mhux wegħda.
- **Għan sekondarju: aċċess esklussiv.** Post mserrup jista’ jfisser ukoll operatur wieħed kull darba; it-tifsiriet it-tnejn jgħixu, il-protezzjoni mill-bidla hija dik primarja.
- **L-eredita tfurx biss ’l isfel:** serrpil ta’ applikazzjoni jserrp il-postijiet tax-xogħol kollha tagħha; serrpil ta’ post tax-xogħol ma jserrpix l-applikazzjoni (semantika difault proposta, konfondibbli).
- Is-serrpil/minkebb jseħħ bit-tip fiċ-chat (prinċipju 1); kontroll grafiku jinbena biss jekk iċ-chat ma tistax timmaniġġja.
- Kmand fiċ-chat hu propost bħal kull wieħed ieħor u jgħaddi mill-bieb tal-verifika ta’ AI-OS.
- Ambigwità = azzjoni miċċūdija (fail-closed), bħal kullimkien f’AI-OS.
- Is-serpil jorbtu mal-artefatti, mhux mal-pixel. Element viżwali hu rendering, mhux sustanza: jista’ jiġi mserrup biss dak li għandu identità u verifikabbiltà — artefatt fil-ħażna bil-katina hash. „Serrep dan" fiċ-chat jiġi tradott mill-UI għall-artefatt li bħalissa jiġi rendrut warajh; il-bżonn ikun kopert mis-serrpil tal-post tax-xogħol/artefatt, u ma jiżdidx regola separata għall-elementi viżwali (skont il-burokratizzjoni tal-żieda). Konfigurazzjoni tal-UI li l-utent irid jippreserva tieħu wkoll bħala artefatt u tidħol fl-istess ħażna. Il-chrome tal-interfaċċa (buttuni, panewijiet, layout) hu implimentazzjoni, mhux standard (prinċipju 6), u qatt ma hu mira tas-serrpil fl-ispeċifikazzjoni.

Mistoqsijiet miftuħa: granularità tas-serrpil taħt il-post tax-xogħol; kondizzjonijiet ta’ eħles għal kull post; interazzjoni tal-istati tas-serrpil mal-bieb tal-verifika u mal-modalità degradata.

## Relazzjoni ma’ AI-OS

Chat-first UI hu proġett separat, żviluppat taħt l-istess arkitettura u regoli bħal [AI-OS](https://github.com/nikiminchev/AI-OS), iżda indipendentement: speċifikazzjoni miftuħa waħda, implimentazzjonijiet konkorrenti, l-eżitu dejjem miftuħ. Xejn f’dan id-dokument ma jneħħi ebda regola ta’ AI-OS.
