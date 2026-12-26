# Chat-first UI — v0.1.0

25 de desembre de 2026 | Conjunt de documents fundacionals | © Unió Europea (2026)

**Interfície primerament conversacional** és el projecte d'interfície d'usuari de [AI-OS](https://github.com/nikiminchev/AI-OS), un projecte separat desenvolupat sota la mateixa arquitectura i normes, però independent: una especificació oberta única, amb implementacions competidores (el principi ARM), que inclou implementacions d'interfície independents.

El seu principi rector és **interfície primerament conversacional, no primerament UI**: si la IA pot oferir-ho en una conversa, no cal cap altra interfície. La interfície principal és la conversa; una interfície gràfica només es construeix per allò que la conversa no pot gestionar.
Aquest paquet és un candidat per a publicació, no una implementació certificada.

## Principis

Vegeu [principis](PRINCIPLES.md). En resum:

- **Interfície primerament conversacional, no primerament UI.** La conversa és la interfície principal.
- **Una pantalla, una tasca.** Necessitat → resultats → elecció, no un catàleg de tot.
- **Desplegament progressiu.** El camí més senzill és el per defecte i visible; tot allò restant s'obre sota demanda.
- **Capes, no uniformitat.** Capa d'usuari, capa d'integrador, capa d'implementador.
- **Burocràcia d'addició.** Una nova funcionalitat ha de ser descobrible sense necessitat de formació.
- **L'UX és implementació, no estàndard.** L'especificació defineix allò que l'usuari ha de poder fer; les implementacions competeixen en com ho mostren.
- **Accessibilitat universal.** Portada juntament amb [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independència respecte al sistema operatiu, entorn gràfic, dispositius, habilitats sensorials, ubicació i protocols.
- **Bloqueig d'aplicacions.** Les aplicacions poden ser bloquejades i desbloquejades; la regla és estrictament additiva i no anul·la cap altra regla. Per defecte, això passa en la conversa i passa la porta de verificació d'AI-OS com qualsevol altra proposta.

## Projectes relacionats

- [AI-OS](https://github.com/nikiminchev/AI-OS) — el sistema operatiu d'IA pel qual aquest projecte proporciona la interfície.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projecte relacionat i independent sobre interacció universal, accessible, segura i tolerant a errors.

## Autoria

Autor i iniciador del projecte: Nikolay Marinov Minchev.
Desenvolupat amb l'assistència de Vibe (Mistral AI, GLM). Vegeu [AUTHORS.md](AUTHORS.md).

## Llicència i drets

Documentació: CC BY-SA 4.0. Dedicada a la Unió Europea — © Unió Europea (2026), amb l'atribució requerida. Vegeu [LICENSE.md](LICENSE.md).

Idiomes: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Historial de canvis: [CHANGELOG.md](CHANGELOG.md).

**Si no jo, qui? Si no avui, quan?**