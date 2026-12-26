# Principai — Chat-first UI

Kalbos: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versija 0.2.0 — 2026 m. gruodžio 25 d. Kandidatas publikuoti; kiekvienas žemiau esantis principas neša savo kilmę ir atviras nepriklausomam paneigimui.

## 1. Visų pirma pokalbis, o ne UI

Jei DI gali tai pateikti pokalbyje, jokios kitos sąsajos nereikia. Pirminė sąsaja yra pokalbis; grafinė sąsaja statoma tik tam, su kuo pokalbis nesusitvarko. Išgyvenimo patikra: jei po metų pagrindinį įėjimą galima apibūdinti vienu sakinys natūraliąja kalba, principas išgyveno.

## 2. Vienas ekranas, viena užduotis

Naudotojas ateina su poreikiu; UI atsako srautu poreikis → rezultatai → pasirinkimas, o ne visų katalogu. Niekada nerodyk variantų „atsargai".

## 3. Laipsniškas atskleidimas

Paprasčiausias kelias yra numatytasis ir matomas; visa kita atsidaro tik pagal pareikalavimą. Išplėstinė funkcionalumas niekada nepradeda kelionės.

## 4. Sluoksniai, ne vienodumas

- Naudotojo sluoksnis: paprastas pasirinkimas.
- Integruotojo sluoksnis: API ir konfigūracija.
- Įgyvendintojo sluoksnis: specifikacija.

## 5. Pridėjimo biurokratija

Nauja funkcija turi pasitikrinti testą „ar naudotojas atranda ją be mokymo?" Funkcijos, reikalaujančios mokymo, neina į pagrindinį ekraną.

## 6. UX yra įgyvendinimas, ne standartas

Kaip ARM: specifikacija apibrėžia, ką naudotojas turi galėti daryti; varžančios įgyvendinimai sprendžia, kaip tai atrodo. Varžybos yra natūrali atranka geras UX. Išėjimas visada atviras.

## 7. Universali prieinamybė (su UII)

Nešama kartu su [UII](https://github.com/nikiminchev/universal-interaction-interoperability): nepriklausomumas nuo operacinių sistemų, grafinių aplinkų, įrenginių, juslinių gebėjimų, fizinės vietos ir ryšio protokolų. Universalumas pagal numatymą, o ne aiškia nuostata.

## 8. Programų užrakinimas

Programas galima užrakinti ir atrakinti. Taisyklė yra griežtai papildoma: ji neatšaukia jokios kitos AI-OS ar Chat-first UI taisyklės (patvirtinimo vartai, vertybių sluoksnio perėjimas, išėjimo vartai ir fail-closed semantika lieka galioti; užrakinta programa nėra atleista programa).

Semantika:

- Užrakinimas/atrakinimas pagal numatymą vyksta pokalbyje (1-as principas); grafinis valdiklis statomas tik tada, kai pokalbis to neapdoroja.
- Komanda pokalbyje užrakinti ar atrakinti yra pasiūlymas kaip ir bet koks kitas ir eina per AI-OS patvirtinimo vartus.
- dviprasmybė = veiksmas atmestas (fail-closed), kaip visur AI-OS.

Atviri klausimai: kiekvienos programos atrakinimo sąlygos; užrakinimo būsenų sąveika su patvirtinimo vartais ir degraduota veiksena.

## 9. Darbo vietų užrakinimas

Jei UI turi darbo vietų (nuolatinius užduočių kontekstus), konkrečios darbo vietos gali būti užrakinamos — atskirai arba kelios vienu metu. Taisyklė yra griežtai papildoma: ji neatšaukia jokios kitos AI-OS ar Chat-first UI taisyklės (patvirtinimo vartai, vertybių sluoksnio perėjimas, išėjimo vartai ir fail-closed semantika lieka galioti; užrakinta darbo vieta nėra atleista darbo vieta).

Semantika:

- **Pagrindinis tikslas: apsauga nuo pokyčių.** Užrakinta darbo vieta atsisako modifikacijų; jos būsena įšaldoma kaip momentinė kopija į AI-OS maišos (hash) grandinės artefaktų saugyklą, taigi užraktas yra patikrinamas įšaldymas, ne pažadas.
- **Antrinis tikslas: išskirtinė prieiga.** Užrakinta darbo vieta gali reikšti ir vieną operatorių vienu metu; abi reikšmės galioja, apsauga nuo pokyčių yra pagrindinė.
- **Paveldėjimas teka tik žemyn:** programos užrakinimas užrakina visas jos darbo vietas; darbo vietos užrakinimas neužrakina programos (siūloma numatytoji semantika, paneigiama).
- Užrakinimas/atrakinimas pagal numatymą vyksta pokalbyje (1-as principas); grafinis valdiklis statomas tik tada, kai pokalbis to neapdoroja.
- Komanda pokalbyje yra pasiūlymas kaip ir bet koks kitas ir eina per AI-OS patvirtinimo vartus.
- dviprasmybė = veiksmas atmestas (fail-closed), kaip visur AI-OS.
- Užraktai susiję su artefaktais, o ne su pikseliais. Vizualus elementas yra atvaizdavimas, ne substancija: užrakinti galima tik tai, kas turi tapatumą ir patikrinamumą — artefaktą maišos grandinės saugykloje. Pokalbyje pasakytą „užrakink tai" UI išverčia į už jo šiuo metu atvaizduojamą artefaktą; poreikį dengia darbo vietos/artefakto užrakinimas, ir atskira vizualiems elementams taisyklė nepridedama (pagal pridėjimo biurokratiją). UI konfigūracija, kurią naudotojas nori išsaugoti, taip pat įšaldoma kaip artefaktas ir patenka į tą pačią saugyklą. Sąsajos apipavidalinimas (mygtukai, skydeliai, išdėstymas) yra įgyvendinimas, ne standartas (6-as principas) ir niekada nėra specifikacijos užrakinimo objektas.

Atviri klausimai: užrakinimo granuliavimas žemiau darbo vietos; kiekvienos vietos atrakinimo sąlygos; užrakinimo būsenų sąveika su patvirtinimo vartais ir degraduota veiksena.

## Santykis su AI-OS

Chat-first UI yra atskiras projektas, vystomas pagal tą pačią architektūrą ir taisykles kaip [AI-OS](https://github.com/nikiminchev/AI-OS), bet nepriklausomai: viena atvira specifikacija, varžančios įgyvendinimai, išėjimas visada atviras. Nieki šiame dokumente neatšaukia jokios AI-OS taisyklės.
