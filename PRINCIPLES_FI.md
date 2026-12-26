# Periaatteet — Chat-first UI

Kielet: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versio 0.2.0 — 25. joulukuuta 2026. Julkaisuehdokas; jokainen alla oleva periaate kantaa alkuperänsä ja on avoin riippumattomalle kumoamiselle.

## 1. Chat ensin, ei UI ensin

Jos tekoäly voi toimittaa sen keskustelussa, mitään muuta käyttöliittymää ei tarvita. Ensisijainen käyttöliittymä on keskustelu; graafinen käyttöliittymä rakennetaan vain sille, mitä keskustelu ei pysty käsittelemään. Selviytymiskoe: jos vuoden päästä pääsisällön voi kuvata yhdellä luonnollisen kielen lauseella, periaate selvisi.

## 2. Yksi näyttö, yksi tehtävä

Käyttäjä saapuu tarpeen kanssa; UI vastaa tarve → tulokset → valinta -virralla, ei kaiken katalogilla. Älä näytä koskaan „kaiken varalta" -vaihtoehtoja.

## 3. Vähittäinen paljastaminen

Yksinkertaisin polku on oletus ja näkyvä; kaikki muu avautuu vain pyynnöstä. Edistynyt toiminnallisuus ei koskaan aloita matkaa.

## 4. Kerrokset, ei yhtenäisyys

- Käyttäjäkerros: yksinkertainen valinta.
- Integroijakerros: API ja konfiguraatio.
- Toteuttajakerros: spesifikaatio.

## 5. Lisäämisen byrokratia

Uuden ominaisuuden on läpäistävä testi „löytääkö käyttäjä sen ilman koulutusta?" Koulutusta vaativat ominaisuudet eivät pääse pääruudulle.

## 6. UX on toteutus, ei standardi

Kuten ARM: spesifikaatio määrittää, mitä käyttäjän on voitava tehdä; kilpailevat toteutukset päättävät, miltä se näyttää. Kilpailu on hyvän UX:n luonnollinen valinta. Uloskäynti on aina auki.

## 7. Universaali saavutettavuus (UII:n kanssa)

Canettu yhdessä [UII](https://github.com/nikiminchev/universal-interaction-interoperability)n kanssa: riippumattomuus käyttöjärjestelmistä, graafisista ympäristöistä, laitteista, aistiakyvyyistä, fyysisestä sijainnista ja viestintäprotokollista. Universaalisuus oletuksena, ei erillisellä säännöllä.

## 8. Sovellusten lukitseminen

Sovellukset voidaan lukita ja avata. Sääntö on tiukasti lisäävä: se ei kumoa mitään muuta AI-OS:n tai Chat-first UI:n sääntöä (varmistusportti, arvokerroksen läpivienti, uloskäyntiportti ja fail-closed-semantiikka pysyvät voimassa; lukittu sovellus ei ole vapautettu sovellus).

Semantiikka:

- Lukitseminen/avaaminen tapahtuu oletuksena keskustelussa (periaate 1); graafinen säädin rakennetaan vain jos keskustelu ei pysty käsittelemään sitä.
- Keskustelun komento lukita tai avata on ehdotus kuten mikä tahansa ja kulkee AI-OS:n varmistusportin läpi.
- Moniselitteisyys = toiminto evätty (fail-closed), kuten kaikkialla AI-OS:ssa.

Avoimet kysymykset: sovelluskohtaiset avausehdot; lukitustilojen vuorovaikutus varmistusportin ja rappeutuneen tilan kanssa.

## 9. Työtilojen lukitseminen

Jos UI:lla on työtiloja (pysyviä tehtäväkonteksteja), tietyt työtilot voidaan lukita — yksittäin tai useita kerralla. Sääntö on tiukasti lisäävä: se ei kumoa mitään muuta AI-OS:n tai Chat-first UI:n sääntöä (varmistusportti, arvokerroksen läpivienti, uloskäyntiportti ja fail-closed-semantiikka pysyvät voimassa; lukittu työtila ei ole vapautettu työtila).

Semantiikka:

- **Ensisijainen tarkoitus: suoja muutokselta.** Lukittu työtila kieltäytyy muutoksista; sen tila tallennetaan tilannekuvana AI-OS:n hajautetun ketjun artefaktivarastoon, joten lukko on varmistettava jäädytys, ei lupaus.
- **Toissijainen tarkoitus: yksinomainen pääsy.** Lukittu työtila voi merkitä myös yhtä operaattoria kerrallaan; molemmat merkitykset pätevät, suoja muutokselta on ensisijainen.
- **Periytyminen virtaa vain alaspäin:** sovelluksen lukitseminen lukitsee kaikki sen työtilat; työtilan lukitseminen ei lukitse sovellusta (ehdotettu oletussesemiikka, kumottavissa).
- Lukitseminen/avaaminen tapahtuu oletuksena keskustelussa (periaate 1); graafinen säädin rakennetaan vain jos keskustelu ei pysty käsittelemään sitä.
- Keskustelun komento on ehdotus kuten mikä tahansa ja kulkee AI-OS:n varmistusportin läpi.
- Moniselitteisyys = toiminto evätty (fail-closed), kuten kaikkialla AI-OS:ssa.
- Lukot sitoutuvat artefakteihin, ei pikseleihin. Visuaalinen elementti on renderöinti, ei substanssi: lukittua voi vain sen, jolla on identiteetti ja varmistettavuus — artefakti hajautetun ketjun varastossa. Keskustelussa sanottu „lukitse tämä" UI kääntää taustalla parhaillaan renderöityväksi artefaktiksi; tarve katetaan työtilan/artefaktin lukitsemisella, eikä erillistä visuaalisten elementtien sääntöä lisätä (lisäämisen byrokratian mukaisesti). UI-konfiguraatio, jonka käyttäjä haluaa säilyttää, tallennetaan myös artefaktina ja menee samaan varastoon. Käyttöliittymän koriste (painikkeet, paneelit, asettelu) on toteutus, ei standardi (periaate 6), eikä se ole koskaan spesifikaation lukituskohde.

Avoimet kysymykset: lukituksen granulaarisuus työtilan alapuolella; työtilakohtaiset avausehdot; lukitustilojen vuorovaikutus varmistusportin ja rappeutuneen tilan kanssa.

## Suhde AI-OS:ään

Chat-first UI on erillinen projekti, joka kehitetään saman arkkitehtuurin ja sääntöjen alla kuin [AI-OS](https://github.com/nikiminchev/AI-OS), mutta itsenäisesti: yksi avoin spesifikaatio, kilpailevat toteutukset, uloskäynti aina auki. Mikään tässä asiakirjassa ei kumoa mitään AI-OS:n sääntöä.
