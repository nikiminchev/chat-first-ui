# Chat-first UI — v0.1.0

25 de Dezembro de 2026 | Conjunto de documentos fundacionais | © União Europeia (2026)

A **Interface de conversa primeiro** é o projeto de interface de utilizador do [AI-OS](https://github.com/nikiminchev/AI-OS) — um projeto separado, desenvolvido sob a mesma arquitetura e regras, mas independente: uma especificação aberta única, com implementações concorrentes (o princípio ARM), incluindo implementações de interface independentes.

O seu princípio orientador é **conversa primeiro, não interface primeiro**: se a IA puder entregar algo na conversa, nenhuma outra interface é necessária. A interface primária é a conversa; uma interface gráfica é construída apenas para o que a conversa não consegue lidar.
Este pacote é um candidato a publicação, não uma implementação certificada.

## Princípios

Ver [princípios](PRINCIPLES.md). Em resumo:

- **Conversa primeiro, não interface primeiro.** A conversa é a interface primária.
- **Um ecrã, uma tarefa.** Necessidade → resultados → escolha, não um catálogo de tudo.
- **Divulgação progressiva.** O caminho mais simples é o padrão e visível; tudo o resto abre mediante pedido.
- **Camadas, não uniformidade.** Camada de utilizador, camada de integrador, camada de implementador.
- **Burocracia da adição.** Uma nova funcionalidade deve ser descoberta sem formação.
- **A UX é implementação, não padrão.** A especificação define o que o utilizador deve conseguir fazer; as implementações competem em como se apresenta.
- **Acessibilidade universal.** Levada a cabo em conjunto com a [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independência do sistema operativo, ambiente gráfico, dispositivos, capacidades sensoriais, localização e protocolos.
- **Bloqueio de aplicações.** As aplicações podem ser bloqueadas e desbloqueadas; a regra é estritamente aditiva e não anula nenhuma outra regra. Por defeito, isto acontece na conversa e passa o portão de verificação do AI-OS como qualquer outra proposta.

## Projetos relacionados

- [AI-OS](https://github.com/nikiminchev/AI-OS) — o sistema operativo de IA para o qual este projeto fornece a interface.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projeto relacionado e independente sobre interação universal, acessível, segura e tolerante a erros.

## Autoria

Autor e iniciador do projeto: Nikolay Marinov Minchev.
Desenvolvido com a assistência da Vibe (Mistral AI, GLM). Ver [AUTHORS.md](AUTHORS.md).

## Licenciamento e direitos

Documentação: CC BY-SA 4.0. Dedicada à União Europeia — © União Europeia (2026), com obrigatoriedade de atribuição. Ver [LICENSE.md](LICENSE.md).

Lhénguas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Histórico de alterações: [CHANGELOG.md](CHANGELOG.md).

**Se não eu, quem? Se não hoje, quando?**