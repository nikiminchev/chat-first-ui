# Chat-first UI — v0.1.0

25. decembra 2026 | Ustanovitveni nabor dokumentov | © Evropska unija (2026)

**Chat-first UI** je projekt uporabniškega vmesnika sistema [AI-OS](https://github.com/nikiminchev/AI-OS) — samostojen projekt, razvit po isti arhitekturi in pravilih, vendar neodvisno: ena odprta specifikacija, tekmovalne izvedbe (načelo ARM), vključno z neodvisnimi izvedbami vmesnika.

Njegovo vodilno načelo je **„Chat-first, not UI-first"**: če lahko UI to izroči v pogovoru, noben drug vmesnik ni potreben. Primarni vmesnik je pogovor; grafični vmesnik se zgradi samo za tisto, česar pogovor ne more obravnavati.

Ta paket je kandidat za objavo, ne certificirana izvedba.

Jeziki: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Načela

Glej [načela](PRINCIPLES.md). Na kratko:

- **Chat-first, not UI-first.** Pogovor je primarni vmesnik.
- **En zaslon, ena naloga.** Potreba → rezultati → izbira, ne katalog vsega.
- **Postopno razkrivanje.** Najpreprostejša pot je privzeta in vidna; vse ostalo se odpre na zahtevo.
- **Plasti, ne enotnost.** Uporabniška plast, integratorska plast, izvedbena plast.
- **Birokracija dodajanja.** Nova funkcija mora biti odkritljiva brez usposabljanja.
- **UX je izvedba, ne standard.** Specifikacija določa, kaj mora uporabnik zmoci; izvedbe tekmujejo v videzu.
- **Univerzalna dostopnost.** Skupaj z [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — neodvisnost od OS, grafičnega okolja, naprav, čutnih zmožnosti, lokacije in protokolov.
- **Zaklepanje aplikacij.** Aplikacije se lahko zaklenejo in odklenejo; pravilo je strogo aditivno in ne razveljavlja nobenega drugega pravila. Privzeto se to zgodi v pogovoru in gre skozi preveritvena vrata AI-OS kot vsak predlog.

## Povezani projekti

- [AI-OS](https://github.com/nikiminchev/AI-OS) — operacijski sistem UI, za katerega ta projekt zagotavlja vmesnik.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — povezan neodvisen projekt o univerzalni, dostopni, varni interakciji, odporne na napake.

## Avtorstvo

Avtor in pobudnik projekta: Nikolay Marinov Minchev.
Razvito s pomočjo Vibe (Mistral AI, GLM). Glej [AUTHORS.md](AUTHORS.md).

## Licence in pravice

Dokumentacija: CC BY-SA 4.0. Posvečeno Evropski uniji — © Evropska unija (2026), navedba avtorja obvezna. Glej [LICENSE.md](LICENSE.md).

**Če ne jaz, kdo? Če ne danes, kdaj?**
