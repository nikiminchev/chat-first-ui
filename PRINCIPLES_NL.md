# Principes — Chat-first UI

Talen: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versie 0.2.0 — 25 december 2026. Publicatiekandidaat; elk beginsel hieronder draagt zijn oorsprong en staat open voor onafhankelijke weerlegging.

## 1. Chat eerst, niet UI eerst

Als de AI het in het gesprek kan leveren, is geen andere interface nodig. De primaire interface is het gesprek; een grafische interface wordt alleen gebouwd voor wat het gesprek niet aankan. Overlevingstoets: als het hoofdpad over een jaar in één zin in natuurlijke taal te beschrijven is, heeft het beginsel overleefd.

## 2. Eén scherm, één taak

De gebruiker komt met een behoefte; de UI antwoordt met de stroom behoefte → resultaten → keuze, niet met een catalogus van alles. Toon nooit opties „voor het geval dat".

## 3. Progressieve ontsluiting

Het eenvoudigste pad is standaard en zichtbaar; al het andere opent alleen op verzoek. Geavanceerde functionaliteit begint nooit de reis.

## 4. Lagen, geen eenvormigheid

- Gebruikerslaag: eenvoudige keuze.
- Integratorslaag: API en configuratie.
- Implementatorslaag: specificatie.

## 5. Bureaucratie van de toevoeging

Een nieuwe functie moet de test doorstaan „ontdekt de gebruiker haar zonder training?" Functies die training vereisen, komen niet op het hoofdscherm.

## 6. UX is implementatie, geen standaard

Zals ARM: de specificatie definieert wat de gebruiker moet kunnen; concurrerende implementaties bepalen hoe het eruitziet. Concurrentie is de natuurlijke selectie voor goede UX. De uitgang is altijd open.

## 7. Universele toegankelijkheid (met UII)

Gedragen samen met [UII](https://github.com/nikiminchev/universal-interaction-interoperability): onafhankelijkheid van besturingssystemen, grafische omgevingen, apparaten, zintuiglijke vermogens, fysieke locatie en communicatieprotocollen. Universaliteit standaard, niet door uitdrukkelijke bepaling.

## 8. Vergrendeling van applicaties

Applicaties kunnen worden vergrendeld en ontgrendeld. De regel is strikt additief: ze heft geen andere regel van AI-OS of Chat-first UI op (verificatiepoort, doorgang van de waardensublaag, uitgangspoort en fail-closed-semantiek blijven van kracht; een vergrendelde applicatie is geen vrijgestelde applicatie).

Semantiek:

- Vergrendelen/ontgrendelen gebeurt standaard in het gesprek (beginsel 1); een grafische besturing wordt alleen gebouwd als het gesprek het niet aankan.
- Een commando in het gesprek om te vergrendelen of te ontgrendelen is een voorstel zoals elk ander en passeert de verificatiepoort van AI-OS.
- Dubbelzinnigheid = actie geweigerd (fail-closed), zoals overal in AI-OS.

Open vragen: ontgrendelingsvoorwaarden per applicatie; wisselwerking van vergrendelingsstatussen met de verificatiepoort en met gedegradeerde modus.

## 9. Vergrendeling van werkplekken

Als de UI werkplekken heeft (blijvende taakcontexten), kunnen specifieke werkplekken worden vergrendeld — afzonderlijk of meerdere tegelijk. De regel is strikt additief: ze heft geen andere regel van AI-OS of Chat-first UI op (verificatiepoort, doorgang van de waardensublaag, uitgangspoort en fail-closed-semantiek blijven van kracht; een vergrendelde werkplek is geen vrijgestelde werkplek).

Semantiek:

- **Primaire doel: bescherming tegen verandering.** Een vergrendelde werkplek weigert wijzigingen; de toestand ervan wordt als momentopname vastgelegd in de met hash geketende artefactopslag van AI-OS, zodat een slot een verifieerbare invriezing is, geen belofte.
- **Secundaire doel: exclusieve toegang.** Een vergrendelde werkplek kan ook één operator tegelijk betekenen; beide betekenissen gelden, de bescherming tegen verandering is de primaire.
- **Overerving vloeit alleen neerwaarts:** een applicatie vergrendelen vergrendelt al haar werkplekken; een werkplek vergrendelen vergrendelt de applicatie niet (voorgestelde standaardsemantiek, weerlegbaar).
- Vergrendelen/ontgrendelen gebeurt standaard in het gesprek (beginsel 1); een grafische besturing wordt alleen gebouwd als het gesprek het niet aankan.
- Een commando in het gesprek is een voorstel zoals elk ander en passeert de verificatiepoort van AI-OS.
- Dubbelzinnigheid = actie geweigerd (fail-closed), zoals overal in AI-OS.
- Sloten binden aan artefacten, niet aan pixels. Een visueel element is een weergave, geen substantie: vergrendeld kan alleen wat identiteit en verifieerbaarheid heeft — een artefact in de met hash geketende opslag. „Vergrendel dit" in het gesprek wordt door de UI vertaald naar het artefact dat er op dit moment achter weergegeven wordt; de behoefte wordt gedekt door werkplek-/artefactvergrendeling en er wordt geen aparte regel voor visuele elementen toegevoegd (volgens de bureaucratie van de toevoeging). Een UI-configuratie die de gebruiker wil bewaren wordt eveneens als artefact vastgelegd en gaat in dezelfde opslag. De chroming van de interface (knoppen, panelen, lay-out) is implementatie, geen standaard (beginsel 6) en is nooit een vergrendelingsdoel van de specificatie.

Open vragen: granulariteit van het slot onder de werkplek; ontgrendelingsvoorwaarden per plek; wisselwerking van vergrendelingsstatussen met de verificatiepoort en met gedegradeerde modus.

## Relatie tot AI-OS

Chat-first UI is een afzonderlijk project, ontwikkeld onder dezelfde architectuur en regels als [AI-OS](https://github.com/nikiminchev/AI-OS), maar onafhankelijk: één open specificatie, concurrerende implementaties, de uitgang altijd open. Niets in dit document heft enige AI-OS-regel op.
