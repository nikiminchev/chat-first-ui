Lughāt/ⵜⴰⵔⴰⵢⵜ ⵏ ⵓⵎⴰⵀⵉⵍ ⵏⵏⵙ: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslensna](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

# Principles — Chat-first UI

Version 0.2.0 — 25 December 2026. Publication candidate; kulli qāʿida fī al-suqūl taḥmilu aṣlahā wa-maftūḥa li-l-ibtikār (refutation) al-mustaqill.

## 1. Chat-first, not UI-first

Idhā kāna al-AI yumkin an yuqaddimahu fī chat, fa-lā yaḥtāj ilā UI ākhar. Al-interface al-asliyy huwa al-ḥiwār; UI graphical tunshāʾ li-mā lā yastatīʿ al-chat an yataḥammaluh faqaṭ. Success check: idhā fī ʿām wāḥid yumkin waṣf al-madkhal al-asliyy bi-jumla waḥda min al-lugha al-ṭabīʿiyya, fa-qad naqāhat al-qāʿida.

## 2. One screen, one task

Al-user yaʾtī bi-ḥāja; al-UI yujīb ʿabr masīr ḥāja → results → ikhtiyār, laysa catalogue li-kulli shayʾ. Abadan lā tuʿriḍ options "just in case".

## 3. Progressive disclosure

Al-ṭarīq al-asʾal huwa default wa-ẓāhir; kulli mā siwāhu maftūḥ ʿalā al-ṭalab faqaṭ. Al-wāẓāʾif al-mutaqaddima abadan lā tabdaʾ al-riḥla.

## 4. Layers, not uniformity

- User layer: ikhtiyār basīṭ.
- Integrator layer: API wa-configuration.
- Implementer layer: specification.

## 5. Bureaucracy of addition

Feature jadīd lāzim an yamurru min al-imtiḥān: "hal yajiduh al-user min dūn training?" Al-features allatī taḥtāj training lā tudkhul al-screen al-asliyy.

## 6. UX is implementation, not standard

Mithl ARM: al-specification yaḥddud mā lāzim an yastatīʿ al-user an yafʿaluh; competing implementations taqarrir kayfa yabdu. Al-tanāfus huwa al-ikhtiyār al-ṭabīʿī (natural selection) li-UX jayyid. Al-khurūj maftūḥ abadan.

## 7. Universal accessibility (with UII)

Maʿa [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independence min operating systems, graphical environments, devices, sensory abilities, al-makān al-fizīki wa-communication protocols. Universal bi-l-default, lā bi-takāssus ṣarīḥ.

## 8. Application locking

Applications yumkin an tuqfal wa-tuftaḥ. Al-qāʿida strictly additive: lā tulghī ay qāʿida ukhra min AI-OS aw Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics — kulluhā bāqiya nāfidha; application muqfal laysa application maʿfī minhum).

Semantics:

- Bi-l-aṣl, al-qafl wa-l-fatḥ yaḥduthān fī chat (bi-ḥasab al-qāʿida 1); graphical control tunshāʾ faqaṭ idhā lā yastatīʿ al-chat an yataḥammaluh.
- Amr chat li-l-qafl aw li-l-fatḥ huwa proposal ka-ay shayʾ ākhar, wa-yamurru min AI-OS verification gate.
- Al-lubāʿ (ambiguity) = rafḍ al-fiʿl (fail-closed), ka-fī kulli makān fī AI-OS.

Open questions: shurūṭ al-fatḥ li-kulli application; taʾthīr ḥālāt al-qafl ʿalā verification gate wa-ʿalā degraded mode.

## 9. Workplace locking

Idhā kāna fī al-UI workplaces (task contexts dāʾima), mumkin qafl workplaces muʿayyina — wāḥdatan aw baʿḍahā maʿa baʿḍ fī waḥd wāḥid. Al-qāʿida strictly additive: lā tulghī ay qāʿida ukhra min AI-OS aw Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics — kulluhā bāqiya nāfidha; workplace muqfal laysa workplace maʿfī minhum).

Semantics:

- **Al-gharaḍ al-asliyy: al-ḥimāya min al-tabdīl.** Workplace muqfal yaʾrif al-taʿdīl; ḥālatuh tuṣawwar (snapshot) fī AI-OS hash-chained artifact store, fa-l-qafl huwa freeze qābil li-l-taḥaqq, laysa waʿd.
- **Al-gharaḍ al-thānawiyy: al-wuṣūl al-ḥāṣir (exclusive access).** Workplace muqfal yumkin ay yaʿnī ʿāmil wāḥid fī al-waqt; al-maʿnāyān kullāhumā qāʾimān, wa-l-ḥimāya min al-tabdīl hiya al-asliyya.
- **Al-irth yanāzil li-l-asfal faqaṭ:** qafl application yaqful kulli workplaces fī dākhilih; qafl workplace lā yaqful al-application (default muqtaḥa, qāʾila li-l-ibtikār).
- Bi-l-aṣl, al-qafl wa-l-fatḥ yaḥduthān fī chat (bi-ḥasab al-qāʿida 1); graphical control tunshāʾ faqaṭ idhā lā yastatīʿ al-chat an yataḥammaluh.
- Amr chat li-l-qafl aw li-l-fatḥ huwa proposal ka-ay shayʾ ākhar, wa-yamurru min AI-OS verification gate.
- Al-lubāʿ = rafḍ al-fiʿl (fail-closed), ka-fī kulli makān fī AI-OS.
- Al-qufūl tartabiṭ bi-l-artifacts, lā bi-l-pixels. Al-ʿunṣur al-baṣarī rendering, laysa mādda: mā yumkin qafluh huwa ay shayʾ bi-huwiyya wa-qābiliyyat taḥaqq — artifact fī hash-chained store. User yaqūl "lock this" fī chat → al-UI tarjiʿuh ilā al-artifact al-muʿarraḍ warāʾahu fī hādhā al-waqt; al-ḥāja mughtamila bi-workplace/artifact locking, wa-lā yuzāf qāʿida qafl ʿanṣur baṣarī minfāsila (bi-ḥasab bureaucracy of addition). UI configuration alladhī yurīd al-user ḥifẓuh ayḍan tuṣawwar ka-artifact wa-tadkhul nafs al-store. Interface chrome (buttons, panels, layout) implementation, laysa standard (al-qāʿida 6), wa-abadan laysa hadaf qafl li-l-specification.

Open questions: lock granularity taḥt al-workplace; shurūṭ al-fatḥ li-kulli workplace; taʾthīr ḥālāt qafl al-workplace ʿalā verification gate wa-ʿalā degraded mode.

## Relationship to AI-OS

Chat-first UI mashruʿ mukhtalif, mutanawwal bi-nafs al-architecture wa-l-qawāʿid ka-[AI-OS](https://github.com/nikiminchev/AI-OS), lākin mustaqill: qāʿida maftūḥa waḥda, competing implementations, al-khurūj maftūḥ abadan. Lā shayʾ fī hādhā al-document yalghī ay qāʿida min AI-OS.
