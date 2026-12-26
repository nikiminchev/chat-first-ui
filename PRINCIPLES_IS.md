# Grundvallarreglur — Chat-first UI

Tungumál: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Útgáfa 0.2.0 — 25. desember 2026. Framleiðslukröfu; hver regla hér að neðan er með upprunatáknun og er opin fyrir óháðri afsönkun.

## 1. **Spjall fyrst, ekki viðmót fyrst**

Ef gervigreindin getur afhent það í spjalli, þarf ekkert annað viðmót. Aðalviðmótið er samtal; grafískt viðmót er byggt aðeins fyrir það sem spjall getur ekki afhent. Gildispróf: ef á einu ári má lýsa aðal aðganginum með einni setningu á náttúrulegu máli, þá hefur reglunni verið uppfyllt.

## 2. Einn skjár, ein verkefni

Notandinn kemur með þörf; viðmótið svara með flæði þarfa → niðurstöður → val, ekki með yfirliti yfir allt. Sýna aldrei „varúðarvalkosti“.

## 3. Stigvaxandi uppljóstrun

Einfaldasta leiðin er sjálfgefin og sýnileg; allt annað opnast aðeins eftir beiðni. Framúrstefnandi virkni byrjar aldrei ferðina.

## 4. Lög, ekki einsleiki

- Notendalag: einfalt val.
- Samþættingarlag: API og uppsetning.
- Framkvæmdarlag: sérstöðukröfur.

## 5. Reglur um viðbætur

Ný virkni verður að standast prófið „upplifir notandinn hana án þjálfunar?“. Virkni sem krefst þjálfunar fer ekki inn á aðalskjá.

## 6. Notendaupplifun er framkvæmd, ekki staðall

Líkt og ARM: sérstöðukröfur skilgreina það sem notandinn verður að geta framkvæmt; samkeppnisframkvæmdir ákveða hvernig það lítur út. Samkeppni er náttúrulegt val fyrir góða notendaupplifun. Útgangur er alltaf opinn.

## 7. Almenn aðgengi (með UII)

Fylgst með [UII](https://github.com/nikiminchev/universal-interaction-interoperability): óháð stýrikerfum, grafískum umhverfum, tækjum, skynjunarhæfni, staðsetningu og samskiptastaðli. Almenn aðgengi sjálfgefi, ekki með sérstökum úrræðum.

## 8. Læsingu forrita

Forrit geta verið læs eða ólæs. Reglan er stranglega viðbótarregla: hún fellir ekki niður neina aðra reglu AI-OS eða Chat-first UI (staðfestingarhlið, gildislögun, útgangshlið, „fail-closed“ merkingarhalda öll; læs forrit er ekki undanþegið). Merkingar:

- Læsingu/ó-læsingu fer fram í spjalli sjálfgefið (samkvæmt reglu 1); grafísk stjórnun er byggð aðeins ef spjall getur ekki afhent það.
- Spjallskipun til að læs eða ólæs er tillaga eins og aðrar og fer í gegnum staðfestingarhlið AI-OS.
- Tvíræðni = aðgerð neitað („fail-closed“), eins og alls staðar í AI-OS.

Opin spurningar: aðskilinn ó-læsingu per forrit; samspil læsingu ástands við staðfestingarhlið og við skertan ham.

## 9. Læsingu vinnustaða

Ef viðmótið hefur vinnustaði (varanleg verkefnissamhenur), geta einstakir vinnustaðir verið læsir — einn eða fleiri samtímis. Reglan er stranglega viðbótarregla: hún fellir ekki niður neina aðra reglu AI-OS eða Chat-first UI (staðfestingarhlið, gildislögun, útgangshlið, „fail-closed“ merkingarhalda öll; læs vinnustaður er ekki undanþegið). Merkingar:

- **Aðaltilgangur: vernd gegn breytingum.** Læs vinnustaður neitar breytingum; ástand hans er vistað í gagnageymslu AI-OS með hash-tengdum listum, svo læsingu er staðfest frysting, ekki loforð.
- **Annað tilgangur: einokunar aðgangur.** Læs vinnustaður getur einnig þýtt einn notandi í einu; bæði merkingar standa, vernd gegn breytingum er aðaltilgangurinn.
- **Arfgengni gengur aðeins niður:** að læs forrit læsir allan vinnustaði innan þess; að læs vinnustað læsir ekki forritið (tillaga, afsönnunarskylda).
- Læsingu/ó-læsingu fer fram í spjalli sjálfgefið (samkvæmt reglu 1); grafísk stjórnun er byggð aðeins ef spjall getur ekki afhent það.
- Spjallskipun til að læs eða ólæs er tillaga eins og aðrar og fer í gegnum staðfestingarhlið AI-OS.
- Tvíræðni = aðgerð neitað („fail-closed“), eins og alls staðar í AI-OS.
- Læsingar bindast við hluti, ekki við punkta. Sýnilegt stjórntæki er túlkun, ekki efnislegur hlutur: það sem má læs er allt með auðkenni og staðfestanleika — hlutur í hash-tengdri gagnageymslu. Notandi sem segir „læs þetta“ í spjalli er þýtt af viðmótinu yfir í hlutinn sem fyrir er sýndur bak við það; þörfin er uppfyllt með læsingu vinnustaða/hluta, og sérstök regla um læsingu sýnilegra stjórntækja er ekki bætt við (samkvæmt reglu um viðbætur). Notandinn getur einnig viljað varðveita stillingar viðmótsins sem hlut og þær eru vistaðar í sömu gagnageymslu. Viðmótshlutir (hnappar, gluggar, uppsetning) eru framkvæmd, ekki staðall (regla 6), og eru aldrei læsihlutur samkvæmt sérstöðukröfum.

Opin spurningar: smæðarmörk læsingu fyrir neðan vinnustað; ó-læsingu skilyrði per vinnustað; samspil læsingu ástands við staðfestingarhlið og við skertan ham.

## Tengsl við AI-OS

Chat-first UI er aðskilið verkefni, þróað samkvæmt sömu arkitektúr og reglum og [AI-OS](https://github.com/nikiminchev/AI-OS), en óháð: ein opin sérstöðukröfur, samkeppnisframkvæmdir, útgangur alltaf opinn. Ekkert í þessum skjali fellir niður neina reglu AI-OS.