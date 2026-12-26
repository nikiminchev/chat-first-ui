# Chat-first UI — v0.1.0

25 Nollaig 2026 | Bunachar doiciméad bunaithe | © an tAontas Eorpach (2026)

Is é **Chat-first UI** tionscadal comhéadain úsáideora [AI-OS](https://github.com/nikiminchev/AI-OS) — tionscadal ar leith, á fhorbairt faoin ailtireacht agus na rialacha céanna, ach neamhspleách: sonrúchán oscailte amháin, cur i bhfeidhm iomaíoch (prionsabal ARM), lena n-áirítear cur i bhfeidhm comhéadain neamhspleách.

Is é a phrionsabal treorach **„Chat-first, not UI-first"**: más féidir leis an AI é a sheachadadh sa chomhrá, ní bhítear ag teastáil comhéadan eile. Is é an comhrá an phríomh-chomhéadan; ní thógtar comhéadan grafach ach dóibh siúd nach féidir leis an gcomhrá a láimhseáil.

Is iarrthóir foilseacháin an pacáiste seo, ní cur i bhfeidhm deimhnithe.

Teangacha: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Prionsabail

Féach [prionsabail](PRINCIPLES.md). Go hachomair:

- **Chat-first, not UI-first.** Is é an comhrá an phríomh-chomhéadan.
- **Scáileán amháin, tasc amháin.** Riachtan → torthaí → rogha, ní catalóg gach rud.
- **Nochtadh forásach.** Is é an cosán is simplí an réamhshocair agus infheicthe; osclaíonn gach rud eile ar iarratas.
- **Ciseal, ní aonfhoirmeachas.** Ciseal úsáideora, ciseal comhtháthaitheora, ciseal cur i bhfeidhm.
- **Burocracie an chur leis.** Ní mór d'fheidhm nua a bheith in aimsiú gan oiliúint.
- **Is é UX cur i bhfeidhm, ní caighdeán.** Sainiúcháin an sonrúchán cad is féidir leis an úsáideoir a dhéanamh; iomaíonn na cur i bhfeidhm ar an gcuma.
- **Inrochtaineacht uilíoch.** In éineacht le [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — neamhspleáchas ó chóras oibriúcháin, timpeallacht ghrafach, gléasanna, cumais chéadfadh, suíomh agus prótacail.
- **Glasáil feidhmchláir.** Is féidir feidhmchláir a ghlasáil agus a dhíghlasáil; is riail dhian-chomhdhuite í agus ní chuirfear ceann ar bith eile ar ceal. De réir an réamhshocair tarlaíonn sé seo sa chomhrá agus théann sé trí gheata fhíoraithe AI-OS mar aon le haon tairiscint eile.

## Tionscadail gaolmhara

- [AI-OS](https://github.com/nikiminchev/AI-OS) — an córas oibriúcháin AI a chuireann an tionscadal seo an comhéadan ar fáil dó.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — tionscadal gaolmhara neamhspleách maidir le comhghníomhaíocht uilíoch, inrochtaine, slán agus fulaingt mícheartais.

## Údarás

Údar agus tionscnaí an tionscadail: Nikolay Marinov Minchev.
Forbartha le cúnamh Vibe (Mistral AI, GLM). Féach [AUTHORS.md](AUTHORS.md).

## Ceadúnais agus cearta

Doiciméadú: CC BY-SA 4.0. Tiomnaithe don Aontas Eorpach — © an tAontas Eorpach (2026), le hainmniú an údair de dhíth. Féach [LICENSE.md](LICENSE.md).

**Mura mise, cé? Mura inniu, cathain?**
