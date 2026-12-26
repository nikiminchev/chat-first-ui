# Chat-first UI — v0.1.0

25 de diciembre de 2026 | Conjunto de documentos fundacionales | © Unión Europea (2026)

**Chat-first UI** es el proyecto de interfaz de usuario de [AI-OS](https://github.com/nikiminchev/AI-OS) — un proyecto separado, desarrollado bajo la misma arquitectura y reglas, pero independiente: una especificación abierta, implementaciones que compiten (el principio ARM), incluidas implementaciones de interfaz independientes.

Su principio rector es **«Chat-first, not UI-first»**: si la IA puede entregarlo en la conversación, no se necesita ninguna otra interfaz. La interfaz primaria es la conversación; una interfaz gráfica se construye solo para lo que la conversación no puede manejar.

Este paquete es candidato a publicación, no una implementación certificada.

Idiomas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principios

Véase [principios](PRINCIPLES.md). En breve:

- **Chat-first, not UI-first.** La conversación es la interfaz primaria.
- **Una pantalla, una tarea.** Necesidad → resultados → elección, no un catálogo de todo.
- **Revelación progresiva.** El camino más simple es el predeterminado y visible; todo lo demás se abre a petición.
- **Capas, no uniformidad.** Capa de usuario, capa de integrador, capa de implementador.
- **Burocracia de la adición.** Una función nueva debe ser descubrible sin formación.
- **El UX es implementación, no estándar.** La especificación define lo que el usuario debe poder hacer; las implementaciones compiten en el aspecto.
- **Accesibilidad universal.** Junto con [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independencia del sistema operativo, entorno gráfico, dispositivos, capacidades sensoriales, ubicación y protocolos.
- **Bloqueo de aplicaciones.** Las aplicaciones pueden bloquearse y desbloquearse; la regla es estrictamente aditiva y no anula ninguna otra regla. Por defecto ocurre en la conversación y pasa la puerta de verificación de AI-OS como cualquier otra propuesta.

## Proyectos relacionados

- [AI-OS](https://github.com/nikiminchev/AI-OS) — el sistema operativo de IA para el que este proyecto proporciona la interfaz.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — proyecto relacionado e independiente sobre interacción universal, accesible, segura y tolerante a errores.

## Autoría

Autor e iniciador del proyecto: Nikolay Marinov Minchev.
Desarrollado con la asistencia de Vibe (Mistral AI, GLM). Véase [AUTHORS.md](AUTHORS.md).

## Licencias y derechos

Documentación: CC BY-SA 4.0. Dedicado a la Unión Europea — © Unión Europea (2026), atribución requerida. Véase [LICENSE.md](LICENSE.md).

**Si no yo, ¿quién? Si no hoy, ¿cuándo?**
