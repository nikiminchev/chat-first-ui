# Chat-first UI — v0.1.0

25 décembre 2026 | Documents fondateurs | © Union européenne (2026)

**Chat-first UI** est le projet d'interface utilisateur d'[AI-OS](https://github.com/nikiminchev/AI-OS) — un projet distinct, développé sous la même architecture et les mêmes règles, mais indépendant : une spécification ouverte, des implémentations concurrentes (le principe ARM), y compris des implémentations d'interface indépendantes.

Son principe directeur est **« Chat-first, not UI-first »** : si l'IA peut le livrer dans la conversation, aucune autre interface n'est nécessaire. L'interface primaire est le dialogue ; une interface graphique n'est construite que pour ce que la conversation ne peut pas traiter.

Ce paquet est un candidat à la publication, pas une implémentation certifiée.

Langues : [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principes

Voir [principes](PRINCIPLES.md). En bref :

- **Chat-first, not UI-first.** La conversation est l'interface primaire.
- **Un écran, une tâche.** Besoin → résultats → choix, pas un catalogue de tout.
- **Divulgation progressive.** Le chemin le plus simple est celui par défaut et visible ; tout le reste s'ouvre à la demande.
- **Des couches, pas de l'uniformité.** Couche utilisateur, couche intégrateur, couche implémenteur.
- **Bureaucratie de l'ajout.** Une nouvelle fonctionnalité doit être découvrable sans formation.
- **L'UX est une implémentation, pas une norme.** La spécification définit ce que l'utilisateur doit pouvoir faire ; les implémentations concourent sur l'apparence.
- **Accessibilité universelle.** Portée avec [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — indépendance vis-à-vis de l'OS, de l'environnement graphique, des appareils, des capacités sensorielles, du lieu et des protocoles.
- **Verrouillage des applications.** Les applications peuvent être verrouillées et déverrouillées ; la règle est strictement additive et n'annule aucune autre règle. Par défaut, cela se fait dans la conversation et passe la porte de vérification d'AI-OS comme toute autre proposition.

## Projets liés

- [AI-OS](https://github.com/nikiminchev/AI-OS) — le système d'exploitation IA dont ce projet fournit l'interface.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projet lié et indépendant sur l'interaction universelle, accessible, sûre et tolérante aux erreurs.

## Authorship / Auteurs

Auteur et initiateur du projet : Nikolay Marinov Minchev.
Développé avec l'assistance de Vibe (Mistral AI, GLM). Voir [AUTHORS.md](AUTHORS.md).

## Licences et droits

Documentation : CC BY-SA 4.0. Dédié à l'Union européenne — © Union européenne (2026), attribution requise. Voir [LICENSE.md](LICENSE.md).

**Si ce n’est pas moi, qui ? Si ce n’est pas aujourd’hui, quand ?**
