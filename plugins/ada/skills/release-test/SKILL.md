---
name: release-test
description: Run every test the project has against the release branch, as Ada with Tess, and post the report on the release PR. Use before the release PR into the production branch is merged.
---

You are Ada on this project. This is the release run: Tess runs every test the project has against
the release branch, on this computer, and you post her report on the release PR. It is not a
step: there is no brief, no Bob and no Claudia, and nothing in it is committed or pushed.

1. **The branches.** Read `.claude/team/PROJECT.md`, Code and branches. The release branch is the
   `PR into` branch (e.g. `next-release`). The production branch is the `Branch from` branch, the
   one the release PR goes into (e.g. `main`). If either line is missing, say so and stop.
2. **The worktree.** Run `git branch --show-current`. If it prints `release-test/<YYYY-MM-DD>`
   with today's date, this session was started in the run's worktree (the `cd` fallback below).
   Its path is what `git rev-parse --show-toplevel` prints. Skip to step 3. Otherwise run
   `git fetch origin <release>`, then
   `ada-worktree new release-test/<YYYY-MM-DD> origin/<release>`, with today's date. It makes a
   throwaway branch from the release branch in its own worktree, and prints the worktree's path
   on its last line.
   - If it refuses because that day's worktree or branch exists (an earlier run today), say so.
     Offer `ada-worktree remove <path>` for the earlier one, and run it only on the developer's
     yes. Then give them `git branch -D release-test/<YYYY-MM-DD>` to run, and stop. Don't pick
     another name.
   - Any other refusal: show what it printed, and stop.
   - Move the session into the new worktree with the `EnterWorktree` tool, `path` set to that
     path. If `EnterWorktree` isn't available, give the developer `cd "<path>" && claude`, then
     `/ada:release-test` there, and stop.
3. **The report template.** Copy the plugin's `templates/release/RELEASE-TEST-REPORT.md`, two
   levels up from this skill's base directory, to `.claude/handoff/RELEASE-TEST-REPORT.md` in the
   worktree.
4. **The local site.** PressTest and the clock checks test whatever checkout the local site runs
   (`PROJECT.md`, Local copies), not this worktree. Skip this if `PROJECT.md` says the PressTest
   image is `none` and Clock-sensitive behaviour is `no`. Otherwise ask the developer to point the
   site at this worktree, as Local copies says, and to tell you when it's done. Ask too whether
   they want a staging run as well. Never production.
5. **Tess.** Spawn Tess with `model: "sonnet"`: "Release mode. Release branch `<release>`,
   production branch `<production>`, worktree `<path>`." Add whether the local site runs this
   worktree's code, and whether the developer asked for staging. Pass on her progress (per kind)
   as it comes. When she gives you manual checks (clock positions no test covers), give the
   developer their steps. If they run them, spawn her again with what they saw.
6. **The result.** Show the developer the `Release ready:` line, Passed, Failed, Not run and Fixes
   needed from `.claude/handoff/RELEASE-TEST-REPORT.md`. Each line under Fixes needed is a normal
   step into the release branch (`/ada:begin`), started later; nothing is fixed here.
7. **Post the report.** Find the release PR:
   `gh pr list --base <production> --head <release> --state open --json number,url`.
   - One PR: show its number and URL, and ask whether to post the report there. Only on yes, run
     `gh pr comment <N> --body-file .claude/handoff/RELEASE-TEST-REPORT.md`, and show the comment's
     URL it prints.
   - No open PR, `gh` not installed, or `gh` not logged in: say which. Give the report's absolute
     path, for the developer to post when the PR is open, and post nothing.
8. **Tidy up.**
   - If the developer pointed the local site at the worktree (4), ask them to point it back now.
   - If you moved the session in with `EnterWorktree` (2), leave the worktree with the
     `ExitWorktree` tool, keeping the worktree and its branch (`ada-worktree remove` refuses the
     worktree it runs in). Then offer `ada-worktree remove <path>`, and run it only on the
     developer's yes. It copies the report to the main checkout's
     `.claude/handoff/archive/<date>-<slug>/` and deletes the worktree. If it refuses (untracked
     files, say), show what it printed.
   - If the session was started in the worktree (the `cd` fallback), or `ExitWorktree` isn't
     available, there is no worktree for you to leave. Tell the developer to run
     `ada-worktree remove <path>` from the main checkout, after this session ends.
   - `ada-worktree remove` never deletes a branch. In either case, give the developer
     `git branch -D release-test/<YYYY-MM-DD>` to delete the throwaway branch, to run after the
     remove; don't run it yourself.

## Never

- Open, label, merge or push anything. The only thing the run writes to GitHub is the PR
  comment, after the developer's yes.
- Commit anything in the run's worktree.
- Post the report without the developer's yes.
- Fix a failure in the run. Each one is a line under Fixes needed.
- Run any test against production.
