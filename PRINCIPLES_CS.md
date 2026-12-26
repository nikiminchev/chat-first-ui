# Principy — Chat-first UI

Jazyky: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Verze 0.2.0 — 25. prosince 2026. Kandidát k publikaci; každé zásada níže nese svůj původ a je otevřená nezávislému vyvrácení.

## 1. Chat na prvním místě, ne UI

Pokud to AI dokáže dodat v konverzaci, žádné jiné rozhraní není potřeba. Primárním rozhraním je konverzace; grafické rozhraní se staví jen pro to, se čím si konverzace neporadí. Test přežití: pokud lze za rok hlavní vstup popsat jednou větou v přirozeném jazyce, zásada přežila.

## 2. Jedna obrazovka, jeden úkol

Uživatel přichází s potřebou; UI odpovídá tokem potřeba → výsledky → volba, ne katalogem všeho. Nikdy neukazuj volby „pro jistotu".

## 3. Postupné odhalování

Nejjednodušší cesta je výchozí a viditelná; všechno ostatní se otevírá jen na vyžádání. Pokročilá funkcionalita nikdy nezačíná cestu.

## 4. Vrstvy, ne uniformita

- Vrstva uživatele: jednoduchá volba.
- Vrstva integrátora: API a konfigurace.
- Vrstva implementátora: specifikace.

## 5. Byrokracie přidávání

Nová funkce musí projít testem „objeví ji uživatel bez školení?" Funkce vyžadující školení nevstupují na hlavní obrazovku.

## 6. UX je implementace, ne standard

Jako ARM: specifikace definuje, co musí uživatel moci; konkurenční implementace rozhodují, jak to vypadá. Konkurence je přirozený výběr pro dobré UX. Východisko je vždy otevřené.

## 7. Univerzální přístupnost (s UII)

Nesen společně s [UII](https://github.com/nikiminchev/universal-interaction-interoperability): nezávislost na operačních systémech, grafických prostředích, zařízeních, smyslových schopnostech, fyzickém místě a komunikačních protokolech. Univerzalita ve výchozím stavu, nikoli výslovným ustanovením.

## 8. Zamykání aplikací

Aplikace lze zamknout a odemknout. Zásada je přísně aditivní: neruší žádné jiné pravidlo AI-OS ani Chat-first UI (verifikační brána, průchod vrstvou hodnot, výstupní brána a sémantika fail-closed zůstávají v platnosti; zamčená aplikace není vyjmutá aplikace).

Sémantika:

- Zamykání/odemykání probíhá ve výchozím stavu v konverzaci (zásada 1); grafický ovládací prvek se staví jen tehdy, když si s tím konverzace neporadí.
- Příkaz v konverzaci k zamknutí nebo odemknutí je návrh jako každý jiný a prochází verifikační bránou AI-OS.
- Dvojznačnost = akce zamítnuta (fail-closed), jako všude v AI-OS.

Otevřené otázky: podmínky odemčení podle aplikace; interakce stavů zámku s verifikační bránou a s degradovaným režimem.

## 9. Zamykání pracovních míst

Pokud má UI pracovní místa (perzistentní kontexty úloh), lze zamknout konkrétní pracovní místa — jednotlivě nebo více najednou. Zásada je přísně aditivní: neruší žádné jiné pravidlo AI-OS ani Chat-first UI (verifikační brána, průchod vrstvou hodnot, výstupní brána a sémantika fail-closed zůstávají v platnosti; zamčené pracovní místo není vyjmuté pracovní místo).

Sémantika:

- **Primární účel: ochrana před změnou.** Zamčené pracovní místo odmítá úpravy; jeho stav se ukládá jako snímek do hash-řetězeného úložiště artefaktů AI-OS, takže zámek je ověřitelné zmrazení, ne slib.
- **Sekundární účel: výhradní přístup.** Zamčené pracovní místo může také znamenat jednoho operátora najednou; oba významy platí, ochrana před změnou je ta hlavní.
- **Dědičnost teče jen směrem dolů:** zamčení aplikace zamkne všechna její pracovní místa; zamčení pracovního místa nezamyká aplikaci (navržená výchozí sémantika, vyvratitelná).
- Zamykání/odemykání probíhá ve výchozím stavu v konverzaci (zásada 1); grafický ovládací prvek se staví jen tehdy, když si s tím konverzace neporadí.
- Příkaz v konverzaci je návrh jako každý jiný a prochází verifikační bránou AI-OS.
- Dvojznačnost = akce zamítnuta (fail-closed), jako všude v AI-OS.
- Zámky se váží na artefakty, ne na pixely. Vizuální prvek je vykreslení, ne substance: zamknout lze jen to, co má identitu a ověřitelnost — artefakt v hash-řetězeném úložišti. „Zamkni toto" v konverzaci UI přeloží na artefakt právě vykreslený za ním; potřeba je pokryta zamykáním pracovního místa/artefaktu a nepřidává se samostatné pravidlo pro vizuální prvky (per byrokracie přidávání). Konfigurace UI, kterou chce uživatel zachovat, se také ukládá jako artefakt a vchází do téhož úložiště. Rozhraní (tlačítka, panely, rozložení) je implementace, ne standard (zásada 6) a nikdy není cílem zámku ve specifikaci.

Otevřené otázky: granularita zámku pod pracovním místem; podmínky odemčení podle místa; interakce stavů zámku s verifikační bránou a s degradovaným režimem.

## Vztah k AI-OS

Chat-first UI je samostatný projekt, vyvíjený pod stejnou architekturou a pravidly jako [AI-OS](https://github.com/nikiminchev/AI-OS), ale nezávisle: jedna otevřená specifikace, konkurenční implementace, východisko vždy otevřené. Nic v tomto dokumentu neruší žádné pravidlo AI-OS.
