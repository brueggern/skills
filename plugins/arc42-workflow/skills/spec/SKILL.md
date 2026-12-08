---
name: spec
description: Legt die Spec eines Funktionsbereichs unter docs/specs/ an oder erweitert sie für ein grösseres Feature-Ticket. Nur ausdrücklich aufrufen als /spec <Ticket-ID oder Funktionsbereich>.
disable-model-invocation: true
argument-hint: <Ticket-ID oder Funktionsbereich>
---

Spec anlegen oder erweitern für: $ARGUMENTS

**Als Erstes, vor dem Lesen: EnterPlanMode aufrufen** (ausser der Plan-Modus ist schon aktiv).
Lesen und Kernfragen (Schritte 1 und 2) geschehen im Plan-Modus, ohne Änderungen. Der Plan zeigt
die geplante Änderung: Datei der Spec, betroffene Abschnitte, neue oder geänderte
Abnahmekriterien mit AC-IDs, Änderungen in `docs/` und am Ticket. Vorlegen mit ExitPlanMode,
letzte Zeile wie im arc42-Skill unter „Plan-Modus“. Erst nach der Freigabe schreiben (Schritte 3
und 4).

Sprache, Schreibweise, IDs, Glossar und die Regeln für `docs/` stehen im Skill `arc42`
(`../arc42/SKILL.md` relativ zu diesem Skill-Verzeichnis). Ist er noch nicht geladen, zuerst
lesen. Hier steht nur, was für Specs dazukommt.

Eine Spec pro Funktionsbereich, laufend gepflegt. Ein Ticket ändert die bestehende Spec seines
Bereichs; nachvollziehbar wird das über den Git-Diff und die Zeile unter „Changes“. Die FA
bleiben die kurze, priorisierte Übersicht, die Spec beschreibt das Verhalten im Detail.

## 1. Lesen

- Bei einer Ticket-ID das Ticket samt Kommentaren lesen (`../arc42/references/tickets.md`).
- Funktionsbereich bestimmen (Feld „Funktionsbereich“ der FA). Die Spec liegt unter
  `docs/specs/<area>.md`; `<area>` ist der englische Glossarbegriff des Bereichs in
  Kleinbuchstaben mit Bindestrichen, z. B. `job-postings.md`. Fehlt der Begriff im Glossar,
  zuerst dort erfassen.
- Lesen: die Spec (falls vorhanden), die FA des Bereichs, betroffene QZ, RB und ADR, das Glossar
  und den betroffenen Code. Nichts fragen, was dort schon steht.
- Ist der Bereich nicht eindeutig, fragen.

## 2. Kernfragen

Nur wenige Kernfragen (höchstens fünf) mit AskUserQuestion: Umfang, wer was tun kann, was
ausdrücklich nicht dazugehört. Empfohlene Antwort zuerst. Die Tiefenprüfung macht `/spec-clarify`.

## 3. Schreiben

- Neue Spec aus `../arc42/assets/vorlagen/SPEC.md`. Eine bestehende Spec an den passenden
  Stellen ändern, Bestehendes nicht ohne Grund umschreiben.
- Englisch, Begriffe aus dem Glossar. Was und warum, kein Umsetzungsplan, kein Code. Module,
  Endpunkte und Modelle zu benennen ist erwünscht.
- „References“ auf alle FA-, QZ-, RB- und ADR-IDs des Bereichs nachführen.
- Abnahmekriterien prüfbar formulieren, mit fortlaufender ID pro Spec (`AC-1`, `AC-2`, …). IDs
  werden nie neu vergeben; ein geändertes Kriterium behält seine ID, ein entfallenes bleibt als
  `~~AC-3~~ removed (<Ticket>)` stehen. Mindestens ein End-to-End-Prüfschritt.
- Antworten direkt in den passenden Abschnitt schreiben, kein Frage-Antwort-Protokoll. Offenes
  kommt unter „Open questions“.
- Unter „Changes“ eine Zeile pro Ticket.
- Neue oder geänderte FA, Glossarbegriffe usw. nach den arc42-Regeln in `docs/` erfassen, mit
  Vermerk „(ergänzt am JJJJ-MM-TT mit <Ticket>)“.
- Im Ticket den Abschnitt der Spec verlinken und die neuen oder geänderten AC-IDs nennen.

## 4. Abschliessen

Committen und pushen wie im arc42-Skill. Kurz melden: Datei, neue oder geänderte AC-IDs, was in
`docs/` geändert wurde, offene Fragen. Dann `/spec-clarify <Ticket oder Bereich>` empfehlen.
