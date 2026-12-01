# Skills

Personal skills, published as a plugin marketplace.

## spec-workflow

Two skills that split feature work into "decide what to build" and "decide how to build it",
each in its own session.

| Command | What it does |
| --- | --- |
| `/spec-new <feature name>` | Interviews you — scope, behaviour, data and interfaces, edge cases, errors, non-goals — then writes a specification to `docs/specs/NNN-<slug>.md` (or wherever the project keeps its specs). WHAT and WHY only, always in English, ending in acceptance criteria with an end-to-end verification step. |
| `/spec-plan <number, slug or path>` | Reads that specification, reads the code it touches, and produces an implementation plan for it. |

Both are invoked explicitly only — Claude never loads them on its own.

## arc42-workflow

One skill, `arc42`, for capturing requirements and bugs, documenting architecture in German, and
working through tickets that point at them.

- A requirement or bug comes in through a ticket or straight in the session; both go through the
  same steps: take in → clarify → document → implement → close. Call it with `quick-flow`
  (`/arc42-workflow:arc42 quick-flow NIC-21`) to skip the docs step for a bug or small change.
- Under `docs/`, Zielsetzung, Architektur, Design and Glossar are single documents; Randbedingungen
  (`RB-`), Qualitätsziele (`QZ-`, ISO 25010), funktionale Anforderungen (`FA-`), ADRs (`ADR-`) and
  Risiken (`RISK-`) are one file per entry with a stable ID, e.g. `02_Randbedingungen/RB-001-backend-in-go.md`.
- Claude only records what you said, asks when something is unclear, and scaffolds `docs/` from the
  skill's templates if a project has none yet.

Claude loads it on its own whenever requirements, bugs, `docs/` or tickets come up; you can also
call it as `/arc42-workflow:arc42`. The ticket system, team/project and status names live in each
project's `CLAUDE.md`, not in the skill.

## Install

Globally, for your own machine:

```
/plugin marketplace add brueggern/skills
/plugin install spec-workflow@skills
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
ln -s ../../.agents/skills/plugins/spec-workflow/skills/spec-new  ~/.claude/skills/spec-new
ln -s ../../.agents/skills/plugins/spec-workflow/skills/spec-plan ~/.claude/skills/spec-plan
ln -s ../../.agents/skills/plugins/arc42-workflow/skills/arc42    ~/.claude/skills/arc42
```

Do one or the other, not both — symlinking *and* installing the plugin registers each command
twice.

## License

MIT
