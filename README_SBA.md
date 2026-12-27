Tà gɨ̄: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslensna](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

> **Draft translation — not final.** This translation is incomplete and not yet reviewed; it may contain untranslated passages (English or French) and errors. The authoritative version is the [English original](README.md).

# Chat-first UI — v0.1.0

25 December 2026 | document gɨ̄ kɨ́ ùndā dò̰-ə̀ (founding document set) | © European Union (2026)

**Chat-first UI** tō project kɨ́ user interface lə̀ [AI-OS](https://github.com/nikiminchev/AI-OS) — project kárā, dò̰ kùlà mḛ̀ architecture à principle gɨ̄ kárā, mais indépendant: une spécification ouverte, des implémentations concurrentes (le principe ARM), y compris des implémentations UI indépendantes.

Son principe directeur est **Chat-first, àĺ UI-first**: kɨ́ AI à ɗā kùlà nè kɨ́ chat tɨ́, UI kɨ́ ràngɨ̄ à ɗā né àĺ. L'interface principale est la conversation; une interface graphique n'est construite que pour ce que le chat ne peut pas gérer.
Ce package est une publication candidate, pas une implémentation certifiée.

## Principles

O̰ principle gɨ̄: [principles](PRINCIPLES_SBA.md). En bref:

- **Chat-first, not UI-first.** La conversation est l'interface principale.
- **One screen, one task.** Besoin → résultats → choix, pas un catalogue de tout.
- **Progressive disclosure.** Le chemin le plus simple est par défaut et visible; tout le reste s'ouvre à la demande.
- **Layers, not uniformity.** User layer, integrator layer, implementer layer.
- **Bureaucracy of addition.** Une nouvelle fonctionnalité doit être découvrable sans formation.
- **UX is implementation, not standard.** La spécification définit ce que l'utilisateur doit pouvoir faire; les implémentations concurrentes décident de l'apparence.
- **Universal accessibility.** Portée avec [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — indépendance vis-à-vis de l'OS, de l'environnement graphique, des appareils, des capacités sensorielles, de la localisation et des protocoles.
- **Application locking.** Les applications peuvent être verrouillées et déverrouillées; la règle est strictement additive et n'annule aucune autre règle. Par défaut, cela se passe dans le chat et passe la AI-OS verification gate comme toute autre proposition.

## Related projects

- [AI-OS](https://github.com/nikiminchev/AI-OS) — le système d'exploitation AI pour lequel ce projet fournit l'UI.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projet lié, indépendant, sur l'interaction universelle, accessible, sécurisée et tolérante aux erreurs.

## Authorship

Auteur et initiateur du projet (dèē kɨ́ ɗā kùlà à kɨ́ ùndā dò̰-ə̀): Nikolay Marinov Minchev.
Développé avec l'assistance de Vibe (Mistral AI, GLM). Voir [AUTHORS.md](AUTHORS.md).

## Licensing and rights

Documentation: CC BY-SA 4.0. Dédiée à l'Union européenne — © European Union (2026), attribution requise. Voir [LICENSE.md](LICENSE.md).

Historique des modifications: [CHANGELOG.md](CHANGELOG.md).

**If not me, who? If not today, when?**
