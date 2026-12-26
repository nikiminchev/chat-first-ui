# Printzipioak — Chat-first UI

Hizkuntzak: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

2026ko abenduaren 25eko 0.2.0 bertsioa. Argitalpen hautagai bat; azpiko printzipio bakoitzak jatorria darama eta independenteki errefusatzeko irekita dago.

## 1. **Txat-lehen, ez UI-lehen**

AIak txataren bidez eman dezakeen guztia, ez dago beste UIrik beharrik. Interfaze nagusia elkarrizketa da; interfaze grafikoa txatek ezin duena kudeatzeko soilik eraikitzen da. Arrakasta-neurria: urte batean sarrerarik nagusiena hizkuntza naturalaren esaldi bakar batean deskribatu daitekeenean, printzipioa iraun duela.

## 2. Ezkar bat, zeregin bat

Erabiltzailea behar batekin heltzen da; UIak behar → emaitzak → aukera fluxuaren bidez erantzuten du, ez "just in case" aukera guztien katalogo bat. Inoiz ez erakutsi "just in case" aukera.

## 3. Disko-progresiboa

Bide sinpleena lehenetsia eta ikusgai dago; guztia eskaeraren arabera irekitzen da. Funtzionalitate aurreratuak ez du inoiz bidea hasten.

## 4. Geruzak, uniformetasunaren ordez

- Erabiltzaile geruza: aukera sinplea.
- Integratzaile geruza: API eta konfigurazioa.
- Inplementatzaile geruza: espezifikazioa.

## 5. Gehikuntzaren burokrazia

Funtsezko galdera: "Erabiltzaileak prestakuntza barik aurkitu dezake?" Prestakuntza behar duten ezaugarriak ez dira pantaila nagusian sartzen.

## 6. UXa inplementazioa da, estandarra ez

ARM bezala: espezifikazioak zehazten du erabiltzaileak zer egin behar duen; inplementazioek lehiatzen dute nola itxuratu. Lehiaketa da UX onaren hautaketa naturala. Irteera beti dago irekita.

## 7. Unibertsaltasun irisgarria (UIIrekin batera)

[UII](https://github.com/nikiminchev/universal-interaction-interoperability)rekin batera eramana: eragile-sistemen, ingurune grafikoen, gailuen, gaitasun sentsorialen, kokapen fisikoaren eta protokoloen independentzia. Unibertsaltasuna lehenetsia, espreski hornitzeko baino.

## 8. Aplikazioen blokeoa

Aplikazioak blokeatu eta desblokeatu daitezke. Araua gehikuntza hutsa da: ez du AI-OS edo Chat-first UIren beste araurik ezeztatzen (berrespena, balioen geruza, irteera, fail-closed semantika guztiak indarrean dira; aplikazio blokeatu batek ez du inolaz ere esemptzio estatusik).

Semantika:

- Blokeatu/desblokeatu txataren bidez gertatzen da lehenetsita (1. printzipioaren arabera); interfaze grafikoa soilik eraikitzen da txatek ezin duenean kudeatu.
- Blokeatzeko edo desblokeatzeko komandoa proposamen bat da beste edozein bezala eta AI-OSen berrespena pasatzen du.
- Anbiguotasuna = ekintza ukatu (fail-closed), AI-OSen beste edozein tokitan bezala.

Galderei irekita: aplikazio bakoitzeko desblokeatzeko baldintzak; blokeo-egoeren arteko elkarrekintza berrespenarekin eta degradatutako moduarekin.

## 9. Lanpostuen blokeoa

UIak lanpostuak baditu (egoera iraunkorreko testuinguruak), lanpostu zehatzak blokeatu daitezke — banaka edo batzuk batera. Araua gehikuntza hutsa da: ez du AI-OS edo Chat-first UIren beste araurik ezeztatzen (berrespena, balioen geruza, irteera, fail-closed semantika guztiak indarrean dira; lanpostu blokeatu batek ez du inolaz ere esemptzio estatusik).

Semantika:

- **Helburu nagusia: aldaketetatik babestea.** Lanpostu blokeatu batek aldaketak ukatzen ditu; egoera AI-OSen hash-kateatutako objektu-storean argazkitan hartzen da, beraz blokeoa izoztze verifikagarri bat da, promes bat baino.
- **Helburu sekundarioa: sarbide esklusiboa.** Lanpostu blokeatu batek erabiltzaile bakarra adieraz dezake aldi berean; bi esanahiak onartzen dira, aldaketetatik babestea da nagusia.
- **Oinordetza beherantz soilik doa:** aplikazio bat blokeatzean barruko lanpostu guztiak blokeatzen dira; lanpostu bat blokeatzean aplikazioa ez da blokeatzen (proposatutako lehenetsia, errefusagarria).
- Blokeatu/desblokeatu txataren bidez gertatzen da lehenetsita (1. printzipioaren arabera); interfaze grafikoa soilik eraikitzen da txatek ezin duenean kudeatu.
- Blokeatzeko edo desblokeatzeko komandoa proposamen bat da beste edozein bezala eta AI-OSen berrespena pasatzen du.
- Anbiguotasuna = ekintza ukatu (fail-closed), AI-OSen beste edozein tokitan bezala.
- Blokeoak objektuetara lotzen dira, pixeletara ez. Elementu bisuala errendatzea da, substantzia ez: blokeatu daitekeena identitatea eta verifikagarritasuna dituena da — hash-kateatutako objektu-storean objektu bat. Erabiltzaile batek txatetik "blokeatu hau" esaten duenean, UIak objektuaren arabera itzultzen du; beharrak lanpostu/objektu blokeoaren bidez estaltzen da eta ez dago elementu bisualen blokeoaren arau berezirik (gehikuntzaren burokraziaren arabera). Erabiltzaileak gorde nahi duen interfazearen konfigurazioa ere objektu gisa argazkitan hartzen da eta store berdinean sartzen da. Interfazearen chromea (botoiak, paneak, layout-a) inplementazioa da, estandarra ez (6. printzipioa), eta inoiz ez da espezifikazioaren blokeo-helburua.

Galderei irekita: lanpostuaren azpimailak; lanpostu bakoitzeko desblokeatzeko baldintzak; lanpostu blokeo-egoeren arteko elkarrekintza berrespena eta degradatutako moduarekin.