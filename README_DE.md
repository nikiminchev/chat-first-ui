# Chat-first UI — v0.1.0

25. Dezember 2026 | Gründungsdokumente | © Europäische Union (2026)

**Chat-first UI** ist das Benutzeroberflächen-Projekt von [AI-OS](https://github.com/nikiminchev/AI-OS) — ein eigenständiges Projekt, entwickelt unter derselben Architektur und denselben Regeln, aber unabhängig: eine offene Spezifikation, konkurrierende Implementierungen (das ARM-Prinzip), einschließlich unabhängiger UI-Implementierungen.

Sein Leitprinzip ist **„Chat-first, not UI-first"**: Wenn die KI es im Gespräch liefern kann, ist keine andere Oberfläche nötig. Die primäre Schnittstelle ist das Gespräch; eine grafische Oberfläche wird nur für das gebaut, was das Gespräch nicht leisten kann.

Dieses Paket ist ein Veröffentlichungskandidat, keine zertifizierte Implementierung.

Sprachen: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Prinzipien

Siehe [Prinzipien](PRINCIPLES.md). Kurz:

- **Chat-first, not UI-first.** Das Gespräch ist die primäre Schnittstelle.
- **Ein Bildschirm, eine Aufgabe.** Bedarf → Ergebnisse → Wahl, kein Katalog von allem.
- **Progressive Offenlegung.** Der einfachste Weg ist Standard und sichtbar; alles andere öffnet sich auf Anfrage.
- **Schichten, keine Gleichförmigkeit.** Nutzerschicht, Integratorschicht, Implementierungsschicht.
- **Bürokratie des Hinzufügens.** Eine neue Funktion muss ohne Schulung auffindbar sein.
- **UX ist Implementierung, nicht Standard.** Die Spezifikation legt fest, was der Nutzer können können muss; die Implementierungen konkurrieren im Aussehen.
- **Universelle Zugänglichkeit.** Gemeinsam mit [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — Unabhängigkeit von Betriebssystem, grafischer Umgebung, Geräten, sensorischen Fähigkeiten, Ort und Protokollen.
- **App-Sperre.** Anwendungen können gesperrt und entsperrt werden; die Regel ist streng additiv und hebt keine andere Regel auf. Standardmäßig geschieht dies im Gespräch und durchläuft das Verifikations-Gate von AI-OS wie jeder andere Vorschlag.

## Verwandte Projekte

- [AI-OS](https://github.com/nikiminchev/AI-OS) — das KI-Betriebssystem, für das dieses Projekt die Oberfläche bereitstellt.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — verwandtes, unabhängiges Projekt zu universeller, zugänglicher, sicherer und fehlerverträglicher Interaktion.

## Autoren

Autor und Projektinitiator: Nikolay Marinov Minchev.
Entwickelt mit Unterstützung von Vibe (Mistral AI, GLM). Siehe [AUTHORS.md](AUTHORS.md).

## Lizenz und Rechte

Dokumentation: CC BY-SA 4.0. Der Europäischen Union gewidmet — © Europäische Union (2026), Namensnennung erforderlich. Siehe [LICENSE.md](LICENSE.md).

**Wenn nicht ich, wer? Wenn nicht heute, wann?**
