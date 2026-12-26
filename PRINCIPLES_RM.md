# Principis — Chat-first UI

Lingas: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versiun 0.2.0 — ils 25 da december 2026. In candidat da publicaziun; mintga principi porta la sia orígine e è ubert a refutaziun independenta.

## 1. **Chat-first, nagin UI-first**

Sche l’IA po cumprir in’activitad en chat, nagina autra UI è necessaria. L’interfatscha primara è la conversaziun; in’interfatscha grafica è construida mo per quai che chat nagin è betg en stadi da cumprir. Control da success: sche en in onn la via d’entrada principala po esser descritta en in frase en lingua naturala, alura ha il principi survitgiu.

## 2. In’eschina, in’activitad

L’utent vegn cun in’activitad; l’UI respund tras in fluss „activitad → resultats → scossa“, nagin cun in catalóg da tuts quai „soltanto en cas“.

## 3. Disclosziun progressiva

La via la pli simpla è la via da default e vegn mussada; tuts quai auter spertga mo a dumonda. La funcziunalitad avantgada n’inizia mai il viadi.

## 4. Layers, nagin uniformitad

- Layer da l’utent: scossa simpla.
- Layer da l’integratur: API e configuraziun.
- Layer da l’implementatur: spezialisaziun.

## 5. Burocrazia da l’aggiunta

In nov funcziun ha da passar il control „sche l’utent la discuvra senza instrucziun?“. Funcziuns che necessitan instrucziun n’entran betg en l’eschina principala.

## 6. L’UX è implementaziun, nagin standard

Tschern sco ARM: la spezialisaziun definis quai che l’utent ha da pudair cumprir; implementaziuns concurrentas decidin sco chei vegn mussau. La concurrenza è la selecziun naturala per in’UX buna. L’exit è semper ubert.

## 7. Accessibiltad universala (cun UII)

Pigliada ensemen cun [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independenza da sistems d’operaziun, ambientas grafics, dispositifs, abilities sensitivas, localitad fisica e protocols da communicaziun. Universitad per default, nagin per provisiun explizita.

## 8. Bloccaziun da l’applicaziun

Las applicaziuns pon vegnir bloccadas e sboccadas. La regula è strictamain aditiva: ella n’invalida nagina autra regula da AI-OS u Chat-first UI (porta da verificaziun, pass-through da la layar da vals, porta d’egress, semantica fail-closed tuts restan en vigur; in’applicaziun bloccada n’è betg in’applicaziun exempida).

Semantica:

- Bloccaziun/sboccaziun vegn fatga per default en chat (secun principi 1); in control grafico è construiu mo sche chat nagin è en stadi da cumprir.
- In cummanda da chat per bloccar u sboccar è inas proposiziun sco tuts autras e passa la porta da verificaziun da AI-OS.
- Ambiguitad = acciun negada (fail-closed), sco en tut ils auters loghens da AI-OS.

Questiuans avertas: condiziuns per sboccar per applicaziun; interactiun da las stadas da bloccaziun cun la porta da verificaziun e cun il mod degradau.

## 9. Bloccaziun da las plazas da lavur

Sche l’UI ha plazas da lavur (contexts da lavur persistents), plazas da lavur spezialas pon vegnir bloccadas — individualmain u da pliras ensemen. La regula è strictamain aditiva: ella n’invalida nagina autra regula da AI-OS u Chat-first UI (porta da verificaziun, pass-through da la layar da vals, porta d’egress, semantica fail-closed tuts restan en vigur; in plazza da lavur bloccada n’è betg in plazza exempida).

Semantica:

- **Scop primari: protecziun da midificaziun.** In plazza da lavur bloccada refusa midificaziun; la sia stad è registrada en in magatzin da artifacts da AI-OS ligads cun hash, perquai ch’in bloc è in cuncgelaziun verificabla, nagin in’promessa.
- **Scop secundari: access exclusiv.** In plazza da lavur bloccada po significar „in operatur a in temp“, tuts duos significats restan, la protecziun da midificaziun è il scop primari.
- **L’ereditad flussa mo en il bass:** bloccar in’applicaziun blocca tuts plazas da lavur en ella; bloccar in plazza da lavur n’inbloca betg l’applicaziun (proposta da default, refutabla).
- Bloccaziun/sboccaziun vegn fatga per default en chat (secun principi 1); in control grafico è construiu mo sche chat nagin è en stadi da cumprir.
- In cummanda da chat per bloccar u sboccar è inas proposiziun sco tuts autras e passa la porta da verificaziun da AI-OS.
- Ambiguitad = acciun negada (fail-closed), sco en tut ils auters loghens da AI-OS.
- Blocs ligan a artifacts, nagin a pixels. In element visual è in renderiziun, nagin in sustanza: quai che po vegnir blocau è tut quai che ha identitad e verificabilitad — in artifact en il magatzin da artifacts ligads cun hash. In utent che di „blocca quai“ en chat è traduciu da l’UI a l’artifact che vegn renderiu dadattamein; il besogn è cuvrà per bloccaziun da plazza da lavur/artifact, e nagina nova regula per bloccaziun da elements visuals è agiunta (secun la burocrazia da l’aggiunta). Configuraziun da l’UI che l’utent vuls preservar è similmaing registrada sco in artifact e entra en il medem magatzin. Il chrome da l’interfatscha (butunas, panels, layout) è implementaziun, nagin standard (principi 6), e n’è mai in object da bloccaziun da la spezialisaziun.

Questiuans avertas: granularitad da bloccaziun en under la plazza da lavur; condiziuns per sboccar per plazza da lavur; interactiun da las stadas da bloccaziun da plazza da lavur cun la porta da verificaziun e cun il mod degradau.

## Relaziun cun AI-OS

Chat-first UI è in project separat, sviluppau en la medema architèctura e las medemas regulas sco [AI-OS](https://github.com/nikiminchev/AI-OS), ma independent: inas spezialisaziun uberta, implementaziuns concurrentas, exit semper ubert. Nagin element en quest document n’invalida nagina regula da AI-OS.