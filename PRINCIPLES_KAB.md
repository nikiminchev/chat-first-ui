# Principles — Chat-first UI

Tamsaɣliwin: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Lqem 0.2.0 — 25 Duǧember 2026. Aḍris yettwasewjed i usuffeɣ; yal amenzay i d-iteddun yesɛa aɣbalu-ines, yerna yezmer yal yiwen, s timmad-is, ad d-yawi adellel i t-id-ineggiren.

## 1. Chat-first, not UI-first

Ma yezmer AI ad d-yefk ayen i ilaqen deg udiwenni, ulac lḥaǧa n UI-nniḍen. Adiwenni d agrudem agejdan; agrudem udlif yettwabna kan i wayen ur yezmir ara udiwenni ad t-yexdem. Asenqed n unerni: ma, seld useggas, yezmer umdan ad d-yeglem anekcum agejdan s yiwet n tefyirt deg tutlayt tagamant, amenzay mazal-it yettwaseqdac.

## 2. One screen, one task

Aseqdac yettas-d s yiwet n tewtilt; UI yettara-d s ubrid n wayen i ilaqen → igmaḍ → afran, mačči s tebdart n wayen akk yellan. Ur d-skan ara ifranen kan « ahat ad ilaqen ».

## 3. Progressive disclosure

Abrid afessas akk d win i d-yettbanen seg tazwara; ayen-nniḍen akk yettban-d kan mi ara t-id-yessuter useqdac. Timahilin n uswir unnig ur ttwasnakaden ara deg tazwara n ubrid.

## 4. Layers, not uniformity

- Aswir n useqdac: afran afessas.
- Aswir n umsemlal: API d twila.
- Aswir n win yettsebdaden: specification.

## 5. Bureaucracy of addition

Tamahilt tamaynut ilaq ad tɛeddi asenqed-agi: « Yezmer useqdac ad tt-yaf war asileɣ? » Timahilin yesran asileɣ ur ttwarennunt ara ɣer ugdil agejdan.

## 6. UX is implementation, not standard

Am ARM: specification tesbadu ayen ilaq ad yezmer useqdac ad t-yexdem; iberdan yemgaraden n implementation, yettemseḍfaren gar-asen, ttfernen amek ara d-yettban. Amseḍfer d afran agaman i UX yelhan. Abrid n tuffɣa yeldi yal ass.

## 7. Universal accessibility (with UII)

Yettnerni akked [UII](https://github.com/nikiminchev/universal-interaction-interoperability): timunent ɣef yinagrawen n wammud, tiwenaḍin tudlifin, ibenkan, tizemmar n yihulfan, adeg anda yella umdan d yiluɣma n teywalt. Tazmert n useqdec i medden akk seg tazwara, mačči kan mi ara tettwaheggi s wudem usrid.

## 8. Application locking

Isnasen zemren ad ttwaqeflen neɣ ad ttwalden. Alugen-agi yettmerni kan ɣer yilugan yellan: ur yettsefsex ara ula d yiwen n ulugen n AI-OS neɣ n Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics, akk mazal-iten ttwasnasen; asnas yettwaqeflen ur yettwakkas ara seg yilugan).

Anamek n ulugen:

- Aqfal d tulya ttmagaden deg udiwenni seg tazwara (ilmend n umenzay 1); asenqad udlif yettwabna kan ma ur yezmir ara udiwenni ad yexdem aya.
- Taladna deg udiwenni i uqfal neɣ i tulya d asumer am yisumar-nniḍen, tettɛedday seg verification gate n AI-OS.
- Ma ur iban ara unamek = tigawt tettwagi (fail-closed), am deg wayen-nniḍen akk n AI-OS.

Isteqsiyen yeldin: tiwtilin n tulya i yal asnas; assaɣ gar waddaden n uqfal, verification gate d degraded mode.

## 9. Workplace locking

Ma yesɛa UI idgan n umahil (imnaḍen n umahil i yettɣimin), izmer useqdac ad yeqfel kra n yidgan n umahil — yiwen neɣ aṭas deg yiwet n tikkelt. Alugen-agi yettmerni kan ɣer yilugan yellan: ur yettsefsex ara ula d yiwen n ulugen n AI-OS neɣ n Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics, akk mazal-iten ttwasnasen; adeg n umahil yettwaqeflen ur yettwakkas ara seg yilugan).

Anamek n ulugen:

- **Iswi agejdan: ammesten seg ubeddel.** Adeg n umahil yettwaqeflen yugi abeddel; addad-is yettwasekles deg umkan n usekles n artifacts n AI-OS, anda artifacts qqnen gar-asen s hash. Ihi, aqfal d aḥbas n ubeddel i izemren ad yettwasenqed, mačči d lemɛahda kan.
- **Iswi wis sin: anekcum i yiwen kan.** Adeg n umahil yettwaqeflen yezmer daɣen ad yesɛu anamek n useqdec sɣur yiwen n umdan deg yiwet n tallit; sin n yinumak llan, maca ammesten seg ubeddel d iswi agejdan.
- **Tukksa n wayla seg ufella ɣer wadda kan:** aqfal n usnas yeqfel akk idgan n umahil yellan daxel-is; aqfal n wadeg n umahil ur yeqqefal ara asnas (d asumer n waddad amezwaru, yezmer ad yettwagi s udellel).
- Aqfal d tulya ttmagaden deg udiwenni seg tazwara (ilmend n umenzay 1); asenqad udlif yettwabna kan ma ur yezmir ara udiwenni ad yexdem aya.
- Taladna deg udiwenni i uqfal neɣ i tulya d asumer am yisumar-nniḍen, tettɛedday seg verification gate n AI-OS.
- Ma ur iban ara unamek = tigawt tettwagi (fail-closed), am deg wayen-nniḍen akk n AI-OS.
- Aqfal yeqqen ɣer artifacts, mačči ɣer pixels. Aferdis udlif d askan n kra, mačči d kra-nni s timmad-is: ayen izemren ad yettwaqfel d ayen yesɛan tamagit yerna yezmer ad yettwasenqed — artifact deg umkan n usekles anda artifacts qqnen gar-asen s hash. Mi ara d-yini useqdac « qfel aya » deg udiwenni, UI yettara taladna-agi ɣer artifact i d-yettbanen deg lawan-nni; ayen i ilaqen i useqdac yettwaf s uqfal n wadeg n umahil neɣ n artifact, war timerna n ulugen iman-is i uqfal n yiferdisen udlifen (ilmend n ulugen n tmerna). Twila n UI i yebɣa useqdac ad yeḥrez tettwaseklas daɣen am artifact, tettwasekcam ɣer yiwen n umkan n usekles. Iferdisen n ugrudem (tiqeffalin, panels, aseggem n yiferdisen) d implementation, mačči d standard (amenzay 6); specification ur ten-tettara ara d iswiyen n uqfal.

Isteqsiyen yeldin: aswir n uqfal ddaw n wadeg n umahil; tiwtilin n tulya i yal adeg n umahil; assaɣ gar waddaden n uqfal n yidgan n umahil, verification gate d degraded mode.

## Relationship to AI-OS

Chat-first UI d asenfar iman-is, yettnerni ilmend n tɣessa d yilugan n [AI-OS](https://github.com/nikiminchev/AI-OS), maca d asenfar ilelli: yiwet n specification yeldin, iberdan yemgaraden n implementation yettemseḍfaren gar-asen, abrid n tuffɣa yeldi yal ass. Ulac ayen deg uḍris-agi i yettsefsexen kra n ulugen n AI-OS.
