# Principios — Chat-first UI

Llingües: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versión 0.2.0 — 25 d’avientu de 2026. Un candidate pa publicación; cada principiu darréu lleva la so orixe y ta abiertu a refutación independiente.

## 1. **Chat-first, non UI-first**

Si la AI ye capaz d’entregalo nel chat, nun fai falta otra interfaz. La interfaz principal ye la conversación; una interfaz gráfica únicamiente s’usa pa lo que’l chat nun pueda xestionar. Comprobación del éxitu: si en un añu la entrada principal pue describirse en una frase en llingua natural, el principiu sobrevivió.

## 2. Una pantalla, una tarea

L’usuariu llega con una necesidá; la interfaz responde a traviés d’un fluyu de necesidá → resultáu → elección, nun catálogu de too. Nun amosar nunca opciones “por si acasu”.

## 3. Desveláu progresivu

El camín más simple ye’l por defeutu y visible; too lo demás únicamiente s’amosar a demanda. Les funciones avanzadaes nun empiecen nunca’l viaxe.

## 4. Capes, non uniformidá

- Capa d’usuariu: elección simple.
- Capa d’integrador: API y configuración.
- Capa d’implementador: especificación.

## 5. Burocracia de l’afegíu

Una nueva carauterística tien que superar’l test “¿descubrirá-y el usuariu ensin necesidá de formación?”. Les carauterístiques que precisen formación nun entran na pantalla principal.

## 6. La UX ye implementación, non estándar

Como’l ARM: la especificación define lo que’l usuariu tien que poder facer; les implementaciones competidores deciden cómo lo amuestren. La competencia ye la sel.eición natural pa una bona UX. La salida ye siempre abiertu.

## 7. Accesibilidá universal (xunto con UII)

Lleváu xunto con [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independencia de los sistemes operativos, entornos gráficos, preses, capacidaes sensoriales, llugar físicu y protocolos de comunicación. Universalidá por defeutu, en vez de por provisión explícita.

## 8. Bloqueu d’aplicaciones

Les aplicaciones pueden bloquease y desbloquease. La regla ye estrictamente aditiva: nun anula nenguna otra regla de AI-OS nin de Chat-first UI (la puerta de verificación, el pasu de la capa de valores, la puerta d’eixida, la semántica de fallu cerráu permanez en vigor; una aplicación bloqueada nun ye una aplicación esenta).

Semántica:

- Bloquear/desbloquear faise por defeutu nel chat (según el principiu 1); un controlu gráficu únicamiente s’usa si’l chat nun ye capaz de xestionalo.
- Un comandu nel chat pa bloquear o desbloquear ye una propuesta como cualquier otra y pasa la puerta de verificación de AI-OS.
- Ambigüedá = acción denegada (falu cerráu), como en too AI-OS.

Preguntes abiertas: condiciones de desbloqueu por aplicación; interacción de los estaos de bloqueu cola puerta de verificación y col mou degradáu.

## 9. Bloqueu de llugares de trabayu

Si la interfaz tien llugares de trabayu (contextos de tarea persistentes), los llugares específicos pueden bloquease — individualmente o varios a la vegada. La regla ye estrictamente aditiva: nun anula nenguna otra regla de AI-OS nin de Chat-first UI (la puerta de verificación, el pasu de la capa de valores, la puerta d’eixida, la semántica de fallu cerráu permanez en vigor; un llugar de trabayu bloqueáu nun ye un llugar esentu).

Semántica:

- **Finalidá principal: protección ante cambeos.** Un llugar de trabayu bloqueáu rexeuta cualquier modificación; el so estáu faise una instantánea nel almacenamientu d’artificios con cadenes de hash de AI-OS, asina que un bloqueu ye una conxelación verificable, nun una promesa.
- **Finalidá secundaria: accesu exclusivu.** Un llugar de trabayu bloqueáu tamién puede significar un operador a la vegada; les dos acepciones son válides, siendo la protección ante cambeos la principal.
- **La herencia fluye únicamiente en sentíu descendente:** bloquear una aplicación bloquea tolos llugares de trabayu que contenga; bloquear un llugar de trabayu nun bloquea la aplicación (propuesta por defeutu, refutable).
- Bloquear/desbloquear faise por defeutu nel chat (según el principiu 1); un controlu gráficu únicamiente s’usa si’l chat nun ye capaz de xestionalo.
- Un comandu nel chat pa bloquear o desbloquear ye una propuesta como cualquier otra y pasa la puerta de verificación de AI-OS.
- Ambigüedá = acción denegada (falu cerráu), como en too AI-OS.
- Los bloqueos vincúlense a los artificios, nun a los pixeles. Un elementu visual ye un renderizáu, nun una sustancia: lo que puede bloquease ye cualquier cousa con identidá y verificabilidá —un artificiu nel almacenamientu con cadenes de hash—. Cuando un usuariu diz “bloquéa esto” nel chat, la interfaz tradúcelo al artificiu que se ta renderizando detrás; la necesidá cubre’l bloqueu de llugar de trabayu/artificiu, y nun s’añade nenguna regla aparte de bloqueu d’elementos visuales (según la burocracia de l’afegíu). La configuración de la interfaz que quiera preservar l’usuariu tamién faise una instantánea como artificiu y entra nel mesmu almacenamientu. El chrome de la interfaz (botones, paneles, distribución) ye implementación, nun estándar (principiu 6), y nunca ye oxetu de bloqueu de la especificación.

Preguntes abiertas: granularidá del bloqueu por debaxo del llugar de trabayu; condiciones de desbloqueu por llugar de trabayu; interacción de los estaos de bloqueu de llugar de trabayu cola puerta de verificación y col mou degradáu.

## Relación cola AI-OS

Chat-first UI ye un proyeutu aparte, desenvueltu so la mesma arquitectura y regles que [AI-OS](https://github.com/nikiminchev/AI-OS), pero independiente: una especificación abiertu, implementaciones competidores, salida siempre abiertu. Nada nel presente documentu anula nenguna regla de AI-OS.