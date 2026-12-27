Tǝlam: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslensna](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

> **Draft translation — not final.** This translation is incomplete and not yet reviewed; it may contain untranslated passages (English or French) and errors. The authoritative version is the [English original](README.md).

# Chat-first UI — v0.1.0

25 December 2026 | Founding document set | © European Union (2026)

**Chat-first UI** is the user interface project of [AI-OS](https://github.com/nikiminchev/AI-OS) — a separate project, developed under the same architecture and rules, but independent: one open specification, competing implementations (the ARM principle), including independent UI implementations.

Its guiding principle is **Chat-first, not UI-first**: if the AI can deliver it in chat, no other UI is needed. The primary interface is conversation; a graphical UI is built only for what chat cannot handle.
This package is a publication candidate, not a certified implementation.

## Principles

See [principles](PRINCIPLES.md). In brief:

- **Chat-first, not UI-first.** Conversation is the primary interface.
- **One screen, one task.** Need → results → choice, not a catalog of everything.
- **Progressive disclosure.** The simplest path is default and visible; everything else opens on demand.
- **Layers, not uniformity.** User layer, integrator layer, implementer layer.
- **Bureaucracy of addition.** A new feature must be discoverable without training.
- **UX is implementation, not standard.** The spec defines what the user must be able to do; implementations compete on how it looks.
- **Universal accessibility.** Carried together with [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independence from OS, graphical environment, devices, sensory abilities, location and protocols.
- **Application locking.** Applications can be locked and unlocked; the rule is strictly additive and cancels no other rule. By default this happens in chat, and passes the AI-OS verification gate like any other proposal.

## Related projects

- [AI-OS](https://github.com/nikiminchev/AI-OS) — the AI operating system this project provides the UI for.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — related, independent project on universal, accessible, secure, error-tolerant interaction.

## Authorship

Author and project initiator: Nikolay Marinov Minchev.
Developed with the assistance of Vibe (Mistral AI, GLM). See [AUTHORS.md](AUTHORS.md).

## Licensing and rights

Documentation: CC BY-SA 4.0. Dedicated to the European Union — © European Union (2026), with attribution required. See [LICENSE.md](LICENSE.md).


Change history: [CHANGELOG.md](CHANGELOG.md).

**If not me, who? If not today, when?**
