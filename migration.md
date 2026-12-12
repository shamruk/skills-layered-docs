# Migrating a project to layered docs

**This is important work.** The pages you write are what every later agent reads first; one wrong
sentence gets repeated in their work for months. Use a top-tier model, such as Claude Fable, for this
and for any subagent that writes pages. If you are not one, or cannot tell, say so before starting.

Read [SKILL.md](SKILL.md) first. The aim is not to move the old text: it is to write a few true pages
and let most of the old text go.

A branch, and one change the owner can review, is usual. In a big project the part pages are
independent and can be written in parallel; the map is best written by one author at the end.
Changing code is a different job; adding or correcting a comment is the usual exception.

## Steps

1. **Look at what exists.** The always-loaded file, every Markdown file, long comments, a wiki if
   there is one. Note sizes. Delete nothing yet.
2. **List the parts from the code**, not from the old docs: what a person would name when asked "what
   is in here?". If the owner is reachable, the list is worth showing them before writing.
3. **Write the part pages.** Start from the code and use old docs as hints. Check each sentence about
   the code against the code. A part with no rules and nothing strange needs only its line on the map.
4. **Write a topic page** where a strange thing outgrew a few lines on its part page.
5. **Write the map** from the first lines of the part pages, and end it with a short "How these docs
   are written" section: the layers, the page size, and anything this project does differently.
6. **Slim the always-loaded file.** Keep every instruction to agents, whatever its subject, in the
   owner's words; a rule about one part can move to that part's page. Move description down a layer.
   Show the owner this file's diff on its own.
7. **Remove the old files that are in git**, in the same change, once every fact in them has a home
   or was dropped on purpose. Leave a wiki or anything outside git to the owner. Search code, scripts
   and CI for the old paths and fix them.

## Where an old fact goes

| The old text is | It goes |
|---|---|
| True, and the code alone would mislead | A part or topic page |
| The reason for one strange piece of code | A comment at that code |
| A rule or outside fact the code cannot show (a policy, a limit, who decides) | Kept, in the owner's words; listed for the owner if you could not confirm it |
| A claim about the code you could not confirm | Left off the pages, listed for the owner |
| Old docs and code disagree, and the code may be the stale side | The page says what the code does and names the disagreement as a gap; listed for the owner |
| Steps a person follows | A runbook |
| A choice that still warns (a road tried and left) | One line on its page |
| How a very important decision was made, when one line cannot hold it (rare) | A background page, linked from that line |
| Other history, a decision record, a changelog | Left in place if the project keeps it on purpose (ask if unsure); otherwise dropped |
| A to-do | The project's tracker if it has one; otherwise left in place and listed for the owner |
| Research or a design for something not built, worth keeping | An idea page, linked from the line that states the present fact |
| A repeat of what the code says | Dropped |
| A key, password or token | Not carried over. It stays in git history: tell the owner, who may want to replace it |

## Checks before you finish

- Pages are near the page size, and every link resolves.
- Every part page is linked from the map; every topic page from its part.
- A cold read, if you can start one: give an agent with no context two or three real questions. It
  starts from the rules file and the map and may read down and into the code. Fix the page where it
  got lost.
- Tell the owner what was dropped, what could not be confirmed, and the "Maybe fix" notes you wrote.
