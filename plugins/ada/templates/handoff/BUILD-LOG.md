# Build log

Owned by Ada, updated by Bob. One step's log: archived with the other handoff files when the step
finishes (`ada-handoff-init --archive`). Not committed; the PR description carries what PIE needs
to see.

## Current

- Step:
- Branch:
- State:

## Steps

### Step N — <title>

- Files changed:
- Decisions made during the build:
- Review findings and how they were resolved:
- Test result:
- PR:

## Known gaps

Out-of-scope items found in this step. Each entry becomes an Asana card when the PR opens, so a
person or an agent must be able to work from it with nothing but the card. Gaps from earlier steps
aren't copied here; they're in the archive and their PRs.

- Whoever finds a gap writes its entry, while the code is still open, and searches the repo for
  `Also uses this:`.
- An entry stands alone: full paths from the repo root, what a rule means and not only its number,
  no "see the PR" or "see KG-2".
- Never guess a decision.
- All seven headings every time, small gaps too (a phpcs count, a file over its P44 level). An
  answer may be as short as "None".
- One job per entry, with one file in `Change:` where possible. Split a gap when each part would
  work if merged alone. A fix that needs two files together stays one entry listing both.

Copy this layout for each gap, below the block. The `KG-n` and `Card:` lines aren't card text: the
card is everything from `Problem:` down. `KG-n` is temporary: once there is a card, its full ID,
`KG-<PROJECT>-<card ID>`, replaces it on the heading.

```text
### KG-1 — <what needs doing>

Card:

Problem:
<what goes wrong, where, and why it matters>

Source:
<the repo, and the PR it was found in (its URL goes in when the PR opens)>

Change:
<the full path from the repo root of each file to edit, the function, and exactly what to do there,
naming every value or place. No other file's path goes here>

Also uses this:
<other code that relies on what's changing (PHP, JavaScript, CSS, templates, hooks). If there is
none, what you searched for>

Done when:
<results a test can check, including what must still work. Describe the test the fix needs by what
it must prove, with no file path>

Leave alone:
<related work that isn't part of this card>

Decision needed:
<None, alone on the first line, when nothing is outstanding. Otherwise start with the question a
person has to answer>
```
