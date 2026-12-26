# Chat-first UI — v0.1.0

25 grudnia 2026 | Zestaw dokumentów założycielskich | © Unia Europejska (2026)

**Chat-first UI** to projekt interfejsu użytkownika systemu [AI-OS](https://github.com/nikiminchev/AI-OS) — odrębny projekt, rozwijany w tej samej architekturze i zasadach, ale niezależnie: jedna otwarta specyfikacja, konkurujące implementacje (zasada ARM), w tym niezależne implementacje interfejsu.

Jego zasadą przewodnią jest **„Chat-first, not UI-first"**: jeśli AI może to dostarczyć w rozmowie, żaden inny interfejs nie jest potrzebny. Podstawowym interfejsem jest rozmowa; interfejs graficzny powstaje tylko do tego, czego rozmowa nie obsłuży.

Ten pakiet jest kandydatem do publikacji, nie certyfikowaną implementacją.

Języki: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Zasady

Zobacz [zasady](PRINCIPLES.md). Krótko:

- **Chat-first, not UI-first.** Rozmowa jest podstawowym interfejsem.
- **Jeden ekran, jedno zadanie.** Potrzeba → wyniki → wybór, nie katalog wszystkiego.
- **Stopniowe odsłanianie.** Najprostsza ścieżka jest domyślna i widoczna; wszystko inne otwiera się na życzenie.
- **Warstwy, nie jednolitość.** Warstwa użytkownika, warstwa integratora, warstwa implementatora.
- **Biurokracja dodawania.** Nowa funkcja musi być odkrywalna bez szkolenia.
- **UX to implementacja, nie standard.** Specyfikacja określa, co użytkownik musi móc zrobić; implementacje konkurują wyglądem.
- **Powszechna dostępność.** Wraz z [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — niezależność od systemu operacyjnego, środowiska graficznego, urządzeń, zdolności zmysłowych, lokalizacji i protokołów.
- **Blokowanie aplikacji.** Aplikacje można blokować i odblokowywać; zasada jest ściśle addytywna i nie uchyala żadnej innej zasady. Domyślnie dzieje się to w rozmowie i przechodzi bramkę weryfikacyjną AI-OS jak każda propozycja.

## Powiązane projekty

- [AI-OS](https://github.com/nikiminchev/AI-OS) — system operacyjny AI, dla którego ten projekt zapewnia interfejs.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — powiązany niezależny projekt o uniwersalnej, dostępnej, bezpiecznej i odpornej na błędy interakcji.

## Autorstwo

Autor i inicjator projektu: Nikolay Marinov Minchev.
Rozwinięte z pomocą Vibe (Mistral AI, GLM). Zobacz [AUTHORS.md](AUTHORS.md).

## Licencje i prawa

Dokumentacja: CC BY-SA 4.0. Poświęcone Unii Europejskiej — © Unia Europejska (2026), wymagane wskazanie autora. Zobacz [LICENSE.md](LICENSE.md).

**Jeśli nie ja, to kto? Jeśli nie dziś, to kiedy?**
