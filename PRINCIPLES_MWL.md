# Princípios — Chat-first UI

Lhénguas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versión 0.2.0 — 25 de decembro de 2026. Un canidato de publicación; cada principio inda leva a sua orixe e ye aberto a refutação independiente.

## 1. **Chat-first, no UI-first**

Se a IA puder entregar-lo na conversa, nunha outra IU nun ye precisu. A interface principal ye a conversa; uma IU gráfica constrói-se apenas pra o que a conversa nun ye capaz de fazer. Teste de sucesso: se num ano a entrada principal puder ser descrita numa única sentença em linguagem natural, o princípio sobreviviu.

## 2. Uma tela, uma tarefa

O utente chega com uma necessidade; a IU responde através de um fluxo necessidade → resultados → escolha, nun dum catálogo de tudo. Nunca mostre opções “só por si”.

## 3. Divulgação progressiva

O camínho mais simples ye o padrão e visível; tudo mais abre apenas quando solicitado. A funcionalidade avançada nun comece a jornada.

## 4. Camadas, nun uniformidade

- Camada do utente: escolha simples.
- Camada do integrador: API e configuração.
- Camada do implementador: especificação.

## 5. Burocracia da adição

Uma nova funcionalidade tem de passar no teste “descobre-lha o utente sem treinamento?”. Funcionalidades que precisem de treinamento nun entram na tela principal.

## 6. A UX ye implementação, nun padrão

Como o ARM: a especificação define o que o utente tem de poder fazer; as implementações competidoras decidem como ye a aparência. A competição ye a seleção natural pra uma boa UX. A saída sempre ye aberta.

## 7. Acessibilidade universal (com UII)

Levada em conjunto com [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independência de sistemas operativos, ambientes gráficos, dispositivos, capacidades sensoriais, localização física e protocolos de comunicação. Universalidade por defeito, nun por provisão explícita.

## 8. Bloqueio de aplicações

As aplicações podem ser bloqueadas e desbloqueadas. A regra ye estritamente aditiva: nun cancela nenhuma outra regra do AI-OS ou do Chat-first UI (porta de verificação, passagem da camada de valores, porta de saída, semânticas de falha-fechada mantêm-se todas em vigor; uma aplicação bloqueada nun ye uma aplicação isenta).

Semânticas:

- Bloquear/desbloquear faça-se por defeito na conversa (segundo o princípio 1); um controlo gráfico constrói-se apenas se a conversa nun puder lidar com isso.
- Um comando de conversa pra bloquear ou desbloquear ye uma proposta como qualquer outra e passa na porta de verificação do AI-OS.
- Ambiguidade = ação negada (falha-fechada), como em todo o AI-OS.

Questões em aberto: condições de desbloqueio por aplicação; interação dos estados de bloqueio com a porta de verificação e com o modo degradado.

## 9. Bloqueio de postos de trabalho

Se a IU tiver postos de trabalho (contextos de tarefa persistentes), postos específicos podem ser bloqueados — individualmente ou vários ao mesmo tempo. A regra ye estritamente aditiva: nun cancela nenhuma outra regra do AI-OS ou do Chat-first UI (porta de verificação, passagem da camada de valores, porta de saída, semânticas de falha-fechada mantêm-se todas em vigor; um posto bloqueado nun ye um posto isento).

Semânticas:

- **Objetivo principal: proteção contra alterações.** Um posto bloqueado recusa modificações; o seu estado ye gravado num instantâneo no repositório de artefactos encadeados por hash do AI-OS, assi um bloqueio ye um congelamento verificável, nun uma promessa.
- **Objetivo secundário: acesso exclusivo.** Um posto bloqueado pode também significar um operador de cada vez; ambos os significados mantêm-se, a proteção contra alterações ye o objetivo principal.
- **A herança flui apenas para baixo:** bloquear uma aplicação bloqueia todos os postos dentro dela; bloquear um posto nun bloqueia a aplicação (padrão proposto, refutável).
- Bloquear/desbloquear faça-se por defeito na conversa (segundo o princípio 1); um controlo gráfico constrói-se apenas se a conversa nun puder lidar com isso.
- Um comando de conversa pra bloquear ou desbloquear ye uma proposta como qualquer outra e passa na porta de verificação do AI-OS.
- Ambiguidade = ação negada (falha-fechada), como em todo o AI-OS.
- Os bloqueios ligam-se a artefactos, nun a píxeis. Um elemento visual ye um render, nun uma substância: o que pode ser bloqueado ye tudo aquilo que tem identidade e verificabilidade — um artefacto no repositório encadeado por hash. Quando um utente diz “bloqueia isto” na conversa, a IU traduz isso para o artefacto atualmente renderizado atrás; a necessidade ye coberta pelo bloqueio de postos/artefactos, e nun se adiciona uma regra separada de bloqueio de elementos visuais (segundo a burocracia da adição). A configuração da IU que o utente queira preservada ye também gravada como um artefacto e entra no mesmo repositório. O interface chrome (botões, painéis, disposição) ye implementação, nun padrão (princípio 6), e nun ye nunca um alvo de bloqueio da especificação.

Questões em aberto: granularidade do bloqueio abaixo do posto; condições de desbloqueio por posto; interação dos estados de bloqueio de postos com a porta de verificação e com o modo degradado.

## Relação com o AI-OS

O Chat-first UI ye um projeto separado, desenvolvido sob a mesma arquitetura e regras que o [AI-OS](https://github.com/nikiminchev/AI-OS), mas independente: uma especificação aberta, implementações competidoras, saída sempre aberta. Nada neste documento substitui nenhuma regra do AI-OS.