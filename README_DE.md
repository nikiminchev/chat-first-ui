# Chat-first UI — v0.1.0

25. Dezember 2026 | Gründungsdokumente | © Europäische Union (2026)

**Chat-first UI** ist das Benutzeroberflächen-Projekt von [AI-OS](https://github.com/nikiminchev/AI-OS) — ein eigenständiges Projekt, entwickelt unter derselben Architektur und denselben Regeln, aber unabhängig: eine offene Spezifikation, konkurrierende Implementierungen (das ARM-Prinzip), einschließlich unabhängiger UI-Implementierungen.

Sein Leitprinzip ist **„Chat-first, not UI-first"**: Wenn die KI es im Gespräch liefern kann, ist keine andere Oberfläche nötig. Die primäre Schnittstelle ist das Gespräch; eine grafische Oberfläche wird nur für das gebaut, was das Gespräch nicht leisten kann.

Dieses Paket ist ein Veröffentlichungskandidat, keine zertifizierte Implementierung.

Sprachen: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · Deutsch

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
