Tà gɨ̄: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslensna](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

# Principles — Chat-first UI

Version 0.2.0 — 25 December 2026. Publication candidate; chaque principe ci-dessous porte son origine et reste ouvert à la réfutation indépendante.

## 1. Chat-first, not UI-first

Kɨ́ AI à ɗā kùlà nè kɨ́ chat tɨ́, UI kɨ́ ràngɨ̄ à ɗā né àĺ. L'interface principale est la conversation; une interface graphique n'est construite que pour ce que le chat ne peut pas gérer. Contrôle de réussite: si dans un an l'entrée principale peut être décrite en une seule phrase en langage naturel, le principe a survécu.

## 2. One screen, one task

L'utilisateur arrive avec un besoin; l'UI répond par un parcours besoin → résultats → choix, pas un catalogue de tout. Ne jamais montrer d'options «juste au cas où».

## 3. Progressive disclosure

Le chemin le plus simple est par défaut et visible; tout le reste ne s'ouvre qu'à la demande. Les fonctionnalités avancées ne commencent jamais le parcours.

## 4. Layers, not uniformity

- User layer: choix simple.
- Integrator layer: API et configuration.
- Implementer layer: spécification.

## 5. Bureaucracy of addition

Une nouvelle fonctionnalité doit passer le test: «l'utilisateur la découvre-t-il sans formation?» Les fonctionnalités nécessitant une formation n'entrent pas dans l'écran principal.

## 6. UX is implementation, not standard

Comme ARM: la spécification définit ce que l'utilisateur doit pouvoir faire; les implémentations concurrentes décident de l'apparence. La concurrence est la sélection naturelle d'un bon UX. La sortie reste toujours ouverte.

## 7. Universal accessibility (with UII)

Portée avec [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indépendance vis-à-vis des systèmes d'exploitation, des environnements graphiques, des appareils, des capacités sensorielles, du lieu physique et des protocoles de communication. L'universalité par défaut, plutôt que par disposition explicite.

## 8. Application locking

Les applications peuvent être verrouillées et déverrouillées. La règle est strictement additive: elle n'annule aucune autre règle d'AI-OS ou de Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics restent toutes en vigueur; une application verrouillée n'est pas une application exemptée).

Semantics:

- Par défaut, le verrouillage et le déverrouillage se font dans le chat (selon le principe 1); un contrôle graphique n'est construit que si le chat ne peut pas le gérer.
- Une commande de chat pour verrouiller ou déverrouiller est une proposition comme une autre et passe la AI-OS verification gate.
- L'ambiguïté = action refusée (fail-closed), comme partout dans AI-OS.

Open questions: conditions de déverrouillage par application; interaction des états de verrouillage avec la verification gate et avec le degraded mode.

## 9. Workplace locking

Si l'UI comporte des workplaces (contextes de tâches persistants), des workplaces spécifiques peuvent être verrouillées — individuellement ou plusieurs à la fois. La règle est strictement additive: elle n'annule aucune autre règle d'AI-OS ou de Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics restent toutes en vigueur; un workplace verrouillé n'est pas un workplace exempté).

Semantics:

- **Objectif principal: la protection contre le changement.** Un workplace verrouillé refuse toute modification; son état est capturé (snapshot) dans l'AI-OS hash-chained artifact store, de sorte qu'un verrou est un gel vérifiable, pas une promesse.
- **Objectif secondaire: l'accès exclusif.** Un workplace verrouillé peut aussi signifier un seul opérateur à la fois; les deux sens subsistent, la protection contre le changement étant l'objectif principal.
- **L'héritage ne descend que vers le bas:** verrouiller une application verrouille tous les workplaces qu'elle contient; verrouiller un workplace ne verrouille pas l'application (défaut proposé, réfutable).
- Par défaut, le verrouillage et le déverrouillage se font dans le chat (selon le principe 1); un contrôle graphique n'est construit que si le chat ne peut pas le gérer.
- Une commande de chat pour verrouiller ou déverrouiller est une proposition comme une autre et passe la AI-OS verification gate.
- L'ambiguïté = action refusée (fail-closed), comme partout dans AI-OS.
- Les verrous se lient aux artifacts, pas aux pixels. Un élément visuel est un rendu, pas une substance: ce qui peut être verrouillé est toute chose dotée d'identité et de vérifiabilité — un artifact dans le hash-chained store. Un utilisateur qui dit «lock this» dans le chat est ramené par l'UI à l'artifact actuellement rendu derrière; le besoin est couvert par le verrouillage workplace/artifact, et aucune règle distincte de verrouillage d'élément visuel n'est ajoutée (selon la bureaucracy of addition). La configuration de l'UI que l'utilisateur veut préserver est elle aussi capturée comme artifact et entre dans le même store. L'interface chrome (boutons, panneaux, disposition) est une implémentation, pas un standard (principe 6), et n'est jamais une cible de verrouillage de la spécification.

Open questions: granularité du verrouillage sous le workplace; conditions de déverrouillage par workplace; interaction des états de verrouillage des workplaces avec la verification gate et avec le degraded mode.

## Relationship to AI-OS

Chat-first UI tō project kárā, dò̰ kùlà mḛ̀ architecture à principle gɨ̄ kárā ka-[AI-OS](https://github.com/nikiminchev/AI-OS), mais indépendant: une spécification ouverte, des implémentations concurrentes, la sortie toujours ouverte. Rien dans ce document n'annule une règle d'AI-OS.
