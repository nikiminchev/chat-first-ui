# Zasady — Chat-first UI

Języki: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Wersja 0.2.0 — 25 grudnia 2026. Kandydat do publikacji; każda z poniższych zasad niesie swoje pochodzenie i jest otwarta na niezależny sceptycyzm.

## 1. Najpierw czat, nie UI

Jeśli AI może to dostarczyć w rozmowie, żadny inny interfejs nie jest potrzebny. Podstawowym interfejsem jest rozmowa; interfejs graficzny powstaje tylko dla tego, z czym czat sobie nie poradzi. Test przetrwania: jeśli za rok główne wejście da się opisać jednym zdaniem w języku naturalnym, zasada przetrwała.

## 2. Jeden ekran, jedno zadanie

Użytkownik przychodzi z potrzebą; UI odpowiada przepływem potrzeba → wyniki → wybór, a nie katalogiem wszystkiego. Nigdy nie pokazuj opcji „na wszelki wypadek".

## 3. Stopniowe ujawnianie

Najprostsza ścieżka jest domyślna i widoczna; wszystko inne otwiera się tylko na żądanie. Zaawansowana funkcjonalność nigdy nie rozpoczyna podróży.

## 4. Warstwy, nie jednolitość

- Warstwa użytkownika: prosty wybór.
- Warstwa integratora: API i konfiguracja.
- Warstwa realizatora: specyfikacja.

## 5. Biurokracja dodawania

Nowa funkcja musi przejść test „czy użytkownik odkryje ją bez szkolenia?" Funkcje wymagające szkolenia nie wchodzą na główny ekran.

## 6. UX to implementacja, nie standard

Jak w ARM: specyfikacja definiuje, co użytkownik musi móc zrobić; konkurujące implementacje decydują, jak to wygląda. Konkurencja jest doorem naturalnym dla dobrego UX. Wyjście zawsze otwarte.

## 7. Uniwersalna dostępność (z UII)

Noszone razem z [UII](https://github.com/nikiminchev/universal-interaction-interoperability): niezależność od systemów operacyjnych, środowisk graficznych, urządzeń, zdolności zmysłowych, fizycznej lokalizacji i protokołów komunikacyjnych. Uniwersalność domyślnie, a nie przez wyraźne postanowienie.

## 8. Blokowanie aplikacji

Aplikacje mogą być blokowane i odblokowywane. Zasada jest ściśle addytywna: nie anuluje żadnej innej zasady AI-OS ani Chat-first UI (bramka weryfikacji, przejście warstwy wartości, bramka wyjściowa i semantyka fail-closed pozostają w mocy; zablokowana aplikacja nie jest aplikacją zwolnioną).

Semantyka:

- Blokowanie/odblokowywanie odbywa się domyślnie w rozmowie (zasada 1); kontrolka graficzna powstaje tylko wtedy, gdy czat sobie nie poradzi.
- Komenda w rozmowie jest propozycją jak każda inna i przechodzi bramkę weryfikacji AI-OS.
- Niejednoznaczność = działanie odrzucone (fail-closed), jak wszędzie w AI-OS.

Otwarte pytania: warunki odblokowania per aplikacja; interakcja stanów blokady z bramką weryfikacji i trybem zdegradowanym.

## 9. Blokowanie miejsc pracy

Jeśli UI ma miejsca pracy (trwałe konteksty zadań), konkretne miejsca pracy mogą być blokowane — pojedynczo lub kilka naraz. Zasada jest ściśle addytywna: nie anuluje żadnej innej zasady AI-OS ani Chat-first UI (bramka weryfikacji, przejście warstwy wartości, bramka wyjściowa i semantyka fail-closed pozostają w mocy; zablokowane miejsce pracy nie jest miejscem zwolnionym).

Semantyka:

- **Cel główny: ochrona przed zmianą.** Zablokowane miejsce pracy odmawia modyfikacji; jego stan jest utrwalany w łańcuchu hash magazynu artefaktów AI-OS, więc blokada to weryfikowalne zamrożenie, nie obietnica.
- **Cel drugorzędny: dostęp wyłączny.** Zablokowane miejsce może też oznaczać jednego operatora naraz; oba znaczenia obowiązują, ochrona przed zmianą jest głównym.
- **Dziedziczenie płynie tylko w dół:** zablokowanie aplikacji blokuje wszystkie jej miejsca pracy; zablokowanie miejsca pracy nie blokuje aplikacji (proponowana semantyka domyślna, podważalna).
- Blokowanie/odblokowywanie odbywa się domyślnie w rozmowie (zasada 1); kontrolka graficzna powstaje tylko wtedy, gdy czat sobie nie poradzi.
- Komenda w rozmowie jest propozycją jak każda inna i przechodzi bramkę weryfikacji AI-OS.
- Niejednoznaczność = działanie odrzucone (fail-closed), jak wszędzie w AI-OS.
- Blokady wiążą się z artefaktami, nie z pikselami. Element wizualny to render, nie substancja: blokować można tylko to, co ma tożsamość i weryfikowalność — artefakt w magazynie z łańcuchem hash. „Zablokuj to" w rozmowie UI tłumaczy na artefakt aktualnie wyrenderowany za nim; potrzeba jest pokryta przez blokowanie miejsca pracy/artefaktu i nie dodaje się osobnej zasady dla elementów wizualnych (per biurokracja dodawania). Konfiguracja UI, którą użytkownik chce zachować, również jest utrwalana jako artefakt i trafia do tego samego magazynu. Chrom interfejsu (przyciski, panele, układ) to implementacja, nie standard (zasada 6) i nigdy nie jest celem blokady w specyfikacji.

Otwarte pytania: granularność blokady poniżej miejsca pracy; warunki odblokowania per miejsce; interakcja stanów blokady z bramką weryfikacji i trybem zdegradowanym.

## Relacja do AI-OS

Chat-first UI to odrębny projekt, rozwijany pod tą samą architekturą i zasadami co [AI-OS](https://github.com/nikiminchev/AI-OS), ale niezależnie: jedna otwarta specyfikacja, konkurujące implementacje, wyjście zawsze otwarte. Nic w tym dokumencie nie uchyla żadnej zasady AI-OS.
