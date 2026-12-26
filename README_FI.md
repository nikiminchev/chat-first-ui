# Chat-first UI — v0.1.0

25. joulukuuta 2026 | Perustava dokumenttikokoelma | © Euroopan unioni (2026)

**Chat-first UI** on [AI-OS](https://github.com/nikiminchev/AI-OS):n käyttöliittymähanke — erillinen hanke, jota kehitetään saman arkkitehtuurin ja sääntöjen mukaan, mutta riippumattomana: yksi avoin spesifikaatio, kilpailevat toteutukset (ARM-periaate), mukaan lukien riippumattomat käyttöliittymätoteutukset.

Sen johtava periaate on **„Chat-first, not UI-first"**: jos tekoäly voi toimittaa asian keskustelussa, muuta käyttöliittymää ei tarvita. Ensisijainen liittymä on keskustelu; graafinen liittymä rakennetaan vain sille, mitä keskustelu ei pysty käsittelemään.

Tämä paketti on julkaisukandidaatti, ei sertifioitu toteutus.

Kielet: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · suomi · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Periaatteet

Katso [periaatteet](PRINCIPLES.md). Lyhyesti:

- **Chat-first, not UI-first.** Keskustelu on ensisijainen liittymä.
- **Yksi näyttö, yksi tehtävä.** Tarve → tulokset → valinta, ei kaiken katalogi.
- **Progressiivinen paljastaminen.** Yksinkertaisin polku on oletus ja näkyvä; kaikki muu avautuu pyynnöstä.
- **Kerrokset, ei yhdenmukaisuutta.** Käyttäjäkerros, integraattorikerros, toteutuskerros.
- **Lisäämisen byrokratia.** Uusi toiminto on löydettävissä ilman koulutusta.
- **UX on toteutus, ei standardi.** Spesifikaatio määrittää, mitä käyttäjän on voitava tehdä; toteutukset kilpailevat ulkoasusta.
- **Universaali saavutettavuus.** Yhdessä [UII](https://github.com/nikiminchev/universal-interaction-interoperability):n kanssa — riippumattomuus käyttöjärjestelmästä, graafisesta ympäristöstä, laitteista, aisteista, sijainnista ja protokollista.
- **Sovellusten lukitseminen.** Sovelluksia voi lukita ja avata; sääntö on tiukasti additiivinen eikä kumoa mitään muuta sääntöä. Oletuksena tämä tapahtuu keskustelussa ja kulkee AI-OS:n varmennusportin läpi kuten mikä tahansa ehdotus.

## Liittyvät hankkeet

- [AI-OS](https://github.com/nikiminchev/AI-OS) — tekoälykäyttöjärjestelmä, jolle tämä hanke tarjoaa liittymän.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — liittyvä riippumaton hanke universaalista, saavutettavasta, turvallisesta ja virhesietoisesta vuorovaikutuksesta.

## Tekijyys

Hankkeen tekijä ja aloittaja: Nikolay Marinov Minchev.
Kehitetty Viben (Mistral AI, GLM) avustuksella. Katso [AUTHORS.md](AUTHORS.md).

## Lisenssit ja oikeudet

Dokumentaatio: CC BY-SA 4.0. Omistettu Euroopan unionille — © Euroopan unioni (2026), maininta tekijästä pakollinen. Katso [LICENSE.md](LICENSE.md).

**Jos ei minä, niin kuka? Jos ei tänään, niin milloin?**
