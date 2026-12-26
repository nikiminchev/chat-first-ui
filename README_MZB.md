Lughāt/ⵜⴰⵔⴰⵢⵜ ⵏ ⵓⵎⴰⵀⵉⵍ ⵏⵏⵙ: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslensna](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

# Chat-first UI — v0.1.0

25 December 2026 | majmūʿat al-wathāʾiq al-taʾsīsiyya (founding document set) | © European Union (2026)

**Chat-first UI** huwa mashruʿ al-user interface li-[AI-OS](https://github.com/nikiminchev/AI-OS) — mashruʿ ākhar, mutanawwal bi-nafs al-architecture wa-l-qawāʿid, lākin mustaqill: qāʿida maftūḥa waḥda (open specification), competing implementations (mabdaʾ ARM), wa-zālikan UI implementations mustaqilla.

Qāʿidatuhu al-murshida: **Chat-first, laysa UI-first**: idhā kāna al-AI yumkin an yuqaddimahu fī chat, fa-lā yaḥtāj ilā UI ākhar. Al-interface al-asliyy huwa al-ḥiwār; UI graphical tunshāʾ li-mā lā yastatīʿ al-chat an yataḥammaluh faqaṭ.
Hādhā al-package huwa publication candidate, laysa implementation certified.

## Principles

Unẓur [principles](PRINCIPLES_MZB.md). Fī al-khiṭāṭ:

- **Chat-first, not UI-first.** Al-ḥiwār huwa al-interface al-asliyy.
- **One screen, one task.** Ḥāja → results → ikhtiyār, laysa catalogue li-kulli shayʾ.
- **Progressive disclosure.** Al-ṭarīq al-asʾal huwa default wa-ẓāhir; kulli mā siwāhu maftūḥ ʿalā al-ṭalab.
- **Layers, not uniformity.** User layer, integrator layer, implementer layer.
- **Bureaucracy of addition.** Feature jadīd lāzim an yajidahu al-user min dūn training.
- **UX is implementation, not standard.** Al-spec yaḥddud mā lāzim an yastatīʿ al-user an yafʿaluh; implementations tanāfis ʿalā kayfa yabdu.
- **Universal accessibility.** Maʿa [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independence min al-OS, graphical environment, devices, sensory abilities, al-makān wa-l-protocols.
- **Application locking.** Applications yumkin an tuqfal wa-tuftaḥ; al-qāʿida strictly additive wa-lā tulghī ay qāʿida ukhra. Bi-l-aṣl hādhā yaḥduth fī chat, wa-yamurru min AI-OS verification gate ka-ay proposal ākhar.

## Related projects

- [AI-OS](https://github.com/nikiminchev/AI-OS) — nizām al-tashghīl al-AI alladhī yuqaddimu hādhā al-mashruʿ al-UI lahu.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — mashruʿ mutaʿalliq, mustaqill, ʿalā interaction universal, accessible, secure, error-tolerant.

## Authorship

Al-muʾallif wa-mubtadiʾ al-mashruʿ: Nikolay Marinov Minchev.
Mutanawwal bi-musāʿada n Vibe (Mistral AI, GLM). Unẓur [AUTHORS.md](AUTHORS.md).

## Licensing and rights

Documentation: CC BY-SA 4.0. Mukhliṣ li-European Union — © European Union (2026), maʿa attribution mulzim. Unẓur [LICENSE.md](LICENSE.md).

Change history: [CHANGELOG.md](CHANGELOG.md).

**If not me, who? If not today, when?**
