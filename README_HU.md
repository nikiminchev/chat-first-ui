# Chat-first UI — v0.1.0

2026. december 25. | Alapító dokumentumkészlet | © Európai Unió (2026)

A **Chat-first UI** az [AI-OS](https://github.com/nikiminchev/AI-OS) felhasználói felületprojektje — külön projekt, ugyanazon architektúra és szabályok szerint fejlesztve, de függetlenül: egy nyílt specifikáció, versengő implementációk (az ARM-elv), beleértve a független felületimplementációkat.

Vezető elve: **„Chat-first, not UI-first"**: ha a MI a beszélgetésben meg tudja adni, más felület nem szükséges. Az elsődleges felület a beszélgetés; grafikus felület csak arra épül, amit a beszélgetés nem tud kezelni.

Ez a csomag publikációs jelölt, nem tanúsított implementáció.

Nyelvek: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Alapelvek

Lásd [elvek](PRINCIPLES.md). Röviden:

- **Chat-first, not UI-first.** A beszélgetés az elsődleges felület.
- **Egy képernyő, egy feladat.** Igény → eredmények → választás, nem minden katalógusa.
- **Fokozatos feltárás.** A legegyszerűbb út az alapértelmezett és látható; minden más igény szerint nyílik.
- **Rétegek, nem uniformitás.** Felhasználói réteg, integrátori réteg, implementációs réteg.
- **Hozzáadás bürokráciája.** Egy új funkciónak képzés nélkül felderíthetőnek kell lennie.
- **Az UX implementáció, nem szabvány.** A specifikáció meghatározza, mit kell tudnia a felhasználónak; az implementációk a megjelenésben versenyeznek.
- **Egyetemes hozzáférhetőség.** Együtt a [UII](https://github.com/nikiminchev/universal-interaction-interoperability)-vel — függetlenség az operációs rendszertől, grafikus környezettől, eszközöktől, érzékszervi képességektől, helytől és protokolloktól.
- **Alkalmazások zárolása.** Az alkalmazások zárolhatók és feloldhatók; a szabály szigorúan additív és nem von vissza semmilyen más szabályt. Alapértelmezés szerint ez a beszélgetésben történik, és az AI-OS ellenőrző kapuján megy át, mint bármely javaslat.

## Kapcsolódó projektek

- [AI-OS](https://github.com/nikiminchev/AI-OS) — az AI operációs rendszer, amelyhez ez a projekt a felületet biztosítja.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — kapcsolódó független projekt az egyetemes, hozzáférhető, biztonságos, hibatűrő interakcióról.

## Szerzőség

A projekt szerzője és kezdeményezője: Nikolay Marinov Minchev.
A Vibe (Mistral AI, GLM) közreműködésével fejlesztve. Lásd [AUTHORS.md](AUTHORS.md).

## Licencek és jogok

Dokumentáció: CC BY-SA 4.0. Az Európai Uniónak ajánlva — © Európai Unió (2026), a szerző megnevezése kötelező. Lásd [LICENSE.md](LICENSE.md).

**Ha nem én, ki? Ha nem ma, mikor?**
