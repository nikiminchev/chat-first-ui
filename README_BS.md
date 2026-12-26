# Chat-first UI — v0.1.0

25. decembar 2026. | Osnovni dokumenti | © Evropska unija (2026)

**Korisnički interfejs usmjeren razgovoru** (eng. *Chat-first UI*) je projekat korisničkog interfejsa [AI-OS](https://github.com/nikiminchev/AI-OS) — zasebnog projekta razvijenog prema istoj arhitekturi i pravilima, ali nezavisnog: jedna otvorena specifikacija, konkurentne implementacije (ARM princip), uključujući i nezavisne implementacije korisničkih interfejsa.

Vodeni princip je **„Razgovor prije svega, ne UI prije svega“** (eng. **Chat-first, not UI-first**): ako veštačka inteligencija može da uradi nešto u razgovoru, nije potreban drugi UI. Primarni interfejs je razgovor; grafički UI se gradi samo za ono što razgovor ne može da obradi.
Ovaj paket je kandidat za objavljivanje, a ne sertifikovana implementacija.

## Principi

Pogledajte [principi](PRINCIPLES.md). Ukratko:

- **„Razgovor prije svega, ne UI prije svega“. Primarni interfejs je razgovor.**
- **Jedan ekran, jedan zadatak.** Potreba → rezultati → izbor, umjesto kataloga svega.
- **Postepeno otkrivanje.** Najjednostavniji put je podrazumijevan i vidljiv; sve ostalo se otvara na zahtjev.
- **Slojevi, ne uniformnost.** Korisnički sloj, sloj integratora, sloj implementatora.
- **Birokratija dodavanja.** Nova funkcionalnost mora biti otkrivajuća bez potrebe za obukom.
- **UX je implementacija, ne standard.** Specifikacija definiše šta korisnik mora moći da uradi; implementacije se takmiče u tome kako to izgleda.
- **Univerzalna pristupačnost.** Nosimo je zajedno sa [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — nezavisnost od OS-a, grafičkog okruženja, uređaja, senzornih sposobnosti, lokacije i protokola.
- **Zaključavanje aplikacija.** Aplikacije se mogu zaključati i otključati; pravilo je strogo aditivno i ne poništava nijedno drugo pravilo. Po defaultu se ovo dešava u razgovoru i prolazi AI-OS proveru kao i svaka druga prijedlog.

## Povezani projekti

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI operativni sistem za koji ovaj projekat obezbjeđuje UI.
- [UII — Univerzalna interoperabilnost interakcije](https://github.com/nikiminchev/universal-interaction-interoperability) — povezan, nezavisan projekat o univerzalnoj, pristupačnoj, sigurnoj i otpornoj na greške interakciji.

## Autorska prava

Autor i inicijator projekta: Nikolay Marinov Minchev.
Razvijeno uz pomoć Vibe (Mistral AI, GLM). Pogledajte [AUTHORS.md](AUTHORS.md).

## Licenciranje i prava

Dokumentacija: CC BY-SA 4.0. Posvećeno Evropskoj uniji — © Evropska unija (2026), uz obavezno navođenje izvora. Pogledajte [LICENSE.md](LICENSE.md).

Jezici: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Historija izmjena: [CHANGELOG.md](CHANGELOG.md).

**Ako ne ja, ko onda? Ako ne danas, kada?**