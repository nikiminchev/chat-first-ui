# Načela — Chat-first UI

Jezici: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Verzija 0.2.0 — 25. decembar 2026. Kandidat za objavljivanje; svako načelo u nastavku ima svoje porijeklo i otvoreno je za nezavisnu opovrgavanje.

## 1. **Razgovor-prvo, a ne UI-prvo**

Ako AI može da to uradi u razgovoru, nije potreban drugi UI. Primarni interfejs je konverzacija; grafički UI se gradi samo za ono što razgovor ne može da obradi. Kriterijum uspjeha: ako za godinu dana glavni ulaz može da se opiše jednom rečenicom na prirodnom jeziku, načelo je preživjelo.

## 2. Jedan ekran, jedan zadatak

Korisnik dolazi sa potrebom; UI odgovara kroz tok potreba → rezultati → izbor, a ne kroz katalog svega. Nikada ne prikazuj opcije „za svaki slučaj“.

## 3. Postepeno otkrivanje

Najjednostavniji put je podrazumijevan i vidljiv; sve ostalo se otvara samo na zahtjev. Napredne funkcionalnosti nikada ne započinju putanju.

## 4. Slojevi, a ne uniformnost

- Korisnički sloj: jednostavan izbor.
- Sloj integratora: API i konfiguracija.
- Sloj implementatora: specifikacija.

## 5. Birokratija dodavanja

Nova funkcionalnost mora proći test „da li korisnik otkrije bez obuke?“. Funkcionalnosti koje zahtijevaju obuku ne ulaze na glavni ekran.

## 6. UX je implementacija, a ne standard

Kao i ARM: specifikacija definiše šta korisnik mora da može da uradi; konkurentne implementacije odlučuju kako će to izgledati. Konkurencija je prirodna selekcija za dobar UX. Izlaz je uvijek otvoren.

## 7. Univerzalna pristupačnost (uz UII)

Nosimo zajedno sa [UII](https://github.com/nikiminchev/universal-interaction-interoperability): nezavisnost od operativnih sistema, grafičkih okruženja, uređaja, senzornih sposobnosti, fizičke lokacije i komunikacionih protokola. Univerzalnost po defaultu, umjesto eksplicitnog obezbjeđenja.

## 8. Zaključavanje aplikacija

Aplikacije se mogu zaključati i otključati. Pravilo je strogo aditivno: ne ukida nijedno drugo pravilo AI-OS-a ili Chat-first UI (verifikaciona kapija, prolaženje kroz sloj vrijednosti, izlazna kapija, semantika fail-closed ostaju na snazi; zaključana aplikacija nije izuzeta).

Semantika:

- Zaključavanje/otključavanje se po defaultu odvija u razgovoru (prema načelu 1); grafička kontrola se gradi samo ako razgovor ne može da obradi.
- Komanda u razgovoru za zaključavanje ili otključavanje je prijedlog kao i svaki drugi i prolazi kroz verifikacionu kapiju AI-OS-a.
- Dvosmislenost = akcija odbijena (fail-closed), kao i svuda u AI-OS-u.

Otvorena pitanja: uslovi za otključavanje po aplikaciji; interakcija stanja zaključavanja sa verifikacionom kapijom i sa degradiranim režimom.

## 9. Zaključavanje radnih mjesta

Ako UI ima radna mjesta (perzistentni konteksti zadataka), specifična radna mjesta se mogu zaključati — pojedinačno ili više njih istovremeno. Pravilo je strogo aditivno: ne ukida nijedno drugo pravilo AI-OS-a ili Chat-first UI (verifikaciona kapija, prolaženje kroz sloj vrijednosti, izlazna kapija, semantika fail-closed ostaju na snazi; zaključano radno mjesto nije izuzeto).

Semantika:

- **Primarna svrha: zaštita od promjena.** Zaključano radno mjesto odbija izmjene; njegovo stanje se snima u AI-OS-ov hash-lančani sistem za artefakte, pa je zaključavanje verifikabilno zamrzavanje, a ne obećanje.
- **Sekundarna svrha: ekskluzivan pristup.** Zaključano radno mjesto može također značiti i jednog operatera u isto vrijeme; oba značenja su validna, a zaštita od promjena je primarna.
- **Nasljeđivanje teče samo naniže:** zaključavanje aplikacije zaključava sva radna mjesta unutar nje; zaključavanje radnog mjesta ne zaključava aplikaciju (predloženi default, opovrgljivo).
- Zaključavanje/otključavanje se po defaultu odvija u razgovoru (prema načelu 1); grafička kontrola se gradi samo ako razgovor ne može da obradi.
- Komanda u razgovoru za zaključavanje ili otključavanje je prijedlog kao i svaki drugi i prolazi kroz verifikacionu kapiju AI-OS-a.
- Dvosmislenost = akcija odbijena (fail-closed), kao i svuda u AI-OS-u.
- Zaključavanja se vezuju za artefakte, a ne za piksele. Vizuelni element je rendering, a ne supstanca: ono što se može zaključati je sve što ima identitet i verifikabilnost — artefakt u hash-lančanom sistemu. Kada korisnik u razgovoru kaže „zaključaj ovo“, UI to prevodi u artefakt koji je trenutno renderovan iza toga; potreba je pokrivena zaključavanjem radnog mjesta/artefakta, i nema zasebnog pravila za zaključavanje vizuelnih elemenata (prema birokratiji dodavanja). Konfiguracija UI-a koju korisnik želi da sačuva se također snima kao artefakt i ulazi u isti sistem. Interfejs hroma (dugmad, paneli, raspored) je implementacija, a ne standard (načelo 6), i nikada nije meta zaključavanja specifikacije.

Otvorena pitanja: granularnost zaključavanja ispod nivoa radnog mjesta; uslovi za otključavanje po radnom mjestu; interakcija stanja zaključavanja radnog mjesta sa verifikacionom kapijom i sa degradiranim režimom.

## Odnos prema AI-OS-u

Chat-first UI je zaseban projekat, razvijen pod istom arhitekturom i pravilima kao i [AI-OS](https://github.com/nikiminchev/AI-OS), ali nezavisan: jedna otvorena specifikacija, konkurentne implementacije, izlaz uvijek otvoren. Ništa u ovom dokumentu ne override-uje nijedno pravilo AI-OS-a.