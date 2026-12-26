# Principles — Chat-first UI

Lengac: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25 de decembro 2026. Un candidat a publicazion; ognidun principel chësc de sot porta la sò orìjin e è dapart sostnì a refutazion indipendenta.

## 1. **Chat-first, no UI-first**

Se l’IA la pues furnir en chat, nia autra interfaza grafica n è nia nia. L’interfaza primara è la conversazion; n interfaza grafica n è fata che per ciò che n è nia possìbil a furnir en chat. Criteri de success: se en un on se pues descriver l’entrada principala en na sentenza en lengaz natural, alora al principel à superà.

## 2. Un scherm, un lavur

L’utent che rivà con n bisugn; l’interfaza risponde per n fluss bisugn → resultats → sëlzion, no per n catalòg de dut. Mai mostrar opzions “just in case”.

## 3. Divulgazion progresiva

La via plü semplëza è la predefinida e visibla; dut l’autr n ven fòra che a domënda. La funzionalità avansada n’inìzia mai la via.

## 4. Livels, no uniformità

- **Livel d’utent:** sëlzion semplëza.
- **Livel d’integrator:** API e configurazion.
- **Livel d’implementador:** specificazion.

## 5. Burocrazia de l’agion

Na nua carateristica n à da passar al test “l’utent la descuvra nia nia che con n cors de furmazion?” Carateristiche che nèssesitan furmazion n’entra nia en la scherm principala.

## 6. L’UX è implementazion, no standard

Sëgnal come l’ARM: la specificazion definìs che l’utent n à da èsser capì a far; lis implementazions competidëres decìden come che n’à da èsser. La competizion è la sëlession naturala par n bogn UX. L’ëscida è semper dapart.

## 7. Accessibilità universala (con UII)

Portà ensem con [UII](https://github.com/nikiminchev/universal-interaction-interoperability): indipendensa da sistëmes operatîfs, ambient grafich, dispositîfs, abilitads sensorialis, luech físich e protocoll de comunicazion. Universalità de default, no per providiment explicit.

## 8. Bloc de aplicazions

L’aplicazions è posìbil blocar e sblocar. La regola è strictament aditiva: n cancela nia autra regola de AI-OS o de Chat-first UI (gate de verificazion, passà per la layera de valors, gate de egress, semantica fail-closed; n’aplicazion blocada n’è nia na aplicazion esentada).

Semantica:

- Blocar/sblocar n’à nia nia da èsser fat de default en chat (per principel 1); n control grafich n è fat che se chat n’à nia la possìbilità.
- Un comànd en chat par blocar o sblocar è na proposta come dut l’autr e n à da passar la gate de verificazion de AI-OS.
- Ambiguità = azion negada (fail-closed), come en dut AI-OS.

Domëndes dapart: condizions de sbloc per aplicazion; interazion de stadi de bloc con la gate de verificazion e con il mod degradà.

## 9. Bloc de ambient de lavur

Se l’interfaza à ambient de lavur (contenidors persistents de lavur), ambient specifici è posìbil blocar — singular o plü ensem. La regola è strictament aditiva: n cancela nia autra regola de AI-OS o de Chat-first UI (gate de verificazion, passà per la layera de valors, gate de egress, semantica fail-closed; n’ambient de lavur blocà n’è nia n’ambient esentat).

Semantica:

- **Scop primari: protezion da mutazion.** Un ambient de lavur blocà refusa mutazions; lëur stà n è salvà en la memòria a catena de hash de AI-OS, cussì un bloc è n “congelà” verificàbel, no na promëssa.
- **Scop secundari: acsès esclusiv.** Un ambient de lavur blocà n’à nia nia da significar che n operadour sol en n on; dut doi i scopi valen, ma la protezion da mutazion è la primara.
- **Eredità n’à nia nia da èsser trasfèrida che da sù a jù:** blocar na aplicazion blocarà dut ambient de lavur che n’à dent; blocar n’ambient de lavur n blocarà nia l’aplicazion (propost par default, refutàbel).
- Blocar/sblocar n’à nia nia da èsser fat de default en chat (per principel 1); n control grafich n è fat che se chat n’à nia la possìbilità.
- Un comànd en chat par blocar o sblocar è na proposta come dut l’autr e n à da passar la gate de verificazion de AI-OS.
- Ambiguità = azion negada (fail-closed), come en dut AI-OS.
- I blocs s’legan a i artifats, no a i pixels. Un element visual è n render, no na sostanza: ciò che n’à nia da èsser blocà è dut ciò che à identità e verificabilità — un artifat en la memòria a catena de hash. Se n utent dìs “bloca chest” en chat, l’interfaza tradùs al artifat che n’à nia nia da èsser renderìz adess; al bisugn n è coverì per bloc de ambient/artifat, e n’à nia nia da èsser agiont na regola separada par bloc de elements visuals (per la burocrazia de l’agion). La configurazion de l’interfaza che l’utent n à nia nia da èsser salvada è salvada ensem come artifat e ntra en la stessa memòria. La “chrome” de l’interfaza (botons, panëi, disposizion) è implementazion, no standard (principel 6), e n’è mai n obiet da bloc de la specificazion.

Domëndes dapart: granularità de bloc suta al ambient de lavur; condizions de sbloc per ambient; interazion de stadi de bloc de ambient con la gate de verificazion e con il mod degradà.

## Relazion con AI-OS

Chat-first UI è n projet separat, svilupà sot la stessa architetura e lis stesse regoles de [AI-OS](https://github.com/nikiminchev/AI-OS), ma indipendent: na specificazion dapart, implementazions competidëres, ëscida semper dapart. Nia nia de chest document n’à nia nia da superar nia regola de AI-OS.