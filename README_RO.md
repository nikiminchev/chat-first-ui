# Chat-first UI — v0.1.0

25 decembrie 2026 | Set de documente fondatoare | © Uniunea Europeană (2026)

**Chat-first UI** este proiectul de interfață cu utilizatorul al sistemului [AI-OS](https://github.com/nikiminchev/AI-OS) — un proiect separat, dezvoltat sub aceeași arhitectură și reguli, dar independent: o specificație deschisă, implementări concurente (principiul ARM), inclusiv implementări de interfață independente.

Principiul său călăuzitor este **„Chat-first, not UI-first"**: dacă IA o poate livra în conversație, nicio altă interfață nu este necesară. Interfața primară este conversația; o interfață grafică se construiește doar pentru ce nu poate gestiona conversația.

Acest pachet este un candidat la publicare, nu o implementare certificată.

Limbi: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Principii

Vezi [principii](PRINCIPLES.md). Pe scurt:

- **Chat-first, not UI-first.** Conversația este interfața primară.
- **Un ecran, o sarcină.** Nevoie → rezultate → alegere, nu un catalog cu tot.
- **Dezvăluire progresivă.** Calea cea mai simplă este implicită și vizibilă; tot restul se deschide la cerere.
- **Straturi, nu uniformitate.** Stratul utilizatorului, stratul integratorului, stratul implementatorului.
- **Birocrația adăugării.** O funcție nouă trebuie să fie descoperită fără instruire.
- **UX este implementare, nu standard.** Specificația definește ce trebuie să poată face utilizatorul; implementările concurează la aspect.
- **Accesibilitate universală.** Împreună cu [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — independență de sistemul de operare, mediul grafic, dispozitive, capacități senzoriale, locație și protocoale.
- **Blocarea aplicațiilor.** Aplicațiile pot fi blocate și deblocate; regula este strict aditivă și nu abrogă nicio altă regulă. În mod implicit se întâmplă în conversație și trece poarta de verificare a AI-OS ca orice propunere.

## Proiecte conexe

- [AI-OS](https://github.com/nikiminchev/AI-OS) — sistemul de operare IA căruia acest proiect îi furnizează interfața.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — proiect conex independent despre interacțiunea universală, accesibilă, sigură și tolerantă la erori.

## Autorie

Autor și inițiatorul proiectului: Nikolay Marinov Minchev.
Dezvoltat cu asistența Vibe (Mistral AI, GLM). Vezi [AUTHORS.md](AUTHORS.md).

## Licențe și drepturi

Documentație: CC BY-SA 4.0. Dedicat Uniunii Europene — © Uniunea Europeană (2026), atribuirea necesară. Vezi [LICENSE.md](LICENSE.md).

**Dacă nu eu, atunci cine? Dacă nu azi, atunci când?**
