# Principes — Chat-first UI

Langues: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 décembre 2026. Candidat à la publication ; chaque principe ci-dessous porte son origine et est ouvert à une réfutation indépendante.

## 1. Le chat d'abord, pas l'UI d'abord

Si l'IA peut le livrer dans la conversation, aucune autre interface n'est nécessaire. L'interface principale est la conversation ; une interface graphique n'est construite que pour ce que le chat ne peut pas gérer. Test de survie : si dans un an l'entrée principale peut être décrite en une phrase en langage naturel, le principe a survécu.

## 2. Un écran, une tâche

L'utilisateur arrive avec un besoin ; l'UI répond par un flux besoin → résultats → choix, pas par un catalogue de tout. Ne jamais montrer d'options « au cas où ».

## 3. Divulgation progressive

Le chemin le plus simple est par défaut et visible ; tout le reste ne s'ouvre qu'à la demande. Les fonctionnalités avancées ne commencent jamais le parcours.

## 4. Des couches, pas de l'uniformité

- Couche utilisateur : choix simple.
- Couche intégrateur : API et configuration.
- Couche implémenteur : spécification.

## 5. Bureaucratie de l'addition

Une nouvelle fonctionnalité doit passer le test « l'utilisateur la découvre-t-il sans formation ? » Les fonctionnalités exigeant une formation n'entrent pas dans l'écran principal.

## 6. L'UX est une implémentation, pas un standard

Comme ARM : la spécification définit ce que l'utilisateur doit pouvoir faire ; les implémentations concurrentes décident de l'apparence. La concurrence est la sélection naturelle d'une bonne UX. La sortie est toujours ouverte.

## 7. Accessibilité universelle (avec UII)

Porté conjointement avec [UII](https://github.com/nikiminchev/universal-interaction-interoperability) : indépendance des systèmes d'exploitation, des environnements graphiques, des appareils, des capacités sensorielles, du lieu physique et des protocoles de communication. L'universalité par défaut, plutôt que par disposition explicite.

## 8. Verrouillage des applications

Les applications peuvent être verrouillées et déverrouillées. La règle est strictement additive : elle n'annule aucune autre règle d'AI-OS ou de Chat-first UI (porte de vérification, passage de la couche des valeurs, porte de sortie et sémantique fail-closed restent en vigueur ; une application verrouillée n'est pas une application exemptée).

Sémantique :

- Le verrouillage/déverrouillage se fait par défaut dans la conversation (principe 1) ; un contrôle graphique n'est construit que si le chat ne peut pas le gérer.
- Une commande de verrouillage ou de déverrouillage dans la conversation est une proposition comme une autre et passe la porte de vérification d'AI-OS.
- Ambiguïté = action refusée (fail-closed), comme partout dans AI-OS.

Questions ouvertes : conditions de déverrouillage par application ; interaction des états de verrouillage avec la porte de vérification et avec le mode dégradé.

## 9. Verrouillage des espaces de travail

Si l'UI a des espaces de travail (contextes de tâches persistants), des espaces de travail spécifiques peuvent être verrouillés — individuellement ou plusieurs à la fois. La règle est strictement additive : elle n'annule aucune autre règle d'AI-OS ou de Chat-first UI (porte de vérification, passage de la couche des valeurs, porte de sortie et sémantique fail-closed restent en vigueur ; un espace verrouillé n'est pas un espace exempté).

Sémantique :

- **Objectif principal : protection contre le changement.** Un espace verrouillé refuse la modification ; son état est capturé dans le magasin d'artefacts à chaîne de hachage d'AI-OS, ainsi un verrou est un gel vérifiable, pas une promesse.
- **Objectif secondaire : accès exclusif.** Un espace verrouillé peut aussi signifier un seul opérateur à la fois ; les deux sens tiennent, la protection contre le changement est le principal.
- **L'héritage ne coule que vers le bas :** verrouiller une application verrouille tous ses espaces de travail ; verrouiller un espace ne verrouille pas l'application (sémantique proposée par défaut, réfutable).
- Le verrouillage/déverrouillage se fait par défaut dans la conversation (principe 1) ; un contrôle graphique n'est construit que si le chat ne peut pas le gérer.
- Une commande dans la conversation est une proposition comme une autre et passe la porte de vérification d'AI-OS.
- Ambiguïté = action refusée (fail-closed), comme partout dans AI-OS.
- Les verrous se lient aux artefacts, pas aux pixels. Un élément visuel est un rendu, pas une substance : ce qui peut être verrouillé est tout ce qui a une identité et une vérifiabilité — un artefact dans le magasin à chaîne de hachage. « Verrouille ceci » dans la conversation est traduit par l'UI vers l'artefact actuellement rendu derrière lui ; le besoin est couvert par le verrouillage d'espace de travail/d'artefact, et aucune règle séparée de verrouillage d'éléments visuels n'est ajoutée (per la bureaucratie de l'addition). Une configuration d'UI que l'utilisateur veut préserver est également capturée comme artefact et entre dans le même magasin. L'habillage de l'interface (boutons, panneaux, disposition) est une implémentation, pas un standard (principe 6), et n'est jamais une cible de verrouillage de la spécification.

Questions ouvertes : granularité du verrouillage sous l'espace de travail ; conditions de déverrouillage par espace ; interaction des états de verrouillage avec la porte de vérification et avec le mode dégradé.

## Relation avec AI-OS

Chat-first UI est un projet séparé, développé sous la même architecture et les mêmes règles qu'[AI-OS](https://github.com/nikiminchev/AI-OS), mais indépendant : une spécification ouverte, des implémentations concurrentes, la sortie toujours ouverte. Rien dans ce document ne remplace aucune règle d'AI-OS.
