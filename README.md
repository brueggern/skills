# Skills

Personal skills, published as a plugin marketplace.

## arc42-workflow

Four skills for capturing requirements and bugs, documenting architecture in German, writing
English specs per functional area, and working through tickets that point at them.

### `arc42`

- A requirement or bug comes in through a ticket or straight in the session; both go through the
  same steps: take in → clarify → document → implement → close.
- Claude proposes one of three levels and names the next command; you decide:
  - **Quick-flow** for bugs and small changes that touch no requirement or decision. Skips the
    docs step (`/arc42-workflow:arc42 quick-flow NIC-21`).
  - **Normal** when the acceptance criteria fit comfortably into the ticket.
  - **Spec** for several roles or states, non-obvious edge cases, a new data model or a new
    interface. The ticket then links the spec section and names the new acceptance criteria.
- Under `docs/`, Zielsetzung, Architektur, Design and Glossar are single documents; Randbedingungen
  (`RB-`), Qualitätsziele (`QZ-`, ISO 25010), funktionale Anforderungen (`FA-`), ADRs (`ADR-`) and
  Risiken (`RISK-`) are one file per entry with a stable ID, e.g. `02_Randbedingungen/RB-001-backend-in-go.md`.
- Claude only records what you said, asks when something is unclear, and scaffolds `docs/` from the
  skill's templates if a project has none yet.
- Working on or creating a ticket, implementing something, `/spec` and `/spec-plan` start in plan
  mode: Claude reads and clarifies without changing anything, then presents a plan. When you approve
  it, the approval dialog lets you switch to auto mode. Quick-flow and capturing ideas in `docs/` run
  without plan mode.

Claude loads it on its own whenever requirements, bugs, `docs/` or tickets come up; you can also
call it as `/arc42-workflow:arc42`. It holds the shared rules (language, IDs, glossary) the spec
skills refer to. The ticket system, team/project and status names live in each project's
`CLAUDE.md`, not in the skill.

### Specs: `spec`, `spec-clarify`, `spec-plan`

One living spec per functional area in `docs/specs/<area>.md` (e.g. `job-postings.md`), in English
using the glossary's terms. A larger feature ticket changes the spec of its area; the git diff and
a line under "Changes" show what the ticket changed. The FA entries stay the short, prioritised
overview; the spec describes behaviour in detail and refers to their IDs. Acceptance criteria have
stable IDs per spec (`AC-1`, `AC-2`, …).

| Command | What it does |
| --- | --- |
| `/spec <ticket or area>` | Reads the ticket, `docs/` and the code, asks a few core questions, then creates or extends the spec and updates `docs/` (FA, glossary) with a change note. |
| `/spec-clarify <ticket, area or path>` | Checks coverage topic by topic and against FA, QZ, RB, ADR and the glossary, asks at most five questions per round with a recommended answer, and writes each answer straight into the spec. For a ticket it focuses on what the ticket changed. |
| `/spec-plan <ticket, area or path>` | In a fresh session: plans only the ticket's new or changed acceptance criteria against the current code. |

These three are invoked explicitly only — Claude never loads them on its own.

### In practice

Name the ticket (e.g. `NIC-42`) and Claude proposes a level:

- **Quick-flow** — a date shows in the wrong format: fix, PR, done. Docs and specs stay untouched.
- **Normal** — filter job postings by region: one new FA in `docs/`, a few acceptance criteria in
  the ticket, then implement.
- **Spec** — applications with statuses that applicants and employers see differently:
  `/spec NIC-42` → `/spec-clarify NIC-42` → new session: `/spec-plan NIC-42` → implement.

### Docs website

`docs/` including the specs can be published as a small wiki: navigation in the order of the
numbered sections, an overview page as table of contents, search and Mermaid diagrams. When
`docs/` is first created, Claude asks once whether you want it; it copies `docs-site/` and the
workflow `.github/workflows/docs-site.yml` into the project.

On every push to `main` that touches `docs/`, the workflow builds the site with
[Zensical](https://zensical.org) and deploys it over SSH to `~/apps/<repo>-docs` on the VPS:
an nginx container with basic auth behind Traefik. Navigation and overview are generated from
the folders and the first heading of each file at build time, so nothing needs to be maintained
by hand. It needs the secrets `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `VPS_SSH_KNOWN_HOSTS`,
`DOCS_USER`, `DOCS_PASSWORD` and the variable `DOCS_HOST` (the domain); without them it only
builds. Details in `plugins/arc42-workflow/skills/arc42/references/website.md`.

## Install

Globally, for your own machine:

```
/plugin marketplace add brueggern/skills
/plugin install arc42-workflow@skills
```

### Per project (works in Claude Code cloud sessions)

Cloud sessions don't see your personal plugins, so declare the marketplace and plugin in the
project's `.claude/settings.json` and commit it:

```json
{
  "extraKnownMarketplaces": {
    "skills": {
      "source": { "source": "github", "repo": "brueggern/skills" }
    }
  },
  "enabledPlugins": {
    "arc42-workflow@skills": true
  }
}
```

Then reduce the project's `CLAUDE.md` to what is specific to the project, for example:

```markdown
# Riffic

Kurze Projektbeschreibung.

## Arbeitsweise

Anforderungen, Doku und Tickets folgen dem Skill `arc42` (Plugin `arc42-workflow`).

## Tickets

- System: Linear, Team „Nicolas“, Projekt „Riffic“, Ticket-Präfix `NIC-`
- Statusnamen: Standard (Backlog, Todo, In Progress, In Review, Done)

## Projektspezifisch

- Branch-Ausnahmen in Cloud-Sessions, Deployment, lokale Umgebung …
```

## Local development

Clone the repo and symlink the skills into `~/.claude/skills/` instead of installing the
plugin — then editing a `SKILL.md` takes effect immediately, and the skill is versioned by
this repo:

```sh
git clone git@github.com:brueggern/skills.git ~/.agents/skills
for s in arc42 spec spec-clarify spec-plan; do
  ln -s ../../.agents/skills/plugins/arc42-workflow/skills/$s ~/.claude/skills/$s
done
```

Do one or the other, not both — symlinking *and* installing the plugin registers each command
twice.

## License

MIT
