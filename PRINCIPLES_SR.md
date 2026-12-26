# Principi — Chat-first UI

Језици: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Verzija 0.2.0 — 25. decembar 2026. Kandidat za objavljivanje; svaki princip ispod sadrži svoje poreklo i otvoren je za nezavisnu opovrgavanje.

## 1. **Razgovor pre svega, ne UI pre svega**

Ako veštačka inteligencija može da pruži ono što je potrebno kroz razgovor, nije potreban drugi UI. Primarni interfejs je konverzacija; grafički UI se pravi samo za ono što razgovor ne može da obradi. Provera uspeha: ako se godinu dana kasnije glavni ulaz može opisati jednom rečenicom na prirodnom jeziku, princip je preživeo.

## 2. Jedan ekran, jedan zadatak

Korisnik dolazi sa potrebom; UI odgovara kroz tok potreba → rezultati → izbor, a ne kroz katalog svega što je moguće. Nikada ne prikazuj opcije „za svaki slučaj“.

## 3. Postepeno otkrivanje

Najjednostavniji put je podrazumevan i vidljiv; sve ostalo se otvara samo na zahtev. Napredne funkcionalnosti nikada ne započinju putanju.

## 4. Slojevi, ne uniformnost

- Korisnički sloj: jednostavan izbor.
- Sloj integratora: API i konfiguracija.
- Sloj implementatora: specifikacija.

## 5. Birokratija dodavanja

Nova funkcionalnost mora proći test: „Da li korisnik otkriva funkcionalnost bez obuke?“ Funkcije koje zahtevaju obuku ne ulaze na glavni ekran.

## 6. UX je implementacija, ne standard

Kao i ARM: specifikacija definiše šta korisnik mora da može da uradi; konkurentne implementacije odlučuju kako će to izgledati. Konkurencija je prirodna selekcija za dobar UX. Izlaz je uvek otvoren.

## 7. Univerzalna pristupačnost (uz UII)

Nosimo zajedno sa [UII](https://github.com/nikiminchev/universal-interaction-interoperability): nezavisnost od operativnih sistema, grafičkih okruženja, uređaja, senzornih sposobnosti, fizičke lokacije i protokola komunikacije. Univerzalnost po defaultu, umesto eksplicitnog obezbeđivanja.

## 8. Zaključavanje aplikacija

Aplikacije mogu biti zaključane i otključane. Pravilo je striktno aditivno: ne poništava nijedno drugo pravilo AI-OS-a ili Chat-first UI (verifikaciona kapija, prolaženje kroz sloj vrednosti, izlazna kapija, semantika fail-closed ostaju na snazi; zaključana aplikacija nije izuzeta).

Semantika:

- Zaključavanje/otključavanje se po defaultu odvija u razgovoru (prema principu 1); grafička kontrola se pravi samo ako razgovor ne može da obradi.
- Komanda u razgovoru za zaključavanje ili otključavanje je predlog kao i svaki drugi i prolazi kroz verifikacionu kapiju AI-OS-a.
- Neodređenost = akcija odbijena (fail-closed), kao i svuda u AI-OS-u.

Otvorena pitanja: uslovi za otključavanje po aplikaciji; interakcija stanja zaključavanja sa verifikacionom kapijom i sa degradiranim režimom.

## 9. Zaključavanje radnih mesta

Ako UI ima radna mesta (perzistentni konteksti zadataka), specifična radna mesta mogu biti zaključana — pojedinačno ili više njih istovremeno. Pravilo je striktno aditivno: ne poništava nijedno drugo pravilo AI-OS-a ili Chat-first UI (verifikaciona kapija, prolaženje kroz sloj vrednosti, izlazna kapija, semantika fail-closed ostaju na snazi; zaključano radno mesto nije izuzeto).

Semantika:

- **Primarna svrha: zaštita od promene.** Zaključano radno mesto odbija modifikaciju; njegovo stanje se snima u AI-OS-ov hash-lančani sistem za artefakte, pa je zaključavanje proverljivo zamrzavanje, a ne obećanje.
- **Sekundarna svrha: isključivi pristup.** Zaključano radno mesto takođe može značiti jedan operator u jednom trenutku; obe namene su važeće, zaštita od promene je primarna.
- **Nasleđivanje teče samo nadole:** zaključavanje aplikacije zaključava sva radna mesta unutar nje; zaključavanje radnog mesta ne zaključava aplikaciju (predložena podrazumevana vrednost, opovrgljiva).
- Zaključavanje/otključavanje se po defaultu odvija u razgovoru (prema principu 1); grafička kontrola se pravi samo ako razgovor ne može da obradi.
- Komanda u razgovoru za zaključavanje ili otključavanje je predlog kao i svaki drugi i prolazi kroz verifikacionu kapiju AI-OS-a.
- Neodređenost = akcija odbijena (fail-closed), kao i svuda u AI-OS-u.
- Zaključavanja se vezuju za artefakte, a ne za piksele. Vizuelni element je renderovanje, a ne supstanca: ono što se može zaključati je sve što ima identitet i proverljivost — artefakt u hash-lančanom sistemu za skladištenje. Korisnik koji u razgovoru kaže „zaključaj ovo“ prevodi ga UI u artefakt koji je trenutno renderovan iza njega; potreba je pokrivena zaključavanjem radnog mesta/artefakta, i nema potrebe za zasebnim pravilom o zaključavanju vizuelnih elemenata (prema birokratiji dodavanja). Konfiguracija UI-a koju korisnik želi da sačuva takođe se snima kao artefakt i ulazi u isti sistem za skladištenje. Interfejs hroma (dugmad, paneli, raspored) je implementacija, a ne standard (princip 6), i nikada nije meta zaključavanja specifikacije.

Otvorena pitanja: granularnost zaključavanja ispod nivoa radnog mesta; uslovi za otključavanje po radnom mestu; interakcija stanja zaključavanja radnog mesta sa verifikacionom kapijom i sa degradiranim režimom.

## Odnos prema AI-OS-u

Chat-first UI je zaseban projekat, razvijen pod istom arhitekturom i pravilima kao i [AI-OS](https://github.com/nikiminchev/AI-OS), ali nezavisan: jedna otvorena specifikacija, konkurentne implementacije, izlaz je uvek otvoren. Ništa u ovom dokumentu ne override-uje nijedno pravilo AI-OS-a.