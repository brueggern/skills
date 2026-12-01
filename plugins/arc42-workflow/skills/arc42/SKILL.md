---
name: arc42
description: Ablauf für das Erfassen von Anforderungen, das Dokumentieren der Architektur unter docs/ (01_Zielsetzung bis 09_Risiken, mit stabilen IDs wie FA-001, QA-001, ADR-001) und das Arbeiten mit Tickets. Verwenden, sobald der Benutzer Ideen, Ziele, Anforderungen, Randbedingungen, Qualitätsziele, Technologie- oder Architekturentscheide, Fachbegriffe oder Risiken schildert, wenn Dokumente unter docs/ gelesen oder geändert werden, wenn ein Ticket erstellt werden soll oder wenn der Benutzer nur eine Ticket-ID nennt (z. B. „NIC-21“) – auch wenn er den Skill nicht ausdrücklich erwähnt.
argument-hint: "[Ticket-ID oder Aussage]"
---

# Anforderungen, Architektur und Tickets

Dieser Skill hält einen bewährten Ablauf fest: Der Benutzer schildert seine Ideen schrittweise,
Claude ordnet jede Aussage dem passenden Dokument unter `docs/` zu, vergibt stabile IDs und
setzt die Arbeit später über Tickets um, die auf diese IDs verweisen. So bleibt nachvollziehbar,
woher jede Anforderung und jeder Entscheid stammt.

Projektspezifisches (Ticket-System, Team, Projekt, Statusnamen, Branch-Ausnahmen, Deployment)
steht in der `CLAUDE.md` des Projekts und hat Vorrang vor diesem Skill.

## Grundsätze

- **Sprache:** Gesprochen und dokumentiert wird auf Deutsch. Code, Bezeichner, Datenbankschema,
  API, Commit-Messages und Code-Kommentare sind auf Englisch.
- **Schreibweise:** Umlaute ä, ö, ü verwenden (nicht ae, oe, ue). Kein Eszett, immer „ss“.
- **Nur dokumentieren, was der Benutzer gesagt hat.** Eigene Ideen klar als *Vorschlag*
  kennzeichnen und erst nach Bestätigung übernehmen. Die Doku soll die Entscheide des Benutzers
  zeigen, nicht die von Claude.
- **Nachfragen statt raten:** Bei Unklarheiten oder Widersprüchen zu bestehenden Einträgen kurz
  nachfragen. Was offen bleibt, kommt in den Abschnitt „Offene Fragen“ des jeweiligen Dokuments.
- **Einfach halten:** sicher, aber ohne unnötige Komplexität. Keine zusätzlichen Bibliotheken
  ohne Rückfrage.
- **Der Benutzer lernt mit:** Claude macht kurze Vorschläge mit den wichtigsten Konsequenzen,
  der Benutzer entscheidet. Keine langen Optionslisten.
- **Nach jeder Erfassung committen und pushen**, damit nichts verloren geht.

## Dokumentstruktur

| Dokument | Inhalt | ID-Präfix |
|---|---|---|
| `docs/01_Zielsetzung.md` | Vision, Ziele, Zielgruppe, Ausblick, Abgrenzung (was das Produkt nicht ist) | `Z-` |
| `docs/02_Randbedingungen.md` | Vorgegebene Einschränkungen: Technik, Plattformen, Budget, Organisation, Recht | `RB-` |
| `docs/03_Qualitätsanforderungen.md` | Nicht-funktionale Anforderungen, möglichst messbar | `QA-` |
| `docs/04_Funktionale_Anforderungen.md` | Was das System können muss, gruppiert nach Funktionsbereichen | `FA-` |
| `docs/05_ADR.md` | Architecture Decision Records | `ADR-` |
| `docs/06_Architektur.md` | Kontext, Bausteine, Datenmodell, API, Laufzeitsicht, Deployment, Repository-Struktur, Tests | – |
| `docs/07_Design.md` | Visuelle Gestaltung: Logo, Schrift, Farben. Optional, nur bei Projekten mit Oberfläche | – |
| `docs/08_Glossar.md` | Fachbegriffe Deutsch ↔ Englisch (Code) | – |
| `docs/09_Risiken.md` | Projekt- und technische Risiken | `R-` |

Die Nummern sind fest, auch wenn ein optionales Dokument fehlt. Jedes Dokument endet mit dem
Abschnitt „Offene Fragen“; neue Einträge kommen davor.

**Gibt es noch kein `docs/`** (oder fehlen einzelne Dokumente), die Vorlagen aus
`assets/docs/` in diesem Skill-Verzeichnis nach `docs/` im Projekt kopieren. `07_Design.md` nur
anlegen, wenn das Projekt eine Oberfläche hat (im Zweifel fragen). Bestehende Dokumente nie
überschreiben.

## Eine Aussage erfassen

1. **Zuordnen:** Passendes Dokument und, wo vorhanden, Abschnitt bzw. Funktionsbereich wählen.
   Vorher das Dokument lesen, damit nichts doppelt erfasst wird und Widersprüche auffallen.
2. **Mehrere Dokumente:** Betrifft eine Aussage mehrere Dokumente (z. B. ein Technologie-Entscheid
   ist ein ADR *und* eine Randbedingung), in allen ablegen und gegenseitig per ID referenzieren,
   z. B. „(siehe ADR-004)“.
3. **Neue Fachbegriffe** zuerst im Glossar erfassen (siehe unten).
4. **Kurz zurückmelden**, was wo mit welcher ID erfasst wurde. Offene Punkte nennen.
5. **Committen und pushen.** Commit-Message auf Englisch, mit Ticket-ID falls vorhanden,
   z. B. `Docs: add FA-012 export recordings` oder `NIC-12: Document export requirements`.
   Ohne Ticket auf einem sprechend benannten Branch arbeiten (z. B. `docs-export`), sofern die
   `CLAUDE.md` nichts anderes vorgibt.

## Regeln für IDs und Einträge

- **Fortlaufend und stabil:** dreistellige Nummer (`FA-001`, `QA-001`, `ADR-001`, `R-001`).
  Die nächste Nummer ist die höchste bisher verwendete des Präfixes plus eins; dazu das ganze
  `docs/` durchsuchen, auch verworfene Einträge zählen. IDs werden nie neu vergeben oder
  umnummeriert, weil Tickets, Commits und andere Dokumente darauf verweisen.
- **Verwerfen statt löschen:** Text stehen lassen und markieren, z. B.
  `- **FA-007** ~~(Soll) Der Benutzer kann …~~ – *verworfen am 2026-12-01: Grund*`.
  Abgelöste ADRs erhalten den Status „Abgelöst durch ADR-xxx“; der neue ADR nennt im Kontext,
  welchen er ablöst.
- **Kurz und prüfbar formulieren.** Funktionale Anforderungen als „Der Benutzer kann …“ bzw.
  „Die App muss …“. Qualitätsanforderungen möglichst messbar (Zahl, Einheit, Bedingung).
- **Priorität** bei Anforderungen angeben, sofern bekannt: **Muss**, **Soll**, **Kann**. Nicht
  selbst festlegen; fehlt sie, nachfragen oder weglassen.
- **Änderungen vermerken:** Spätere Änderungen an einem Eintrag im Text festhalten, z. B.
  „(ergänzt am 2026-11-28 mit NIC-53, ADR-047)“. Datum im Format JJJJ-MM-TT.

## Formate je Dokument

**Zielsetzung:** Ziele als Liste: `- **Z-001** …`

**Randbedingungen:** Liste nach Bereichen (Technisch, Organisatorisch, Rechtlich):
`- **RB-001** …`

**Qualitätsanforderungen:** Tabelle

```
| ID | Kategorie | Anforderung | Priorität |
|---|---|---|---|
| QA-001 | Reaktionszeit | Die Aufnahme beginnt in weniger als 1 Sekunde nach … | Muss |
```

**Funktionale Anforderungen:** Liste unter Überschriften je Funktionsbereich:
`- **FA-001** (Muss) Der Benutzer kann …`

**ADR:**

```
## ADR-xxx: <Titel>

- Status: Vorgeschlagen | Akzeptiert | Abgelöst durch ADR-yyy | Verworfen
- Datum: JJJJ-MM-TT

**Kontext:** …
**Entscheid:** …
**Alternativen:** …
**Konsequenzen:** …
```

Hat der Benutzer entschieden, ist der Status „Akzeptiert“. Ein ADR, den Claude vorschlägt und
der noch nicht bestätigt ist, hat den Status „Vorgeschlagen“.

**Architektur:** Fliesstext, Tabellen und Diagramme (z. B. Mermaid) in den vorgegebenen
Abschnitten. Verweist auf die IDs, aus denen sich etwas ergibt.

**Design:** Freie Beschreibung je Abschnitt (Logo, Schrift, Farben mit Hex-Werten).

**Glossar:** Tabelle

```
| Deutsch | Englisch (Code) | Bedeutung |
|---|---|---|
| Bereich | Workspace | Mandant, dem Aufnahmen gehören (FA-021) |
```

Ein neuer Fachbegriff wird zuerst im Glossar erfasst, erst danach im Code verwendet.
Datenbank-, API- und Klassennamen folgen dem Glossar. So gibt es keine uneinheitlichen
Übersetzungen. Taucht beim Programmieren ein Begriff auf, der fehlt: zuerst ins Glossar.

**Risiken:** Tabelle

```
| ID | Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme | Status | Bezug |
|---|---|---|---|---|---|---|
| R-001 | … | hoch / mittel / tief | hoch / mittel / tief | … | offen / behandelt / eingetreten / verworfen | QA-008, ADR-014 |
```

## Arbeiten mit Tickets

Sobald ein Ticket erstellt, gelesen oder umgesetzt werden soll, oder der Benutzer nur eine
Ticket-ID nennt: `references/tickets.md` in diesem Skill-Verzeichnis lesen und dem Ablauf dort
folgen. Welches Ticket-System, welches Team bzw. Projekt und welche Statusnamen gelten, steht in
der `CLAUDE.md` des Projekts. Fehlt diese Angabe, einmal nachfragen und vorschlagen, sie in der
`CLAUDE.md` zu ergänzen.
