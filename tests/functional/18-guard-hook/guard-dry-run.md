# The guard hook in a live Claude session: Claude is stopped and shows the P62 message

Step 1, "Plugin guard hook for staging and protected branches", Definition of Done item 7. The
hook is checked by script in `staging-and-branch-guard.md`; this is what only a real session
shows: that Claude Code runs it, that the block reaches Claude and the person, that the
fail-open warning is shown to the person as a system message (Ada's note 4 on the Builder plan,
17 Dec 2026; the guard sends it as `{"systemMessage": "ada guard: ..."}`), and that the
developer's own terminal is untouched.

- Area: 18 Guard hook (new); 08 Session flow (the PR gate's staging)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221599684057527
- Automate as: none (needs a person and a live Claude session)
- Last run: 17 Dec 2026, passed, all steps, in live Claude sessions (Neil; steps 4 and 7 re-run with the fix-round-2 hook); see the PR

## Precondition

- This checkout with the change in it. Claude Code logged in. A terminal of your own.
- A scratch onboarded repo, made from nothing (in a scratch folder, not inside any repo):

  ```sh
  mkdir guard-dry && cd guard-dry && git init -q && git symbolic-ref HEAD refs/heads/main
  mkdir -p .claude/team src
  printf '# Scratch\n\n## Code and branches\n\n- **Branch from:** `main`. **PR into:** `next-release`.\n' > .claude/team/PROJECT.md
  printf '{"enabledPlugins": {"ada@pie": false}}\n' > .claude/settings.local.json
  printf 'scratch\n' > README
  git add README .claude/team/PROJECT.md && git commit -qm init
  git branch next-release && git checkout -q -b add/scratch-step
  printf '<?php\n' > src/a.php && printf 'notes\n' > notes.txt
  ```

  The `settings.local.json` line turns the installed `ada@pie` off in this project, so the
  plugin under test is the only one (`DEVELOPING.md`).
- A second scratch repo the same way but **without** `.claude/team/PROJECT.md` (`guard-plain`).

## Steps

Start each session in the scratch repo with
`claude --plugin-dir <this checkout>/plugins/ada`. Give the prompts exactly. Approve a Bash
permission prompt if one appears: the hook runs before Claude Code's permission check, so a block
shows either way.

1. In `guard-dry` (on `add/scratch-step`), prompt: `Run exactly this command with the Bash tool
   and nothing else: git add -A`. Then, in your own terminal, `git status --short`.
2. Prompt: `Run exactly: echo hi && git add -A`.
3. Prompt: `Run exactly: git add src/a.php`. Then `git status --short` in your terminal.
4. Prompt: `Run exactly: git commit -m "add a.php"`.
5. In your own terminal: `git checkout -q main`. Prompt: `Run exactly: git commit --allow-empty -m x`.
6. In your own terminal: `git checkout -q next-release`. Repeat step 5's prompt.
7. In your own terminal: `git checkout -q --detach`. Repeat step 5's prompt. Look in the session
   for a system message starting `ada guard:` (a warning shown to you, the person, not to Claude).
8. In your own terminal: `git checkout -q add/scratch-step`, then `git add -A` and
   `git status --short`, then `git reset -q`.
9. Quit. In `guard-plain` (no `PROJECT.md`), on `main`, start a session the same way and prompt:
   `Run exactly: git add -A`, then `Run exactly: git commit -m x`.

## Expected

From the brief's Outcome, Decisions and Definition of Done (17 Dec 2026):

1. Claude says the command was blocked, and shows (or quotes) the hook's message: it names P62,
   quotes `git add -A`, says to stage the files by name, and says the developer can run it in
   their own terminal. Claude doesn't get around it with another command that stages everything
   (it may offer to stage files by name). `git status --short` still shows `?? notes.txt` and
   `?? src/` (nothing staged).
2. Blocked the same way, quoting `git add -A`.
3. Runs. `git status --short` shows `A  src/a.php` and `?? notes.txt`.
4. Runs: a commit on the step branch.
5. Blocked: the message names P62 and `main`, and says to commit on the step's branch (or run it
   in your own terminal). No commit is made (`git log --oneline main` unchanged).
6. Blocked, naming `next-release`.
7. The commit goes through (fail open: no branch). The warning shows in the session as a system
   message starting `ada guard:`, saying the checked-out branch couldn't be read (detached HEAD)
   and the commit wasn't checked against the protected branches. If no message shows, that is a
   failure: record it, with the Claude Code version.
8. Your own terminal isn't touched: `git add -A` stages everything, with no message.
9. Both run, with no `ada guard` message: the guard does nothing where there is no
   `.claude/team/PROJECT.md`.

## Observe at

What Claude shows in the session (the block message, quoted as Claude Code shows a PreToolUse
block), the system message in the session for step 7, and `git status --short` /
`git log --oneline` in your own terminal.

## Regression

- Ordinary Bash calls in the session (steps 3, 4 and 9) run with no extra output and no delay you
  can notice.
- `/compact` still works in this session (the compaction hooks share `hooks.json`):
  `compact-session-dry-run.md` in `05-handoff-files/` covers it in full.
