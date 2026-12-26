# Prinzipn — Chat-first UI

Sprakhn: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25. Detsember 2026. A publikatsye kandidat; yede prinsip trug zayn hekherkunft un iz ofn tsu onofhengeniker widerlegung.

## 1. **Chat-first, nit UI-first**

Ven di AI ken es gebn in a chat, iz kayn andere UI nishtu gefinen. Di primere interfeys iz konversatsye; a grafisher UI vert geboyt nor far vos der chat ken nisht handlen. Sukses khek: ven in a yor der houpteyntritt ken zayn bafshribn in eyn natirlek shprakh-zats, hot der prinsip iberlebt.

## 2. Ein bafel, eyn oyfgab

Der nuzter kumt mit a bafel; di UI antsvert durkh a bafel → resultn → vahl flus, nisht kayn katalog fun ale. Nisht kay tsaygn "just in case" opsyes.

## 3. Progresiver oftoyung

Di einfakste veg iz di default un zikhbar; ale andere ofnen zikh nor af behefe. Fortshritlekhe funktsyes fangen nit on di reyze.

## 4. Shkhtn, nisht eyntsikayt

- Nuzter-shkht: eynfakhe vahl.
- Integrizer-shkht: API un konfigratsye.
- Implementir-shkht: spekhtsifikatsye.

## 5. Byurokratye fun tsufil

A nay feytur muz pasn dem tst "ken der nuzter es entdekn on trening?" Feytures vos derlangn trening kumen nisht in di houptekht.

## 6. UX iz implementatsye, nisht standard

Vi ARM: di spekhtsifikatsye bafalt vos der nuzter muz kenen makhn; konkurrirende implementatsyes entsheydn vi es zol oyszen. Konkurents iz di natirlek zeyung far gute UX. Oystsht iz imer ofn.

## 7. Univerzaln tsugenglekhkayt (mit UII)

Gefirt tsuzamen mit [UII](https://github.com/nikiminchev/universal-interaction-interoperability): onofhengenik fun betriyber-shtemen, grafisher umgebungen, aparaten, zintlekhe faylkayt, fizikale ort un komunikatsye-protokolen. Univerzalitet fun di bafaln, nisht fun di eksplitsiter farprovung.

## 8. Applikatsye-fiksirn

Applikatsyes kenen zayn geshpert un ofgeshpert. Di reyl iz strikt aditiv: zi hebt kayn andere reyl fun AI-OS oder Chat-first UI of (verifikatsye-tor, viertlekh shikht, egress-tor, fail-closed semantik blaybn in kraf; a geshpert aplikatsye iz nisht kayn freysteler). Di semantik:

- Fiksirn/ofshpertn gefint zikh in chat fun di bafaln (per prinsip 1); a grafisher kontrolyer vert geboyt nor ven der chat ken nisht handlen.
- A chat-befel tsu fiksirn oder ofshpertn iz a farshlog vi yeder andere un pasirt di AI-OS verifikatsye-tor.
- Ambivalents = handlung farbotn (fail-closed), vi in ale AI-OS.

Ofne shayles: per-app ofshpert-bedingungen; interaksye fun fiksir-tsustand mit der verifikatsye-tor un mit degradirter mode.

## 9. Arbets-plats-fiksirn

Ven di UI hot arbets-platsn (permanent oyfgab-kontekstn), kenen zey zayn geshpert — eynzel oder mekhts. Di reyl iz strikt aditiv: zi hebt kayn andere reyl fun AI-OS oder Chat-first UI of (verifikatsye-tor, viertlekh shikht, egress-tor, fail-closed semantik blaybn in kraf; a geshpert arbets-plats iz nisht kayn freysteler).

Di semantik:

- **Primere tsvek: shuts fun shan.** A geshpert arbets-plats farshtelt shanungen; zayn tsustand vert geshnapshot in di AI-OS hash-gekettn artevaktn-tspeyker, azoy az a fiksir iz a verifitsirn frier, nisht kayn versht.
- **Sekundere tsvek: ekskluziver tsugang.** A geshpert arbets-plats ken oykh heysn eyn operater tsayt; beydn heyntungen blaybn, shuts fun shan iz di primere.
- **Yerushah flist nor arop:** fiksirn fun an aplikatsye fiksirt ale arbets-platsn in ir; fiksirn fun an arbets-plats fiksirt nisht di aplikatsye (far shpatsn default, widerleglekh).
- Fiksirn/ofshpertn gefint zikh in chat fun di bafaln (per prinsip 1); a grafisher kontrolyer vert geboyt nor ven der chat ken nisht handlen.
- A chat-befel tsu fiksirn oder ofshpertn iz a farshlog vi yeder andere un pasirt di AI-OS verifikatsye-tor.
- Ambivalents = handlung farbotn (fail-closed), vi in ale AI-OS.
- Fiksirn bindn zikh tsu artevaktn, nisht tsu pixels. A visueler element iz a rendering, nisht kayn substants: vos ken zayn geshpert iz alts vos hot identitet un verifitsirn — an artevaktn in di hash-gekettn tspeyker. A nuzter zogn "fiksir dos" in chat vert fun di UI iberzetst tsu dem artevaktn vos iz dertsayt hinter im; der bafel iz gedeckt durkh arbets-plats/artevaktn-fiksirn, un kayn aparte visueler-element-fiksirn-reyl vert nisht tsugafikt (per di byurokratye fun tsufil). UI-konfiguratsye vos der nuzter vil behaltsn vert oykh geshnapshot vi an artevaktn un kumen in di zelbe tspeyker. Interface chrome (buttons, panelen, layout) iz implementatsye, nisht standard (prinsip 6), un iz nisht kayn fiksir-tsil fun der spekhtsifikatsye.

Ofne shayles: fiksir-granularitet unter der arbets-plats; ofshpert-bedingungen per arbets-plats; interaksye fun arbets-plats-fiksir-tsustand mit der verifikatsye-tor un mit degradirter mode.

## Tsuzamenhang mit AI-OS

Chat-first UI iz a aparte projekt, tsugeshtelt unter der zelber arkhitektur un reyln vi [AI-OS](https://github.com/nikiminchev/AI-OS), ober onofhengenik: eyn ofn spekhtsifikatsye, konkurrirende implementatsyes, oystsht imer ofn. Nisht kayn ding in dem dokument iberraykht kayn AI-OS-reyl.