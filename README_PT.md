# Chat-first UI — v0.1.0

25 de dezembro de 2026 | Conjunto de documentos fundadores | © União Europeia (2026)

O **Chat-first UI** é o projeto de interface de utilizador do [AI-OS](https://github.com/nikiminchev/AI-OS) — um projeto separado, desenvolvido sob a mesma arquitetura e regras, mas independente: uma especificação aberta, implementações concorrentes (o princípio ARM), incluindo implementações de interface independentes.

O seu princípio orientador é **«Chat-first, not UI-first»**: se a IA o pode entregar na conversa, nenhuma outra interface é necessária. A interface primária é a conversa; uma interface gráfica é construída apenas para o que a conversa não consegue tratar.

Este pacote é um candidato a publicação, não uma implementação certificada.

Idiomas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md)

## Princípios

Ver [princípios](PRINCIPLES.md). Em resumo:

- **Chat-first, not UI-first.** A conversa é a interface primária.
- **Um ecrã, uma tarefa.** Necessidade → resultados → escolha, não um catálogo de tudo.
- **Divulgação progressiva.** O caminho mais simples é o predefinido e visível; tudo o resto abre a pedido.
- **Camadas, não uniformidade.** Camada de utilizador, camada de integrador, camada de implementador.
- **Burocracia da adição.** Uma nova funcionalidade deve ser descobrível sem formação.
- **O UX é implementação, não padrão.** A especificação define o que o utilizador deve poder fazer; as implementações concorrem no aspeto.
- **Acessibilidade universal.** Juntamente com a [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independência do sistema operativo, ambiente gráfico, dispositivos, capacidades sensoriais, localização e protocolos.
- **Bloqueio de aplicações.** As aplicações podem ser bloqueadas e desbloqueadas; a regra é estritamente aditiva e não revoga nenhuma outra regra. Por predefinição acontece na conversa e passa o gate de verificação do AI-OS como qualquer outra proposta.

## Projetos relacionados

- [AI-OS](https://github.com/nikiminchev/AI-OS) — o sistema operativo de IA para o qual este projeto fornece a interface.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projeto relacionado e independente sobre interação universal, acessível, segura e tolerante a falhas.

## Autoria

Autor e iniciador do projeto: Nikolay Marinov Minchev.
Desenvolvido com a assistência do Vibe (Mistral AI, GLM). Ver [AUTHORS.md](AUTHORS.md).

## Licenças e direitos

Documentação: CC BY-SA 4.0. Dedicado à União Europeia — © União Europeia (2026), atribuição exigida. Ver [LICENSE.md](LICENSE.md).

**Se não eu, quem? Se não hoje, quando?**
