# Prinzipien — Chat-first UI

Sprachen: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25. Dezember 2026. Ein Publikationskandidat; jedes der folgenden Prinzipien trägt seinen Ursprung und ist offen für unabhängige Widerlegung.

## 1. Chat-first, nicht UI-first

Wenn die KI es im Chat liefern kann, ist keine andere Benutzeroberfläche nötig. Die primäre Schnittstelle ist das Gespräch; eine grafische Oberfläche wird nur für das gebaut, was der Chat nicht handhaben kann. Überlebensprüfung: Wenn sich in einem Jahr der Haupteingang in einem Satz in natürlicher Sprache beschreiben lässt, hat das Prinzip überlebt.

## 2. Ein Bildschirm, eine Aufgabe

Der Nutzer kommt mit einem Bedarf; die UI antwortet mit einem Bedarf → Ergebnisse → Auswahl-Fluss, nicht mit einem Katalog von allem. Niemals „nur für den Fall"-Optionen zeigen.

## 3. Progressive Offenlegung

Der einfachste Weg ist Standard und sichtbar; alles andere öffnet sich nur auf Anfrage. Erweiterte Funktionalität beginnt niemals die Reise.

## 4. Schichten, keine Gleichförmigkeit

- Nutzerschicht: einfache Wahl.
- Integratorschicht: API und Konfiguration.
- Implementiererschicht: Spezifikation.

## 5. Bürokratie der Addition

Ein neues Feature muss den Test bestehen „entdeckt der Nutzer es ohne Schulung?" Features, die Schulung erfordern, kommen nicht auf den Hauptbildschirm.

## 6. UX ist Implementierung, nicht Standard

Wie ARM: die Spezifikation definiert, was der Nutzer können muss; konkurrierende Implementierungen entscheiden, wie es aussieht. Wettbewerb ist die natürliche Auslese für gute UX. Der Ausgang ist immer offen.

## 7. Universelle Zugänglichkeit (mit UII)

Gemeinsam getragen mit [UII](https://github.com/nikiminchev/universal-interaction-interoperability): Unabhängigkeit von Betriebssystemen, grafischen Umgebungen, Geräten, sensorischen Fähigkeiten, physischem Ort und Kommunikationsprotokollen. Universalität standardmäßig, nicht durch ausdrückliche Bestimmung.

## 8. Anwendungssperren

Anwendungen können gesperrt und entsperrt werden. Die Regel ist strikt additiv: sie hebt keine andere Regel von AI-OS oder Chat-first UI auf (Verifikations-Gate, Durchlauf der Wertschicht, Egress-Gate und Fail-Closed-Semantik bleiben in Kraft; eine gesperrte Anwendung ist keine befreite Anwendung).

Semantik:

- Sperren/Entsperren geschieht standardmäßig im Gespräch (nach Prinzip 1); eine grafische Steuerung wird nur gebaut, wenn der Chat es nicht handhaben kann.
- Ein Chat-Befehl zum Sperren oder Entsperren ist ein Vorschlag wie jeder andere und passiert das AI-OS-Verifikations-Gate.
- Mehrdeutigkeit = Aktion verweigert (fail-closed), wie überall in AI-OS.

Offene Fragen: Entsperrbedingungen pro Anwendung; Wechselwirkung der Sperrzustände mit dem Verifikations-Gate und mit dem degradierten Modus.

## 9. Sperren von Arbeitsbereichen

Wenn die UI Arbeitsbereiche hat (persistente Aufgabenkontexte), können konkrete Arbeitsbereiche gesperrt werden — einzeln oder mehrere auf einmal. Die Regel ist strikt additiv: sie hebt keine andere Regel von AI-OS oder Chat-first UI auf (Verifikations-Gate, Durchlauf der Wertschicht, Egress-Gate und Fail-Closed-Semantik bleiben in Kraft; ein gesperrter Arbeitsbereich ist kein befreiter Arbeitsbereich).

Semantik:

- **Hauptzweck: Schutz vor Veränderung.** Ein gesperrter Arbeitsbereich verweigert Änderungen; sein Zustand wird als Schnappschuss in den hash-verketteten Artefaktspeicher von AI-OS gelegt, sodass eine Sperre ein überprüfbares Einfrieren ist, kein Versprechen.
- **Sekundärer Zweck: exklusiver Zugriff.** Ein gesperrter Arbeitsbereich kann auch ein Operator gleichzeitig bedeuten; beide Bedeutungen gelten, der Schutz vor Veränderung ist der Hauptzweck.
- **Vererbung fließt nur nach unten:** eine gesperrte Anwendung sperrt alle ihre Arbeitsbereiche; einen Arbeitsbereich zu sperren sperrt nicht die Anwendung (vorgeschlagene Standardsemantik, widerlegbar).
- Sperren/Entsperren geschieht standardmäßig im Gespräch (nach Prinzip 1); eine grafische Steuerung wird nur gebaut, wenn der Chat es nicht handhaben kann.
- Ein Chat-Befehl ist ein Vorschlag wie jeder andere und passiert das AI-OS-Verifikations-Gate.
- Mehrdeutigkeit = Aktion verweigert (fail-closed), wie überall in AI-OS.
- Sperren binden an Artefakte, nicht an Pixel. Ein visuelles Element ist ein Rendering, keine Substanz: gesperrt werden kann nur, was Identität und Überprüfbarkeit hat — ein Artefakt im hash-verketteten Speicher. „Sperre das" im Gespräch wird von der UI zum dahinter gerenderten Artefakt übersetzt; der Bedarf ist durch Arbeitsbereich-/Artefaktsperren gedeckt, und es wird keine separate Regel für visuelle Elemente hinzugefügt (nach der Bürokratie der Addition). Eine UI-Konfiguration, die der Nutzer bewahren will, wird ebenfalls als Artefakt gespeichert und geht in denselben Speicher. Das Interface-Chrome (Schaltflächen, Panels, Layout) ist Implementierung, nicht Standard (Prinzip 6), und ist niemals ein Sperrziel der Spezifikation.

Offene Fragen: Sperrgranularität unterhalb des Arbeitsbereichs; Entsperrbedingungen pro Arbeitsbereich; Wechselwirkung der Sperrzustände mit dem Verifikations-Gate und mit dem degradierten Modus.

## Verhältnis zu AI-OS

Chat-first UI ist ein eigenständiges Projekt, entwickelt unter derselben Architektur und denselben Regeln wie [AI-OS](https://github.com/nikiminchev/AI-OS), aber unabhängig: eine offene Spezifikation, konkurrierende Implementierungen, der Ausgang immer offen. Nichts in diesem Dokument setzt irgendeine AI-OS-Regel außer Kraft.
