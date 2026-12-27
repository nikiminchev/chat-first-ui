> **Draft translation — not final.** This translation is incomplete and not yet reviewed; it may contain untranslated passages (English or French) and errors. The authoritative version is the [English original](README.md).

# Chat-first UI — v0.1.0

25 December 2026 | ⵜⴰⵔⴰⵊⵎⵄⵜ ⵏ ⵢⵉⵙⴻⵎⵍⵉⵢⴻⵏ ⵏ ⵓⵙⴱⴷⵓ (founding document set) | © European Union (2026)

**Chat-first UI** ⴷ ⴰⵙⴻⵏⴼⴰⵔ ⵏ ⵓⴳⵔⵓⴷⴻⵎ ⵏ ⵓⵙⴻⵇⴷⴰⵛ ⵏ [AI-OS](https://github.com/nikiminchev/AI-OS) — ⴰⵙⴻⵏⴼⴰⵔ ⵢⴻⵍⴷⵉⵏ ⵙ ⵢⵉⵎⴰⵏ-ⵉⵙ, ⵢⴻⵜⵜⵡⴰⵙⵏⴻⴼⵍⴰ ⵙ ⵜⵔⴰⵢⵜ ⴷ ⵢⵉⵍⵓⴳⴰⵏ ⵏⵏⵉ, ⵎⴰⵛⵛⵉ ⵢⴻⵍⴷⵉⵏ ⵙ ⵜⵉⵎⴰⵏⵉⵜ: ⵢⵉⵡⴻⵏ ⵓⵙⴼⴰⵔ ⵢⴻⵍⴷⵉⵏ, ⵜⵉⵙⵏⴰⵙⵉⵏ ⵉⵜⵜⴻⵎⵣⵉⵣⵡⵉⵔⴻⵏ (ⴰⵏⵣⴰⵢ ⵏ ARM), ⴷⴰⵖⴻⵏ ⵜⵉⵙⵏⴰⵙⵉⵏ ⵏ UI ⵉⵎⴰⵏⵉⵢⴻⵏ.

ⵜⴰⵔⴰⵢⵜ ⵏ ⵓⵎⴰⵀⵉⵍ ⵏⵏⵙ: **Chat-first, ⵎⴰⵛⵛⵉ UI-first**: ⵎⴰ ⵉⵣⵎⴻⵔ AI ⴰⴷ ⵜⵜ-ⵉⴳ ⴷⴻⴳ ⵓⴷⵉⵡⴻⵏⵏⵉ, ⵓⵔ ⵉⵍⴰⵇ ⴰⵔⴰ UI ⵏⵏⵉⴹⴻⵏ. ⵓⴷⵉⵡⴻⵏⵏⵉ ⴷ ⴰⴳⵔⵓⴷⴻⵎ ⴰⵎⴻⵣⵡⴰⵔⵓ; UI ⵏ ⵓⴳⴷⵉⵍ ⵢⴻⵜⵜⵡⴰⴱⵏⴰ ⵡⴰⵔ ⵉ ⵡⴰⵢⴻⵏ ⵓⵔ ⵢⵣⵎⵉⵔ ⵓⴷⵉⵡⴻⵏⵏⵉ ⴰⴷ ⵜ-ⵙⴻⵍⴽⴻⵎ.
ⵜⴰⵔⴰⵊⵎⵄⵜ-ⴰ ⵜⴻⵜⵜⵓⵙⵓⴼⵓ ⵖⴻⵔ ⵓⵙⵙⴼⵓⵖ (publication candidate), ⵎⴰⵛⵛⵉ ⵓⵔ ⵜⵍⵍⵉ ⴷ implementation ⵢⴻⵜⵜⵓⵙⴻⵏⵜⴻⵎ.

## ⵉⵏⵣⴰⵢⴻⵏ

ⵥⴻⵔ [ⵉⵏⵣⴰⵢⴻⵏ](PRINCIPLES.md). ⵙ ⵜⴰⵖⵣⴰⴹⵉⵎⵜ (in brief):

- **Chat-first, not UI-first.** ⵓⴷⵉⵡⴻⵏⵏⵉ ⴷ ⴰⴳⵔⵓⴷⴻⵎ ⴰⵎⴻⵣⵡⴰⵔⵓ.
- **One screen, one task.** ⵜⴰⵃⵡⴰⵊⵜ → ⵉⴳⵎⴰⴹⴻⵏ → ⴰⴼⵔⴰⵏ, ⵎⴰⵛⵛⵉ ⵎⴰ ⵛ catalog ⵏ ⵢⴰⵍ ⵜⴰⵖⴰⵡⵙⴰ.
- **Progressive disclosure.** ⴰⴱⵔⵉⴷ ⴰⴼⵔⴰⵙⴰⵏ ⴷ ⴰⵎⴻⵏⵙⴰⵡ ⴷ ⵢⴻⵜⵜⴰⵔⴰⵏ; ⵢⴰⵍ ⵡⴰⵢⴻⵏ ⵏⵏⵉⴹⴻⵏ ⵢⴻⵍⴷⵉ ⴽⴰⵏ ⵙ ⵓⵙⵓⵜⵜⵔ (on demand).
- **Layers, not uniformity.** User layer, integrator layer, implementer layer.
- **Bureaucracy of addition.** ⵜⵉⵡⵓⵔⵉⵜ ⵜⴰⵎⴰⵢⵏⵓⵜ ⵉⵍⴰⵇ ⴰⴷ ⵢⴻⵜⵜⴰⵡⵉⵜ ⵜ ⵓⵙⴻⵇⴷⴰⵛ ⴰⵔ ⴰⵙⴻⵍⵎⴻⴹ (training).
- **UX is implementation, not standard.** ⴰⵙⴼⴰⵔ ⵉⵙⴱⴰⴷⵓⵢ ⴰⵎⴰ ⵢⵣⵎⵉⵔ ⵓⵙⴻⵇⴷⴰⵛ ⴰⴷ ⵢⴻⵅⴷⴻⵎ; ⵜⵉⵙⵏⴰⵙⵉⵏ ⵉⵜⵜⴻⵎⵣⵉⵣⵡⵉⵔⴻⵏ ⵖⴻⴼ ⴰⵎⴽ ⴰⵔⴰ ⴱⴰⵏⴻⵏⵜ.
- **Universal accessibility.** ⵜⵜⵡⴰⵙⵏⴻⵔⵏⴰ ⴷⴰⵖⴻⵏ ⵙ [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — ⵜⵉⵎⴰⵏⵉⵜ ⵙⴻⴳ OS, ⵙⴻⴳ graphical environment, ⵙⴻⴳ ⵉⵙⵓⴷⴰⵙ, ⵙⴻⴳ ⵜⵉⵣⵎⴰⵔ ⵏ ⵢⵉⵃⵓⵍⴼⴰⵏ, ⵙⴻⴳ ⵓⴷⴻⴳ ⴷ protocols.
- **Application locking.** ⵉⵙⵏⴰⵙⴻⵏ ⵣⵎⵔⴻⵏ ⴰⴷ ⵢⴻⵜⵜⵡⴰⵙⴻⴽⴽⴻⵔⴻⵏ ⴷ ⴰⴷ ⵢⴻⵜⵜⵡⴰⵍⵍⴻⵏ; ⴰⵍⵓⴳⴻⵏ-ⴰ ⵉⵜⵜⴻⵎⵣⵉ ⴽⴰⵏ (strictly additive) ⴷ ⵓⵔ ⵉⵙⴼⴰⵙⵉ ⴰⵍⵓⴳⴻⵏ ⵏⵏⵉⴹⴻⵏ. ⵙ ⵡⴰⵎⴻⵏⵙⴰⵡ ⵉⴳ ⵢⴻⵜⵜⵡⴰⴽⴽⴰ ⴷⴻⴳ ⵓⴷⵉⵡⴻⵏⵏⵉ, ⴷ ⵢⴻⵜⵜⴻⵣⴷⵓ ⵙⴻⴳ verification gate ⵏ AI-OS ⴰⵎ ⵢⴰⵍ proposal ⵏⵏⵉⴹⴻⵏ.

## ⵢⵉⵙⴻⵏⴼⴰⵔⴻⵏ ⵢⴻⵜⵜⵉⵛⴷⴻⵏ ⵖⴻⵔ ⵡⴰⵢⴰ

- [AI-OS](https://github.com/nikiminchev/AI-OS) — ⴰⵏⴰⴳⵔⴰⵡ ⵏ ⵓⵎⴰⵀⵉⵍ ⵏ AI; ⴰⵙⴻⵏⴼⴰⵔ-ⴰ ⵢⴻⵜⵜⴰⵡⴰ ⵢⵉⵡⴻⵏ ⵏ ⵓⴳⵔⵓⴷⴻⵎ ⵏ ⵓⵙⴻⵇⴷⴰⵛ.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — ⴰⵙⴻⵏⴼⴰⵔ ⵢⴻⵍⴷⵉⵏ ⵖⴻⴼ interaction ⵉⵡⴰⵜⴰⵏ ⵉ ⵎⴻⴷⴷⴻⵏ ⴰⴽⴽ (universal, accessible), ⴰⵃⵔⵣⴰⵏ, ⵢⴻⵣⵎⵉⵔⴻⵏ ⴰⴷ ⵢⴻⵙⵙⴻⴼⵔⴻⴽ ⵜⵓⵛⵛⴹⵉⵡⵉⵏ (error-tolerant).

## ⴰⵎⴻⴳⴳⴰⵢ

ⴰⵎⴻⴳⴳⴰⵢ ⴷ ⵓⵎⴻⴱⴷⴰⵢ ⵏ ⵓⵙⴻⵏⴼⴰⵔ: Nikolay Marinov Minchev.
ⵢⴻⵜⵜⵡⴰⵙⵏⴻⴼⵍⴰ ⵙ ⵜⵍⴻⵍⵜ ⵏ Vibe (Mistral AI, GLM). ⵥⴻⵔ [AUTHORS.md](AUTHORS.md).

## ⵜⴰⵙⴻⵎⵍⵉⵜ ⴷ ⵢⵉⵣⵔⴼⴰⵏ

ⵜⴰⵙⴻⵎⵍⵉⵜ: CC BY-SA 4.0. ⵜⴻⵜⵜⵓⴼⴽⴰ ⵉ ⵜⵎⵓⵏⵜ ⵜⴰⵡⵔⵓⴼⵉⵜ — © European Union (2026), ⵉⵍⴰⵇ ⴰⴷ ⴷ-ⵉⵜⵜⵓⴱⴷⴻⵔ ⵓⵎⴻⴳⴳⴰⵢ. ⵥⴻⵔ [LICENSE.md](LICENSE.md).

ⵜⵓⵜⵍⴰⵢⵉⵏ: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslensna](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

ⴰⵎⵣⵓⵔⵓ (history) ⵏ ⵢⵉⵙⵏⵉⴼⴰⵍ: [CHANGELOG.md](CHANGELOG.md).

**ⵎⴰ ⵎⴰⵛⵛⵉ ⵏⴻⴽⴽⵉ, ⴰⵏⵡⴰ? ⵎⴰ ⵎⴰⵛⵛⵉ ⴰⵙⵙ-ⴰ, ⵎⴻⵍⵎⵉ?**
