# Principios — Chat-first UI

Linguas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versión 0.2.0 — 25 de decembro de 2026. Candidata a publicación; cada principio inclúe a súa orixe e está aberto a refutación independente.

## 1. **Chat-first, non UI-first**

Se a IA pode ofrecerllo nunha conversa, non se necesita outra interface de usuario. A interface primaria é a conversación; unha interface gráfica constrúese só para aquilo que a conversa non pode xestionar. Proba de éxito: se en dous anos a entrada principal pode describirse nunha única frase en linguaxe natural, o principio sobreviviu.

## 2. Unha pantalla, unha tarefa

O usuario chega cunha necesidade; a interface responde mediante un fluxo de necesidade → resultados → elección, non cunha lista de "por se acaso". Nunca amosar opcións "por se acaso".

## 3. Divulgación progresiva

O camiño máis simple é o predeterminado e visible; todo o resto abre só cando se solicita. A funcionalidade avanzada nunca inicia a interacción.

## 4. Capas, non uniformidade

- Capa de usuario: elección simple.
- Capa de integrador: API e configuración.
- Capa de implementador: especificación.

## 5. Burocracia da adición

Unha nova característica debe superar a proba: "descobreo o usuario sen formación?". As características que requiren formación non entran na pantalla principal.

## 6. A experiencia de usuario é implementación, non estándar

Como ARM: a especificación define o que o usuario debe poder facer; as implementacións competidoras deciden como se ve. A competencia é a selección natural dunha boa experiencia de usuario. A saída sempre está aberta.

## 7. Accesibilidade universal (con UII)

Levado adiante xunto con [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independencia de sistemas operativos, contornos gráficos, dispositivos, habilidades sensoriais, localización física e protocolos de comunicación. Universalidade por defecto, non por provisión explícita.

## 8. Bloqueo de aplicacións

As aplicacións poden bloquearse e desbloquearse. A regra é estritamente aditiva: non anula ningunha outra regra de AI-OS ou Chat-first UI (porta de verificación, pasaxe pola capa de valores, porta de saída, semántica de fallo pechado, todo permanece en vigor; unha aplicación bloqueada non é unha aplicación exenta).

Semántica:

- O bloqueo/desbloqueo prodúcese por defecto nunha conversa (segundo o principio 1); un control gráfico constrúese só se a conversa non pode xestionalo.
- Un comando nunha conversa para bloquear ou desbloquear é unha proposta como calquera outra e pasa pola porta de verificación de AI-OS.
- Ambigüidade = acción denegada (fallo pechado), como en calquera lugar de AI-OS.

Preguntas abertas: condicións de desbloqueo por aplicación; interacción dos estados de bloqueo coa porta de verificación e co modo degradado.

## 9. Bloqueo de espazos de traballo

Se a interface ten espazos de traballo (contextos de tarefas persistentes), poden bloquearse espazos específicos — individualmente ou varios ao mesmo tempo. A regra é estritamente aditiva: non anula ningunha outra regra de AI-OS ou Chat-first UI (porta de verificación, pasaxe pola capa de valores, porta de saída, semántica de fallo pechado, todo permanece en vigor; un espazo de traballo bloqueado non é un espazo exento).

Semántica:

- **Obxectivo principal: protección fronte a cambios.** Un espazo de traballo bloqueado rexeita modificacións; o seu estado faise instantánea nunha tenda de artefactos encadeados por hash de AI-OS, polo que un bloqueo é un conxelamento verificable, non unha promesa.
- **Obxectivo secundario: acceso exclusivo.** Un espazo de traballo bloqueado tamén pode significar un só operador ao mesmo tempo; ambos os significados son válidos, sendo a protección fronte a cambios o principal.
- **A herdanza flúe só cara abaixo:** bloquear unha aplicación bloquea todos os espazos de traballo dentro dela; bloquear un espazo de traballo non bloquea a aplicación (proposta predeterminada, refutable).
- O bloqueo/desbloqueo prodúcese por defecto nunha conversa (segundo o principio 1); un control gráfico constrúese só se a conversa non pode xestionalo.
- Un comando nunha conversa para bloquear ou desbloquear é unha proposta como calquera outra e pasa pola porta de verificación de AI-OS.
- Ambigüidade = acción denegada (fallo pechado), como en calquera lugar de AI-OS.
- Os bloqueos únense a artefactos, non a píxeles. Un elemento visual é unha representación, non unha substancia: o que pode bloquearse é calquera cousa con identidade e verificabilidade — un artefacto na tenda encadeada por hash. Cando un usuario di "bloquea isto" nunha conversa, a interface tradúceo ao artefacto que se está a renderizar detrás; a necesidade queda cuberta polo bloqueo de espazos de traballo/artefactos, e non se engade unha regra separada de bloqueo de elementos visuais (segundo a burocracia da adición). A configuración da interface que o usuario quere preservar tamén se fai instantánea como un artefacto e entra na mesma tenda. O interface chrome (botóns, paneis, disposición) é implementación, non estándar (principio 6), e nunca é obxectivo de bloqueo da especificación.

Preguntas abertas: granularidade do bloqueo por baixo do espazo de traballo; condicións de desbloqueo por espazo de traballo; interacción dos estados de bloqueo de espazos de traballo coa porta de verificación e co modo degradado.

## Relación con AI-OS

Chat-first UI é un proxecto independente, desenvolvido baixo a mesma arquitectura e regras que [AI-OS](https://github.com/nikiminchev/AI-OS), pero independente: unha especificación aberta, implementacións competidoras, saída sempre aberta. Nada neste documento anula ningunha regra de AI-OS.