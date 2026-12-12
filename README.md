# layered-docs

A way to keep a project's documentation short and true, written as a skill for coding agents
([Claude Code](https://claude.com/claude-code) and others that read `SKILL.md`).

Docs are layers of short pages, read top-down:

```
CLAUDE.md / AGENTS.md              what must never break, commands, how to work here
docs/README.md                     the whole project on one page
docs/features/<part>.md            one part
docs/features/<part>-<topic>.md    one strange thing inside a part
docs/background/<subject>.md       rare: how a very important decision was made
docs/ideas/<subject>.md            rare: research or a design, not built, not decided
```

A reader stops at the first layer that answers the question. Only what the code cannot say gets written
down, so there is little to go stale.

## Install

```bash
git clone https://github.com/shamruk/skills-layered-docs ~/.claude/skills/layered-docs
```

Update with `git -C ~/.claude/skills/layered-docs pull --ff-only`.

For another agent, clone into its skills folder.

## Use

Ask the agent in plain words:

- "Update the docs for this change."
- "Start docs for this project."
- "Migrate this project's docs to layered docs." Use your strongest model for this one.

## Files

- [SKILL.md](SKILL.md): the layers, reading, updating, and the writing rules.
- [migration.md](migration.md): read by the agent only when moving existing docs over.

MIT licence.
