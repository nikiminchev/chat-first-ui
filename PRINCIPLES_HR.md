# Načela — Chat-first UI

Jezici: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Inačica 0.2.0 — 25. prosinca 2026. Kandidat za objavu; svako načelo u nastavku nosi svoje podrijetlo i otvoreno je za nezavisnu pobudu.

## 1. Razgovor prvo, ne UI prvo

Ako IA to može isporučiti u razgovoru, nijedno drugo sučelje nije potrebno. Primarno sučelje jest razgovor; grafičko sučelje gradi se samo za ono što razgovor ne može obraditi. Test preživljavanja: ako se za godinu glavni ulaz može opisati jednom rečenicom na prirodnom jeziku, načelo je preživjelo.

## 2. Jedan ekran, jedan zadatak

Korisnik dolazi s potrebom; UI odgovara tokom potreba → rezultati → izbor, a ne katalogom svega. Nikad ne prikazuj opcije „za svaki slučaj".

## 3. Postupno otkrivanje

Najjednostavniji put je zadani i vidljiv; sve se ostalo otvara samo na zahtjev. Napredna funkcionalnost nikad ne započinje putovanje.

## 4. Slojevi, ne uniformnost

- Sloj korisnika: jednostavan izbor.
- Sloj integratora: API i konfiguracija.
- Sloj izvođača: specifikacija.

## 5. Birokracija dodavanja

Nova značajka mora proći test „otkriva li je korisnik bez obuke?" Značajke koje traže obuku ne ulaze na glavni ekran.

## 6. UX je implementacija, ne standard

Kao u ARM-u: specifikacija definira što korisnik mora moći; konkurentne implementacije odlučuju kako izgleda. Konkurencija je prirodna selekcija za dobar UX. Izlaz je uvijek otvoren.

## 7. Univerzalna pristupačnost (s UII)

Nošeno zajedno s [UII](https://github.com/nikiminchev/universal-interaction-interoperability): neovisnost o operativnim sustavima, grafičkim okruženjima, uređajima, osjetilnim sposobnostima, fizičkoj lokaciji i komunikacijskim protokolima. Univerzalnost po zadanome, a ne izričitom odredbom.

## 8. Zaključavanje aplikacija

Aplikacije se mogu zaključati i otključati. Pravilo je strogo aditivno: ne poništava nijedno drugo pravilo AI-OS-a ni Chat-first UI-ja (vrata provjere, prolaz sloja vrijednosti, izlazna vrata i semantika fail-closed ostaju na snazi; zaključana aplikacija nije izuzeta aplikacija).

Semantika:

- Zaključavanje/otključavanje događa se po zadanome u razgovoru (načelo 1); grafička kontrola gradi se samo ako je razgovor ne može obraditi.
- Naredba u razgovoru za zaključavanje ili otključavanje jest prijedlog kao i svaki drugi i prolazi vrata provjere AI-OS-a.
- Dvosmislenost = radnja odbijena (fail-closed), kao svugdje u AI-OS-u.

Otvorena pitanja: uvjeti otključavanja po aplikaciji; interakcija stanja zaključanosti s vratima provjere i s degradiranim načinom.

## 9. Zaključavanje radnih mjesta

Ako UI ima radna mjesta (trajni konteksti zadataka), određena se radna mjesta mogu zaključati — pojedinačno ili više odjednom. Pravilo je strogo aditivno: ne poništava nijedno drugo pravilo AI-OS-a ni Chat-first UI-ja (vrata provjere, prolaz sloja vrijednosti, izlazna vrata i semantika fail-closed ostaju na snazi; zaključano radno mjesto nije izuzeto radno mjesto).

Semantika:

- **Primarna svrha: zaštita od promjene.** Zaključano radno mjesto odbija izmjene; njegovo se stanje snima u spremište artefakata s hash-lancem AI-OS-a, pa je zaključavanje provjerljivo zamrzavanje, ne obećanje.
- **Sekundarna svrha: isključiv pristup.** Zaključano radno mjesto može značiti i jednog operatera odjednom; oba značenja vrijede, zaštita od promjene je primarna.
- **Nasljeđivanje teče samo prema dolje:** zaključavanje aplikacije zaključava sva njezina radna mjesta; zaključavanje radnog mjesta ne zaključava aplikaciju (predložena zadana semantika, pobudljiva).
- Zaključavanje/otključavanje događa se po zadanome u razgovoru (načelo 1); grafička kontrola gradi se samo ako je razgovor ne može obraditi.
- Naredba u razgovoru jest prijedlog kao i svaki drugi i prolazi vrata provjere AI-OS-a.
- Dvosmislenost = radnja odbijena (fail-closed), kao svugdje u AI-OS-u.
- Brave se vežu uz artefakte, ne uz piksele. Vizualni element jest prikaz, ne supstancija: zaključati se može samo ono što ima identitet i provjerljivost — artefakt u spremištu s hash-lancem. „Zaključaj ovo" u razgovoru UI prevodi na artefakt trenutno prikazan iza njega; potreba je pokrivena zaključavanjem radnog mjesta/artefakta i ne dodaje se posebno pravilo za vizualne elemente (per birokracija dodavanja). Konfiguracija UI-ja koju korisnik želi sačuvati također se snima kao artefakt i ulazi u isto spremište. Chrome sučelja (gumbi, paneli, raspored) jest implementacija, ne standard (načelo 6) i nikad nije cilj zaključavanja u specifikaciji.

Otvorena pitanja: granularnost zaključavanja ispod radnog mjesta; uvjeti otključavanja po mjestu; interakcija stanja zaključanosti s vratima provjere i s degradiranim načinom.

## Odnos prema AI-OS-u

Chat-first UI jest samostalan projekt, razvijan pod istom arhitekturom i pravilima kao [AI-OS](https://github.com/nikiminchev/AI-OS), ali neovisno: jedna otvorena specifikacija, konkurentne implementacije, izlaz uvijek otvoren. Ništa u ovom dokumentu ne poništava nijedno pravilo AI-OS-a.
