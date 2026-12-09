# Doku-Website

Ergänzt `SKILL.md`. `docs/` mit Specs lässt sich als Website mit Navigation, Übersicht und
Suche veröffentlichen. Ein GitHub-Workflow baut die Seite mit Zensical und rollt sie per SSH
als nginx-Container mit Basic Auth hinter Traefik auf den VPS aus. Für die Website muss in
`docs/` nichts gepflegt werden: Navigation und Übersichtsseite entstehen beim Bauen aus den
Ordnern und den Überschriften der Dateien.

## Einrichten

Nur auf Wunsch des Benutzers. Beim ersten Anlegen von `docs/` einmal fragen, ob eine
Website gewünscht ist. Bestehendes nie überschreiben.

1. `assets/docs-site/` aus diesem Skill-Verzeichnis nach `docs-site/` im Projekt kopieren,
   samt `.gitignore`.
2. `assets/docs-site.yml` nach `.github/workflows/docs-site.yml` kopieren.
3. In `docs-site/zensical.toml` bei `site_name` den Projektnamen eintragen.
4. Dem Benutzer sagen, was er in GitHub unter *Settings → Secrets and variables → Actions*
   einrichten muss:
   - Secrets `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_SSH_KNOWN_HOSTS`, wie bei den anderen
     Deployments. Optional `VPS_SSH_PORT`.
   - Secrets `DOCS_USER` und `DOCS_PASSWORD` für den Login.
   - Variable `DOCS_HOST` mit der Domain, z. B. `docs.projekt.example.com`. Der DNS-Eintrag
     muss auf den VPS zeigen.
   Fehlt etwas davon, baut der Workflow die Seite trotzdem und überspringt nur das
   Deployment, mit einer Warnung.

## Ablauf im Workflow

Der Workflow läuft bei jedem Push auf `main`, der `docs/`, `docs-site/` oder den Workflow
ändert, und lässt sich auch von Hand starten.

- `python docs-site/build.py` kopiert `docs/` nach `docs-site/build/docs`. Es erzeugt die
  Navigation in der Reihenfolge der Nummern (`01_…` bis `09_…`, danach `specs/`), wobei die
  erste Überschrift jeder Datei den Titel gibt. Dazu kommt eine Übersichtsseite als
  Inhaltsverzeichnis, ausser `docs/index.md` existiert.
- `zensical build -f docs-site/build/zensical.toml` baut das HTML nach `docs-site/build/site`.
- Auf dem VPS landet alles unter `~/apps/<repo>-docs`: `site/`, `conf/` (nginx-Konfiguration
  und `htpasswd`), `compose.yml` und `.env`. Danach startet `docker compose` den Container im
  Netzwerk `proxy`.

## Lokal anschauen

Im Projekt-Root, mit Python:

```sh
pip install zensical
python docs-site/build.py
zensical serve -f docs-site/build/zensical.toml
```

`serve` beobachtet nur die Kopie in `docs-site/build/`. Nach Änderungen in `docs/` den
Befehl `build.py` erneut ausführen.
