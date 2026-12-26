# Ilugan — Chat-first UI

Tutlayin: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 December 2026. Tagrumma yettwasumer i usuffeɣ; yal alugen deg wadda yesɛa aẓar-is yerna yeldi i refutation tilelli.

## 1. Chat-first, mačči UI-first

Ma yezmer AI ad ixdem ay-a deg chat, ur nesḥaǧ ara UI nniḍen. Interface agejdan d adiwenni; UI n ugdil yettwabna kan i wayen ur yezmir ara chat ad yessefrak. Asenqed: ma deg useggwas unekcum agejdan yezmer ad yettwaglem s yiwet n tefyirt n tutlayt tabeḥrant, alugen-a yezga.

## 2. Yiwen n ugdil, yiwen n umahil

Useqdac ad yakkwed s wayen i t-yesḥaǧen; UI ajebb s ubrid: ayen i tesḥaǧeḍ → igmaḍ → afran, mačči s tabdart n yal taɣawsa. Ur seknu ara yara options n "just in case".

## 3. Progressive disclosure

Abrid afessas d amenzaw d ibanen; ayen-nniḍen yeldi kan s usuter. Timahilt tamqqrant (advanced functionality) ur tettabbir ara abrid.

## 4. Tissiwin, mačči yiwen n wudem i kulci

- Tissi n useqdac: afran afessas.
- Tissi n integrator: API akked configuration.
- Tissi n implementer: specification.

## 5. Ilugan n tmerna

Tiwuri tamaynut ilaq ad t-teddu deg usenqed: "ad iẓer useqdac tigawt-a war aselmed?" Timahilt i yesran aselmed ur tettili ara deg ugdil agejdan.

## 6. UX d implementation, mačči d standard amatu

Am ARM: specification tettbadu ayen ilaq ad yezmir useqdac ad yexdem; implementations i yettemyizwaren qquaden amek ara d-yettban. Timzizelt d natural selection i UX igerrzen. Abrid n tuffɣa yeldi dayem.

## 7. Tuffart i medden akk (s UII)

Tettwasnerna akked [UII](https://github.com/nikiminchev/universal-interaction-interoperability): tilelli seg operating systems, seg graphical environments, seg yibenkan, seg tizemmar n yiḥulfan, seg umḍiq awernan akked yiprutukulen n teywalt. Tuffart i medden akk s wudem amenzaw, mačči d ayen yettwammlen (explicit provision).

## 8. Asekkeṛ n yisnasen

Isnasen zemren ad ttusekkṛen neɣ ad ttulden. Alugen-a yettmerni kan (strictly additive): ur yesfasay ara alugen-nniḍen n AI-OS neɣ n Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics qquaden; asnas usekkṛen ur yelli d ayen yeffɣen seg yilugan).

Semantics:

- Asekkeṛ neɣ tildt yettili-d deg chat s wudem amenzaw (s alugen 1); UI n ugdil yettwabna kan ma ur yezmir ara chat ad yessefrak.
- Talɣa (command) n chat i usekkeṛ neɣ tildt d asumer am yal-nniḍen, tettɛedda deg verification gate n AI-OS.
- Ambiguity = tigawt tettwagi (fail-closed), am deg yal amkan n AI-OS.

Open questions: tifawin n tildt i yal asnas; amek ttarraw iddaden n usekkeṛ akked verification gate akked degraded mode.

## 9. Asekkeṛ n imukan n umahil

Ma UI ɣur-s imukan n umahil (workplaces: persistent task contexts), imukan-nni zemren ad ttusekkṛen — yal wa s yiman-is neɣ aṭas i tikelt. Alugen-a yettmerni kan (strictly additive): ur yesfasay ara alugen-nniḍen n AI-OS neɣ n Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics qquaden; amakan n umahil usekkṛen ur yelli d ayen yeffɣen seg yilugan).

Semantics:

- **Iswi amezwaru: aḥraz seg ubeddel.** Amakan n umahil usekkṛen ur yessefrak ara abeddel; addad-is yettwasekles deg AI-OS hash-chained artifact store; s wakka asekkeṛ d asemdu (freeze) izemren ad yettwasenqed, mačči d lɛahd.
- **Iswi wis sin: anekcum amuḥi (exclusive access).** Amakan n umahil usekkṛen yezmer daɣen ad yini d yiwet n tewwuri (one operator at a time); snat tivsiyin qqiment, aḥraz seg ubeddel d nettat i d amezwaru.
- **Arraya (inheritance) teddu d akessar kan:** asekkeṛ n asnas isekkeṛ imukan n umahil akk deg-s; asekkeṛ n umakan n umahil ur isekkeṛ ara asnas (amenzaw yettwasumer, yeldi i refutation).
- Asekkeṛ neɣ tildt yettili-d deg chat s wudem amenzaw (s alugen 1); UI n ugdil yettwabna kan ma ur yezmir ara chat ad yessefrak.
- Talɣa (command) n chat i usekkeṛ neɣ tildt d asumer am yal-nniḍen, tettɛedda deg verification gate n AI-OS.
- Ambiguity = tigawt tettwagi (fail-closed), am deg yal amkan n AI-OS.
- Locks qqnen ɣer artifacts, mačči ɣer pixels. Ungal deg ugdil d rendering, mačči d tawezzit: ayen izemren ad yettusekkeṛ d yal taɣawsa yesɛan tamagit (identity) akked uzewi (verifiability) — artifact deg hash-chained store. Useqdac i yennan deg chat "sekkeṛ ay-a", UI s-tsuɣent arlal ɣer artifact i d-yettwalin deffir-s; tasḥaɣt-a tettwafa deg usekkeṛ n imukan n umahil akked artifacts, ur nemmira ara alugen nniḍen i usekkeṛ n ungalen udligen (s ilugan n tmerna). Configuration n UI i tebɣiḍ ad tḥerzeḍ daɣen tettwasekles d artifact teddu deg store-nni. Chrome n interface (buttons, panels, layout) d implementation, mačči d standard (alugen 6), yerna ur yettili ara d asedfi (target) n usekkeṛ deg specification.

Open questions: aya (granularity) n usekkeṛ seddaw umakan n umahil; tifawin n tildt i yal amakan n umahil; amek ttarraw iddaden n usekkeṛ n imukan n umahil akked verification gate akked degraded mode.

## Assaɣ ɣer AI-OS

Chat-first UI d asenfar iman-is, yettwasnefnu s tɣessa akked yilugan n [AI-OS](https://github.com/nikiminchev/AI-OS), maca d ilelli: yiwen n specification yeldin, implementations i yettemyizwaren, abrid n tuffɣa yeldi dayem. Ula d kra deg wemdl-a ur yettbeybil ara alugen n AI-OS.
