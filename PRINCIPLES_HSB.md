# Zasady — Chat-first UI

Jazyki: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Wersija 0.2.0 — 25. december 2026. Kandydat na wudanje; každa zasahej wotpowiada swojojo wotmołwu a je wotewrjena na samostojne wotpokazanje.

## 1. **Chat-first, nje UI-first**

Jeližo móže wotmołwca dać to w chatowem rozhoworje, njedžeba so žana ina UI. Hłowny wobchad je rozhowor; grafiski UI budźe zbuźowany jedyn za to, što chat njedžěli zrobić. Wotmołwna skala: Jeližo po lěće móže być wjedno wěsće wotewrjene w naturalnym rozhowornym wěsću, to je zasahej přežał.

## 2. Jeden wobraz, jena wulica

Wužiwar přichodźi z potřebu; UI wotmołwja cez toku potřeby → wuslědki → wuběr, a njedaj wšědne "za wšo" opcije.

## 3. Postupne wozjewjenje

Najprostejša cesta je standard a widźoma; wšo inšo wotwari so jedyn na požišću. Postupne funkcionalnosće njesu začatkom cesty.

## 4. Warstwy, njedžo uniformnosć

- Wužiwarska warstwa: prosta wuběr.
- Warstwa integratora: API a konfiguracija.
- Warstwa implementatora: specifikacija.

## 5. Biurokracija přidawanja

Nowa funkcionalnosć musy wotpowiadać na pytanje: "Dźěli wužiwar to wotkryć, wobdźěli so wot wučiwa?" Funkcionalnosće, kotrež wuzwaja wučiwo, njesu wobdźěłane na hłówny wobraz.

## 6. UX je implementacija, njedžo standard

Podobnje ako ARM: specifikacija definuje, što musy wužiwar móc zrobić; konkurencijske implementacije decyduju, kaž to wypadnje. Konkurencija je naturalny wuběr za dobru UX. Wystup je wždy wotewrjeny.

## 7. Wšědna dostupnosć (z UII)

Njesú z [UII](https://github.com/nikiminchev/universal-interaction-interoperability): njezależnosć od wobsluhowych systemow, grafiskich prostrjejow, urjadow, zmyslow, fiziskeje lokalnosće a přenosowych protokolow. Wšědnosć po standardu, a njedžo po wotewrjenym zabezpečenju.

## 8. Zablokowanje aplikacije

Aplikacije móže być zablokowane a wotblokowane. Zasahej je rjadowo aditywny: njepřetoršuje žane inšo zasahej z AI-OS abo Chat-first UI (wotmołwna brána, prechód warstwow zhodnot, wustupowa brána, fail-closed semantika wšědnje wostanja; zablokowana aplikacija njeje wuwolnjena).

Semantika:

- Zablokowanje/wotblokowanje wotdźěla so w chatowem rozhoworje po standardu (podla zasaheja 1); grafiski kontrol je zbuźowany jedyn, jeližo chat to njedžěli zrobić.
- Chatowe pśikazanje za zablokowanje abo wotblokowanje je pśedłożenje, kaž každe inšo, a wotprawi wotmołwnu bránu AI-OS.
- Njasnosć = zakazane wotmołwy (fail-closed), kaž wšědnje w AI-OS.

Njewjasne pytanja: wotblokowace podměnki po aplikacijach; wzačmowanje zablokowaceho stanja z wotmołwnu bránu a z porušenym modusom.

## 9. Zablokowanje mjesca pracy

Jeližo ma UI mjesca pracy (trwałe kontexty wulic), móže być zablokowane — jednotliwe abo wotewrjeno wotewrjeno. Zasahej je rjadowo aditywny: njepřetoršuje žane inšo zasahej z AI-OS abo Chat-first UI (wotmołwna brána, prechód warstwow zhodnot, wustupowa brána, fail-closed semantika wšědnje wostanja; zablokowane mješto pracy njeje wuwolnjene).

Semantika:

- **Hłowny wótměr: ochrana před změnow.** Zablokowane mješto pracy wotprawi změnu; jeje stan je wobrazowany do AI-OS hashowaceho zřědłowego składowanja, tak zablokowanje je wotmołwne zmraženje, njedžo slubowanje.
- **Drugi wótměr: wosobne wužywanje.** Zablokowane mješto pracy móže tak woznačić, zo je jeno operator w džěłu; wobydwaj zmysły wostanja, ochrana před změnow je hłowny wótměr.
- **Dźědženje běži wot góry do dola jedyn:** zablokowanje aplikacije zablokuje wšě mjesca pracy w nim; zablokowanje mjesca pracy njezablokuje aplikaciju (proponowany standard, wotpokazatelny).
- Zablokowanje/wotblokowanje wotdźěla so w chatowem rozhoworje po standardu (podla zasaheja 1); grafiski kontrol je zbuźowany jedyn, jeližo chat to njedžěli zrobić.
- Chatowe pśikazanje za zablokowanje abo wotblokowanje je pśedłożenje, kaž každe inšo, a wotprawi wotmołwnu bránu AI-OS.
- Njasnosć = zakazane wotmołwy (fail-closed), kaž wšědnje w AI-OS.
- Zablokowanja wjaza su k artefaktam, njedžo k pixelam. Wobrazowy element je wobrazowanje, njedžo substancija: što móže być zablokowane, to je wšo z identitu a wotmołwnosću — artefakt w hashowacej zřědłowej składowarni. Wužiwar, ki pša "zablokuj to" w chatowem rozhoworju, je UI přeložene na aktualny artefakt, ki je wobrazowany pod nim; potřeby so wobstarja wót mjesca pracy/artefaktow a njedžadna wotręna zasahej wot zablokowanja wobrazowych elementow (podla biurokracije přidawanja). Wužiwarska konfiguracija, ktoruž wužiwar chce wotpowadu, je wobrazowana wotpowadu jako artefakt a wchadźi do stej składowarnje. Interfejsowy chrome (pśitule, panele, layout) je implementacija, njedžo standard (zasahej 6), a njedžadny wótměr zablokowanja specifikacije.

Njewjasne pytanja: zablokowanska granularnosć pod mjescom pracy; wotblokowace podměnki po mjesce pracy; wzačmowanje zablokowaceho stanja z wotmołwnu bránu a z porušenym modusom.

## Wzačmowanje k AI-OS

Chat-first UI je wotręny projekt, wotewrjeny pod tym samym architekturowym a zasahejowym systémom ako [AI-OS](https://github.com/nikiminchev/AI-OS), ale njezależny: jena wotewrjena specifikacija, konkurencijske implementacije, wystup wždy wotewrjeny. Ničo w tym dokumentje njepřetoršuje žane zasahej AI-OS.