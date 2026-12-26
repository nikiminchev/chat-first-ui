# Chat-first UI — v0.1.0

25 de decembro de 2026 | Conxunto de documentos fundacionais | © Unión Europea (2026)

**Chat-first UI** é o proxecto de interface de usuario de [AI-OS](https://github.com/nikiminchev/AI-OS) — un proxecto independente desenvolvido baixo a mesma arquitectura e regras, pero autónomo: unha especificación aberta única, con implementacións competidoras (o principio ARM), incluíndo implementacións independentes de interfaces de usuario.

O seu principio director é **Chat-first, not UI-first**: se a IA pode ofrecerllo nunha conversa, non é necesario ningún outra interface. A interface primaria é a conversa; unha interface gráfica constrúese unicamente para aquilo que a conversa non pode xestionar.
Este paquete é un candidato para publicación, non unha implementación certificada.

## Principios

Consulta [PRINCIPLES.md](PRINCIPLES.md). En resumo:

- **Chat-first, not UI-first.** A conversa é a interface primaria.
- **Unha pantalla, unha tarefa.** Necesidade → resultados → elección, non un catálogo de todo.
- **Divulgación progresiva.** O camiño máis sinxelo é o predeterminado e visible; todo o demais ábrese por demanda.
- **Capas, non uniformidade.** Capa de usuario, capa de integrador, capa de implementador.
- **Burocracia da adición.** Unha nova funcionalidade debe ser descubrible sen formación.
- **A UX é implementación, non estándar.** A especificación define o que o usuario debe poder facer; as implementacións compiten en como se ve.
- **Accesibilidade universal.** Lévase a cabo xunto con [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independencia do sistema operativo, contorno gráfico, dispositivos, habilidades sensoriais, localización e protocolos.
- **Bloqueo de aplicacións.** As aplicacións poden ser bloqueadas e desbloqueadas; a regra é estritamente aditiva e non anula ningunha outra regra. Por defecto, isto prodúcese na conversa e supera a porta de verificación de AI-OS como calquera outra proposta.

## Proxectos relacionados

- [AI-OS](https://github.com/nikiminchev/AI-OS) — o sistema operativo de IA para o que este proxecto fornece a interface.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — proxecto independente relacionado sobre interacción universal, accesible, segura e tolerante a erros.

## Autoría

Autor e iniciador do proxecto: Nikolay Marinov Minchev.
Desenvolvido coa asistencia de Vibe (Mistral AI, GLM). Consulta [AUTHORS.md](AUTHORS.md).

## Licenza e dereitos

Documentación: CC BY-SA 4.0. Dedicada á Unión Europea — © Unión Europea (2026), con obrigación de atribución. Consulta [LICENSE.md](LICENSE.md).

Linguas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Historial de cambios: [CHANGELOG.md](CHANGELOG.md).

**Se non eu, quen? Se non hoxe, cando?**