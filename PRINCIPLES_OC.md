# Principis — Chat-first UI

Lengas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versión 0.2.0 — 25 de decembre de 2026. Un candidat a publicacion ; cada principi seguís sa provenença e es dobèrt a una refutacion independenta.

## 1. **Chat-first, pas UI-first**

Se l’IA pòt lo far en chat, cap d’autre interface grafica es necessària. L’interface principal es la conversacion ; una interface grafica se construeis solament per çò que lo chat pòt pas gestionar. Criteri de succès : se dempús d’un an l’entrada principal pòt èsser descrita en una sola frasa en lenga naturala, lo principi a passat.

## 2. Una sola pagina, una sola tasca

L’usari arriba amb un besonh ; l’interface li respòn per un fluxe besonh → resultats → eleccion, pas per un catalòg de totas las possibilitats. Mai mostrar d’options « just en cas ».

## 3. Desvelament progressiu

Lo camin mai simple es lo per defaut e visible ; totas las autres possibilitats s’obrin solament en demanda. Lo funcionalitat avançat mai comença pas lo viatge.

## 4. Las capas, pas l’uniformitat

- Capa d’usari : eleccion simple.
- Capa d’integrador : API e configuracion.
- Capa d’implementador : especificación.

## 5. Burocratia d’afegiment

Una novèla fòrça deu passar lo test « l’usari la descobreis sens necessitari cap ensenhament ? » Las fòrças que necessitari un ensenhament mai enteran pas en la pagina principala.

## 6. L’UX es una implementacion, pas un standart

Com l’ARM : la especificación definís çò que l’usari deu poder far ; las implementacions concorrenças decidisson com lo pareis. La concorréncia es la seleccion naturala per un bon UX. La sorti es sempre oberta.

## 7. Accessibilitat universala (amb UII)

Portat en paralèl amb [UII](https://github.com/nikiminchev/universal-interaction-interoperability) : independéncia dels sistèmas operatius, dels ambient grafics, dels aparelhs, de las capacitats sensorialas, del luòc fisic e dels protocols de comunicacion. Universalitat per defaut, pas per provision explicita.

## 8. Blocatge d’aplicacions

Las aplicacions pòdon èsser blocadas e desblocadas. La regla es estrictament additiva : pòt pas anullar cap autra regla de l’IA-OS ni de Chat-first UI (la porta de verificacion, la passarelha de valors, la porta d’egress, la semantica fail-closed demòran totes en plaça ; una aplicacion blocada pòt pas beneficiar d’una exempcion).

Semantica :

- Lo blocatge/desblocatge se fa per defaut en chat (segons lo principi 1) ; un contòls grafics es construït solament se lo chat pòt pas gestionar.
- Un comanda en chat per blocar o desblocar es una proposta com las autras e passa la porta de verificacion de l’IA-OS.
- Ambiguïtat = accion refusada (fail-closed), com totas las autras situacions dins l’IA-OS.

Questions obertas : condicions de desblocatge per aplicacion ; interaccion de l’estat de blocatge amb la porta de verificacion e amb lo mode degradat.

## 9. Blocatge de las planças de trabalh

Se l’interface presenta de planças de trabalh (contextes de tasca persistentas), las planças pòdon èsser blocadas — individualament o en grup. La regla es estrictament additiva : pòt pas anullar cap autra regla de l’IA-OS ni de Chat-first UI (la porta de verificacion, la passarelha de valors, la porta d’egress, la semantica fail-closed demòran totes en plaça ; una plana de trabalh blocada pòt pas beneficiar d’una exempcion).

Semantica :

- **Finalitat principal : proteccion contra las modificacions.** Una plana de trabalh blocada refusarà cap modificacion ; son estat es enregistrat en un artefacte de l’IA-OS encadenat per hash, donc un blocatge es un glaçament verificable, pas una promesa.
- **Finalitat secundària : accés exclusiu.** Una plana de trabalh blocada pòt tanben significar un sol operador a la vegada ; las dos significacions son valentas, la proteccion contra las modificacions es la principala.
- **L’heretatge va sols cap avall :** blocar una aplicacion blocarà totes las planças de trabalh que conté ; blocar una plana de trabalh blocarà pas l’aplicacion (proposta per defaut, refutable).
- Lo blocatge/desblocatge se fa per defaut en chat (segons lo principi 1) ; un contòls grafics es construït solament se lo chat pòt pas gestionar.
- Un comanda en chat per blocar o desblocar es una proposta com las autras e passa la porta de verificacion de l’IA-OS.
- Ambiguïtat = accion refusada (fail-closed), com totas las autras situacions dins l’IA-OS.
- Los blocatges s’afegan als artefactes, pas als pixèls. Un element visual es una representacion, pas una substància : çò que pòt èsser blocat es tot çò que a una identitat e una verificacion — un artefacte dins lo magatzèm encadenat per hash. Quand un usari ditz « blocar aquò » en chat, l’interface tradueix per l’artefacte actualament visualizat darrèr ; lo besonh es cobèrt per lo blocatge de la plana de trabalh/artefacte, e cap regla separada de blocatge d’element visual es afegida (segons la burocratia d’afegiment). La configuracion de l’interface que l’usari vol mantener es tanben enregistrada com un artefacte e entra dins lo meteis magatzèm. Lo chrome de l’interface (botons, panèls, estampilh) es una implementacion, pas un standart (principi 6), e mai es un objectiu de blocatge de la especificación.

Questions obertas : granularitat de blocatge inferior a la plana de trabalh ; condicions de desblocatge per plana de trabalh ; interaccion de l’estat de blocatge de las planças amb la porta de verificacion e amb lo mode degradat.

## Relacion amb l’IA-OS

Chat-first UI es un projècte separat, desenrotlat dins la meteissa architetura e seguissent las meteissas règlas que [l’IA-OS](https://github.com/nikiminchev/AI-OS), mas independent : una especificación oberta, d’implementacions concorrenças, la sorti es sempre oberta. Res dins aqueste document anula cap regla de l’IA-OS.