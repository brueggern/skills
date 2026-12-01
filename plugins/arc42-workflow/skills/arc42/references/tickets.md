# Arbeiten mit Tickets

Der Ablauf ist unabhängig vom Ticket-System (z. B. Linear oder YouTrack). Welches System,
welches Team bzw. Projekt und wie die Status dort heissen, steht in der `CLAUDE.md` des
Projekts. Die Statusnamen unten sind die Standardbezeichnungen; abweichende Namen aus der
`CLAUDE.md` haben Vorrang.

## Was braucht Doku, was nicht

- **Grössere Anforderung über ein Ticket:** wie jede andere Anforderung in `docs/` erfassen
  (FA, QA, ADR, RB, Risiken, Glossar …). Das Ticket verweist im Text auf die IDs.
- **Bugfix oder kleine Anpassung:** direkt umsetzen, ohne Doku. Nur wenn sich dabei eine
  Anforderung oder ein Entscheid ändert, in `docs/` nachführen.

## Ticket erstellen

- Vorher prüfen, ob es das Ticket schon gibt (Suche nach Stichworten und IDs).
- Dem Projekt zuordnen, im Text auf die IDs aus `docs/` verweisen.
- Titel kurz und als Tätigkeit formuliert, z. B. „Aufnahme starten und stoppen“.
- Priorität aus der Anforderung: Muss → High, Soll → Medium, Kann → Low.

## Status

Backlog → Todo → In Progress → In Review → Done.
Verworfene Tickets auf *Canceled*, doppelte auf *Duplicate* setzen statt löschen.

## Ablauf pro Ticket

Jedes Ticket wird in einer eigenen Session umgesetzt. Nennt der Benutzer nur eine Ticket-ID:

1. **Lesen:** Ticket samt Kommentaren lesen, dazu die referenzierten Stellen in `docs/` und den
   betroffenen Code.
2. **Klären:** Umfang und offene Punkte mit dem Benutzer klären. Claude macht kurze Vorschläge,
   der Benutzer entscheidet und gibt die Abnahmekriterien vor. Abnahmekriterien kommen ins
   Ticket, Entscheide in `docs/`. Bei Bugfixes und kleinen Anpassungen darf dieser Schritt knapp
   ausfallen.
3. **Umsetzen:** Erst jetzt das Ticket auf *In Progress* setzen und auf dem Ticket-Branch
   umsetzen, mit Tests und Pull Request.

Die Reihenfolge ist wichtig: Wer vor der Klärung loslegt, baut oft das Falsche, und der
Status *In Progress* soll erst gelten, wenn klar ist, was gebaut wird.

## Branches und Commits

- Ein Branch pro Ticket. Name: Ticket-ID in Kleinbuchstaben plus kurzes Stichwort, höchstens
  20 Zeichen, z. B. `nic-21-backend`. Keine langen, vom Ticket-System vorgeschlagenen
  Branch-Namen.
- Arbeiten ohne Ticket (z. B. reine Doku) auf einem sprechend benannten Branch.
- Jede Commit-Message nennt die Ticket-ID und ist auf Englisch, z. B.
  `NIC-12: Start and stop recording`.
- Gibt die Umgebung einen Branch vor (z. B. in Cloud-Sessions) oder regelt die `CLAUDE.md`
  Ausnahmen, gilt das.

## Abschliessen

Nach Push bzw. Pull Request das Ticket auf *In Review* setzen und den Link zum Branch oder PR
im Ticket ergänzen. Auf *Done* erst, wenn der Benutzer die Arbeit abgenommen hat bzw. der PR
gemergt ist.

## Rückfluss

Ergeben sich bei der Umsetzung neue oder geänderte Anforderungen, in `docs/` erfassen (mit
Änderungsvermerk, z. B. „(ergänzt am 2026-11-28 mit NIC-53)“) und im Ticket referenzieren.
