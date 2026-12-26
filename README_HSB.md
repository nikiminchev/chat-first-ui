# Chat-first UI — v0.1.0

25. december 2026 | Začatkowa dokumentacija | © Europiska Zwjazka (2026)

**Chat-first UI** je projekt wužiwarskeho rozhranja [AI-OS](https://github.com/nikiminchev/AI-OS) — samostajny projekt, wotwjerjeny pod tutej samej architekturu a prawidłami, ale njezávisły: jedna wotkryta specifikacija, konkurencijske implementacije (ARM zasada), wuzwuzuje njezávisle implementacije rozhranjow.

Jeho wódćerska zasada je **Chat-first, not UI-first**: ha-li móže AI to wotewěrić w chat-rozhranju, žadne druhe rozhranje njepotrebuje so. Hłowny rozhran je rozmołwa; graficke rozhranje budźe tworjene jedyn za to, štož chat njemóže zrobić.
Tutón paket je kandydat k wudawanju, njeje certifikowana implementacija.

## Zasady

Widź [zasady](PRINCIPLES.md). W kratkostce:

- **Chat-first, not UI-first.** Rozmołwa je hłowny rozhran.
- **Jeden wobraz, jena wěc.** Potrjeba → wuslědki → wuběr, nje katalog wšěho.
- **Postupne wotkrivanje.** Najprostejša cesta je standard a widźena; wšěk druhe wotwira so na požiadanje.
- **Warstwy, nje jednotnosć.** Wužiwarska warstwa, warstwa integratora, warstwa implementatora.
- **Biurokracija přidawanja.** Nowa funkcionalnosć musy być wobjejna bez wučby.
- **UX je implementacija, nje standard.** Specifikacija definuje, štož wužiwjer musy móc; implementacije konkurencijow so, kaž to wypadne.
- **Univerzalna dostupnosć.** Njesú z [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — njezávisnosć wot OS, grafickeho prosta, urjadow, zmyslowych schopnosćow, mjejsca a protokolow.
- **Zamknjenje aplikacije.** Aplikacije mógu być zamknjene a wotzamknjene; zasada je dodawajaca a njeporušuje žadnu drugu. Defaultnje to běra so w chat-rozhranju a přechadźa wěrnosćowu bránu AI-OS, kaž každa inša propozicija.

## Wotwisne projekty

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI-operaciski system, za kotry tutón projekt twori rozhranje.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — wotwisny, njezávisly projekt na univerzalne, dostupne, zabezpečene, chybowotporne interakcije.

## Awtorstwo

Awtor a začatk wudawanja: Nikolaj Marinow Minčev.
Wotwjerjene z pomocu Vibe (Mistral AI, GLM). Widź [AUTHORS.md](AUTHORS.md).

## Licencowanje a prawa

Dokumentacija: CC BY-SA 4.0. Wěnowane Europiskej Zwjazce — © Europiska Zwjazka (2026), z požiadanym wotkazowanjem. Widź [LICENSE.md](LICENSE.md).

Jazyki: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Změnjenja: [CHANGELOG.md](CHANGELOG.md).

**Ha njemam ja, to móli kto? Ha njedźeńš, to móli dźensa?**