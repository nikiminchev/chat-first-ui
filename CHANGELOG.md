# Changelog — Chat-first UI

## v0.1.0 — 25 December 2026

Founding document set.

- Chat-first UI established as the user interface project of AI-OS: a separate project under the same architecture and rules, independent (one open specification, competing implementations, exit always open).
- Principles recorded: chat-first, not UI-first; one screen, one task; progressive disclosure; layers, not uniformity; bureaucracy of addition; UX is implementation, not standard; universal accessibility (with UII); application locking.
- Application locking rule recorded as strictly additive: cancels no other rule; lock/unlock in chat by default, through the AI-OS verification gate; ambiguity = action denied.
- Relationship recorded to AI-OS and to UII (related, independent).
- Documentation: CC BY-SA 4.0, © European Union (2026), attribution to Nikolay Marinov Minchev required.

Status: publication candidate; no implementation claimed.

## v0.2.0 — 25 December 2026

- Principle 9 recorded: workplace locking. If the UI has workplaces (persistent task contexts), specific workplaces can be locked, individually or several at once. Strictly additive; cancels no other rule.
- Primary purpose: protection from change — a locked workplace refuses modification, its state snapshotted into the AI-OS hash-chained artifact store (lock = verifiable freeze). Secondary purpose: exclusive access (one operator at a time). Both stand; protection from change is primary (decision of Nikolay Minchev, 2026-12-25).
- Inheritance downward only: a locked application locks its workplaces; a locked workplace does not lock the application (proposed default, refutable).
- Lock/unlock in chat by default, through the AI-OS verification gate; ambiguity = action denied.
- Clarification recorded: locks bind to artifacts, not to pixels. „Lock this" in chat is translated to the artifact currently rendered; UI configuration snapshots enter the same store; interface chrome is never a lock target of the specification (no separate visual-element-locking rule; per the bureaucracy of addition).
