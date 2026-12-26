# Chat-first UI — v0.1.0

25 Decemvriu 2026 | Document de fondare stabilit | © Uniunea Europeană (2026)

**Interfață Primară pe Chat** east proiectul de interfață utilizator al [AI-OS](https://github.com/nikiminchev/AI-OS) — un proiect separat, dezvoltat sub aceiași arhitectură și reguli, dar independent: o singură specificație deschisă, implementări concurente (principiul ARM), incluzând implementări independente de interfață.

Principiul său călăuzitor east **„Chat-first, not UI-first”**: dacă AI-ul poate livra asta în chat, nicio altă interfață nu east necesară. Interfața primară east conversația; o interfață grafică se construiește doar pentru ceea ce chat-ul nu poate gestiona.
Acest pachet east un candidat pentru publicare, nu o implementare certificată.

## Principii

Vezi [principii](PRINCIPLES.md). Pe scurt:

- **„Chat-first, not UI-first”.** Conversația east interfața primară.
- **Unu ecran, o sarcină.** Nevoie → rezultate → alegere, nu un catalog cu tot.
- **Dezvăluire progresivă.** Calea cea mai simplă east implicită și vizibilă; tot restul se deschide la cerere.
- **Straturi, nu uniformitate.** Strat utilizator, strat integrator, strat implementator.
- **Birocrație a adăugării.** O nouă funcționalitate trebuie să fie descoperibilă fără antrenament.
- **UX east implementare, nu standard.** Specificăția definește ce trebuie să poată face utilizatorul; implementările concurează pe cum arată.
- **Accesibilitate universală.** Purtat împreună cu [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independență față de sistemul de operare, mediu grafic, dispozitive, abilități senzoriale, locație și protocoale.
- **Blocare aplicații.** Aplicațiile pot fi blocate și deblocate; regula east strict adițională și nu anulează alte reguli. Implicit, asta se întâmplă în chat și trece poarta de verificare AI-OS ca orice altă propunere.

## Proiecte înrudite

- [AI-OS](https://github.com/nikiminchev/AI-OS) — sistemul de operare AI pentru care acest proiect furnizează interfața.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — proiect independent înrudit, despre interacțiune universală, accesibilă, securizată și tolerantă la erori.

## Autori

Autor și inițiator proiect: Nikolay Marinov Minchev.
Dezvoltat cu ajutorul Vibe (Mistral AI, GLM). Vezi [AUTHORS.md](AUTHORS.md).

## Licențiere și drepturi

Documentație: CC BY-SA 4.0. Dedicată Uniunii Europene — © Uniunea Europeană (2026), cu menționarea sursei. Vezi [LICENSE.md](LICENSE.md).

Limbi: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Istoric al schimbărilor: [CHANGELOG.md](CHANGELOG.md).

**Dacă nu eu, cine? Dacă nu astăzi, când?**