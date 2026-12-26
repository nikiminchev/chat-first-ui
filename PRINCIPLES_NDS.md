# Grundsätz — Chat-first UI

Spraken: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25. Dezember 2026. En Kandidat för en Publikation; jede Grundsätz hett hier sien Ursprung un is för en unabhängige Widerlegung offen.

## 1. **Chat-eerst, nich UI-eerst**

Wenn de KI dat in en Chat leveren kann, is keen anner UI nich noodwendig. De hoofdsakliche Schnittstell is dat Gespräch; en grafische UI warrt bloot för dat, wat de Chat nich hanneln kann. Erfolgskontroll: Wenn in en Johr de Hauptzugang in een natürliche Spraak-Satz beschreven warrt, hett de Grundsätz överleevt.

## 2. Een Bildschirm, een Aufgabe

De Bruker kümmt mit en Behoefte; de UI beantwoort dat dör en Behoefte → Resultaten → Wahl-Flow, nich dör en Katalog von allens. Nimmals „blots för alle Fälle“-Opties wiesen.

## 3. Stufenwies Entfollen

De eenfachste Weg is Standard un sichtbar; allens anner openbart sick bloot op Verlangen. Fortgeschrittene Funktionaliteit start nich de Reise.

## 4. Schichten, nich Uniformität

- Bruker-Schicht: eenfach Wahl.
- Integrator-Schicht: API un Konfiguration.
- Implementer-Schicht: Spezifikation.

## 5. Bürokratie vun’t Tohoppen

En nee Funktion mutt de Prüfung „fint de Bruker dat ohne Übung?“ bestehen. Funktionen, de Übung verlangen, kamen nich op’n Hauptbildschirm.

## 6. UX is Implementierung, nich Standard

Gelijk ARM: De Spezifikation definiert, wat de Bruker könnt dohn; konkurrerende Implementierungen besluten, wie dat utseht. Konkurrenz is de natürliche Auslese för gute UX. Utstieg is immer möglich.

## 7. Allgemeine Zugänglichkeit (mit UII)

Mit [UII](https://github.com/nikiminchev/universal-interaction-interoperability) fördragen: Unahängig vun Betriebssystemen, grafischen Umgebungen, Geräten, Sinnesfähigkeiten, physische Ort un Kommunikationsprotokollen. Allgemeinheit is Standard, nich en extra Leistung.

## 8. App-Sperre

Apps könnt sperrt un entsperrt warrt. De Regel is strikt additiv: Se hett keen anner Regel vun AI-OS oder Chat-eerst UI af (Verifikationsgate, Werte-Schicht-Durchlass, Ausstiegsgate, Fail-closed-Semantik bliven alle in Kraft; en gesperrte App is keen freigestellte).

Semantik:

- Sperren/Entsperren geschiht standardmäßig in’n Chat (nach Grundsätz 1); en grafische Steuerung warrt bloot built, wenn de Chat dat nich hanneln kann.
- En Chat-Befehl to sperren oder entsperren is en Vorschlag gleich as anner un geiht dör dat AI-OS-Verifikationsgate.
- Unklarheit = Handlung verweigert (fail-closed), as överall in AI-OS.

Open Frägen: Bedingungen för App-Entsperring per App; Interaktion vun Sperr-Zustännen mit’t Verifikationsgate un mit’t Degraded Mode.

## 9. Arbeitsplatz-Sperre

Wenn de UI Arbeitsplätze hett (persistente Aufgabenkontexte), könnt spezifische Arbeitsplätze sperrt warrt — eenzeln oder mehrere tosam. De Regel is strikt additiv: Se hett keen anner Regel vun AI-OS oder Chat-eerst UI af (Verifikationsgate, Werte-Schicht-Durchlass, Ausstiegsgate, Fail-closed-Semantik bliven alle in Kraft; en gesperrter Arbeitsplatz is keen freigestellter).

Semantik:

- **Hauptzweck: Schutz vör Verännerung.** En gesperrter Arbeitsplatz weigert Verännerungen; sien Zustand warrt in’n AI-OS Hash-geketteten Artefakt-Speicher snapshottet, so is en Sperre en verifizierbares Einfrieren, nich bloot en Versprechen.
- **Sekundärzweck: Exklusiven Zugriff.** En gesperrter Arbeitsplatz kann ok betekenen, dat bloot een Operator togelaten is; beide Bedeutungen bliven, Schutz vör Verännerung is de Hauptsache.
- **Vererbung geiht bloot na unnen:** Wenn en App sperrt warrt, warrt all Arbeitsplätze därin ok sperrt; wenn en Arbeitsplatz sperrt warrt, sperrt dat nich de App (vorschlagen Standard, widerlegbar).
- Sperren/Entsperren geschiht standardmäßig in’n Chat (nach Grundsätz 1); en grafische Steuerung warrt bloot built, wenn de Chat dat nich hanneln kann.
- En Chat-Befehl to sperren oder entsperren is en Vorschlag gleich as anner un geiht dör dat AI-OS-Verifikationsgate.
- Unklarheit = Handlung verweigert (fail-closed), as överall in AI-OS.
- Sperren binden sick an Artefakte, nich an Pixels. En visuelles Element is en Darstellung, nich en Substanz: Wat sperrt warrt, is allens mit Identität un Verifizierbarkeit — en Artefakt in’n Hash-geketteten Speicher. Wenn en Bruker in’n Chat seggt „sperr dat“, übersett de UI dat in dat Artefakt, dat achter de Darstellung steiht; de Behoefte is dör Arbeitsplatz-/Artefakt-Sperre afdekt, un en aparte Regel för visuelle Element-Sperre kümmt nich hinn (nach de Bürokratie vun’t Tohoppen). UI-Konfiguration, de de Bruker bewahren will, warrt ok as Artefakt snapshottet un geiht in de selben Speicher. Interface-Chrome (Knöppe, Panelen, Layout) is Implementierung, nich Standard (Grundsätz 6), un warrt nie en Sperrziel vun de Spezifikation.

Open Frägen: Sperr-Granularität unnerhalb vun’n Arbeitsplatz; Entsperr-Bedingungen per Arbeitsplatz; Interaktion vun Arbeitsplatz-Sperr-Zustännen mit’t Verifikationsgate un mit’t Degraded Mode.

## Verhältnis to AI-OS

Chat-eerst UI is en apart Projekt, dat under de selben Architektur un Regeln as [AI-OS](https://github.com/nikiminchev/AI-OS) entwickelt warrt, aber unabhängig: een offene Spezifikation, konkurrerende Implementierungen, Utstieg is immer möglich. Nix in dat Dokument hett Vorrang vör anner AI-OS-Regel.