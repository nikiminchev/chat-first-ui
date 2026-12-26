# Principles — Chat-first UI

leid: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 December 2026. A publication candidate; ilka principle here haes its origin an is open tae independent refutation.

## 1. **Chat-first, no UI-first**

Gif the AI can hae it doon in chat, nae ither UI is needed. The main face is conversation; a graphic UI is made anly for whit chat cannae hae. Success check: gif in a year the main entry can be telt in ae natural-language sentence, the principle has survived.

## 2. Ae screen, ae task

The user comes wi a need; the UI answers through a need → results → choice flow, no a catalogue o awthing. Never show "just in case" options.

## 3. Progressive disclosure

The simplest path is the default an visible; awthing else opens anly on demand. Advanced featurin never starts the journey.

## 4. Layers, no uniformity

- User layer: simple choice.
- Integrator layer: API an configuration.
- Implementer layer: specification.

## 5. Bureaucracy o addition

A new feature maun pass the test "does the user find it wi nae trainin?" Features that need trainin dinnae enter the main screen.

## 6. UX is featurin, no standard

Like ARM: the specification defines whit the user maun be able tae dae; competing featurins decide how it looks. Competition is the natural winnin for guid UX. Oot is aye open.

## 7. Universal accessibility (wi UII)

Carried alang wi [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independence frae operating systems, graphic environments, devices, sensory abilities, physical place an communication protocols. Universality by default, rather nor by explicit provision.

## 8. Application lockin

Applications can be locked an unlocked. The rule is strictly additive: it cancels nae ither rule o AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics aw remain in force; a locked application is no an exempted ane).

Semantics:

- Lockin/unlockin happens in chat by default (per principle 1); a graphic control is made anly gif chat cannae hae it.
- A chat command tae lock or unlock is a proposal like ony ither an passes the AI-OS verification gate.
- Ambiguity = action denied (fail-closed), as awwhere in AI-OS.

Open questions: per-app unlock conditions; interaction o lock states wi the verification gate an wi degraded mode.

## 9. Workplace lockin

Gif the UI has workplaces (persistent task contexts), specific workplaces can be locked — ane at a time or several. The rule is strictly additive: it cancels nae ither rule o AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics aw remain in force; a locked workplace is no an exempted ane).

Semantics:

- **Main purpose: protection frae change.** A locked workplace refuses modification; its state is snapshotted intae the AI-OS hash-chained artifact store, sae a lock is a verifiable freeze, no a promise.
- **Second purpose: exclusive access.** A locked workplace can mean ane operator at a time; baith meanings stand, protection frae change is the main ane.
- **Inheritance flows doonwards anly:** lockin an application locks aw workplaces inside it; lockin a workplace disnae lock the application (proposed default, refutable).
- Lockin/unlockin happens in chat by default (per principle 1); a graphic control is made anly gif chat cannae hae it.
- A chat command tae lock or unlock is a proposal like ony ither an passes the AI-OS verification gate.
- Ambiguity = action denied (fail-closed), as awwhere in AI-OS.
- Locks bind tae artifacts, no tae pixels. A visual element is a renderin, no a substance: whit can be locked is onything wi identity an verifiability — an artifact in the hash-chained store. A user sayin "lock this" in chat is turned by the UI intae the artifact currently rendered ahint it; the need is covered by workplace/artifact lockin, an nae separate visual-element-lockin rule is added (per the bureaucracy o addition). UI configuration the user wants kept is likewise snapshotted as an artifact an enters the same store. Interface chrome (buttons, panels, layout) is featurin, no standard (principle 6), an is never a lock target o the specification.

Open questions: lock graininess ablow the workplace; unlock conditions per workplace; interaction o workplace lock states wi the verification gate an wi degraded mode.

## Relation tae AI-OS

Chat-first UI is a separate project, developed under the same architecture an rules as [AI-OS](https://github.com/nikiminchev/AI-OS), but independent: ane open specification, competing featurins, oot aye open. Naething in this document overrides ony AI-OS rule.