# Elvek — Chat-first UI

Nyelvek: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

0.2.0-es verzió — 2026. december 25. Közzétételi jelölt; az alábbi elvek mindegyike hordozza eredetét, és nyitott a független cáfolatra.

## 1. Először csevegés, nem UI

Ha az AI a beszélgetésben tudja kézbesíteni, más felület nem szükséges. Az elsődleges felület a beszélgetés; grafikus felület csak arra épül, amivel a csevegés nem boldogul. Túlélési próba: ha egy év múlva a fő belépés egy természetes nyelvű mondattal leírható, az elv túlélte.

## 2. Egy képernyő, egy feladat

A felhasználó egy igénnyel érkezik; a UI igény → eredmények → választás folyamattal válaszol, nem minden katalógusával. Soha ne mutass „esetre fenntartott" opciókat.

## 3. Fokozatos feltárás

A legegyszerűbb út az alapértelmezett és látható; minden más csak igényre nyílik. A haladó funkció soha nem indítja az utazást.

## 4. Rétegek, nem egyformaság

- Felhasználói réteg: egyszerű választás.
- Integrátori réteg: API és konfiguráció.
- Megvalósítói réteg: specifikáció.

## 5. A hozzáadás bürokráciája

Egy új funkción át kell esnie a teszten: „a felhasználó képzés nélkül felfedezi?" A képzést igénylő funkciók nem kerülnek a fő képernyőre.

## 6. Az UX megvalósítás, nem szabvány

Mint az ARM: a specifikáció meghatározza, mit kell tudnia a felhasználónak; a versengő megvalósítások döntik el, hogyan néz ki. A verseny a jó UX természetes kiválasztódása. A kilépés mindig nyitott.

## 7. Egyetemes hozzáférhetőség (a UII-vel)

A [UII](https://github.com/nikiminchev/universal-interaction-interoperability)ivel együtt hordozva: függetlenség az operációs rendszerektől, grafikus környezetektől, eszközöktől, érzékelési képességektől, fizikai helytől és kommunikációs protokolloktól. Egyetemesség alapértelmezetten, nem kifejezett rendelkezéssel.

## 8. Alkalmazások zárolása

Az alkalmazások zárolhatók és feloldhatók. A szabály szigorúan additív: semmilyen AI-OS- vagy Chat-first UI-szabályt nem semmissé (ellenőrző kapu, értékréteg átengedése, kimeneti kapu és fail-closed szemantika mind érvényben marad; a zárolt alkalmazás nem mentesített alkalmazás).

Szemantika:

- A zárolás/feloldás alapértelmezetten a beszélgetésben történik (1. elv); grafikus vezérlő csak akkor épül, ha a csevegés nem boldogul vele.
- A beszélgetésben adott zárolási vagy feloldási parancs bármely más javaslathoz hasonlóan az AI-OS ellenőrző kapuján megy át.
- Kétértelműség = megtagadott művelet (fail-closed), mint mindenhol az AI-OS-ban.

Nyitott kérdések: alkalmazásonkénti feloldási feltételek; a zárolási állapotok kölcsönhatása az ellenőrző kapuval és a degradált móddal.

## 9. Munkaterületek zárolása

Ha a UI rendelkezik munkaterületekkel (állandó feladatkörnyezetekkel), konkrét munkaterületek zárolhatók — egyenként vagy többet egyszerre. A szabály szigorúan additív: semmilyen AI-OS- vagy Chat-first UI-szabályt nem semmissé (ellenőrző kapu, értékréteg átengedése, kimeneti kapu és fail-closed szemantika mind érvényben marad; a zárolt munkaterület nem mentesített munkaterület).

Szemantika:

- **Elsődleges cél: a változás elleni védelem.** A zárolt munkaterület elutasítja a módosítást; állapota pillanatképként a AI-OS hash-láncú artefakt-tárába kerül, így a zár ellenőrizhető lefagyasztás, nem ígéret.
- **Másodlagos cél: kizárólagos hozzáférés.** A zárolt munkaterület jelenthet egyszerre egy operátort is; mindkét jelentés érvényes, a változás elleni védelem az elsődleges.
- **Az öröklődés csak lefelé folyik:** egy alkalmazás zárolása minden munkaterületét zárolja; egy munkaterület zárolása nem zárolja az alkalmazást (javasolt alapértelmezett szemantika, cáfolható).
- A zárolás/feloldás alapértelmezetten a beszélgetésben történik (1. elv); grafikus vezérlő csak akkor épül, ha a csevegés nem boldogul vele.
- A beszélgetésben adott parancs bármely más javaslathoz hasonlóan az AI-OS ellenőrző kapuján megy át.
- Kétértelműség = megtagadott művelet (fail-closed), mint mindenhol az AI-OS-ban.
- A zárak az artefaktokhoz kötődnek, nem a pixelekhez. A vizuális elem megjelenítés, nem szubsztancia: csak az zárolható, ami identitással és ellenőrizhetőséggel bír — artefakt a hash-láncú tárban. A beszélgetésben mondott „zárold ezt"-t a UI az éppen mögötte megjelenített artefaktra fordítja; az igényt a munkaterület/artefakt zárolása fedezi, és külön vizuális elemekre vonatkozó szabály nem kerül hozzáadásra (a hozzáadás bürokráciája szerint). A felhasználó által megőrizni kívánt UI-konfiguráció ugyancsak artefaktként kerül pillanatképbe, és ugyanabba a tárba lép. A felület díszlete (gombok, panelek, elrendezés) megvalósítás, nem szabvány (6. elv), és soha nem a specifikáció zárolási célja.

Nyitott kérdések: a zárolás granularitása a munkaterület alatt; munkaterületenkénti feloldási feltételek; a zárolási állapotok kölcsönhatása az ellenőrző kapuval és a degradált móddal.

## Kapcsolat az AI-OS-szel

A Chat-first UI külön projekt, az [AI-OS](https://github.com/nikiminchev/AI-OS)-szel azonos architektúra és szabályok alatt fejlesztve, de függetlenül: egy nyílt specifikáció, versengő megvalósítások, a kilépés mindig nyitott. Ebben a dokumentumban semmi sem írja felül az AI-OS egyetlen szabályát sem.
