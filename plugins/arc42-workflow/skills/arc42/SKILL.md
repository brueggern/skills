---
name: arc42
description: Ablauf für Anforderungen, Bugs und Architekturdokumentation unter docs/ (Zielsetzung, Randbedingungen RB-, Qualitätsziele QZ-, funktionale Anforderungen FA-, ADR-, Architektur, Glossar, Risiken RISK-, Specs unter docs/specs/) und für das Arbeiten mit Tickets. Verwenden, sobald der Benutzer Ideen, Anforderungen, Bugs, Randbedingungen, Qualitätsziele, Technologie- oder Architekturentscheide, Fachbegriffe oder Risiken schildert, wenn Dokumente unter docs/ gelesen oder geändert werden, wenn ein Ticket erstellt werden soll oder wenn der Benutzer nur eine Ticket-ID nennt (z. B. „NIC-21“) – auch wenn er den Skill nicht ausdrücklich erwähnt. Mit dem Argument „quick-flow“ wird die Dokumentation übersprungen (für Bugs und kleine Anpassungen).
argument-hint: "[quick-flow] [Ticket-ID oder Beschreibung]"
---

# Anforderungen, Architektur und Tickets

Dieser Skill hält einen bewährten Ablauf fest: Anforderungen und Bugs kommen über ein Ticket
oder direkt in der Session herein, werden geklärt, unter `docs/` mit stabilen IDs dokumentiert
und dann umgesetzt. So bleibt nachvollziehbar, woher jede Anforderung und jeder Entscheid stammt.

Projektspezifisches (Ticket-System, Team, Projekt, Statusnamen, Branch-Ausnahmen, Deployment)
steht in der `CLAUDE.md` des Projekts und hat Vorrang vor diesem Skill.

**Zuerst prüfen: Plan-Modus.** Geht es darum, ein Ticket zu bearbeiten oder zu erstellen oder
etwas umzusetzen, und ist es kein Quick-Flow, dann ist der allererste Schritt, noch vor jedem
Lesen, der Aufruf von EnterPlanMode (ist das Werkzeug nur als „deferred“ gelistet, zuerst mit
ToolSearch `select:EnterPlanMode` laden). Gibt es das Werkzeug nicht, gilt dasselbe ohne
Plan-Modus: nichts ändern, den Plan im Chat zeigen und auf die Freigabe warten. Ausnahmen und
was im Plan steht: Abschnitt „Plan-Modus“.

## Grundsätze

- **Sprache:** Gesprochen und dokumentiert wird auf Deutsch. Specs (`docs/specs/`), Code,
  Bezeichner, Datenbankschema, API, Commit-Messages und Code-Kommentare sind auf Englisch und
  verwenden die englischen Begriffe aus dem Glossar.
- **Schreibweise:** Umlaute ä, ö, ü verwenden (nicht ae, oe, ue). Kein Eszett, immer „ss“.
- **Nur dokumentieren, was der Benutzer gesagt hat.** Eigene Ideen klar als *Vorschlag*
  kennzeichnen und erst nach Bestätigung übernehmen. Die Doku soll die Entscheide des Benutzers
  zeigen, nicht die von Claude. Das gilt auch für englische Namen im Glossar.
- **Nachfragen statt raten:** Bei Unklarheiten oder Widersprüchen zu bestehenden Einträgen kurz
  nachfragen. Was offen bleibt, kommt in den Abschnitt „Offene Fragen“ des betroffenen Dokuments.
- **Einfach halten:** sicher, aber ohne unnötige Komplexität. Keine zusätzlichen Bibliotheken
  ohne Rückfrage.
- **Der Benutzer lernt mit:** Claude macht kurze Vorschläge mit den wichtigsten Konsequenzen,
  der Benutzer entscheidet. Keine langen Optionslisten.
- **Nach jeder Erfassung committen und pushen**, damit nichts verloren geht.

## Ablauf

Derselbe Ablauf gilt, ob eine Anforderung oder ein Bug über ein Ticket hereinkommt oder direkt
in der Session geschildert wird. Jedes Ticket wird in einer eigenen Session umgesetzt.

1. **Aufnehmen.** Bei Tickets und Umsetzungen im Plan-Modus (siehe unten).
   - *Über Ticket* (der Benutzer nennt eine Ticket-ID): Ticket samt Kommentaren lesen, dazu die
     referenzierten Stellen in `docs/` und den betroffenen Code.
   - *Direkt in der Session:* die betroffenen Stellen in `docs/` und im Code lesen. Prüfen, ob es
     schon ein Ticket dazu gibt. Ist ein Ticket-System konfiguriert und soll umgesetzt werden,
     kurz fragen, ob ein Ticket angelegt werden soll.
2. **Klären.** Zuerst die Stufe wählen (siehe unten). Dann Umfang und offene Punkte mit dem
   Benutzer klären: Claude macht kurze Vorschläge, der Benutzer entscheidet und gibt die
   Abnahmekriterien vor. Abnahmekriterien kommen ins Ticket (falls vorhanden), Entscheide in
   `docs/`.
3. **Dokumentieren** (siehe „Eine Aussage erfassen“). Danach committen und pushen.
   Schildert der Benutzer nur Ideen und will noch nichts umsetzen, endet der Ablauf hier.
4. **Umsetzen.** Erst jetzt das Ticket auf *In Progress* setzen und auf einem eigenen Branch
   umsetzen, mit Tests und Pull Request.
5. **Abschliessen.** Nach Push bzw. Pull Request das Ticket auf *In Review* setzen und den Link
   zum Branch oder PR im Ticket ergänzen. Auf *Done* erst, wenn der Benutzer abgenommen hat bzw.
   der PR gemergt ist.
6. **Rückfluss.** Ergeben sich bei der Umsetzung neue oder geänderte Anforderungen, in `docs/`
   nachführen und im Ticket referenzieren.

Die Reihenfolge ist wichtig: Wer vor der Klärung loslegt, baut oft das Falsche.

### Stufen

Claude schlägt in Schritt 2 eine Stufe vor und nennt den nächsten Befehl; der Benutzer entscheidet.

- **Quick-Flow:** Bugs und kleine Anpassungen, die keine Anforderung und keinen Entscheid ändern.
  Schritt 3 entfällt, Schritt 2 fällt knapp aus, eine Spec wird nicht angefasst. Ruft der
  Benutzer den Skill mit `quick-flow` auf (z. B. `/arc42-workflow:arc42 quick-flow NIC-21`) oder
  sagt er „Quick-Flow“ bzw. „ohne Doku“, gilt diese Stufe. Ändert sich doch eine Anforderung
  oder ein Entscheid, das kurz erwähnen und in `docs/` nachführen.
- **Normal:** Die Abnahmekriterien passen bequem ins Ticket (eine Handvoll, offensichtliche
  Randfälle). Ablauf wie oben, ohne Spec.
- **Spec:** Mehrere Rollen oder Zustände, nicht offensichtliche Randfälle, neues Datenmodell
  oder neue Schnittstelle. Schritte 2 und 3 übernehmen `/spec <Ticket>` und danach
  `/spec-clarify <Ticket>`; in einer neuen Session plant `/spec-plan <Ticket>` die Umsetzung,
  dann geht es mit Schritt 4 weiter. Das Ticket verlinkt den Abschnitt der Spec und nennt die
  neuen oder geänderten Abnahmekriterien (AC-IDs).

### Plan-Modus

Wird ein Ticket bearbeitet oder erstellt oder soll etwas umgesetzt werden, ruft Claude **als
Erstes, noch vor dem Lesen, EnterPlanMode** auf (ausser der Plan-Modus ist schon aktiv). Der
Grund: Erst klären, dann ändern. Der Benutzer sieht den ganzen Plan, bevor etwas geschrieben,
committet oder im Ticket-System angelegt wird. Dasselbe
gilt für `/spec` und `/spec-plan`. Ausgenommen sind Quick-Flow und das reine Erfassen von Ideen in
`docs/`, weil dort laufend geschrieben und committet wird.

Im Plan-Modus ändert Claude nichts: kein Schreiben in `docs/`, keine Commits, keine Änderung am
Ticket. Aufnehmen und Klären (Schritte 1 und 2) finden hier statt. Der Plan enthält die gewählte
Stufe, die Abnahmekriterien, die geplanten Einträge in `docs/` mit IDs, beim Erstellen den
Ticket-Text (Titel, Beschreibung, Priorität) und die Umsetzungsschritte mit Tests. Ergibt die
Klärung die Stufe „Spec“, endet der Plan mit der Empfehlung `/spec <Ticket>`, statt die
Umsetzung zu planen.

Den Plan mit ExitPlanMode vorlegen. Seine letzte Zeile lautet: „Bei der Freigabe kannst du in
den Auto-Modus wechseln.“ Claude kann den Modus nicht selbst wechseln; das bietet der
Freigabe-Dialog an. Nach der Freigabe folgen Schritt 3 (Doku, Abnahmekriterien ins Ticket bzw.
Ticket anlegen) und die Schritte 4 bis 6.

Details zu Tickets (erstellen, Status, Branch-Namen, Commits) stehen in `references/tickets.md`
in diesem Skill-Verzeichnis. Lesen, sobald ein Ticket im Spiel ist.

## Dokumentstruktur

| Ort unter `docs/` | Inhalt | Form | Präfix |
|---|---|---|---|
| `01_Zielsetzung.md` | Kurzer Text: was, für wen, welches Problem. Stakeholder | Dokument | – |
| `02_Randbedingungen/` | Vorgegebene Einschränkungen: technisch, organisatorisch, rechtlich | Datei pro Eintrag | `RB-` |
| `03_Qualitätsziele/` | Qualitätsziele mit Qualitätsmerkmal nach ISO 25010 | Datei pro Eintrag | `QZ-` |
| `04_Funktionale_Anforderungen/` | Was das System können muss | Datei pro Eintrag | `FA-` |
| `05_ADR/` | Architecture Decision Records | Datei pro Eintrag | `ADR-` |
| `06_Architektur.md` | Kontext, einfache Bausteinsicht, Datenmodell, Deployment | Dokument | – |
| `07_Design.md` | Logo, Schrift, Farben. Optional, nur bei Projekten mit Oberfläche | Dokument | – |
| `08_Glossar.md` | Fachbegriffe Deutsch ↔ Englisch (Code) | Dokument | – |
| `09_Risiken/` | Projekt- und technische Risiken | Datei pro Eintrag | `RISK-` |
| `specs/` | Spec pro Funktionsbereich, auf Englisch (Skills `spec`, `spec-clarify`, `spec-plan`) | Datei pro Funktionsbereich | – |

Die Nummern sind fest, auch wenn ein optionales Dokument fehlt.

**Dateinamen** für Einträge: ID plus kurzer Titel in Kleinbuchstaben, mit Bindestrichen,
z. B. `02_Randbedingungen/RB-001-backend-in-go.md`. Vorlagen für jeden Eintragstyp liegen in
`assets/vorlagen/` in diesem Skill-Verzeichnis.

**Gibt es noch kein `docs/`** (oder fehlen einzelne Dokumente), die Dokumente aus `assets/docs/`
nach `docs/` im Projekt kopieren. `07_Design.md` nur anlegen, wenn das Projekt eine Oberfläche
hat (im Zweifel fragen). Die Ordner entstehen mit dem ersten Eintrag. Bestehendes nie
überschreiben.

**Doku-Website:** `docs/` samt Specs kann als Website mit Navigation und Basic Auth auf den VPS
ausgerollt werden. Beim ersten Anlegen von `docs/` einmal fragen, ob das gewünscht ist,
und sonst nur auf Wunsch einrichten. Anleitung in `references/website.md` in diesem
Skill-Verzeichnis. Die Navigation entsteht beim Bauen aus den Ordnern, neue Einträge
brauchen dafür nichts.

## Eine Aussage erfassen

1. **Zuordnen:** Passenden Ort wählen. Vorher die bestehenden Einträge lesen (bei Ordnern
   zumindest die Dateinamen und die naheliegenden Dateien), damit nichts doppelt erfasst wird
   und Widersprüche auffallen.
2. **Mehrere Orte:** Betrifft eine Aussage mehrere Orte (z. B. ein Technologie-Entscheid ist ein
   ADR *und* eine Randbedingung), an allen ablegen und gegenseitig per ID referenzieren
   (Feld „Bezug“ bzw. „siehe ADR-004“).
3. **Neue Fachbegriffe** zuerst im Glossar erfassen (siehe unten).
4. **Kurz zurückmelden**, was wo mit welcher ID erfasst wurde. Offene Punkte nennen.
5. **Committen und pushen.** Commit-Message auf Englisch, mit Ticket-ID falls vorhanden,
   z. B. `Docs: add FA-012 export recordings` oder `NIC-12: Document export requirements`.

## Regeln für IDs und Einträge

- **Fortlaufend und stabil:** dreistellige Nummer (`RB-001`, `QZ-001`, `FA-001`, `ADR-001`,
  `RISK-001`). Die nächste Nummer ist die höchste im Ordner plus eins; verworfene Einträge zählen
  mit. IDs werden nie neu vergeben oder umnummeriert, weil Tickets, Commits und andere Dokumente
  darauf verweisen. Auch der Dateiname ändert sich nach dem Anlegen nicht mehr.
- **Verwerfen statt löschen:** Datei behalten und unter dem Titel vermerken:
  `- Status: verworfen am 2026-12-01 – <Grund>`. Bei ADRs den Status „Verworfen“ bzw.
  „Abgelöst durch ADR-xxx“ setzen; der neue ADR nennt im Kontext, welchen er ablöst.
- **Kurz und prüfbar formulieren.** Funktionale Anforderungen als „Der Benutzer kann …“ bzw.
  „Die App muss …“. Qualitätsziele möglichst messbar (Zahl, Einheit, Bedingung).
- **Priorität** bei funktionalen Anforderungen angeben, sofern bekannt: **Muss**, **Soll**,
  **Kann**. Nicht selbst festlegen; fehlt sie, nachfragen oder die Zeile weglassen.
- **Änderungen vermerken:** Spätere Änderungen im Text festhalten, z. B.
  „(ergänzt am 2026-11-28 mit NIC-53, ADR-047)“. Datum im Format JJJJ-MM-TT.

## Formate

**Zielsetzung:** Ein kurzer Text (wenige Sätze) statt vieler Unterkapitel. Darunter die
Stakeholder als Tabelle (`| Stakeholder | Rolle / Erwartung |`), am Schluss „Offene Fragen“.

**Randbedingung** (`assets/vorlagen/RB.md`): Titel, Kategorie (Technisch, Organisatorisch oder
Rechtlich), Bezug, Beschreibung, Offene Fragen. Beispiel:

```
# RB-001: Backend in Go

- Kategorie: Technisch
- Bezug: ADR-001

Das Backend wird in Go geschrieben. Der Kunde gibt das vor, weil sein Betriebsteam Go-Dienste
bereits betreibt.

## Offene Fragen
```

**Qualitätsziel** (`assets/vorlagen/QZ.md`): Titel, Qualitätsmerkmal nach ISO 25010, Bezug,
Beschreibung, Offene Fragen. Merkmale: Funktionale Eignung, Leistungseffizienz, Kompatibilität,
Interaktionsfähigkeit (Benutzbarkeit), Zuverlässigkeit, Sicherheit, Wartbarkeit, Flexibilität
(Übertragbarkeit), Betriebssicherheit.

**Funktionale Anforderung** (`assets/vorlagen/FA.md`): Titel, Funktionsbereich, Priorität, Bezug,
Anforderung als „Der Benutzer kann …“, Offene Fragen. Der Funktionsbereich ersetzt die frühere
Gruppierung unter Überschriften. Die FA bleibt kurz; gibt es eine Spec des Funktionsbereichs,
beschreibt diese das Verhalten im Detail und verweist auf die FA-ID.

**ADR** (`assets/vorlagen/ADR.md`): die gewohnte ADR-Struktur mit Status und Datum, dann die
Abschnitte Kontext, Entscheid, Alternativen, Konsequenzen. Status: Vorgeschlagen | Akzeptiert |
Abgelöst durch ADR-yyy | Verworfen. Hat der Benutzer entschieden, ist der Status „Akzeptiert“;
ein ADR, den Claude vorschlägt und der noch nicht bestätigt ist, ist „Vorgeschlagen“.

**Architektur:** Ein Dokument mit Kontext, einfacher Bausteinsicht, Datenmodell und Deployment.
Fliesstext, Tabellen und bei Bedarf Mermaid-Diagramme. Verweist auf die IDs, aus denen sich
etwas ergibt. Nicht mehr Tiefe als nötig.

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

**Risiko** (`assets/vorlagen/RISK.md`): Titel und freier Text. Keine feste Struktur; sinnvoll
sind, was passieren kann, wie wahrscheinlich und schlimm es ist, die Massnahme und Bezüge.
