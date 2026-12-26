# Zásady — Chat-first UI

Jazyky: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Verzia 0.2.0 — 25. decembra 2026. Kandidát na publikáciu; každá zásada nižšie nesie svoj pôvod a je otvorená nezávislému vyvráteniu.

## 1. Chat na prvom mieste, nie UI

Ak to dokáže AI dodať v konverzácii, žiadne iné rozhranie nie je potrebné. Primárnym rozhraním je konverzácia; grafické rozhranie sa stavia len na to, so čím si konverzácia neporadí. Test prežitia: ak sa o rok hlavný vstup dá opísať jednou vetou v prirodzenom jazyku, zásada prežila.

## 2. Jedna obrazovka, jedna úloha

Používateľ prichádza s potrebou; UI odpovedá tokom potreba → výsledky → voľba, nie katalógom všetkého. Nikdy nezobrazuj voľby „pre istotu".

## 3. Postupné odhaľovanie

Najjednoduchšia cesta je predvolená a viditeľná; všetko ostatné sa otvára len na požiadanie. Pokročilá funkcionalita nikdy nezačína cestu.

## 4. Vrstvy, nie uniformita

- Vrstva používateľa: jednoduchá voľba.
- Vrstva integrátora: API a konfigurácia.
- Vrstva implementátora: špecifikácia.

## 5. Byrokracia pridávania

Nová funkcia musí prejsť testom „objaví ju používateľ bez školenia?" Funkcie vyžadujúce školenie nevstupujú na hlavnú obrazovku.

## 6. UX je implementácia, nie štandard

Ako ARM: špecifikácia definuje, čo musí používateľ vedieť robiť; konkurencujúce implementácie rozhodujú, ako to vyzerá. Konkurencia je prirodzený výber pre dobré UX. Východisko je vždy otvorené.

## 7. Univerzálna prístupnosť (s UII)

Nesené spolu s [UII](https://github.com/nikiminchev/universal-interaction-interoperability): nezávislosť od operačných systémov, grafických prostredí, zariadení, zmyslových schopností, fyzického miesta a komunikačných protokolov. Univerzálnosť predvolene, nie výslovným ustanovením.

## 8. Zamykanie aplikácií

Aplikácie možno zamknúť a odomknúť. Zásada je prísne aditívna: neruší žiadne iné pravidlo AI-OS ani Chat-first UI (verifikačná brána, priechod vrstvou hodnôt, výstupná brána a sémantika fail-closed zostávajú v platnosti; zamknutá aplikácia nie je vyňatá aplikácia).

Sémantika:

- Zamykanie/odomykanie prebieha predvolene v konverzácii (zásada 1); grafický ovládací prvok sa stavia len vtedy, keď si s tým konverzácia neporadí.
- Príkaz v konverzácii na zamknutie alebo odomknutie je návrh ako každý iný a prechádza verifikačnou bránou AI-OS.
- Dvojznačnosť = akcia zamietnutá (fail-closed), ako všade v AI-OS.

Otvorené otázky: podmienky odomknutia podľa aplikácie; interakcia stavov zámku s verifikačnou bránou a s degradovaným režimom.

## 9. Zamykanie pracovných miest

Ak má UI pracovné miesta (perzistentné kontexty úloh), možno zamknúť konkrétne pracovné miesta — jednotlivo alebo viac naraz. Zásada je prísne aditívna: neruší žiadne iné pravidlo AI-OS ani Chat-first UI (verifikačná brána, priechod vrstvou hodnôt, výstupná brána a sémantika fail-closed zostávajú v platnosti; zamknuté pracovné miesto nie je vyňaté pracovné miesto).

Sémantika:

- **Primárny účel: ochrana pred zmenou.** Zamknuté pracovné miesto odmieta úpravy; jeho stav sa ukladá ako snímka do hash-reťazového úložiska artefaktov AI-OS, takže zámok je overiteľné zmrazenie, nie sľub.
- **Sekundárny účel: výhradný prístup.** Zamknuté pracovné miesto môže tiež znamenať jedného operátora naraz; oba významy platia, ochrana pred zmenou je tá hlavná.
- **Dedenie tečie len smerom nadol:** zamknutie aplikácie zamkne všetky jej pracovné miesta; zamknutie pracovného miesta nezamyká aplikáciu (navrhnutá predvolená sémantika, vyvratiteľná).
- Zamykanie/odomykanie prebieha predvolene v konverzácii (zásada 1); grafický ovládací prvok sa stavia len vtedy, keď si s tým konverzácia neporadí.
- Príkaz v konverzácii je návrh ako každý iný a prechádza verifikačnou bránou AI-OS.
- Dvojznačnosť = akcia zamietnutá (fail-closed), ako všade v AI-OS.
- Zámky sa viažu na artefakty, nie na pixely. Vizuálny prvok je vykreslenie, nie substancia: zamknúť možno len to, čo má identitu a overiteľnosť — artefakt v hash-reťazovom úložisku. „Zamkni toto" v konverzácii UI preloží na artefakt práve vykreslený za ním; potreba je pokrytá zamykaním pracovného miesta/artefaktu a nepridáva sa samostatné pravidlo pre vizuálne prvky (per byrokracia pridávania). Konfigurácia UI, ktorú chce používateľ zachovať, sa tiež ukladá ako artefakt a vchádza do toho istého úložiska. Rozhranie (tlačidlá, panely, rozloženie) je implementácia, nie štandard (zásada 6) a nikdy nie je cieľom zámku v špecifikácii.

Otvorené otázky: granularita zámku pod pracovným miestom; podmienky odomknutia podľa miesta; interakcia stavov zámku s verifikačnou bránou a s degradovaným režimom.

## Vzťah k AI-OS

Chat-first UI je samostatný projekt, vyvíjaný pod rovnakou architektúrou a pravidlami ako [AI-OS](https://github.com/nikiminchev/AI-OS), ale nezávisle: jedna otvorená špecifikácia, konkurencujúce implementácie, východisko vždy otvorené. Nič v tomto dokumente neruší žiadne pravidlo AI-OS.
