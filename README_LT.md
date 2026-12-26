# Chat-first UI — v0.1.0

2026 m. gruodžio 25 d. | Steigiamųjų dokumentų rinkinys | © Europos Sąjunga (2026)

**Chat-first UI** — tai [AI-OS](https://github.com/nikiminchev/AI-OS) naudotojo sąsajos projektas — atskiras projektas, kuriamas pagal tą pačią architektūrą ir taisykles, bet nepriklausomai: viena atvira specifikacija, konkuruojančios implementacijos (ARM principas), įskaitant nepriklausomas sąsajos implementacijas.

Jo vadovaujantis principas — **„Chat-first, not UI-first"**: jei DI tai gali pateikti pokalbyje, jokios kitos sąsajos nereikia. Pirminė sąsaja yra pokalbis; grafinė sąsaja statoma tik tam, ko pokalbis negali apdoroti.

Šis paketas yra kandidatas publikuoti, ne sertifikuota implementacija.

Kalbos: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principai

Žr. [principus](PRINCIPLES.md). Trumpai:

- **Chat-first, not UI-first.** Pokalbis yra pirminė sąsaja.
- **Vienas ekranas, viena užduotis.** Poreikis → rezultatai → pasirinkimas, ne visų katalogas.
- **Laipsniškas atskleidimas.** Paprasčiausias kelias yra numatytasis ir matomas; visa kita atveriama pagal pareikalavimą.
- **Sluoksniai, ne vienodumas.** Naudotojo sluoksnis, integratoriaus sluoksnis, implementatoriaus sluoksnis.
- **Pridėjimo biurokratija.** Nauja funkcija turi būti atrandama be mokymo.
- **UX yra implementacija, ne standartas.** Specifikacija apibrėžia, ką naudotojas turi galėti; implementacijos varžosi išvaizda.
- **Universali prieiga.** Kartu su [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — nepriklausomumas nuo OS, grafinės aplinkos, įrenginių, juslinių gebėjimų, vietos ir protokolų.
- **Programų blokavimas.** Programas galima blokuoti ir atrakinti; taisyklė griežtai papildoma ir neatšaukia jokios kitos taisyklės. Pagal numatytąjį tai vyksta pokalbyje ir eina per AI-OS verifikavimo vartus kaip bet koks pasiūlymas.

## Susiję projektai

- [AI-OS](https://github.com/nikiminchev/AI-OS) — DI operacinė sistema, kuriai šis projektas teikia sąsają.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — susijęs nepriklausomas projektas apie universalią, prieinamą, saugią ir klaidoms atsparią sąveiką.

## Autorystė

Projekto autorius ir iniciatorius: Nikolay Marinov Minchev.
Sukurta su Vibe (Mistral AI, GLM) pagalba. Žr. [AUTHORS.md](AUTHORS.md).

## Licencijos ir teisės

Dokumentacija: CC BY-SA 4.0. Skirta Europos Sąjungai — © Europos Sąjunga (2026), privaloma nurodyti autorių. Žr. [LICENSE.md](LICENSE.md).

**Jei ne aš, tai kas? Jei ne šiandien, tai kada?**
