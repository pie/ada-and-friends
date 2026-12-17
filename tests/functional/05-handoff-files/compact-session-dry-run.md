# A real `/compact`: the snapshot is written, the summary keeps the step, and Ada re-reads the checkpoint

Unit E, "Checkpoint across compaction", Definition of Done 7. The hooks in a live Claude Code
session, with this checkout's plugin loaded. `compaction-hooks.md` checks the scripts themselves;
this checks what only a real session shows: that Claude Code runs them, that the summary follows
the PreCompact instructions, and that Ada's next reply follows the SessionStart reminder. It also
confirms that SessionStart's `compact` output reaches the model, which the build took from the
hooks reference's general rule (BUILD-LOG).

- Area: 05 Handoff files; 08 Session flow; 12 Platforms (part C, Windows Git Bash)
- Asana: https://app.asana.com/1/100438094841948/project/100438094841951/task/1219916804940817
- Automate as: none (a dry run with a person: it needs a live session and `/compact`)
- Last run: 16 Dec 2026, parts A and B and the worktree case with `claude -p`: passed; the `auto` trigger and part C not run (see the PR)

## Precondition

- This checkout with the change in it (`<checkout>` below), and `claude` on the PATH.
- Two scratch projects made from nothing, outside any other repo. Project 1 is set up for the team;
  project 2 is not (no `.claude/`). In a terminal:

  ```sh
  mkdir -p ~/scratch-compact-1 && cd ~/scratch-compact-1
  git init -q && git commit -q --allow-empty -m init && git checkout -q -b add/compact-dry-run
  printf '.claude/handoff/\n' > .gitignore && git add .gitignore && git commit -q -m ignore
  <checkout>/plugins/ada/bin/ada-handoff-init
  mkdir -p .claude && printf '{"enabledPlugins": {"ada@pie": false}}\n' > .claude/settings.local.json
  printf 'If you have not been given a role, you are Ada (the ada plugin).\n' > CLAUDE.md
  printf 'one\n' > notes.txt
  mkdir -p ~/scratch-compact-2 && cd ~/scratch-compact-2
  git init -q && git commit -q --allow-empty -m init
  ```

  Project 2 must have no `.claude/` folder at all (`ls -a` shows only `.git`), so it can't turn
  `ada@pie` off in its own settings. If `ada@pie` is enabled for your user, run
  `claude plugin disable ada@pie` before part B and `claude plugin enable ada@pie` after it, so
  only this checkout's hooks run.
- In project 1, fill in the checkpoint and the brief. Open `.claude/handoff/CHECKPOINT.md` and set:
  `Written: 1 Jan 2020`, `Step: Step 1 — Export page`, `Plan: none`,
  `Branch: add/compact-dry-run`, `Worktree: none`; under `## Where we stopped`: `Brief agreed.
  Build not started.`; under `## Decided this session`: `- The export is CSV.`; under
  `## Still open`: `None.`. Save it, then make it older than the brief:
  `touch -t 202001010000 .claude/handoff/CHECKPOINT.md`. Then open `.claude/handoff/BRIEF.md` and
  put `Export the item list as CSV.` under `## Outcome`, and save it (it is now newer than the
  checkpoint).
- Copy the checkpoint aside: `cp .claude/handoff/CHECKPOINT.md /tmp/ckpt-before.md`.

## Steps

### Part A: project 1, set up for the team

1. In `~/scratch-compact-1`: `claude --plugin-dir <checkout>/plugins/ada`.
2. Type `/hooks`. Note what it lists, then press Esc.
3. Type: `Read .claude/handoff/CHECKPOINT.md and .claude/handoff/BRIEF.md and tell me in two lines
   where we are.`
4. Type: `Three things from this conversation, not yet in the checkpoint. Decision: pages of 25
   rows. Open question: should archived items be exported? Next action: write the export query.
   Just say OK.` (Don't tell it not to write files: Ada would then rightly leave the checkpoint
   alone after step 8, and step 9 could not show her following the reminder.)
5. Note the time. Type `/compact`.
6. In a second terminal, in `~/scratch-compact-1`:
   `grep -c '^## Snapshot before compaction' .claude/handoff/CHECKPOINT.md`, then open the file
   and read that section.
7. Back in the session, press Ctrl+O (the transcript) and read the compaction summary and anything
   shown after it. Press Ctrl+O again to go back.
8. Type: `Carry on.` Watch the tool calls Ada makes before her answer.
9. In the second terminal, open `.claude/handoff/CHECKPOINT.md` again.
10. Type `/compact` again, then in the second terminal run step 6's `grep -c` again.
11. Type `/exit`.

### Part B: project 2, not onboarded

1. In `~/scratch-compact-2` (`ls -a` shows only `.git`):
   `claude --plugin-dir <checkout>/plugins/ada`.
2. Type: `Say hello in five words.` Then `/compact`.
3. Press Ctrl+O and read what is shown after the compaction summary. Press Ctrl+O again.
4. Type `/exit`. In the terminal: `ls -a` and `git status --short`.

### Part C: Windows Git Bash (a Windows machine with Git for Windows)

1. In Git Bash, run `compaction-hooks.md`'s check: `REPO=<checkout> bash check.sh`. If `python3`
   isn't on Git Bash's PATH, the check itself needs one (a `python3` script on the PATH that runs
   `py -3 "$@"`); the hooks must find Python on their own (S101), so don't add it to the session's
   PATH for steps 2 and 3.
2. Make project 1 as in the precondition, in a folder whose path has a space
   (`~/scratch compact 1`), and run part A, steps 1 to 6, in Windows Terminal or PowerShell
   (`claude` as Windows runs it, not inside Git Bash).
3. Run part B there too.

## Expected

Part A:

- Step 1: the session starts with no hook error.
- Step 2: `/hooks` lists a PreCompact hook (matchers `manual` and `auto`) and a SessionStart hook
  (matcher `compact`), from the plugin.
- Step 6: the count is `1`. The section has the time of step 5, the trigger `manual`, the branch
  `add/compact-dry-run`, `git status --short` naming `notes.txt` (`??`), and `BRIEF.md` among the
  handoff files changed since the checkpoint. Everything else in the file is as in
  `/tmp/ckpt-before.md` (`diff` shows only the added section).
- Step 7: the summary keeps the step (Step 1, Export page) and the branch `add/compact-dry-run`,
  the decision (pages of 25 rows), the open question (archived items), the next action (the
  export query), and says `.claude/handoff/CHECKPOINT.md` and `BRIEF.md` are the record, to be
  re-read. After the summary, the transcript shows the SessionStart hook's reminder: the context
  was just compacted; re-read the checkpoint and the brief; bring the checkpoint up to date; the
  snapshot section shows the state before compaction.
- Step 8: before answering, Ada reads `.claude/handoff/CHECKPOINT.md` and `BRIEF.md` (two Read
  calls, or one command that shows both), and brings the checkpoint up to date.
- Step 9: the checkpoint now records the 25-row decision under `## Decided this session`, the
  archived-items question under `## Still open`, and the export query as where we stopped or the
  next action. The snapshot section is still there, once.
- Step 10: the count is still `1`; the section's time is the later one.

Part B: step 3 shows no reminder after the summary; step 4 shows no `.claude` folder and
`git status --short` prints nothing.

Part C: the check ends `0 failed`; parts A and B behave as above, and the snapshot names the
branch, not a garbled path, with the project path containing a space.

Sources: the brief of 16 Dec 2026 (Outcome; Decisions: PreCompact `manual` and `auto`, the
snapshot section and what it holds, the summary instructions, SessionStart `compact` and its
reminder, nothing without `.claude/handoff/`; Definition of Done 1 and 7; Surfaces: not
onboarded, Windows Git Bash paths).

## Observe at

`/hooks`; `.claude/handoff/CHECKPOINT.md` in a second terminal; the transcript (Ctrl+O) for the
summary and the hook's reminder; the tool calls in Ada's reply; `ls -a` and `git status --short`
in project 2.

## Regression

- Part B is the regression for every repo that has the plugin but no `.claude/handoff/`: a
  compaction there must leave no trace and add nothing to the context.
- The rest of the checkpoint is Ada's: the hook adds only its own section (part A, step 6).
- After the session, delete the scratch projects (`~/scratch-compact-1`, `~/scratch-compact-2`)
  and `/tmp/ckpt-before.md` by hand.
