# Principios — Chat-first UI

Idiomas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versión 0.2.0 — 25 de diciembre de 2026. Candidato a publicación; cada principio que sigue lleva su origen y está abierto a refutación independiente.

## 1. Chat primero, no UI primero

Si la IA puede entregarlo en la conversación, no hace falta ninguna otra interfaz. La interfaz principal es la conversación; una interfaz gráfica se construye solo para lo que el chat no puede manejar. Prueba de supervivencia: si en un año la entrada principal puede describirse en una frase en lenguaje natural, el principio sobrevivió.

## 2. Una pantalla, una tarea

El usuario llega con una necesidad; la UI responde con un flujo necesidad → resultados → elección, no con un catálogo de todo. Nunca mostrar opciones «por si acaso».

## 3. Revelación progresiva

El camino más simple es el predeterminado y visible; todo lo demás se abre solo a petición. La funcionalidad avanzada nunca inicia el viaje.

## 4. Capas, no uniformidad

- Capa de usuario: elección simple.
- Capa de integrador: API y configuración.
- Capa de implementador: especificación.

## 5. Burocracia de la adición

Una función nueva debe pasar la prueba «¿la descubre el usuario sin entrenamiento?» Las funciones que requieren entrenamiento no entran en la pantalla principal.

## 6. La UX es implementación, no estándar

Como ARM: la especificación define qué debe poder hacer el usuario; las implementaciones competidoras deciden cómo se ve. La competencia es la selección natural de una buena UX. La salida siempre está abierta.

## 7. Accesibilidad universal (con UII)

Llevado junto con [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independencia de sistemas operativos, entornos gráficos, dispositivos, capacidades sensoriales, ubicación física y protocolos de comunicación. Universalidad por defecto, y no por disposición expresa.

## 8. Bloqueo de aplicaciones

Las aplicaciones pueden bloquearse y desbloquearse. La regla es estrictamente aditiva: no cancela ninguna otra regla de AI-OS o de Chat-first UI (la puerta de verificación, el paso de la capa de valores, la puerta de salida y la semántica fail-closed siguen en vigor; una aplicación bloqueada no es una aplicación exenta).

Semántica:

- El bloqueo/desbloqueo ocurre por defecto en la conversación (principio 1); un control gráfico se construye solo si el chat no puede manejarlo.
- Un comando de bloqueo o desbloqueo en el chat es una propuesta como cualquier otra y pasa la puerta de verificación de AI-OS.
- Ambigüedad = acción denegada (fail-closed), como en todo AI-OS.

Preguntas abiertas: condiciones de desbloqueo por aplicación; interacción de los estados de bloqueo con la puerta de verificación y con el modo degradado.

## 9. Bloqueo de espacios de trabajo

Si la UI tiene espacios de trabajo (contextos de tarea persistentes), pueden bloquearse espacios específicos — individualmente o varios a la vez. La regla es estrictamente aditiva: no cancela ninguna otra regla de AI-OS o de Chat-first UI (la puerta de verificación, el paso de la capa de valores, la puerta de salida y la semántica fail-closed siguen en vigor; un espacio bloqueado no es un espacio exento).

Semántica:

- **Propósito principal: protección frente al cambio.** Un espacio bloqueado rechaza modificaciones; su estado se congela como instantánea en el almacén de artefactos con cadena hash de AI-OS, de modo que un bloqueo es una congelación verificable, no una promesa.
- **Propósito secundario: acceso exclusivo.** Un espacio bloqueado también puede significar un solo operador a la vez; ambos significados valen, la protección frente al cambio es el principal.
- **La herencia fluye solo hacia abajo:** bloquear una aplicación bloquea todos sus espacios de trabajo; bloquear un espacio de trabajo no bloquea la aplicación (semántica propuesta por defecto, refutable).
- El bloqueo/desbloqueo ocurre por defecto en la conversación (principio 1); un control gráfico se construye solo si el chat no puede manejarlo.
- Un comando en el chat es una propuesta como cualquier otra y pasa la puerta de verificación de AI-OS.
- Ambigüedad = acción denegada (fail-closed), como en todo AI-OS.
- Los bloqueos se vinculan a artefactos, no a píxeles. Un elemento visual es un renderizado, no una sustancia: puede bloquearse solo lo que tiene identidad y verificabilidad — un artefacto en el almacén con cadena hash. «Bloquea esto» en la conversación lo traduce la UI al artefacto actualmente renderizado detrás; la necesidad queda cubierta por el bloqueo de espacio de trabajo/artefacto, y no se añade una regla separada para elementos visuales (por la burocracia de la adición). Una configuración de UI que el usuario quiera conservar también se captura como artefacto y entra en el mismo almacén. El chrome de la interfaz (botones, paneles, disposición) es implementación, no estándar (principio 6), y nunca es objetivo de bloqueo de la especificación.

Preguntas abiertas: granularidad de bloqueo por debajo del espacio de trabajo; condiciones de desbloqueo por espacio; interacción de los estados de bloqueo con la puerta de verificación y con el modo degradado.

## Relación con AI-OS

Chat-first UI es un proyecto separado, desarrollado bajo la misma arquitectura y reglas que [AI-OS](https://github.com/nikiminchev/AI-OS), pero independiente: una especificación abierta, implementaciones competidoras, la salida siempre abierta. Nada en este documento anula ninguna regla de AI-OS.
