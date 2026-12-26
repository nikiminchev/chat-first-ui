# Põhimõtted — Chat-first UI

Keeled: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versioon 0.2.0 — 25. detsember 2026. Avaldamiskandidaat; iga alljärgnev põhimõte kannab oma päritolu ja on avatud sõltumatule ümberlükkamisele.

## 1. Kõigepealt vestlus, mitte UI

Kui tehisintellekt saab selle vestluses tarnida, ei ole muud liidest vaja. Peamine liides on vestlus; graafiline liides ehitatakse ainult selle jaoks, mida vestlus ei suuda hallata. Ellujäämiskontroll: kui aasta pärast saab peamise sisendi kirjeldada ühe loomuliku keele lausega, jäi põhimõte ellu.

## 2. Üks ekraan, üks ülesanne

Kasutaja tuleb vajadusega; UI vastab vajadus → tulemused → valik vooga, mitte kõige kataloogiga. Ära näita kunagi „igaks juhuks" valikuid.

## 3. Sage­nev paljastamine

Lihtsaim tee on vaikimisi ja nähtav; kõik muu avaneb ainult nõudmisel. Täiustatud funktsionaalsus ei alusta kunagi teekonda.

## 4. Kihid, mitte ühtlus

- Kasutajakiht: lihtne valik.
- Integreerija kiht: API ja konfiguratsioon.
- Teostaja kiht: spetsifikatsioon.

## 5. Lisamise bürokraatia

Uus funktsioon peab läbima testi „kas kasutaja avastab selle ilma koolituseta?" Koolitust nõudvad funktsioonid ei pääse peamisele ekraanile.

## 6. UX on teostus, mitte standard

Nagu ARM: spetsifikatsioon määrab, mida kasutaja peab saama teha; konkureerivad teostused otsustavad, kuidas see välja näeb. Konkurents on hea UX-i loomulik valik. Väljapääs on alati avatud.

## 7. Üldine juurdepääsetavus (koos UII-ga)

Kantakse koos [UII](https://github.com/nikiminchev/universal-interaction-interoperability)ga: sõltumatus operatsioonisüsteemidest, graafilistest keskkondadest, seadmetest, meelte võimest, füüsilisest asukohast ja sideprotokollidest. Üldsus vaikimisi, mitte eraldi sättega.

## 8. Rakenduste lukustamine

Rakendusi saab lukustada ja lahti lasta. Reegel on rangelt liituv: ei tühistada ühtegi teist AI-OS-i ega Chat-first UI reeglit (verifitseerimisvärav, väärtuskihi läbipääs, väljumisvärav ja fail-closed semantika jäävad kehtima; lukustatud rakendus ei ole erandlik rakendus).

Semantika:

- Lukustamine/lahtilaskmine toimub vaikimisi vestluses (põhimõte 1); graafiline juht ehitatakse ainult siis, kui vestlus ei suuda seda hallata.
- Vestluse käsk lukustada või lahti lasta on ettepanek nagu iga teine ja läbib AI-OS-i verifitseerimisvärava.
- Kahestiivalisus = tegevus keeldutakse (fail-closed), nagu kõikjal AI-OS-is.

Avatud küsimused: rakendusepõhised lahtilaskmise tingimused; lukustusseisundite vastastikmõju verifitseerimisväravaga ja degradeeritud režiimiga.

## 9. Töökohtade lukustamine

Kui UI-l on töökohti (püsivad ülesannete kontekstid), saab konkreetsed töökohad lukustada — ükshaaval või mitu korraga. Reegel on rangelt liituv: ei tühistada ühtegi teist AI-OS-i ega Chat-first UI reeglit (verifitseerimisvärav, väärtuskihi läbipääs, väljumisvärav ja fail-closed semantika jäävad kehtima; lukustatud töökoht ei ole erandlik töökoht).

Semantika:

- **Peamine eesmärk: kaitse muutuse eest.** Lukustatud töökoht keeldub muudatustest; selle seisund pildistatakse AI-OS-i räsiahelaga artefaktide ladu, nii et lukk on kontrollitav külmutamine, mitte lubadus.
- **Teisene eesmärk: ainuõiguslik juurdepääs.** Lukustatud töökoht võib tähendada ka ühte operaatorit korraga; mõlemad tähendused kehtivad, kaitse muutuse eest on peamine.
- **Pärand voolab ainult allapoole:** rakenduse lukustamine lukustab kõik selle töökohad; töökoha lukustamine ei lukusta rakendust (pakutud vaikimisi semantika, ümberlükkav).
- Lukustamine/lahtilaskmine toimub vaikimisi vestluses (põhimõte 1); graafiline juht ehitatakse ainult siis, kui vestlus ei suuda seda hallata.
- Vestluse käsk on ettepanek nagu iga teine ja läbib AI-OS-i verifitseerimisvärava.
- Kahestiivalisus = tegevus keeldutakse (fail-closed), nagu kõikjal AI-OS-is.
- Lukud siduvad artefaktidega, mitte pikslitega. Visuaalne element on renderdus, mitte substants: lukustada saab ainult seda, millel on identiteet ja kontrollitavus — artefakt räsiahelaga ladus. Vestluses öeldud „lukusta see" tõlgib UI taga hetkel renderdatud artefaktiks; vajadus on kaetud töökoha/artefakti lukustamisega ja eraldi visuaalelementide reeglit ei lisata (lisamise bürokraatia järgi). UI konfiguratsioon, mida kasutaja soovib säilitada, pildistatakse samuti artefaktina ja läheb samasse ladu. Liidese kroom (nupud, paneelid, paigutus) on teostus, mitte standard (põhimõte 6) ega ole kunagi spetsifikatsiooni lukustamise sihtmärk.

Avatud küsimused: lukustamise granulaarsus töökohast allpool; töökohapõhised lahtilaskmise tingimused; lukustusseisundite vastastikmõju verifitseerimisväravaga ja degradeeritud režiimiga.

## Suhe AI-OS-iga

Chat-first UI on eraldiseisev projekt, arendatud sama arhitektuuri ja reeglite all nagu [AI-OS](https://github.com/nikiminchev/AI-OS), kuid sõltumatult: üks avatud spetsifikatsioon, konkureerivad teostused, väljapääs alati avatud. Mitu selles dokumendis ei tühistata ühtegi AI-OS-i reeglit.
