# Principi — Chat-first UI

Valodas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versija 0.2.0 — 2026. gada 25. decembris. Publicēšanas kandidāts; katrs zemāk esošais princips nes savu izcelsmi un ir atvērts neatkarīgai apstrīdēšanai.

## 1. Vispirms čats, ne vispirms UI

Ja MI to var piegādāt sarunā, neviena cita saskarne nav vajadzīga. Primārā saskarne ir saruna; grafiskā saskarne tiek būvēta tikai tam, ar ko saruna nespēj tikt galā. Izdzīvošanas pārbaude: ja pēc gada galveno ieeju var aprakstīt ar vienu teikumu dabiskajā valodā, princips izdzīvoja.

## 2. Viens ekrāns, viens uzdevums

Lietotājs ierodas ar vajadzību; UI atbild ar plūsmu vajadzība → rezultāti → izvēle, nevis visa katalogu. Nekad nerādi opcijas „jebkurā gadījumā".

## 3. Progresīva atklāšana

Vienkāršākais ceļš ir noklusējums un redzams; viss cits atveras tikai pēc pieprasījuma. Papildu funkcionalitāte nekad nesāk ceļojumu.

## 4. Slāņi, ne viendabība

- Lietotāja slānis: vienkārša izvēle.
- Integrētāja slānis: API un konfigurācija.
- Īstenotāja slānis: specifikācija.

## 5. Papildināšanas birokrātija

Jauna funkcija jāiztur tests „vai lietotājs to atklāj bez apmācības?" Funkcijas, kas prasa apmācību, neiekļūst galvenajā ekrānā.

## 6. UX ir implementācija, ne standarts

Kā ARM: specifikācija nosaka, ko lietotājam jāvar; konkurējošās implementācijas izlemj, kā tas izskatās. Konkurence ir dabisks atlases process labam UX. Izeja vienmēr ir atvērta.

## 7. Universāla pieejamība (ar UII)

Nesams kopā ar [UII](https://github.com/nikiminchev/universal-interaction-interoperability): neatkarība no operētājsistēmām, grafiskajām vidēm, ierīcēm, maņu spējām, fiziskās atrašanās vietas un komunikācijas protokoliem. Universalitāte pēc noklusējuma, nevis ar izteiktu noteikumu.

## 8. Lietotņu bloķēšana

Lietotnes var bloķēt un atbloķēt. Noteikums ir stingri papildinošs: tas neatceļ nevienu citu AI-OS vai Chat-first UI noteikumu (verifikācijas vārti, vērtību slāņa caurlaide, izejas vārti un fail-closed semantika paliek spēkā; bloķēta lietotne nav atbrīvota lietotne).

Semantika:

- Bloķēšana/atbloķēšana pēc noklusējuma notiek sarunā (1. princips); grafisks vadīklas tiek būvēts tikai tad, ja saruna to nespēj apstrādāt.
- Sarunas komanda bloķēt vai atbloķēt ir priekšlikums kā jebkurš cits un iet cauri AI-OS verifikācijas vārtiem.
- Divdomība = darbība atteikta (fail-closed), kā visur AI-OS.

Atvērtie jautājumi: atbloķēšanas nosacījumi katrai lietotnei; bloķēšanas stāvokļu mijiedarbošanās ar verifikācijas vārtiem un degradēto režīmu.

## 9. Darba vietu bloķēšana

Ja UI ir darba vietas (pastāvīgi uzdevumu konteksti), konkrētas darba vietas var bloķēt — atsevišķi vai vairākas vienlaikus. Noteikums ir stingri papildinošs: tas neatceļ nevienu citu AI-OS vai Chat-first UI noteikumu (verifikācijas vārti, vērtību slāņa caurlaide, izejas vārti un fail-closed semantika paliek spēkā; bloķēta darba vieta nav atbrīvota darba vieta).

Semantika:

- **Galvenais mērķis: aizsardzība pret izmaiņām.** Bloķēta darba vieta atsakās no modifikācijām; tās stāvoklis tiek uzņemts kā momentuzņēmums AI-OS jahtuķē  (hash-ķēdes) artefaktu glabātavā, tāpēc bloķēšana ir pārbaudāma sasalšana, nevis solījums.
- **Sekundārais mērķis: ekskluzīva piekļuve.** Bloķēta darba vieta var nozīmēt arī vienu operatoru vienlaikus; abas nozīmes ir spēkā, aizsardzība pret izmaiņām ir galvenā.
- **Mantošana plūst tikai uz leju:** lietotnes bloķēšana bloķē visas tās darba vietas; darba vietas bloķēšana nebloķē lietotni (priekšlikuma noklusējuma semantika, apstrīdama).
- Bloķēšana/atbloķēšana pēc noklusējuma notiek sarunā (1. princips); grafisks vadīklas tiek būvēts tikai tad, ja saruna to nespēj apstrādāt.
- Sarunas komanda ir priekšlikums kā jebkurš cits un iet cauri AI-OS verifikācijas vārtiem.
- Divdomība = darbība atteikta (fail-closed), kā visur AI-OS.
- Bloķējumi saistās ar artefaktiem, ne ar pikseļiem. Vizuālais elements ir renderējums, ne substance: bloķēt var tikai to, kam ir identitāte un pārbaudāmība — artefakts jahtuķēdes glabātavā. Sarunā teikto „bloķē to" UI tulko uz aiz tā pašlaik renderēto artefaktu; vajadzību sedz darba vietas/artefakta bloķēšana, un atsevišķs vizuālo elementu noteikums netiek pievienots (papildināšanas birokrātijas dēļ). UI konfigurācija, ko lietotājs vēlas saglabāt, arī tiek uzņemta kā artefakts un nonāk tajā pašā glabātavā. Saskarnes apdare (pogas, paneļi, izkārtojums) ir implementācija, ne standarts (6. princips) un nekad nav bloķēšanas mērķis specifikācijā.

Atvērtie jautājumi: bloķēšanas granularitāte zem darba vietas; atbloķēšanas nosacījumi katrai vietai; bloķēšanas stāvokļu mijiedarbība ar verifikācijas vārtiem un degradēto režīmu.

## Attiecības ar AI-OS

Chat-first UI ir atsevišķs projekts, kas tiek attīstīts zem tādu pašu arhitektūru un noteikumiem kā [AI-OS](https://github.com/nikiminchev/AI-OS), bet neatkarīgi: viena atvērta specifikācija, konkurējošas implementācijas, izeja vienmēr atvērta. Nekas šajā dokumentā neatceļ nevienu AI-OS noteikumu.
