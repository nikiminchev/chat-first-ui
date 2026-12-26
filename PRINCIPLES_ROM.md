# Principles — Chat-first UI

Chibenca: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versija 0.2.0 — 25 Dekembri 2026. Kandidat pŏl publikim; hər princip andel pesa originăle, thaj avena opre za refutimă independenta.

## 1. **Chat-first, not UI-first**

Sar o AI de lăsavăpăl and-o chat, nai aver UI zhanes. O primar interface si le xabenă; o grafikano UI si băxtălo ando kado kado kado kado kado kado kado kado kado kado kado kado

## 2. Ekran ek, task ek

O uzer avena and-o nevo; o UI phenel trajo nevo → rezultă → choce, nai ando katalogo sar sako xoxav. Na phenel "just in case" opcijă.

## 3. Disclosure progresiva

O sarinutno pătro si default thaj dikhel; sako xoxav avena opre ando mangimata. O funkcionalitetă and-o sarinutno pătro nai startăl o journey.

## 4. Layers, na uniformitetă

- Layer o uzer: choce sarinutno.
- Layer o integrator: API thaj konfigurimata.
- Layer o implementer: specification.

## 5. Bureaucracy and-o plus

Ek nova featura trăbăl te pasăl o test "o uzer te zhanel pesa bezexă?" Featură and-o bezexă nai avena and-o ekran primar.

## 6. UX si implementimata, na standardă

Sar ARM: o specification phenel so o uzer trăbăl te zhanel te kerdă; konkurenca implementăcijă decida sar dikhel. Konkurenca si selekcija naturală pŏl UX. Ekzit si sarinutno opre.

## 7. Accessibility universale (thaj UII)

Kerdă ando sa o [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independence and-o operating systems, graphical environments, devices, sensory abilities, fizikală location thaj protocols. Universalitetă ando default, na ando provision explicită.

## 8. Lockimata pŏl aplikăcijă

Aplikăcijă trăbăl te jivdă thaj te anjivdă. O rule si strict aditivă: nai kăndel aver rule pŏl AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics si sarinutno; ek aplikăcijă lockăto nai ek aplikăcijă exemptă).

Semantika:

- Lockimata/anlockimata avena ando chat ando default (per principle 1); ek grafikano control si băxtălo ando kado kado kado kado kado kado kado kado kado kado kado kado
- Ek komanda ando chat te lockăs or te anlockăs si ek propusă sar aver thaj pasăl o AI-OS verification gate.
- Ambiguity = action denied (fail-closed), sar sar ando sa AI-OS.

Open questions: per-app unlock conditions; interaction of lock states with the verification gate and with degraded mode.

## 9. Lockimata pŏl workplace

Sar o UI si workplaces (persistent task contexts), ek workplace specifică trăbăl te jivdă — ek opre, ek opre opre. O rule si strict aditivă: nai kăndel aver rule pŏl AI-OS or Chat-first UI (verification gate, values layer pass-through, egress gate, fail-closed semantics si sarinutno; ek workplace lockăto nai ek workplace exemptă).

Semantika:

- **Purpos primar: protection and-o change.** Ek workplace lockăto nai modifikăto; so state si snapshottă ando AI-OS hash-chained artifact store, so ek lock si ek verifikăto freeze, nai ek prome.
- **Purpos sekundar: ekskluzivă access.** Ek workplace lockăto si te phenel ek operator ando sam moment; duj meanings si sarinutno, protection and-o change si purpos primar.
- **Inheritance si avena ando downward only:** lockimata ek aplikăcijă lockăs sako workplace ando sa; lockimata ek workplace nai lockăs ek aplikăcijă (proposed default, refutable).
- Lockimata/anlockimata avena ando chat ando default (per principle 1); ek grafikano control si băxtălo ando kado kado kado kado kado kado kado kado kado kado kado kado
- Ek komanda ando chat te lockăs or te anlockăs si ek propusă sar aver thaj pasăl o AI-OS verification gate.
- Ambiguity = action denied (fail-closed), sar sar ando sa AI-OS.
- Lockă ando artifacts, na ando pixels. Ek vizual element si ek rendering, nai substanca: so trăbăl te jivă si sako kado kado kado kado kado kado kado kado kado kado kado kado
- Ek uzer phenel "lock this" ando chat si traduisă ando UI te kerdăl ek artifact ando kado kado kado kado kado kado kado kado kado kado kado kado
- UI configuration o uzer zhanel te kerdăs preserved si snapshottă sar ek artifact thaj avena ando sa store. Interface chrome (buttons, panels, layout) si implementimata, na standardă (principle 6), thaj nai zhanel te jivă ando lockimata pŏl specification.

Open questions: lock granularity below the workplace; unlock conditions per workplace; interaction of workplace lock states with the verification gate and with degraded mode.

## Relationship pŏl AI-OS

Chat-first UI si ek projekt independent, kerdă ando sa architecture thaj rules sar [AI-OS](https://github.com/nikiminchev/AI-OS), but independent: ek specification opre, konkurenca implementăcijă, exit sarinutno opre. Na kado dokument nai override aver rule pŏl AI-OS.