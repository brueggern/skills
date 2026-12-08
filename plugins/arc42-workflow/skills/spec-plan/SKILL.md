---
name: spec-plan
description: Plant die Umsetzung der neuen oder geänderten Abnahmekriterien eines Tickets aus der Spec unter docs/specs/. Nur ausdrücklich aufrufen als /spec-plan <Ticket-ID, Funktionsbereich oder Pfad>, am besten in einer neuen Session.
disable-model-invocation: true
argument-hint: <Ticket-ID, Funktionsbereich oder Pfad>
---

Umsetzung planen für: $ARGUMENTS

**Als Erstes, vor dem Lesen: EnterPlanMode aufrufen** (ausser der Plan-Modus ist schon aktiv).
Alles Folgende geschieht im Plan-Modus, ohne Änderungen.

Sprache, Ticket-Ablauf und die Regeln für `docs/` stehen im Skill `arc42`
(`../arc42/SKILL.md` relativ zu diesem Skill-Verzeichnis).

## 1. Umfang bestimmen

- Bei einer Ticket-ID: Ticket lesen, die Spec über den Link im Ticket oder den Funktionsbereich
  finden. Geplant werden nur die neuen oder geänderten Abnahmekriterien dieses Tickets (laut
  Ticket, Zeile unter „Changes“ und Git-Diff der Spec).
- Bei einem Bereich oder Pfad ohne Ticket: fragen, welche Abnahmekriterien geplant werden sollen.
- Nie raten zwischen zwei Specs, nie planen, ohne die Spec gelesen zu haben.

## 2. Lesen

Spec vollständig lesen, dann den Code, den sie betrifft: wie er heute ist, was sich
wiederverwenden lässt (Hilfsfunktionen, Muster, ähnliche Features).

Mit AskUserQuestion nachfragen, wenn offene Fragen der Spec die Umsetzung ändern, der Code der
Spec widerspricht oder die Spec zu etwas schweigt, das sonst erfunden werden müsste. Die Spec
nicht selbst ändern, sondern die Änderung vorschlagen.

## 3. Plan

Der Plan nennt die zu ändernden oder neuen Dateien, die wiederverwendeten Funktionen und Module
(mit Pfad), die Reihenfolge und die Tests. Er deckt jedes geplante Abnahmekriterium ab und nennt
dazu die AC-ID; was bewusst nicht geplant wird, steht ausdrücklich da. Am Schluss der
End-to-End-Prüfschritt aus der Spec.

Den Plan mit ExitPlanMode vorlegen; seine letzte Zeile lautet: „Bei der Freigabe kannst du in
den Auto-Modus wechseln.“ Nach der Freigabe geht es mit Schritt 4 im arc42-Ablauf weiter
(Ticket auf *In Progress*, eigener Branch, Tests, Pull Request).
