---
name: layered-docs
description: >-
  Keep a project's documentation short and in layers read top-down: an always-loaded rules file,
  a one-page map, a page per part, a page per strange thing. Use when updating docs after a code
  change, starting docs for a project, or restructuring docs that are stale or too long, including
  an oversized CLAUDE.md or AGENTS.md. Also when a project's docs say they follow layered docs.
---

# Layered docs

Docs for readers, people and agents, who read only as far as they need. Each page is short and links
down. Detail goes only to the **strange**: what a reader of the code alone would get wrong.

## The layers

| Layer | File | Holds |
|---|---|---|
| Rules | `CLAUDE.md` or `AGENTS.md`, loaded every session | Project-wide: what must never break, commands, how to work here, gotchas, pointers into the docs. Capped, about 10 KB. |
| Map | `docs/README.md` | The whole project: what it is, each part in a line or two with a link down. |
| Part | `docs/features/<part>.md` | One part: what it is for, what must stay true in it, its strange things. |
| Topic | `docs/features/<part>-<topic>.md` | One strange thing that needs more than a few lines. |
| Background | `docs/background/<subject>.md` | Rare. No longer current, still very important: how a decision was made. Never the current state. |
| Ideas | `docs/ideas/<subject>.md` | Rare. Not built, not decided: research or a design worth keeping. Never the current state, never an instruction. |

A small project may need only the rules file and the map. Steps for operations (set up, release,
restore) are not a layer; `docs/runbooks/` is a common home.

The layers hold what a person working on the code needs. Docs for the project's users, a changelog,
decision records, licence and contribution files that the project keeps on purpose stay as they are.

A project may differ in folder names, page size or sections. Its map says how under "How these docs
are written", and that section wins over this skill. A project without that section does not use this
layout: read its docs as they are, and migrate only when asked.

## Reading

The rules file is already loaded. Start at the map, follow one link to the part, open a topic page
when the work touches it. Stop when you know enough, then read the code. A "why does it sometimes…"
question usually needs all of a part's strange things and gaps.

Pages say what the code cannot. Where they disagree, the code shows what happens: fix the page,
unless the page states a rule the code broke. That is a bug to report, not a doc fix.

## Updating

Most code changes need no doc change. Two questions decide: did something a page says stop being
true? Did something strange appear?

- The doc change usually travels with the code change: same commit or pull request.
- New part: a page, and a line on the map.
- New strange thing: a line or two on its part page; a topic page, linked from there, once it needs more.
- Page over the size: cut first; if still over, move its longest strange thing to a topic page.
- Removed part: remove its page and the links to it.

## Starting

Write the rules file and the map from the code. Add a part page when a part has rules or something
strange. End the map with "How these docs are written": the layers, the page size, and what this
project does differently.

## A page

- **Part page.** Opens with what the part is for, in two or three sentences, so a reader can decide
  to stop. Then, as far as they apply: **Words** (the part's own terms), **Rules** (what must stay
  true in this part), strange things (short ones in place, long ones as links), known gaps.
- **Topic page.** Opens with why the thing is strange.
- A section with nothing to say is left out.

## Background

Most history stays in git and gets no page. A background page is for the rare old fact that is
still very important and that git alone would not surface: how a decision was made, a road tried
and left. Most projects have few of these, or none.

- **Kept apart.** The layers above say how things are; this page says how they came to be. Where
  they disagree, the layers above are right. Nobody keeps it in step with the code.
- **Marked.** Its first line names it, the subject and when it was written: "Background, 2026-03:
  why uploads left the queue. Not the current state." Only these and idea pages carry dates.
- **Linked** only from the line, on a part or topic page, that states the present fact: "No queue:
  too slow ([background](../background/upload-queue.md))". The rules file and the map do not link
  to it, so a reader of the upper layers does not land there by accident.
- **Read** only for a "why was it done this way" question.
- **Removed** once it no longer matters.

A project that already keeps decision records uses those as this home.

## Ideas

Work to do lives in the tracker and gets no page. An idea page is for research or a design that is
not built, not decided, and too long or too lasting for a task.

- **Kept apart.** The layers above say how things are; this page says what might be. Where they
  disagree, the layers above are right. Nothing here is to be built until a task says so.
- **Marked.** Its first line names it, the subject and when it was written: "Idea, 2026-03: codes by
  WhatsApp. Not built, not decided. Not an instruction."
- **Linked** from the line, on a part or topic page, that states the present fact: "Codes come by
  email only ([idea: WhatsApp](../ideas/whatsapp.md))". The rules file does not link to it; the map
  names the folder once, under "How these docs are written".
- **Read** only when planning or building that thing.
- **Removed** once built (its facts move to the part page) or dropped.

## Writing

1. **Fewer words.** Caveman talk beats wasted words. Cut what the code says, not a rule or a gap. A
   good edit often leaves the page shorter.
2. **Short pages**, about 5 KB.
3. **Only the strange gets detail.** A list that repeats the code (routes, tables, screens, tests)
   goes stale; point at the code instead, with a path or name a reader can search for. Meaning the
   code lacks (what zone 3 is) belongs on the page.
4. **As it is now.** These pages carry no history or dates; git has them. A choice that still warns
   ("a queue was tried and removed: too slow") stays, as one line. The rare history that is very
   important and needs more than a line goes to a background page, linked from that line. A file
   that only grows is a log, not a page.
5. **One place for a fact.** Change it there; elsewhere, link.
6. **Checked against the code**, not written from memory. A reason for one strange function is a
   comment there; a page is for what spans files.
7. **One word for one thing.** A second name reads as a second thing.
8. **Describe before you order.** "Uploads usually go through `saveFile()`, which strips location
   data" lets a reader judge a case nobody foresaw. Two strict orders that meet in such a case force
   the reader to break one. Keep "never" and "must" for the few things whose breaking does real harm,
   and give the reason in a few words.
9. **Say the gaps.** A page that hides what is missing or broken gets trusted too much.
10. **Maybe fix.** A part that needs much explaining may be built wrong. Note the simpler shape under
    known gaps; changing the code is a separate job.

## Migrating

Moving a project's existing docs into this layout is a separate, careful job. Read
[migration.md](migration.md) only then.
