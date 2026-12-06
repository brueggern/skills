# Arbeiten mit Tickets

Ergänzt den Ablauf in `SKILL.md`. Unabhängig vom Ticket-System (z. B. Linear oder YouTrack):
Welches System, welches Team bzw. Projekt und wie die Status dort heissen, steht in der
`CLAUDE.md` des Projekts. Die Statusnamen unten sind die Standardbezeichnungen; abweichende
Namen aus der `CLAUDE.md` haben Vorrang. Fehlt die Angabe, einmal nachfragen und vorschlagen,
sie in der `CLAUDE.md` zu ergänzen.

## Ticket erstellen

- Vorher prüfen, ob es das Ticket schon gibt (Suche nach Stichworten und IDs).
- Dem Projekt zuordnen, im Text auf die IDs aus `docs/` verweisen.
- Titel kurz und als Tätigkeit formuliert, z. B. „Aufnahme starten und stoppen“.
- Priorität aus der Anforderung: Muss → High, Soll → Medium, Kann → Low.
- Mit Spec (Stufe „Spec“): statt ausgeschriebener Abnahmekriterien den Abschnitt in
  `docs/specs/<area>.md` verlinken und die neuen oder geänderten AC-IDs nennen.

## Status

Backlog → Todo → In Progress → In Review → Done.
Verworfene Tickets auf *Canceled*, doppelte auf *Duplicate* setzen statt löschen.
*In Progress* erst nach der Klärung (Schritt 2 im Ablauf), *Done* erst nach Abnahme bzw. Merge.

## Branches und Commits

- Ein Branch pro Ticket. Name: Ticket-ID in Kleinbuchstaben plus kurzes Stichwort, höchstens
  20 Zeichen, z. B. `nic-21-backend`. Keine langen, vom Ticket-System vorgeschlagenen
  Branch-Namen.
- Arbeiten ohne Ticket (z. B. reine Doku) auf einem sprechend benannten Branch, z. B.
  `docs-export`.
- Jede Commit-Message nennt die Ticket-ID und ist auf Englisch, z. B.
  `NIC-12: Start and stop recording`.
- Gibt die Umgebung einen Branch vor (z. B. in Cloud-Sessions) oder regelt die `CLAUDE.md`
  Ausnahmen, gilt das.

## Abschliessen

Nach Push bzw. Pull Request das Ticket auf *In Review* setzen und den Link zum Branch oder PR
im Ticket ergänzen. Abnahmekriterien aus der Klärung stehen im Ticket bzw. in der Spec, Entscheide in `docs/`.
