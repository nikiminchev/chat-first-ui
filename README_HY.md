# Chat-first UI — v0.1.0

25 դեկտեմբերի, 2026 | Հիմնադիր փաստաթղթերի հավաքածու | © Եվրոպական միություն (2026)

**Chat-first UI**-ն [AI-OS](https://github.com/nikiminchev/AI-OS)-ի օգտագործողի ինտերֆեյսի նախագիծն է — առանձին նախագիծ, զարգացված նույն ճարտարապետությամբ և կանոններով, բայց անկախ՝ մեկ բաց հստակեցում, մրցակցող իրականացումներ (ARM սկզբունք), ներառյալ անկախ ինտերֆեյսի իրականացումները։

Նրա ուղղորդող սկզբունքն է **նախ զրույցը, ոչ թե նախ ինտերֆեյսը**. եթե ԿԻ-ն կարող է այն մատուցել զրույցում, այլ ինտերֆեյս պետք չէ։ Հիմնական ինտերֆեյսը խոսակցությունն է; գրաֆիկական ինտերֆեյս կառուցվում է միայն այն բանի համար, ինչի հետ զրույցը չի կարողանում գործ ունենալ։

Լեզուներ: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Այս փաթեթը հրապարակման թեկնածու է, ոչ թե հավաստագրված իրականացում։

## Սկզբունքներ

Տես [սկզբունքները](PRINCIPLES_HY.md). Հակիրճ՝

- **Նախ զրույցը, ոչ թե նախ ինտերֆեյսը.** Խոսակցությունը հիմնական ինտերֆեյսն է։
- **Մեկ էկրան, մեկ խնդիր.** Կարիք → արդյունքներ → ընտրություն, ոչ թե ամեն ինչի կատալոգ։
- **Աստիճանական բացահայտում.** Ամենապարզ ուղին լռելյայն է և տեսանելի. մնացած ամեն ինչ բացվում է ըստ պահանջի։
- **Շերտեր, ոչ թե միատեսակություն.** Օգտագործողի շերտ, ինտեգրատորի շերտ, իրականացնողի շերտ։
- **Ավելացման բյուրոկրատիա.** Յուրաքանչյուր նոր հնարավորություն պետք է հայտնաբերվի առանց ուսուցման։
- **UX-ը իրականացում է, ոչ թե ստանդարտ.** Հստակեցումը սահմանում է, թե ինչ պետք է կարողանա օգտագործողը; իրականացումները մրցում են տեսքով։
- **Համընդհանուր մատչելիություն.** Կրվում է [UII](https://github.com/nikiminchev/universal-interaction-interoperability)-ի հետ միասին՝ անկախություն ՕՀ-ից, գրաֆիկական միջավայրից, սարքերից, զգայական կարողություններից, տեղադրման վայրից և արձանագրություններից։
- **Հավելվածների արգելափակում.** Հավելվածները կարելի է արգելափակել և ապաարգելափակել; կանոնը խիստ հավելողական է և ոչ մի այլ կանոն չեղարկում։ Լռելյայն դեպքում դա կատարվում է զրույցում և, ինչպես ցանկացած այլ առաջարկ, անցնում է AI-OS-ի ստուգման դարպասով։

## Կապված նախագծեր

- [AI-OS](https://github.com/nikiminchev/AI-OS) — ԿԻ օպերացիոն համակարգը, որի համար այս նախագիծն ինտերֆեյս է ապահովում։
- [UII — Համընդհանուր փոխգործունակ փոխհարաբերություն](https://github.com/nikiminchev/universal-interaction-interoperability) — հարակից, անկախ նախագիծ՝ համընդհանուր, մատչելի, անվտանգ, սխալադիմացկուն փոխհարաբերության վերաբերյալ։

## Հեղինակություն

Հեղինակ և նախաձեռնող՝ Նիկոլայ Մարինով Մինչև։
Զարգացվել է Vibe-ի (Mistral AI, GLM) օգնությամբ։ Տես [AUTHORS.md](AUTHORS.md).

## Լիցենզավորում և իրավունքներ

Փաստաթղթեր՝ CC BY-SA 4.0. Նվիրված է Եվրոպական միությանը — © Եվրոպական միություն (2026), հեղինակի նշումը պարտադիր է։ Տես [LICENSE.md](LICENSE.md).

Փոփոխությունների պատմություն՝ [CHANGELOG.md](CHANGELOG.md).

Արգելափակում (խիստ հավելողական). հավելվածներ, աշխատանքային տարածքներ — հիմնական նպատակը փոփոխությունից պաշտպանությունն է (ստուգելի սառեցում hash-շղթայում); կողպեքները կապվում են արտեֆակտների, ոչ թե պիքսելների հետ։ Տես սկզբունքները՝ [PRINCIPLES_HY.md](PRINCIPLES_HY.md).

**Եթե ոչ ես՝ ո՞վ։ Եթե ոչ այսօր՝ ե՞րբ։**
