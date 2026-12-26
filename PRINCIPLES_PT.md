# Princípios — Chat-first UI

Idiomas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versão 0.2.0 — 25 de dezembro de 2026. Candidato a publicação; cada princípio que se segue carrega a sua origem e está aberto a refutação independente.

## 1. Chat primeiro, não UI primeiro

Se a IA o pode entregar na conversa, não é precisa nenhuma outra interface. A interface primária é a conversa; uma interface gráfica constrói-se apenas para o que a conversa não consegue tratar. Prova de sobrevivência: se daqui a um ano a entrada principal puder ser descrita numa frase em linguagem natural, o princípio sobreviveu.

## 2. Um ecrã, uma tarefa

O utilizador chega com uma necessidade; a UI responde com um fluxo necessidade → resultados → escolha, não com um catálogo de tudo. Nunca mostrar opções «por acaso».

## 3. Divulgação progressiva

O caminho mais simples é predefinido e visível; todo o resto abre-se apenas a pedido. A funcionalidade avançada nunca começa a viagem.

## 4. Camadas, não uniformidade

- Camada de utilizador: escolha simples.
- Camada de integrador: API e configuração.
- Camada de implementador: especificação.

## 5. Burocracia da adição

Uma nova funcionalidade tem de passar no teste «o utilizador descobre-a sem formação?» As funcionalidades que exigem formação não entram no ecrã principal.

## 6. A UX é implementação, não padrão

Como o ARM: a especificação define o que o utilizador deve poder fazer; as implementações concorrentes decidem como parece. A concorrência é a seleção natural para uma boa UX. A saída está sempre aberta.

## 7. Acessibilidade universal (com a UII)

Levado em conjunto com a [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independência de sistemas operativos, ambientes gráficos, dispositivos, capacidades sensoriais, localização física e protocolos de comunicação. Universalidade por predefinição, e não por disposição expressa.

## 8. Bloqueio de aplicações

As aplicações podem ser bloqueadas e desbloqueadas. A regra é estritamente aditiva: não cancela nenhuma outra regra do AI-OS ou do Chat-first UI (porta de verificação, passagem da camada dos valores, porta de saída e semântica fail-closed mantêm-se em vigor; uma aplicação bloqueada não é uma aplicação isenta).

Semântica:

- Bloquear/desbloquear acontece por predefinição na conversa (princípio 1); um controlo gráfico constrói-se apenas se a conversa não o conseguir tratar.
- Um comando na conversa para bloquear ou desbloquear é uma proposta como qualquer outra e passa a porta de verificação do AI-OS.
- Ambiguidade = ação negada (fail-closed), como em todo o AI-OS.

Questões abertas: condições de desbloqueio por aplicação; interação dos estados de bloqueio com a porta de verificação e com o modo degradado.

## 9. Bloqueio de locais de trabalho

Se a UI tiver locais de trabalho (contextos de tarefa persistentes), locais de trabalho específicos podem ser bloqueados — individualmente ou vários ao mesmo tempo. A regra é estritamente aditiva: não cancela nenhuma outra regra do AI-OS ou do Chat-first UI (porta de verificação, passagem da camada dos valores, porta de saída e semântica fail-closed mantêm-se em vigor; um local bloqueado não é um local isento).

Semântica:

- **Objetivo primário: proteção contra a alteração.** Um local de trabalho bloqueado recusa modificações; o seu estado é capturado no arquivo de artefactos com cadeia hash do AI-OS, pelo que um bloqueio é um congelamento verificável, não uma promessa.
- **Objetivo secundário: acesso exclusivo.** Um local bloqueado também pode significar um operador de cada vez; ambos os significados valem, a proteção contra a alteração é o principal.
- **A herança flui apenas para baixo:** bloquear uma aplicação bloqueia todos os seus locais de trabalho; bloquear um local de trabalho não bloqueia a aplicação (semântica proposta por predefinição, refutável).
- Bloquear/desbloquear acontece por predefinição na conversa (princípio 1); um controlo gráfico constrói-se apenas se a conversa não o conseguir tratar.
- Um comando na conversa é uma proposta como qualquer outra e passa a porta de verificação do AI-OS.
- Ambiguidade = ação negada (fail-closed), como em todo o AI-OS.
- Os bloqueios ligam-se a artefactos, não a píxeis. Um elemento visual é um render, não uma substância: só pode ser bloqueado o que tem identidade e verificabilidade — um artefacto no arquivo com cadeia hash. «Bloqueia isto» na conversa é traduzido pela UI para o artefacto atualmente renderizado por trás; a necessidade fica coberta pelo bloqueio de local de trabalho/artefacto, e não se acrescenta uma regra separada para elementos visuais (pela burocracia da adição). Uma configuração da UI que o utilizador queira conservar também é capturada como artefacto e entra no mesmo arquivo. O chrome da interface (botões, painéis, disposição) é implementação, não padrão (princípio 6), e nunca é um alvo de bloqueio da especificação.

Questões abertas: granularidade do bloqueio abaixo do local de trabalho; condições de desbloqueio por local; interação dos estados de bloqueio com a porta de verificação e com o modo degradado.

## Relação com o AI-OS

O Chat-first UI é um projeto separado, desenvolvido sob a mesma arquitetura e regras que o [AI-OS](https://github.com/nikiminchev/AI-OS), mas independente: uma especificação aberta, implementações concorrentes, a saída sempre aberta. Nada neste documento anula qualquer regra do AI-OS.
