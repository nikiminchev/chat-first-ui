# Načela — Chat-first UI

Jeziki: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Različica 0.2.0 — 25. december 2026. Kandidat za objavo; vsako načelo spodaj nosi svoj izvor in je odprto za neodvisno ovrženje.

## 1. Klepet najprej, ne UI najprej

Če lahko UI to izroči v pogovoru, ni potreben noben drug vmesnik. Primarni vmesnik je pogovor; grafični vmesnik se zgradi samo za to, česar pogovor ne more obravnavati. Preizkus preživetja: če se čez leto glavni vstop da opisati z enim stavkom v naravnem jeziku, je načelo preživelo.

## 2. En zaslon, ena naloga

Uporabnik pride s potrebo; UI odgovarja s tokom potreba → rezultati → izbira, ne s katalogom vsega. Nikoli ne kaži možnosti „za vsak primer".

## 3. Postopno razkrivanje

Najpreprostejša pot je privzeta in vidna; vse ostalo se odpre samo na zahtevo. Napredna funkcionalnost nikoli ne začne potovanja.

## 4. Plasti, ne enotnost

- Plast uporabnika: preprosta izbira.
- Plast integratorja: API in konfiguracija.
- Plast izvajalca: specifikacija.

## 5. Birokracija dodajanja

Nova funkcija mora opraviti preizkus „ali jo uporabnik odkrije brez usposabljanja?" Funkcije, ki zahtevajo usposabljanje, ne vstopijo na glavni zaslon.

## 6. UX je izvedba, ne standard

Kot ARM: specifikacija določa, kaj mora uporabnik zmogoti; tekmujoče izvedbe odločajo, kako izgleda. Tekmovanje je naravni izbor za dober UX. Izhod je vedno odprt.

## 7. Univerzalna dostopnost (z UII)

Nošeno skupaj z [UII](https://github.com/nikiminchev/universal-interaction-interoperability): neodvisnost od operacijskih sistemov, grafičnih okolij, naprav, čutnih zmožnosti, fizičnega kraja in komunikacijskih protokolov. Univerzalnost po privzetosti in ne z izrecno določbo.

## 8. Zaklepanje aplikacij

Aplikacije je mogoče zakleniti in odkleniti. Pravilo je strogo aditivno: ne prekliče nobenega drugega pravila AI-OS ali Chat-first UI (preveritvena vrata, prehod plasti vrednot, izhodna vrata in semantika fail-closed ostanejo v veljavi; zaklenjena aplikacija ni izvzeta aplikacija).

Semantika:

- Zaklepanje/odklepanje se privzeto dogaja v pogovoru (načelo 1); grafični kontrolnik se zgradi samo, če pogovor ne more obravnavati.
- Ukaz v pogovoru za zaklepanje ali odklepanje je predlog kot vsak drug in gre skozi preveritvena vrata AI-OS.
- Dvoumnost = dejanje zavrnjeno (fail-closed), kot povsod v AI-OS.

Odprta vprašanja: pogoji odklenitve po aplikaciji; interakcija stanj zaklepa s preveritvenimi vrati in z degradiranim načinom.

## 9. Zaklepanje delovnih mest

Če ima UI delovna mesta (vztrajne kontekste nalog), je mogoče zakleniti določena delovna mesta — posamično ali več hkrati. Pravilo je strogo aditivno: ne prekliče nobenega drugega pravila AI-OS ali Chat-first UI (preveritvena vrata, prehod plasti vrednot, izhodna vrata in semantika fail-closed ostanejo v veljavi; zaklenjeno delovno mesto ni izvzeto delovno mesto).

Semantika:

- **Primarni namen: zaščita pred spremembo.** Zaklenjeno delovno mesto zavrača spremembe; njegovo stanje se shrani kot posnetek v verižno (hash) shrambo artefaktov AI-OS, tako da je zaklep preverljivo zamrzovanje, ne obljuba.
- **Sekundarni namen: izključni dostop.** Zaklenjeno delovno mesto lahko pomeni tudi enega operaterja naenkrat; oba pomena veljata, zaščita pred spremembo je primarna.
- **Dedovanje teče samo navzdol:** zaklenitev aplikacije zaklene vsa njena delovna mesta; zaklenitev delovnega mesta ne zaklene aplikacije (predlagana privzeta semantika, ovržljiva).
- Zaklepanje/odklepanje se privzeto dogaja v pogovoru (načelo 1); grafični kontrolnik se zgradi samo, če pogovor ne more obravnavati.
- Ukaz v pogovoru je predlog kot vsak drug in gre skozi preveritvena vrata AI-OS.
- Dvoumnost = dejanje zavrnjeno (fail-closed), kot povsod v AI-OS.
- Zaklepi se vežejo na artefakte, ne na piksle. Vizualni element je izris, ne substanca: zakleniti je mogoče samo tisto, kar ima identiteto in preverljivost — artefakt v verižni (hash) shrambi. „Zakleni to" v pogovoru UI prevede na artefakt, ki je trenutno izrisan za njim; potreba je pokrita z zaklepanjem delovnega mesta/artefakta in ne dodaja se ločeno pravilo za vizualne elemente (per birokracija dodajanja). Konfiguracija UI, ki jo uporabnik želi ohraniti, se prav tako shrani kot artefakt in vstopi v isto shrambo. Okras vmesnika (gumbi, panoji, postavitev) je izvedba, ne standard (načelo 6) in ni nikoli cilj zaklepa v specifikaciji.

Odprta vprašanja: granularnost zaklepa pod delovnim mestom; pogoji odklenitve po mestu; interakcija stanj zaklepa s preveritvenimi vrati in z degradiranim načinom.

## Odnos do AI-OS

Chat-first UI je samostojen projekt, razvijan pod isto arhitekturo in pravili kot [AI-OS](https://github.com/nikiminchev/AI-OS), vendar neodvisno: ena odprta specifikacija, tekmujoče izvedbe, izhod vedno odprt. Nič v tem dokumentu ne prekliče nobenega pravila AI-OS.
