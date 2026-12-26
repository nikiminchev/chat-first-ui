# Principis — Chat-first UI

Idiomes: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versió 0.2.0 — 25 de desembre de 2026. Un candidat a publicació; cada principi que hi ha a continuació porta el seu origen i està obert a refutació independent.

## 1. **Primera prioritat el xat, no la interfície**

Si la IA pot oferir-ho mitjançant el xat, no cal cap altra interfície. La interfície principal és la conversa; una interfície gràfica només es construeix per allò que el xat no pot gestionar. Prova d'èxit: si en un any la funcionalitat principal es pot descriure en una sola frase en llenguatge natural, el principi ha sobreviscut.

## 2. Una pantalla, una tasca

L'usuari arriba amb una necessitat; la interfície respon mitjançant un flux de necessitat → resultats → elecció, no mitjançant un catàleg de tot. Mai no s'han d'oferir opcions "per si de cas".

## 3. Revelació progressiva

El camí més senzill és el per defecte i visible; tot allò restant s'obre únicament a demanda. Les funcionalitats avançades mai no inicien el recorregut.

## 4. Capes, no uniformitat

- Capa d'usuari: elecció simple.
- Capa d'integrador: API i configuració.
- Capa d'implementador: especificació.

## 5. Burocràcia d'addició

Una nova funcionalitat ha de superar la prova "l'usuari la descobreix sense necessitat de formació?". Les funcionalitats que requereixen formació no entren a la pantalla principal.

## 6. L'experiència d'usuari és implementació, no estàndard

Igual que el principi ARM: l'especificació defineix allò que l'usuari ha de poder fer; les implementacions competidores decideixen com ha de ser l'aspecte. La competència és la selecció natural per a una bona experiència d'usuari. La sortida sempre és oberta.

## 7. Accessibilitat universal (amb UII)

Portat conjuntament amb [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independència respecte als sistemes operatius, entorns gràfics, dispositius, habilitats sensorials, ubicació física i protocols de comunicació. Universalitat per defecte, no per provisionat explícit.

## 8. Bloqueig d'aplicacions

Les aplicacions es poden bloquejar i desbloquejar. La regla és estrictament additiva: no anul·la cap altra regla de l'AI-OS ni del Chat-first UI (la porta de verificació, el pas de la capa de valors, la porta d'eixida, la semàntica de fallada tancada continuen en vigor; una aplicació bloquejada no és una aplicació eximida).

Semàntica:

- El bloqueig/desbloqueig es realitza per defecte mitjançant el xat (segons el principi 1); un control gràfic només es construeix si el xat no pot gestionar-ho.
- Una ordre en el xat per bloquejar o desbloquejar és una proposta com qualsevol altra i passa la porta de verificació de l'AI-OS.
- Ambigüitat = acció denegada (fallada tancada), com en tot l'AI-OS.

Preguntes obertes: condicions de desbloqueig per aplicació; interacció dels estats de bloqueig amb la porta de verificació i amb el mode degradat.

## 9. Bloqueig de llocs de treball

Si la interfície té llocs de treball (contextos de tasca persistents), es poden bloquejar llocs de treball concrets —individualment o diversos alhora. La regla és estrictament additiva: no anul·la cap altra regla de l'AI-OS ni del Chat-first UI (la porta de verificació, el pas de la capa de valors, la porta d'eixida, la semàntica de fallada tancada continuen en vigor; un lloc de treball bloquejat no és un lloc eximit).

Semàntica:

- **Propòsit principal: protecció contra canvis.** Un lloc de treball bloquejat rebutja modificacions; el seu estat es captura en una instantània dins de l'emmagatzematge d'artefactes encadenats per hash de l'AI-OS, de manera que un bloqueig és una congelació verificable, no una promesa.
- **Propòsit secundari: accés exclusiu.** Un lloc de treball bloquejat també pot significar un sol operador alhora; tots dos significats es mantenen, i la protecció contra canvis és el principal.
- **La herència flueix únicament cap avall:** bloquejar una aplicació bloqueja tots els llocs de treball que conté; bloquejar un lloc de treball no bloqueja l'aplicació (proposta per defecte, refutable).
- El bloqueig/desbloqueig es realitza per defecte mitjançant el xat (segons el principi 1); un control gràfic només es construeix si el xat no pot gestionar-ho.
- Una ordre en el xat per bloquejar o desbloquejar és una proposta com qualsevol altra i passa la porta de verificació de l'AI-OS.
- Ambigüitat = acció denegada (fallada tancada), com en tot l'AI-OS.
- Els bloquejos s'uneixen als artefactes, no als píxels. Un element visual és una representació, no una substància: allò que es pot bloquejar és qualsevol cosa amb identitat i verificabilitat —un artefacte en l'emmagatzematge encadenat per hash. Quan un usuari diu "bloqueja això" en el xat, la interfície ho tradueix a l'artefacte que s'està renderitzant darrere seu; la necessitat queda coberta pel bloqueig de llocs de treball/artefactes, i no s'afegeix cap regla addicional de bloqueig d'elements visuals (segons la burocràcia d'addició). La configuració de la interfície que l'usuari desitja preservar també es captura com un artefacte i entra en el mateix emmagatzematge. Els elements de la interfície (botons, panells, disposició) són implementació, no estàndard (principi 6), i mai no són objectiu de bloqueig de l'especificació.

Preguntes obertes: granularitat del bloqueig per sota del lloc de treball; condicions de desbloqueig per lloc de treball; interacció dels estats de bloqueig de llocs de treball amb la porta de verificació i amb el mode degradat.

## Relació amb l'AI-OS

El Chat-first UI és un projecte independent, desenvolupat sota la mateixa arquitectura i normes que l'[AI-OS](https://github.com/nikiminchev/AI-OS), però independent: una especificació oberta, implementacions competidores, sortida sempre oberta. Res en aquest document anul·la cap regla de l'AI-OS.