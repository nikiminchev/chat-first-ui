# Principles — Chat-first UI

Languages: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 December 2026. A publication candidate; each principle below carries its origin and is open to independent refutation.

## 1. Chat-first, not UI-first

If the AI can deliver it in chat, no other UI is needed. The primary interface is conversation; a graphical UI is built only for what chat cannot handle. Success check: if in a year the main entry can be described in one natural-language sentence, the principle survived.

## 2. One screen, one task

The user arrives with a need; the UI answers through a need → results → choice flow, not a catalog of everything. Never show "just in case" options.

## 3. Progressive disclosure

The simplest path is default and visible; everything else opens only on demand. Advanced functionality never starts the journey.

## 4. Layers, not uniformity

- User layer: simple choice.
- Integrator layer: API and configuration.
- Implementer layer: specification.

## 5. Bureaucracy of addition

A new feature must pass the test "does the user discover it without training?" Features requiring training do not enter the main screen.

## 6. UX is implementation, not standard

Like ARM: the specification defines what the user must be able to do; competing implementations decide how it looks. Competition is the natural selection for good UX. Exit is always open.

## 7. Universal accessibility (with UII)

Carried together with [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independence from operating systems, graphical environments, devices, sensory abilities, physical location and communication protocols. Universality by default, rather than by explicit provision.

## 8. Application locking

Applications can be locked and unlocked. The rule is strictly additive: it cancels no other rule of AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics all remain in force; a locked application is not an exempted one).

Semantics:

- Locking/unlocking happens in chat by default (per principle 1); a graphical control is built only if chat cannot handle it.
- A chat command to lock or unlock is a proposal like any other and passes the AI-OS verification gate.
- Ambiguity = action denied (fail-closed), as everywhere in AI-OS.

Open questions: per-app unlock conditions; interaction of lock states with the verification gate and with degraded mode.

## 9. Workplace locking

If the UI has workplaces (persistent task contexts), specific workplaces can be locked — individually or several at once. The rule is strictly additive: it cancels no other rule of AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics all remain in force; a locked workplace is not an exempted one).

Semantics:

- **Primary purpose: protection from change.** A locked workplace refuses modification; its state is snapshotted into the AI-OS hash-chained artifact store, so a lock is a verifiable freeze, not a promise.
- **Secondary purpose: exclusive access.** A locked workplace can also mean one operator at a time; both meanings stand, protection from change is the primary one.
- **Inheritance flows downward only:** locking an application locks all workplaces inside it; locking a workplace does not lock the application (proposed default, refutable).
- Locking/unlocking happens in chat by default (per principle 1); a graphical control is built only if chat cannot handle it.
- A chat command to lock or unlock is a proposal like any other and passes the AI-OS verification gate.
- Ambiguity = action denied (fail-closed), as everywhere in AI-OS.
- Locks bind to artifacts, not to pixels. A visual element is a rendering, not a substance: what can be locked is anything with identity and verifiability — an artifact in the hash-chained store. A user saying „lock this" in chat is translated by the UI to the artifact currently rendered behind it; the need is covered by workplace/artifact locking, and no separate visual-element-locking rule is added (per the bureaucracy of addition). UI configuration the user wants preserved is likewise snapshotted as an artifact and enters the same store. Interface chrome (buttons, panels, layout) is implementation, not standard (principle 6), and is never a lock target of the specification.

Open questions: lock granularity below the workplace; unlock conditions per workplace; interaction of workplace lock states with the verification gate and with degraded mode.

## Relationship to AI-OS

Chat-first UI is a separate project, developed under the same architecture and rules as [AI-OS](https://github.com/nikiminchev/AI-OS), but independent: one open specification, competing implementations, exit always open. Nothing in this document overrides any AI-OS rule.
