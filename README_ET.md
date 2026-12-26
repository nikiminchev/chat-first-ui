# Chat-first UI — v0.1.0

25. detsember 2026 | Asutavate dokumentide kogu | © Euroopa Liit (2026)

**Chat-first UI** on [AI-OS](https://github.com/nikiminchev/AI-OS)-i kasutajaliidese projekt — eraldiseisev projekt, mida arendatakse sama arhitektuuri ja reeglite järgi, kuid sõltumatult: üks avatud spetsifikatsioon, konkureerivad rakendused (ARM-põhimõte), sealhulgas sõltumatud liideserakendused.

Selle juhtiv põhimõte on **„Chat-first, not UI-first"**: kui AI suudab selle vestluses edasi anda, pole teist liidest vaja. Esmane liides on vestlus; graafiline liides ehitatakse ainult selle jaoks, mida vestlus ei suuda käsitleda.

See pakett on avaldamiskandidaat, mitte sertifitseeritud rakendus.

Keeled: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · eesti · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Põhimõtted

Vaata [põhimõtteid](PRINCIPLES.md). Lühidalt:

- **Chat-first, not UI-first.** Vestlus on esmane liides.
- **Üks ekraan, üks ülesanne.** Vajadus → tulemused → valik, mitte kõige kataloog.
- **Progressiivne paljastamine.** Lihtsaim tee on vaikimisi ja nähtav; kõik muu avaneb nõudmisel.
- **Kihid, mitte ühtlus.** Kasutajakiht, integraatorikiht, rakenduskiht.
- **Lisamise bürokraatia.** Uus funktsioon peab olema leitav ilma väljaõppeta.
- **UX on rakendus, mitte standard.** Spetsifikatsioon määrab, mida kasutaja peab saama; rakendused võistlevad välimuses.
- **Universaalne ligipääsetavus.** Koos [UII](https://github.com/nikiminchev/universal-interaction-interoperability)-ga — sõltumatus opsüsteemist, graafilisest keskkonnast, seadmetest, meelelistest võimetest, asukohast ja protokollidest.
- **Rakenduste lukustamine.** Rakendusi saab lukustada ja avada; reegel on rangelt lisa- ega tühist ühtegi teist reeglit. Vaikimasi toimub see vestluses ja läbib AI-OS-i verifitseerimisvärava nagu iga teine ettepanek.

## Seotud projektid

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI-operatsioonisüsteem, millele see projekt liidest pakub.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — seotud sõltumatu projekt universaalse, ligipääsetava, turvalise ja vigataluva interaktsiooni kohta.

## Autorlus

Projekti autor ja algataja: Nikolay Marinov Minchev.
Arendatud Vibe (Mistral AI, GLM) abil. Vaata [AUTHORS.md](AUTHORS.md).

## Litsentsid ja õigused

Dokumentatsioon: CC BY-SA 4.0. Pühendatud Euroopa Liidule — © Euroopa Liit (2026), autorile viitamine kohustuslik. Vaata [LICENSE.md](LICENSE.md).

**Kui mitte mina, siis kes? Kui mitte täna, siis millal?**