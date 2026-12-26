# Chat-first UI — v0.1.0

25 de decembre de 2026 | Document fondacional establit | © Union Europea (2026)

**Interfàcia de primièr chat** es lo projècte d’interfàcia d’usari de [AI-OS](https://github.com/nikiminchev/AI-OS) — un projècte separat, desenrotlat dins la meteissa architetura e las meteissas règlas, mas independent : una especificación oberta, amb implementacions concorrenças (lo principi ARM), amb implementacions d’interfàcia independentas.

Sa règle de guia es **Chat-first, pas UI-first** : se l’IA pòt lo far en chat, capautra d’autra interfàcia es necessària. L’interfàcia primièra es la conversacion ; una interfàcia grafica se bastís solament per çò que lo chat pòt pas gestionar.
Aqueste pachatge es un candidat de publicacion, pas una implementacion certificada.

## Principis

Veire [principis](PRINCIPLES.md). En resum :

- **Chat-first, pas UI-first.** La conversacion es l’interfàcia primièra.
- **Un écran, una taissa.** Necessitat → resultats → eleccion, pas un catalòg de tot.
- **Desvelament progressiu.** Lo camin mai simplè es per defaut e visible ; totas las autras opcions s’obrin a deman.
- **Layers, pas uniformitat.** Layer d’usari, layer d’integrador, layer d’implementador.
- **Burocratia d’afegiment.** Una novèla foncionalitat deu èsser descobribla sens cap de formacion.
- **L’UX es implementacion, pas norma.** La especificación definís çò que l’usari deu poder far ; las implementacions concorren sus lo com s’es presenta.
- **Accessibilitat universala.** Portada enjòc amb [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independéncia del sistèma operatiu, de l’entorn grafica, dels aparelhs, de las capacitats sensorials, del luòc e dels protocols.
- **Blocatge d’aplicacions.** Las aplicacions pòdon èsser blocadas e desblocadas ; la règle es strictament additiva e res revòca capautra règle. Per defaut, aquò se fa en chat, e passa la porta de verificacion d’AI-OS coma capautra proposta.

## Projèctes relacionats

- [AI-OS](https://github.com/nikiminchev/AI-OS) — lo sistèma operatiu d’IA per lo qual aqueste projècte fornís l’interfàcia.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — projècte independent relacionat, sus l’interaccion universala, accessible, segura e tolerant als errors.

## Autorship

Autor e iniciador del projècte : Nikolay Marinov Minchev.
Desenrotlat amb l’ajuda de Vibe (Mistral AI, GLM). Veire [AUTHORS.md](AUTHORS.md).

## Licéncia e dreches

Documentacion : CC BY-SA 4.0. Dedicat a l’Union Europea — © Union Europea (2026), amb atribución obligatòria. Veire [LICENSE.md](LICENSE.md).

Lengas: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Istòria dels cambiaments : [CHANGELOG.md](CHANGELOG.md).

**Se pas jo, qui ? Se pas avui, quand ?**