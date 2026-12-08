---
name: spec-clarify
description: Prüft eine Spec unter docs/specs/ in die Tiefe, stellt gezielte Fragen und arbeitet die Antworten direkt ein. Nur ausdrücklich aufrufen als /spec-clarify <Ticket-ID, Funktionsbereich oder Pfad>.
disable-model-invocation: true
argument-hint: <Ticket-ID, Funktionsbereich oder Pfad>
---

Spec klären für: $ARGUMENTS

Sprache, Schreibweise, IDs, Glossar und die Regeln für `docs/` stehen im Skill `arc42`
(`../arc42/SKILL.md`), der Aufbau einer Spec in `../spec/SKILL.md` (beide relativ zu diesem
Skill-Verzeichnis). Ist einer davon noch nicht geladen, zuerst lesen.

## 1. Spec finden und eingrenzen

- `$ARGUMENTS` ist eine Ticket-ID, ein Funktionsbereich oder ein Pfad. Ist es unklar, die Specs
  unter `docs/specs/` auflisten und fragen.
- Bei einer Ticket-ID vor allem prüfen, was das Ticket ändert: die Zeile unter „Changes“, die
  genannten AC-IDs und den Git-Diff der Spec. Der Rest der Spec zählt nur, wo er davon berührt wird.
- Dazu lesen: Ticket, die FA des Bereichs, betroffene QZ, RB und ADR, das Glossar, betroffener Code.

## 2. Abdeckung prüfen

Für jedes Thema festhalten: geklärt, teilweise oder fehlend.

- Umfang und Rollen
- Verhalten, Abläufe und Zustände
- Datenmodell
- Schnittstellen und externe Systeme
- Randfälle und Fehler (leer, gleichzeitig, Berechtigungen, Limiten, bestehende Daten)
- Qualität: Leistung, Sicherheit, Datenschutz, Barrierefreiheit (gegen die QZ)
- Vorgaben aus RB und ADR
- Begriffe: alle im Glossar, einheitlich verwendet
- Abnahmekriterien: prüfbar, vollständig, mit End-to-End-Prüfschritt
- Nicht enthalten

Widersprüche zu FA, QZ, RB, ADR oder Glossar gelten als fehlend.

## 3. Fragen

- Höchstens fünf Fragen pro Runde, mit AskUserQuestion. Nur fragen, was Verhalten, Daten, Tests
  oder Abnahme ändert. Reihenfolge nach Wirkung und Unsicherheit.
- Pro Frage zwei bis vier Optionen, die empfohlene zuerst mit „(Empfohlen)“ und einer kurzen
  Begründung.
- Was offensichtlich ist, nicht fragen, sondern als Annahme in die Spec schreiben und im
  Überblick nennen.

## 4. Einarbeiten

Jede Antwort sofort in die Spec schreiben, in den passenden Abschnitt: Text präzisieren,
Abnahmekriterien ergänzen oder schärfen, Widersprüchliches ersetzen statt danebenstellen.
Kein Frage-Antwort-Protokoll. Neue Begriffe zuerst ins Glossar, geänderte FA nach den
arc42-Regeln mit Vermerk. Die Zeile unter „Changes“ für dieses Ticket ergänzen, nicht eine
zweite anlegen.

## 5. Abschliessen

Kurzer Überblick als Tabelle: Thema | Status (geklärt, angenommen, offen). Offene Punkte stehen
unter „Open questions“. Committen und pushen. Dann empfehlen: bei wichtigen offenen Punkten
eine weitere Runde `/spec-clarify`, sonst in einer neuen Session `/spec-plan <Ticket>`.
