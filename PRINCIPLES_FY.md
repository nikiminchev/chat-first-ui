# Beginsel — Chat-first UI

Talen: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Ferzje 0.2.0 — 25 desimber 2026. In publikoade kandidaat; elk beginsel hieûnder hat syn oersprong en is oan it ynlûn oanbyldich.

## 1. **Chat-first, net UI-first**

As de AI it yn in chat leverje kin, is der gjin oare UI nedich. De primêre ynterfaas is it gesprek; in grafyske UI wurdt allene boud foar wat chat net hantearje kin. Sukseskecheck: as yn in jier de haad yntrêde yn in natuerlike taal yn in sin beskreaun wurde kin, hat it beginsel it overleefd.

## 2. Ien skerm, ien task

De brûker komt mei in nedich; de UI antwurdt troch in flow fan nedich → resultaten → keuze, net in katalogus fan alles. Noait "just in case" opsjes toane.

## 3. Progressieve openbaring

De simpelste wei is standert en sichtber; alles oare opent allene op eask. Geavancearre funksjonaliteit begjint de reis net.

## 4. Lagen, net uniformiteit

- Brûkerslag: simpele keuze.
- Integratorslag: API en konfiguraasje.
- Implementeerslag: spesifikaasje.

## 5. Burokrasy fan tafoeging

In nije funksje moat de test "kin de brûker it sonder opleiding opfine?" pasje. Funksjes dy’t opleiding nedich hawwe, komme net op it haadskerm.

## 6. UX is implementaasje, net standert

Lyk as ARM: de spesifikaasje definiearret wat de brûker meast hawwe moatte kin; konkurrerende implementaasjes beslútte hoe’t it derút sjogt. Konkurrinsje is de natuerlike seleksje foar goede UX. Utgong is altyd oan.

## 7. Universele beskikberheid (mei UII)

Mei [UII](https://github.com/nikiminchev/universal-interaction-interoperability): onafhanklik fan bestjoerssystemen, grafyske omjouwingen, apparaten, sinnelike abilities, fysike lokatie en kommunikaasjeprotokollen. Universeel by standert, net troch eksplisite foarnimming.

## 8. Applikaasje-beslyting

Applikaasjes kinne beslet en losmakke wurde. De regel is strikt additief: it kân gjin oare regel fan AI-OS of Chat-first UI ofhâld (ferifikaasjegate, weardelaag passthrough, egress gate, fail-closed semantyk blieve yn kracht; in beslet applikaasje is gjin vrijgestelde).

Semantyk:

- Beslyting/losmakking happens yn chat by standert (nei beginsel 1); in grafyske kontrole wurdt allene boud as chat it net hantearje kin.
- In chatkommando om te besletten of los te meitsjen is in foarstel lykas elk oar en passt de AI-OS ferifikaasjegate.
- Twivel = aksje weigere (fail-closed), lykas elts yn AI-OS.

Oanwêzjende fragen: per-app losmakkingstoannen; ynteraksje fan besletten staten mei de ferifikaasjegate en mei degradearre modus.

## 9. Wurkpleats-beslyting

As de UI wurkpleatsen hat (persistente taskkonteksten), kinne spesifike wurkpleatsen beslet wurde — ynidividueel of meardere tegelyk. De regel is strikt additief: it kân gjin oare regel fan AI-OS of Chat-first UI ofhâld (ferifikaasjegate, weardelaag passthrough, egress gate, fail-closed semantyk blieve yn kracht; in beslet wurkpleats is gjin vrijgestelde).

Semantyk:

- **Primêre doel: beskerming tsjin feroaring.** In beslet wurkpleats weigert feroaring; syn state wurdt yn in AI-OS hash-ketting kunststik opslage, dus in beslyting is in verifieerber fries, net in belofte.
- **Sekundêre doel: eksklúzive beskikberheid.** In beslet wurkpleats kin ek beteken dat der allene ien operator tegelyk kin wêze; beide betekenings hâlde steat, beskerming tsjin feroaring is de primêre.
- **Oererving giet allene nei beneden:** in applikaasje besletten lockt alle wurkpleatsen dêr yn; in wurkpleats besletten lockt de applikaasje net (foarstel standert, tegenspraaklik).
- Beslyting/losmakking happens yn chat by standert (nei beginsel 1); in grafyske kontrole wurdt allene boud as chat it net hantearje kin.
- In chatkommando om te besletten of los te meitsjen is in foarstel lykas elk oar en passt de AI-OS ferifikaasjegate.
- Twivel = aksje weigere (fail-closed), lykas elts yn AI-OS.
- Besluten bindt oan kunststikken, net oan pixels. In sichtber element is in rendering, net in substansje: wat beslet wurde kin is alles mei identiteit en verifiearberheid — in kunststik yn de hash-ketting opslag. In brûker dy’t yn chat sizt „beslet dit“ wurdt troch de UI oerset nei de kunststik dy’t op dit moment werjûn is; de nedich is dekkend mei wurkpleats/kunststik-beslyting, en gjin aparte regel foar sichtber-elements-beslyting wurdt tafoege (nei de burokrasy fan tafoeging). UI konfiguraasje dy’t de brûker bewarje wol, wurdt lykas oan opslage as kunststik en komt yn de selde opslag. Interface chrome (knoppen, panelen, layout) is implementaasje, net standert (beginsel 6), en is noait in beslet doel fan de spesifikaasje.

Oanwêzjende fragen: beslet granulariteit onder de wurkpleats; losmakkingstoannen per wurkpleats; ynteraksje fan wurkpleats-besletten staten mei de ferifikaasjegate en mei degradearre modus.

## Relasje mei AI-OS

Chat-first UI is in apart projekt, ûntwikkeld onder de selde arhitektuer en regels as [AI-OS](https://github.com/nikiminchev/AI-OS), mar onafhanklik: ien oan it ynlûn spesifikaasje, konkurrerende implementaasjes, útgong altyd oan. Nettsjin yn dit dokumint oerride it gjin AI-OS regel.