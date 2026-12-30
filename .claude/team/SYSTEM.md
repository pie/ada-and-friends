# How Ada and friends behaves

Drafted by `/ada:onboard` from the code and its history; **corrected by a developer**. Anything
marked *(unverified)* is a reading of the code nobody has confirmed yet. The team trusts this file,
so a wrong line here becomes wrong code: fix it, don't work round it.

Line numbers are as of release 0.6.0 (`d7a274b`, `origin/main`). Paths under `bin/`, `skills/`,
`agents/`, `templates/` and `extras/` are in `plugins/ada/`.

## The model

This repo is a Claude Code plugin marketplace, not a site. There is no database and no server.
What it "stores" is files in *other* repos (the onboarded projects) and labels and PRs on GitHub.

- **The marketplace and the plugin.** `.claude-plugin/marketplace.json:2` names the marketplace
  `pie`; it lists one plugin, `ada`, at `./plugins/ada` (`marketplace.json:7-8`). The version lives
  only in `plugins/ada/.claude-plugin/plugin.json:3`; `marketplace.json` has none. The marketplace
  installs straight from `main` (`DEVELOPING.md:134-136`, `release.yml:4-5`).
- **Skills** (`skills/*/SKILL.md`): `begin`, `pickup`, `bughunt`, `design`, `onboard`, `check-pr` are
  commands (`/ada:begin` etc.); `planning`, `standards`, `standards-data`,
  `standards-tests`, `standards-accessibility`, `efficiency` are loaded or preloaded, not commands
  (`DEVELOPING.md`, Layout). `design` (Iris) runs in the main session, usually loaded by Ada from
  `begin` or `planning`. Its Write DESIGN.md steps are in `design/write-design.md`, read only when
  needed.
- **Agents** (`agents/*.md`): `bob`, `claudia`, `tess`, spawned as `ada:bob` etc.
  (`DEVELOPING.md:52`, `skills/begin/SKILL.md`, Direct Bob, Claudia and Tess). Each has a `tools:` allowlist
  (`agents/bob.md:6`, `agents/claudia.md:6`, `agents/tess.md:6`). Tess's also has `ToolSearch` and
  the Claude in Chrome tools (`mcp__claude-in-chrome__*`), for local checks the developer asks her
  to run (`agents/tess.md`, Running local checks yourself).
- **Subagents and the canvas.** No agent's `tools:` list has Artifact, so only the main session
  (Ada, and Iris in `skills/design/SKILL.md`) reaches a Design artifact. Bob, Claudia and Tess
  work from `.claude/handoff/DESIGN.md` instead, with token values from the project's root
  `DESIGN.md`. Don't add Artifact to an agent to change this.
- **Scripts** (`bin/`): on the Bash PATH while the plugin is enabled (`DEVELOPING.md:44,55`):
  `ada-brief`, `ada-plan`, `ada-size`, `ada-handoff-init`, `ada-worktree`, `ada-onboard`, `prod-wp`, `presstest`. Each is bash,
  and `ada-brief`, `ada-plan`, `ada-onboard` and `ada-size` also have Python 3.8+ heredocs.
- **Templates** (`templates/`): `handoff/` (the role handoff files), `plan/PLAN.md`, `repo/`
  (everything `/ada:onboard` copies into a project, including `PROJECT.md`), and `DESIGN.md` (the
  skeleton Iris fills to create a project's root `DESIGN.md`; no script copies it).
- **Extras** (`extras/`): `ada-clock-extension/`, the Chrome extension. `ada-clock extension` copies it
  to `~/.config/ada-clock/chrome-extension/` and Chrome loads it from there; no script reads it at
  runtime except that one.

State the scripts read and write, in an onboarded project:

| State | Written by | Read by |
|---|---|---|
| `.claude/team/PROJECT.md` "Brief approval" section (`**Approvers:**`, `**Trusted:**`, optional `**Re-approval triggers:**`, optional `**Areas:** defaults kept (<name>, <date>)` (read only by `ada-onboard check`; `policy()` and `read_areas()` ignore it), optional areas table `\| Area \| Slug \| Approved by \|`; the repo template has the seven starter rows inside an HTML comment, where they are ignored) | the developer; `/ada:onboard` offers the starter table to edit and writes the agreed one out of the comment, or the `defaults kept` line when they keep one area; `/ada:begin` offers it once to a project with neither (`begin/approval.md`, The areas note) | `ada-brief` `policy()` (`bin/ada-brief:229-245`) reads Approvers and Trusted, and checks the optional areas table through `read_areas()`, which `areas` and `who <area>` read; `ada-onboard check` (`bin/ada-onboard:436-443`) reads the `defaults kept` line; Ada runs `ada-brief areas` and `who <area>...` (`skills/begin/approval.md`, Getting the brief approved; `design-step.md` for the design area's approvers) and reads the triggers (Amending an approved brief) |
| `PROJECT.md` `**Branch from:**` / `**PR into:**` | the developer | `ada-plan` (`bin/ada-plan:75-93`, `111`); `ada-brief overlap` (`branches()`) |
| `.claude/handoff/*.md` (BRIEF, BUILD-LOG, CHECKPOINT, DESIGN, FINDINGS, REVIEW-*, TEST-*), one set per checkout: the main checkout and each step's worktree | `ada-handoff-init` copies; roles fill (DESIGN: Iris) | the roles (DESIGN only when it says `Status: agreed`) |
| `BUILD-LOG.md` Known gaps entries (the layout is in `templates/handoff/BUILD-LOG.md`, and nowhere else) and `PROJECT.md` `**Known gap cards go in:**` (Asana project and section) and `**Known gap prefix:**` (the `<PROJECT>` in card names, `KG-<PROJECT>-<card ID>`) | whoever finds a gap; the `Source:` URL, the `Card:` line and the full ID in place of `KG-n` by Ada at the PR gate. The prefix line: onboarding, or Ada at the PR gate when it is missing. The `Known gap cards go in:` line: the developer, at onboarding, or Ada when it and a "Known issues live in" project are both missing | Claudia (`agents/claudia.md`, item 16); Ada (`pr-gate.md`, Known gap cards); no script |
| `CHECKPOINT.md` `- Branch:` (the branch alone) and `- Worktree:` | Ada, at session end | `ada-worktree check` (`Branch:`), `ada-worktree list` (`Step:`); `/ada:begin` and `/ada:pickup` run `check` before reading the checkpoint |
| `.claude/worktrees/<slug>/`: one git worktree per step, in the main checkout, git-ignored | `ada-worktree new` (from `/ada:begin` or `ada:planning`; from `/ada:check-pr` for a PR's `check-pr/pr-<N>-<short sha>`, with git hooks off); removed by `ada-worktree remove` | git; `ada-worktree list`; Claude Code's `EnterWorktree` |
| `.gitignore` lines (`.claude/handoff/`, `.claude/worktrees/`, local config) | `ada-onboard gitignore`; its `--list` is the list | `ada-worktree new`, which copies the lines that name a file into a new worktree |
| `.claude/handoff/plan/DESIGN-<task id>.md` | Iris, in a plan: the only handoff design file she writes then, and `.claude/handoff/DESIGN.md` stays the template (`skills/design/write-design.md`); the project's root `DESIGN.md` is written at agreement, as in a step | Ada, who copies it to `.claude/handoff/DESIGN.md` when a unit that names it is built (`skills/planning/SKILL.md`) |
| `DESIGN.md` at the repo root: the project's design system, in the DESIGN.md format (spec `version: alpha`: YAML front matter tokens, then the spec's 8 `##` sections). Committed in the PR of the step that builds from the design | Iris, from `templates/DESIGN.md`, when a design is agreed: created if missing, else new tokens added; an existing token changed or removed only with the developer's yes, recorded in the handoff `DESIGN.md`. Linted with the version pinned in `skills/design/write-design.md` when `npx` is available | Iris first (Look first); Bob, Claudia and Tess for token values; `/ada:onboard` sets `Design guide: DESIGN.md` when it exists |
| `.claude/handoff/archive/<name>/` | `ada-handoff-init --archive` / `--archive-plan` (`bin/ada-handoff-init:25-51`); `ada-worktree remove`, into the main checkout's, as `<YYYY-MM-DD>-<slug>/` | people |
| `.claude/handoff/plan/PLAN.md` and `plan/<task>.md`, in the main checkout only (the first entry of `git worktree list --porcelain`, printed by `ada-worktree main`) | `ada-plan init` / `briefs` (`bin/ada-plan:58-64`, `225-248`); Ada adds "Building in `<worktree path>`; the live brief is there." under a unit's title when its build starts | `ada-plan`, `ada-brief submit`, `ada-handoff-init --archive-plan`, from any worktree |
| `.claude/briefs/<task>.md`, `.claude/briefs/<epic>-plan.md` (committed) | `ada-brief submit` (`bin/ada-brief:1292-1330`) | `ada-brief status`/`body`/`submit` via `git show` and `git log` (`git_show()`, `bin/ada-brief:294-296`; `approved_version()`, `:463-467`; `since`, `:1437`) |
| `brief-approved` label on the draft PR (a brief without `Areas:`), or one `approved:<slug>` label per area on `Areas:` | `submit` creates them (`create_labels`); an approver adds their area's, by hand; `submit` removes `brief-approved` when re-approval is needed (`bin/ada-brief:1359`), and only the labels of the areas an amendment sends back | `approval()` (`bin/ada-brief:593-604`), from `status`'s path for a brief without `Areas:` (`:1494-1521`), `area_state()` (`:684-726`) and `submit` (`after_submit`, `:1009-1122`) |
| Amendments table of the brief (five columns: `Date`, `What changed (old → new)`, `Why (evidence)`, `Re-approval`, `Agreed by`) | Ada, with the developer's yes (`templates/handoff/BRIEF.md`) | `compare()` (`bin/ada-brief:374-395`); `render_body` (`amendments_table()`, `:325-333`); Claudia and Tess read `Agreed by` |
| A brief's `Areas: <slug>, ...` and `Author: @<login>` header lines (after `Approval:`; the template's `<…>` prompts read as none) | Ada (`skills/begin/approval.md`, Getting the brief approved): `Areas:` from what the brief changes, checked against `ada-brief areas`, left as the prompt with no areas table; `Author:` from `gh api user`, always; an amendment adds an area it sends the brief back to (Amending an approved brief) | `ada-brief` `brief_areas()` and `brief_author()` (in `brief_py()`), for `submit` (labels, area path), `status` (area path; `Author:` for the exemption), `body` (one line per area) and `compare` (the `areas:` line) |
| PR comment listing the Amendments rows added since approval | `submit`, when the approval is kept (`allowed_comment()`, `bin/ada-brief:1020-1031`, in `after_submit`; posted at `:1352`) | the approver |
| `<!-- ada-brief: <path> -->` marker in the PR body | `render_body` (`bin/ada-brief:896`) | `ada-brief status` (`bin/ada-brief:1432-1435`) |
| `.claude/team/.template-hashes` (`<copied\|declined\|removed> <sha256> <path>`; `removed` marks a template the project deleted, with the sha its line held) | `ada-onboard files` / `refresh` (`bin/ada-onboard:106-132`) | `ada-onboard files` and `refresh` |
| `.claude/settings.json` | `ada-onboard settings` (`bin/ada-onboard:339-406`) | Claude Code |
| `.claude/team/prod.env` | the developer | `prod-wp`; `ada-onboard settings` (SSH host to deny, `bin/ada-onboard:340-343`) |
| `PROJECT.md` `**PressTest image:**` and `**PressTest staging:**` (first code span, else first word), `**PressTest shared suites:**` (every code span, else the words); `none` or a `<prompt>` means none | the developer, at onboarding | `presstest` (`bin/presstest`, `project_line` and `project_list`) |
| `PROJECT.md` `**Kind:**` (`product` or `site`) and `**Knowledge base:**` (the folder's path, or `none`), read the same way; no Kind line, `site`, `none` or a `<prompt>` switch nothing on | the developer, at onboarding (`/ada:onboard`, steps 4 and 5) | `ada-onboard check` (`bin/ada-onboard:445-474`); Grace (`/ada:bughunt`, Intake and step 7); Ada (`begin/SKILL.md`, Direct Bob, Claudia and Tess, item 3, sends her to `begin/knowledge-base.md`; `pr-gate.md`, steps 3 and 5); Claudia (`agents/claudia.md`, item 13) |
| A product's knowledge-base folder (default `knowledge-base/`: `README.md`, `INDEX.md`, `config.json` with `asana.projectName`, `asana.projectGid`, `issues/`), committed | `ada-onboard kb` creates it from `templates/knowledge-base/` (`bin/ada-onboard:241-278`); `/ada:onboard` fills `config.json`; Grace (`/ada:bughunt` step 7): entries and `INDEX.md`, left uncommitted in the main checkout; Ada (`begin/knowledge-base.md`): a support card's entry and `INDEX.md` in the step's worktree before Claudia's review, committed in the PR | `ada-onboard check` (`config.json`'s `{{KEY}}`s); Grace, Intake; Ada and Claudia (`asana.projectGid`, the entry); people |
| `.claude/team/local.env` (`LOCAL_URL`, `PRESSTEST_*`, `PRESSTEST_STAGING_*`, `PRESSTEST_ENV_<NAME>` (the project's own settings, passed to local `presstest run` only; the project's tests mustn't print the values), `ADA_CLOCK_ADAPTER`, `LOCAL_WP_PATH`, `LOCAL_WP`, `ADA_CLOCK_LOCAL_SITE`; git-ignored, other keys ignored) | each developer; `ada-onboard clock` appends `ADA_CLOCK_ADAPTER`, `LOCAL_WP_PATH` and `LOCAL_WP` when they have no value (`bin/ada-onboard:476-494`), and `ada-onboard local-wp` appends `LOCAL_WP_PATH`, and `LOCAL_WP=wp` when the repo is inside the site's root, the same way (`:495-630`), both through `env_add` (`:171-183`) | `presstest` (`bin/presstest`, the local.env parser); `ada-clock`; `ada-onboard clock` and `local-wp`; Tess and Iris read `LOCAL_URL` |

## What fires when

The plugin has three hooks, registered in `hooks/hooks.json` (no change to a project's settings):
two for compaction and a guard before each Bash command. It has no cron or webhooks, and a plugin
has no install or update hook (`DEVELOPING.md:84`). Everything else runs because a skill tells Ada
to run a script, or a person runs it, or (in this repo only) a push to `main` runs the Release
workflow.

**Around a compaction** (`hooks/hooks.json`; each command is `bash "${CLAUDE_PLUGIN_ROOT}/hooks/<script>"`,
so a checkout that lost the exec bit, as on Windows, still runs):

- **PreCompact** (`manual` and `auto`) runs `hooks/precompact-snapshot`. In a project with
  `.claude/handoff/CHECKPOINT.md` (the project is the git top level of `cwd` from the hook's JSON,
  else `CLAUDE_PROJECT_DIR`: in a worktree step `CLAUDE_PROJECT_DIR` can still be the main checkout)
  it writes a `## Snapshot before compaction` section at the end
  of the checkpoint (time, trigger, branch, `git status --short` capped at 20 lines, the handoff
  files changed since Ada last wrote the checkpoint), replacing any earlier one and putting the
  checkpoint's modified time back. It prints instructions for the compaction summary on stdout:
  keep the step, branch, decisions, open questions and next action, and re-read the checkpoint and
  the brief afterwards.
- **SessionStart** (`compact`) runs `hooks/session-start-compact`. In a project with
  `.claude/handoff/` (the git top level of the JSON's `cwd`, or of the current folder when it has
  none, else `CLAUDE_PROJECT_DIR`) it prints a reminder (stdout, added to Claude's context) to re-read the
  checkpoint and the brief and bring the checkpoint up to date.
- Neither blocks anything: both always exit 0. PreCompact prints and writes nothing when the
  project has no `CHECKPOINT.md`, no git, no Python 3.8+, or unreadable input. SessionStart prints
  nothing when the project has no `.claude/handoff/`; without Python it takes the current folder
  as `cwd`.
  Neither uses `jq`. There is no PostCompact hook: its output doesn't reach the model.

**Before a Bash command** (`hooks/hooks.json`, PreToolUse, matcher `Bash`, timeout 10 s, so a
hung guard fails open): `hooks/pretooluse-git-guard` enforces P62 in every Claude session,
subagents and developers' own chats included, never in a terminal.

- It reads `tool_name`, `tool_input.command` and `cwd` from the hook's JSON. It splits the command
  with Python's `shlex` into segments at `&&`, `||`, `;`, `|`, `&`, `(`, `)` and new lines, after
  dropping line continuations, comments and heredoc bodies (`without_heredocs`, `segments`). A
  comment is a `#` that starts a word outside quotes and runs to the end of its line, so the next
  line is still a segment; a `#` inside a word is part of it. A `<<` opens a heredoc only outside
  quotes, backslash escapes and comments (`scan_line`); a quote left
  open makes the command one it can't parse, so it fails open with a warning. A redirection
  (`>`, `2>&1`, `<<EOF`) is dropped with its target and a number word just before it, so the
  segment quoted in a block message is the command without it.
  In each segment it reads past `NAME=value` words and git's global options; `-C` paths are
  joined to `cwd` as git joins them (`git_call`).
- Only `git add`, `git stage` and `git commit` are looked at. The staging rule is `sweeps`; the
  branch rule reads the checked-out branch (`git symbolic-ref --short -q HEAD`) and `PROJECT.md`'s
  `Branch from` and `PR into` with `ada-plan`'s regexes (`PR into` defaults to `next-release`).
  Git runs only for a segment that is one of those, so other commands cost two Python starts (the
  bash version probe, then the guard): about 73 ms in all.
- It acts only when the repo's top level (of `cwd` plus the `-C` paths) has
  `.claude/team/PROJECT.md`; elsewhere it prints nothing and exits 0. When `git rev-parse` fails,
  the top level is the nearest folder above with a `.git` entry (`onboarded_root`,
  `root_without_git`).
- Block: the reason on stderr (``ada guard (P62): blocked `<segment>` …``), exit 2. Claude Code
  shows it to Claude, and the command doesn't run.
- Fail open, exit 0 with one line on stdout, the hook JSON `{"systemMessage": "ada guard: …"}`
  (`warn`), which Claude Code shows to the person; a plain stdout line isn't shown, not even in
  the transcript view. Several warnings share the one message, a line each. The cases: unreadable
  input or a non-Bash payload, a command `shlex` can't parse, no Python 3.8+ (checked from the
  current folder in bash), git failing (`ada guard: git failed in <root>, nothing checked`), a
  detached HEAD or no `Branch from` line (commits only; the staging rule still runs), or an
  internal error. Each is printed only in an onboarded repo.
- `--decide '<command>' [<branch> <production> <release>]` runs the same decision with fixed
  facts, for tests.

**A step, from `/ada:begin`** (`skills/begin/SKILL.md`, with `checkpoint.md`, `design-step.md`,
`approval.md`, `knowledge-base.md`, `pr-gate.md` and `requirements.md` beside it, read only when the step needs
them, to keep Ada's context small):

1. Session start: read `PROJECT.md`; load `ada:efficiency`; `ada-handoff-init` if `.claude/handoff/`
   is missing; `ada-worktree check` before reading a checkpoint (on `other`, `EnterWorktree` to that
   branch's worktree, or name it and stop; on exit 2, show the developer the `Branch:` line and
   rewrite it as the name alone once they confirm; on either, a step whose PR is merged or closed is
   archived by Ada on the developer's yes, with `ada-worktree remove` for a `.claude/worktrees/`
   worktree and `ada-handoff-init --archive` here); archive a finished step with
   `ada-handoff-init --archive` in the main checkout (in a step's worktree, send the developer to
   the main checkout and stop); in the main checkout, `ada-worktree list` and an offer of `ada-worktree remove` for
   each finished step under `.claude/worktrees/`, one yes each; `ada-plan status` if the main
   checkout's plan is under way; for a new step, `ada-worktree new <branch> <base>` (for a fix
   after a bughunt, the developer first picks the `bughunt/*` worktree from `ada-worktree list`,
   and Ada copies its `FINDINGS.md` into the new worktree before reading it) then
   `EnterWorktree` (`path`), or `cd "<path>" && claude` and stop, unless the session is already in a
   worktree with no step on the step's branch; check the branch; `ada-onboard refresh`; the areas note (step 11, `approval.md`: once, when `ada-onboard check` prints `missing  areas table`, that is when
   `PROJECT.md` has neither an areas table nor an `Areas: defaults kept` line, it offers the starter
   set and commits the answer with the step's first commit). No step facts in auto-memory.
2. Brief (Your three jobs; `design-step.md`): one PR or a plan; `.claude/handoff/BRIEF.md` with an
   `Expected review:` level. In Direction mode Ada first pins down the requirements as
   `requirements.md` says: rounds of numbered questions, about 7 at most a round, each with a
   recommended answer; code facts looked up (a Sonnet Explore agent), not asked; no brief while an
   assumption is open (each answered or accepted, accepted ones marked in Decisions). Iris follows it
   for standalone `/ada:design`, recording accepted assumptions under "The problem" in the handoff
   `DESIGN.md`, and asks her in-step design questions in the same round format. Then, once "done"
   is pinned down, Ada applies the design test (begin, The design step); when it passes she offers
   the design step and loads `ada:design`, and finishes the brief from `.claude/handoff/DESIGN.md`.
   The same test runs again if undesigned UI turns up during the build. A plan (`ada:planning`)
   is for work that doesn't fit one PR: each unit is a thin vertical slice through every layer it
   touches (behind a setting that is off until it is whole, where it would change what a customer
   sees or what other projects get), a wide refactor splits as expand / migrate / contract, and a
   unit fits when its brief's `Expected review:` is small or medium (a large one is split); the
   level is on the unit's brief, not in `PLAN.md`'s Units table, whose columns `ada-plan` reads.
   Before the brief is confirmed, `ada-brief overlap` with its expected files; Ada fills
   `Overlaps:` and stops for the developer on any overlap.
3. Approval (`approval.md`): `ada-brief areas`; with an areas table Ada writes the brief's
   `Areas:` (the slugs it touches) and, always, `Author:` (`gh api user`), then runs
   `ada-brief who <areas>` (`ada-brief who` with no table). On `required <login>` she names the
   approvers of each `needs <slug>:` area, `ada-brief submit <task> <base>` opens a draft PR,
   and the session stops until `ada-brief status` says `approved`; its `area <slug>: …` lines
   say which areas wait, and on whom. When `who` says an area needs approval and the step has a
   design, she asks the developer to share the artifact with the design area's approvers (the
   catch-all's without one; `design-step.md`). After approval, Ada checks each amendment against
   the re-approval triggers, records `not needed` or `needed: <area>, ...` in its row
   (`needed: <trigger>` with no table), adding a missing area to `Areas:`, and runs
   `ada-brief submit`: `(approval kept)` carries on; `(approval reset: <slug>, ...)` or
   `(approval reset)` stops for approval again (`approval.md`, Amending an approved brief).
4. Build (Direct Bob, Claudia and Tess): Tess plan-and-write, Bob (plan then build), Claudia review, fix rounds
   (Bob fresh; Claudia re-review on Sonnet; Tess for test items), Tess run on Sonnet. Every Agent call names its model from begin's table; one without `model:`
   falls back to the agent file's Opus. Bob runs on Sonnet for a small step with no fragile area
   (moved up to Opus if the review shows it was harder), and `Budget: lean` in `PROJECT.md` adds
   `effort: "medium"` to the Opus spawns. In a product (`Kind: product` with a `Knowledge base:`
   folder), when the brief's Asana task is a card from the support project (`config.json`
   `asana.projectGid`), Ada (`knowledge-base.md`) writes or updates its knowledge-base entry in
   the worktree once every `UI not specified:` line says `none` or the brief covers that UI (item
   3's design check; a return to design or to Bob starts item 3 again) and before Claudia's
   review, and records it, or why none was needed, on a `Knowledge base:` line in `BUILD-LOG.md`.
   Claudia's item 13 (Docs still true) makes a missing
   entry, or one whose Cause, Solution or status doesn't match the fix, Should Fix; Ada fixes it,
   not Bob.
5. Session end at each phase break (Session end): `CHECKPOINT.md`, then `/ada:pickup` in a fresh
   session.
6. PR gate (`pr-gate.md`): `ada-size <base>`; `ada-brief overlap --gate` (the branch's changed and
   untracked files), any new overlap to the developer; summary (for a product, the knowledge-base
   entry written or updated, or why none was needed); on yes, commit with role trailers
   (Commits and credit; a product's knowledge-base entry in Ada's own commit), push, `PR.md` from
   the PR template including the `## Squash commit` section (`## Built`'s `Knowledge base:` line
   filled for a product with a knowledge base folder, deleted otherwise), then
   `gh pr create` or `ada-brief ready "<title>" .claude/handoff/PR.md` if a draft PR exists; then
   one Asana card per known gap, or a link to an open one, with the links added to `BUILD-LOG.md`
   and the PR (Known gap cards).
   Nobody on the team merges.

**`/ada:pickup`** (`skills/pickup/SKILL.md`) runs begin's Session start, `ada-worktree check` before
reading the checkpoint (on `other`, `EnterWorktree` or stop; on exit 2, the `Branch:` line is
confirmed with the developer; a finished step is archived on their yes, as in begin), re-checks
`ada-brief status` if the brief is `awaiting approval` or was approved and its draft PR hasn't been
made ready (`ada-brief ready` replaces the PR body, after which `status` says `not-submitted` and the
PR review is the gate), where a second line `amended since approval; no re-approval needed` means
carry on and the `area <slug>: …` lines name the areas still waiting, and `ada-plan status` for
the main checkout's plan.

**`/ada:bughunt`** (`skills/bughunt/SKILL.md`) is Grace's read-only hunt, from Intake to
`FINDINGS.md`. Only when `PROJECT.md` says `Kind: product` with a `Knowledge base:` folder (the
same reading as `ada-onboard check`: no `Kind:` line, `site`, `none` or a `<prompt>` switch nothing
on), two steps run that a site never sees. Intake checks the folder's `INDEX.md` and `issues/`
first, and a `resolved`, `workaround` or `fixed-in-release` entry that fits the report, checked
against the customer's version, ends the hunt; otherwise the hunt goes on as in a site. Step 7
runs for every bughunt, including one that ended at Intake or found "not a bug": it writes or
updates an entry (and `INDEX.md` for a new one) in the main checkout's knowledge-base folder,
never in a `bughunt/<slug>` worktree, left uncommitted for the developer; `FINDINGS.md` "Known
issue?" names the entry that matched and the file written or updated.

**`/ada:check-pr <PR> [commit]`** (`skills/check-pr/SKILL.md`; `review.md` for Claudia and
`testing.md` for Tess beside it, `templates/check-pr/PR-CHECK.md` for the report) checks a PR the
team didn't build. Bob isn't in it, and nothing is fixed, committed or pushed.

1. Ada reads the PR with `gh pr view --json` and named fields, never `comments` or `reviews` yet.
   The base SHA comes from `gh api repos/{owner}/{repo}/pulls/<N>` (`gh` 2.46.0 has no
   `baseRefOid`). She fetches `refs/pull/<N>/head`, and the diff runs from the merge base of that
   SHA and the commit checked, to the commit: a merged PR's base branch already holds the change.
2. It stops, with nothing made, when the commit isn't in the PR, when `PROJECT.md` isn't there at the
   merge base (`/ada:onboard`), or when the PR tracks anything under `.claude/handoff/` or makes
   `.claude`, `.claude/team`, `.claude/handoff`, `.claude/team/local.env` or
   `.claude/settings.local.json` a symlink. `ada-handoff-init` keeps handoff files that are already
   there, and `ada-worktree new` writes through a symlink.
3. `ada-worktree new check-pr/pr-<N>-<short sha> <sha>` with `core.hooksPath` set to `/dev/null`
   through `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0` and `GIT_CONFIG_VALUE_0`. With a tracked hooks
   folder, git otherwise runs the PR's `reference-transaction` and `post-index-change` hooks. Git
   before 2.31 ignores those variables, so she first checks that `git config` sees the setting, and
   stops if it doesn't.
   `ada-worktree remove` and Tess's git commands in that worktree run the same way.
4. The session stays in the developer's checkout (no `EnterWorktree`), so the PR's `CLAUDE.md` and
   settings aren't loaded. The team's files are read at the merge base, with `git show`.
   Each of the three files tells its role never to type text from the PR into a command: a name goes
   through a quoted heredoc into a variable, and a report's heredoc ends with `END_<commit>`. The PR
   argument has to be a number or a `github.com` PR link before any command runs.
5. Claudia (Opus) reviews by SHA, runs none of the PR's code, and writes `REVIEW-FEEDBACK.md`, whose
   first line is `Safe to run: YES` or `Safe to run: NO` and whose last section is `To test`. Only
   then does Ada read the PR's comments and reviews.
6. On `NO`, or for a fork, the developer decides whether the PR's code runs. Then Tess (Sonnet) runs
   the unit suite and `To test`, and writes `TEST-REPORT.md`.
7. Ada writes the verdict in `PR-CHECK.md`, and the comment in `PR-COMMENT.md`. On the developer's
   yes she posts that file, once, with `gh pr comment --body-file`. All four files are in the
   worktree's `.claude/handoff/`, where `ada-worktree remove` archives them.

**A release of this plugin** (`.github/workflows/release.yml`), on every push to `main`
(`:13-16`): see Fragile areas, The release workflow.

## Fragile areas

### ada-brief: brief approval through GitHub

How it works:

- `who` with no arguments (`bin/ada-brief:1247-1261`): reads `PROJECT.md` through `policy()`
  (`:229-245`), which runs `brief_py`'s readers: `approval_section()` finds `## Brief approval`
  with a regex, and `logins()` the `- **Approvers:**` / `- **Trusted:**` bullets. A value starting
  `none` means empty; otherwise every `@login` is taken, lowercased. Other bullets in the section,
  such as `- **Re-approval triggers:**`, are not read. `policy()` also runs `read_areas()`, so a bad
  areas table stops `who`, `status`, and `submit` to an existing PR (after its push), with exit 2.
  No section prints `not-needed` plus the `NO_SECTION` warning on stderr (`:223`, `:1249`). Then
  `gh api user` gives the login (`me()`). `ADA_BRIEF_REQUIRE=1` forces `required` (`:1255`).
- The areas table (`| Area | Slug | Approved by |`) in the Brief approval section is read by
  `read_areas()` (`:581-592`) and checked by `table_areas()` (`:520-575`). `read_areas()` passes
  the section through `strip_comments(..., keep_newline=True)` first, so a table inside an HTML
  comment is ignored and a line ending in a comment stays its own line rather than joining the
  table's header (`approved_sections()`, `amendments()` and `show()` call it without
  `keep_newline`, which removes the newline after `-->`). The Approvers and Trusted lines are
  read from the section as it is. The rules: the section's one table, that header, a
  `|---|---|---|` line, three cells a row, one row whose Area ends
  `(catch-all)`, slugs `[a-z0-9][a-z0-9-]*` of at most 40 characters, unique, not `catch-all` or
  `everything`, Approved by `@login`s, `Approvers`, both, or `none`. Each area is a dict like
  `implicit_areas()`'s, label `approved:<slug>`. No table gives `implicit_areas()` with the
  Approvers line; no section, with no approvers. The first problem stops with `ada-brief: <message>`
  (exit 2 through the caller's `|| exit 2`).
- `areas` (`:1262-1265`) and `who <area>...` (`:1236-1245`) run `area_report` (`:1159-1211`). `areas`
  needs no `gh`. `who <area>...` runs it twice: first with no login, which prints `not-needed`
  when no named area has an approver (no `gh` needed); otherwise again with `me()`'s login.
  Ada runs both (`skills/begin/approval.md`, Getting the brief approved; `design-step.md` for
  the design area's approvers; `ada:planning` step 6), and `/ada:onboard` runs `areas` on the
  table it writes.
- `brief_py()` (`:282-747`) prints the Python that reads briefs and PROJECT.md's Brief approval
  section, shared by `policy()`, `render_body`, `after_submit`, `area_labels`, `area_report`,
  `status` and `compare`: each runs `{ brief_py; cat <<'PY' ... PY; } | py -`. It holds
  `strip_comments()`, `split()` and `table_rows()` (what a section and a table data row are),
  `compare()`, `approved_version()`, `since_approval()`, `gh()`/`flat()`, `implicit_areas()`, the
  project readers `read_project()`, `approval_section()`, `logins()`, `table_areas()` and
  `areas_table()` (the table with comments stripped; `None` without one), `read_areas()`,
  `approval()`, `parse_time()`, `counts_for()` (an area's Approved by logins
  plus Trusted: who counts for it) and `area_state()`.
- `compare <approved> <current>` (`:1534-1561`, rules in `compare()`, `:374-395`): offline. `same`
  when the files match after each line is right-stripped (a CR too) and blank lines at the end are
  dropped. Otherwise the added rows are the Amendments data rows of `<current>` not in
  `<approved>`, as cell lists, counted as a multiset. The first added row, in table order, with
  Re-approval `needed: <trigger>`, no `Agreed by`, or no `not needed` (`row_problem()`, `:362-373`;
  a row of other than five cells has no Re-approval) gives `reapprove <reason>`. Then, with no
  added row, a change to Decisions or Constraints less its `- Out of scope:` bullet and that
  bullet's indented lines (`approved_sections()`, `:342-357`, comments stripped) gives
  `reapprove approved section changed with no amendment recorded`. Else `allowed`, followed by
  the added rows. Exit 0 for all three; 2 on usage or an unreadable file. After `reapprove`, when
  `<current>` has an `Areas:` header line, a second line `areas: <slug>, ...`
  (`reapprove_areas()`, in `brief_py()` after `compare()`): from each added row
  (`row_areas()`, which classifies it with `row_problem()`), the slugs of its `needed: <slug>,
  ...` when all are on `Areas:` and the row has an `Agreed by`, none for `not needed`, else all
  of them; `catch-all` for an approved section changed with no added row; listed in `Areas:`
  order. `header_value()` reads a header line (before the first `##`, comments stripped): a
  missing line, an empty value or one starting `<` (the template's prompt) is none, so such a
  brief prints only the first line. `brief_areas()` lowercases the slugs and drops repeats; an
  `Areas:` line holding only commas is none too, and prints only the first line as well.
  `brief_author()` reads `Author: @<login>` (lowercased; `None` unless the value is one
  `@login`), which `status` reads on its area path.
- The approved version (`approved_version()`, `:463-467`): `git log -1 --until=<label time>
  <ref> -- <brief>`, then `git show`. The label time is the last `labeled` event's `created_at`
  (`approval()`, `:593-604`, which returns nothing unless the label is on the PR).
- `submit` (`:1267-1371`): validates names (`:1268-1276`), refuses `production`, `next-release`,
  `review`, `main`, `master` (`:1276`). If the base branch has its own PR, the base's brief must be
  `approved`, `not-needed` or `not-submitted` first, by calling itself as `"$here/ada-brief" status "$base"`
  (`:1284-1290`). On the current branch it copies `BRIEF.md` (and the plan) into `.claude/briefs/`,
  commits only those paths, plus `.claude/team/PROJECT.md` when it has uncommitted changes (printing
  `with     .claude/team/PROJECT.md`), pushes (`:1302-1320`). For another branch it commits without a checkout
  through a throwaway index and `git commit-tree` / `git update-ref` (`commit_to`, `:1215-1229`),
  refusing a branch checked out in another worktree (`:1322-1325`). It creates its labels if missing
  (`area_labels` and `create_labels`, `:1332-1333`) and renders the PR body (`:1334-1335`). On a new branch it opens a draft PR (`:1366-1369`,
  prints `opened   <url>`). On an existing PR it runs `policy()` and `after_submit` (`:1009-1122`),
  which compares the approved version on `origin/<branch>` with the brief just pushed, when the
  label is on and was added by an approver, and prints an action (`:1336-1365`):
  - `keep` (`same` or `allowed`, PR body text unchanged): nothing changes on the PR. For
    `allowed` this is a repeat of a submit that already replaced the body and posted the comment.
  - `patch` (`same`, body differs, e.g. the plan in it changed): PATCH the body.
  - `comment` (`allowed`, body differs): PATCH the body, then POST one PR comment listing the
    added rows.
  - `reset` (`reapprove`, no approver's label, or no approved version): PATCH the body and DELETE
    the label.
  The first three print `updated  <url> (approval kept)`; `reset` prints
  `updated  <url> (approval reset)`. A brief with `Areas:` is decided area by area, as `status`
  decides it: `create_labels` makes each area's `approved:<slug>` label, the label of each area
  `compare` sends back is removed, and when a label counted before the submit it prints
  `updated  <url> (approval reset: <slug>, ...)`, the areas that need approval and have no label
  that counts afterwards, or `(approval kept)`. Ada reads all three forms
  (`skills/begin/approval.md`, Amending an approved brief).
- `status` (`:1373-1532`): the PR body's marker names the brief path (`:1432-1435`); `since` is the
  committer date of the last commit touching it on the pushed branch (`:1437`). If the label is on
  and was last added by an approver (`approval()`): at or after `since`, `approved`; before it,
  `since_approval()` on the pushed branch, where `same` or `allowed` prints `approved @<login>
  <time>` and a second line `amended since approval; no re-approval needed`, and `reapprove
  <reason>` adds the note `@<login> approved an earlier version; the brief has changed since:
  <reason>` (`:1494-1521`). Otherwise `changes-requested` if any approver review, line comment or PR
  comment is newer than `since`, else `waiting` (`:1522-1528`).
  `gh pr view` also gives the PR's `author` (its opener). `policy()` `missing`, or `none` with
  no areas table, still prints `not-needed` before any `gh pr view`: which brief is the PR's is
  known only from the PR body's marker, so no brief can be read first. `none` with a table
  (`policy()`'s second line `table`, from `areas_table()`) goes on: every answer before the
  approval is read (no PR, no marker, the brief not pushed, no `Areas:` on the pushed brief) is
  then `not-needed`. The pushed brief's
  `Areas:` line (`brief_areas()`) picks the path: without one, the path above, unchanged; with
  one, the area path (`:1449-1492`). It reads the areas with `read_areas()`, exits 2 on a slug
  the project doesn't list, and runs `area_state()` (`:684-727`) for each slug in `Areas:`
  order: `not needed` when the exempt author or no approver; `approved` when the area's
  `approved:<slug>` label was last added by a login in `counts_for()`, at or after `since`, or
  before it with the area left out of `reapprove_areas()` (the `catch-all` token mapped to the
  catch-all's slug); `changes-requested` when a login that counts said something since `since`;
  else `waiting`. The author is the PR's opener when the brief's `Author:` (`brief_author()`)
  names them and `ADA_BRIEF_REQUIRE` isn't `1`; the `gh` login running `status` plays no part.
  When an area's approval was compared and the catch-all came back, the catch-all is evaluated
  too and its line goes last. Reviews and comments are fetched once (`said_since()`) for
  everyone; the base path keeps only the approvers'. Labels of areas the brief doesn't touch are
  never read. `brief-approved` is read on the area path only as the label of `everything`, the
  one area of a project with no areas table. The area lines (`area <slug>: approved @<login>
  <time>`, `waiting (@a, @b)`, `changes-requested`, `not needed (@<author> approves it)`, `not
  needed (no approvers)`) are read by Ada (`skills/begin/approval.md`, Getting the brief
  approved) and by `/ada:pickup` step 4.
- `ready` (`:1572-1583`): PATCHes title and body, keeps the Asana block, `gh pr ready`.
- `render_body` (`:756-965`) parses the brief's headings and bullets and the plan's Units table,
  and calls `gh pr list` once per unit (`:819-822`). The Amendments table keeps its column count:
  five columns if any row has five cells (a four-cell row then gets an empty Re-approval), else
  the old four (`amendments_table()`, `:325-333`). A filled `Overlaps:` header
  line becomes `> Overlaps with work in flight: …` in the note to the approver; without the line
  the body is as before.
- `overlap [<file>...]`: `branches()` reads `Branch from` and `PR into` from `PROJECT.md` with
  `ada-plan`'s `**<label>:**` regex; a missing `Branch from` line dies (`ada-brief: ... has no
  **Branch from:** line`) and a missing `PR into` line gives `next-release`; no `PROJECT.md`
  dies. Arguments are normalised (`\` to `/`, leading `./` dropped) and refused with `die` if they
  start with `-` or `/`, have a `..` segment, or hold a control character such as a newline (each
  entry is one line); any other character is accepted. It fetches both branches
  into `origin/<name>` with explicit refspecs (a failure dies), then lists `git log --no-merges
  --no-renames --name-only origin/<PR into> ^origin/<Branch from>`, grouped by the trailing
  `(#N)` of each subject, and `gh pr list --base <b> --state open --limit 101 --json
  number,title,isDraft,headRefName,files` for each branch. `need_gh` runs in a command
  substitution, so its `die` only gives the reason printed as `unknown (<reason>)`.
- `overlap --gate` (no file arguments, or it dies): after the fetch, `git merge-base
  origin/<PR into> HEAD`, dying if it fails (a shallow clone). Then `git diff -z --no-renames
  --name-only <merge base>` (committed, staged and unstaged) and `git ls-files -z --others
  --exclude-standard` go NUL-separated into a temp file; each path is checked for control
  characters in bash and the file's path (not its contents, which could pass a Windows command
  line's limit of about 32,000 characters) is passed to the Python as an argument, so Git Bash
  converts it, and the Python reads it. No `xargs`, so the exit code reaches the caller.

Traps:

- **Rows are compared as text, not mapped to changes.** Once an agreed `not needed` row has been
  added since approval, a later change to Decisions or Constraints with no row of its own still
  gives `allowed` (`compare()`, `:374-395`). Claudia's review checks each change has its row.
- **Approval time is the committer date.** `since` uses `%cI` (`last_change()`, `:625-627`) and the approved version
  uses `git log --until` (`:463-468`), so rebasing or amending the brief commit moves both: an
  earlier label stops counting, or no approved version is found and approval is reset.
- **`status <branch>` reads `origin/<branch>`** (`:1396`) and never fetches, so a stale
  remote-tracking ref gives an old `since` and an old brief to compare.
- **One page only.** Every GitHub list is fetched with `per_page=100`, no paging (`gh()`,
  `:475-476`); a PR with over 100 events or comments would miss later ones. `flat()` is a no-op
  left for this.
- **PR edits go through `gh api`, not `gh pr edit`,** which fails before gh 2.50 (header,
  `:193-194`). Keep it that way.
- **`gh pr create` errors are swallowed** (`:1367`, `2>/dev/null`): only "couldn't open the draft
  PR" reaches the user.
- **The first line of `status` is an interface** read by `/ada:begin` (`skills/begin/approval.md`, Getting the brief approved),
  by `submit`, for a part's base (`:1284-1290`), and by `ada-plan status` (`bin/ada-plan:312`). Don't change its words.
- **The Asana block** is found by a fixed English sentence (`:976`); if Asana changes it, the
  block is dropped on the next description replace.
- **`overlap`'s first line is an interface** read by `/ada:begin`, as are its group headings,
  ` touches: ` and `unknown (`. Change them only with the begin skill.
- **`overlap` reads one page, and says so.** It asks for 101 open PRs per branch; if 101 come
  back the open group is `unknown (more than 100 open PRs into <base>)`. `gh pr list` gives at
  most 100 files per PR (`files(first: 100)` in gh 2.45), so a listed PR with 100 files makes it
  `unknown (#N has 100 or more files)`. The current branch's own PR is left out before that
  check.
- **`overlap` leaves out PRs by head branch name.** A PR whose head has the same name as the
  current branch is left out, even one from a fork.
- **`overlap` with the same `Branch from` and `PR into`** has nothing waiting to ship, by
  construction: the range is empty.
- Parsing depends on template wording: `# Brief…:` title (`:785`, `:1293`), `Plan:` line pointing
  at `.claude/briefs/<id>-plan.md` (`:806`, `:1296`), `- Out of scope:` / `- Expected review:`
  bullets under `## Constraints` (`:792-800`), `- [ ]` Definition of Done items (`:801`), the
  `Overlaps:` line (`:790`, `:904`), the `Areas:` and `Author:` header lines (`header_value()`;
  a value starting `<`, the template's prompt, is none). A change
  to `templates/handoff/BRIEF.md` can silently empty parts of the PR body.

Test it in a scratch GitHub repo you own (it pushes, labels and opens PRs).

### ada-onboard: templates, settings and refresh

- `files` (`bin/ada-onboard:194-240`): walks `templates/repo/`, never overwrites (prints `kept`,
  `:218-220`), fills `{{KEY}}` for nine known keys (`:199`), writes LF, keeps the mode bits (`:231`),
  and records `copied <sha>` of what it wrote (`:232`). Kept files get no hash, and their line is
  left as it is. A template whose path has a line in `.template-hashes` (any kind) but no file
  was deleted by the project (`:221-225`): `files` prints `removed`, writes nothing, and records
  the line as `removed` with the sha it held. A missing template with no line is new, and is
  copied. `write_hashes` writes one line per path, sorted by path, with LF endings, so in a file
  the tool wrote the other lines keep their text and order. A hand-reordered file, or one with
  CRLF endings, is rewritten sorted with LF.
- `kb [<path>]` (`:241-278`): for a product only (`/ada:onboard` step 5). Takes at most one
  argument, default `knowledge-base`, strips one trailing `/`, and refuses (exit 2, nothing
  written) a path that doesn't match `:246` (relative, no part starting with a dot, so no `..` and
  no absolute path). Then, part by part, it refuses (`:248-259`) a part that exists and isn't a
  folder (a file, or a symlink to nothing), and one whose real folder (`pwd -P`, so after any
  symlink) isn't inside the repo's. A part that doesn't exist ends the walk: `os.makedirs`
  creates it and the rest inside the last real folder. Walks `templates/knowledge-base/` (`:260`,
  next to `templates/repo/`, so `files` never copies it) in sorted order and, per file, prints
  `kept` when it exists, else writes it with LF and prints `created` (`:271`, `:276`). It records
  no hashes and fills no placeholders, so `refresh` never touches the folder, and
  `config.json`'s two `{{KEY}}`s are left for the onboarding to fill by hand.
- `refresh` (`:279-321`): only `.github/pull_request_template.md` (`:287`), because only
  placeholder-free templates can be refreshed (`:286`). Order of the decision (`:295-317`): same
  text → `current`; a missing file with a hash line (any kind), without `--force` → `removed`,
  nothing written, the line recorded as `removed` with the sha it held, whatever `--decline` says
  (`:297-302`); `--force`, a missing file with no hash line, or an untouched `copied` copy →
  `refreshed` (and rewrites the hash as `copied`); `--decline` → records
  `declined <sha of plugin copy>`; already declined at this plugin hash → `declined`; otherwise
  `edited` (hash recorded) or `unknown` (none, or `removed` with the file put back) followed by
  a unified diff, file left alone. `--force` brings a removed PR template back; for any
  template, so does deleting its line and running `files`. Hashes are of LF-normalised text
  (`:106-116`), so CRLF checkouts on Windows still match.
- `settings` (`:339-406`): loads `.claude/settings.json` with `json.load` (`:348`), sets the
  marketplace and `ada@pie`, blanks commit/PR attribution (`:353`), sets `promptCacheTtl` only if
  absent (`:356`), appends allow and deny rules not already present (`:368-401`), denies SSH to
  the `PROD_SSH` host if `prod.env` has one (`:398-400`), and rewrites the file with two-space
  indent (`:403`).
- `check` (`:407-474`): reports `missing`, `fill in` (placeholders, `placeholders()` at `:412`),
  `draft` (a `<prompt>` outside code, `:420-423`) or `ok` per file, then checks `ada@pie` and the
  Brief approval section, and runs `ada-brief who`. Then, when the section exists with neither an areas table
  outside a comment (`ada-brief areas` prints `everything:` first) nor a `- **Areas:** defaults kept`
  line (read from the section with CRs stripped), `missing  areas table in …` (`:436-443`), the
  state `/ada:begin` offers the starter set for (`begin/SKILL.md` Session start 11, `begin/approval.md`,
  The areas note). Then the knowledge base (`:461-474`): only
  when `PROJECT.md`'s `Kind:` reads exactly `product` and `Knowledge base:` reads a value other
  than empty or `none` (trailing `/` stripped). Then `missing  <path>/` if the folder isn't there,
  `missing  <path>/config.json` if it has none, `fill in  <path>/config.json: …` while it holds a
  `{{KEY}}`, and nothing once it's filled, so a filled-in product prints what a site does. It
  reads both lines with a copy of `presstest`'s `project_line` (`:449-460`, beside
  `bin/presstest:129-140`): the first code span, else the first word; a value starting `<` is unset.
  A change to one copy is made to both. The path isn't validated here: `kb` refuses a bad one.
- `clock` (`:476-494`): run by `/ada:onboard` in a clock-sensitive project. Takes exactly
  `LOCAL_WP_PATH=` and `LOCAL_WP=`, each once and non-empty; any other argument, or a value with a
  newline, a `#` or the `<…>` form, exits 2 before anything is written (`:477-490`). The setup is
  `local-linux` when `uname -s` is `Linux` and `$HOME/.config/Local` is a folder, else `manual`
  (`local_setup`, `:184-191`). It reads `local.env` with a copy of `ada-clock`'s parser
  (`env_value`, `:137-160`; the third copy, beside `bin/ada-clock:128-151` and `bin/presstest`),
  checks each value with `env_check` (`:161-170`), and for `ADA_CLOCK_ADAPTER`, `LOCAL_WP_PATH`
  and `LOCAL_WP` in turn calls `env_add` (`:171-183`): `kept` when the key reads non-empty, else
  it appends `KEY=value` (a newline first if the file doesn't end in one) and prints `added`. The
  appended line is last, so it wins over an empty or `<placeholder>` line above it. Existing lines
  are never changed. Then `setup: <ADA_CLOCK_ADAPTER as local.env now reads>`. The four functions
  sit before the `case` (`:134-191`), shared with `local-wp`.
- `local-wp [--check | <site root>]` (`:495-630`): makes plain `wp` reach a Local site's MySQL
  on Linux (Known gotchas). In order, each refusal exiting before anything is written: more than
  one argument, or `--check` with a root, exits 2; a root argument goes through `env_check`
  (`:496-504`). Then `local_setup` `manual` prints `manual` (and, without `--check`, the two
  files' text with `<socket path>`) and exits 3 (`:511-517`), even with no root anywhere. The
  root is the argument, else `env_value LOCAL_WP_PATH`; `~` and `~/` are expanded and one
  trailing `/` stripped. `--check` stops there (`:524-536`): `missing LOCAL_WP_PATH`, `missing
  wp-cli-local-socket.php` or `missing wp-cli.yml` (exit 1) for the first one absent, else `ok`;
  these words are read by `begin` and `bughunt` (S103). Otherwise the root must be given,
  absolute and a folder, and its real path (`pwd -P`) must not be the repo's real path or under
  it (`:537-543`), because the files hold this computer's paths. `local_site_id` (`:547-563`)
  finds the one site in `~/.config/Local/sites.json` whose `path` + `app/public`, `~`-expanded
  and realpath'd, is the root's real path: a copy of `ada-clock`'s `local_site_line` match
  (`bin/ada-clock:213-221`), changed with it. No single match exits 2 (4 from Python), an
  unreadable or non-JSON file or a site without `path` exits 2 (5 from Python), and an ID
  outside `ada-clock`'s `SITE_ID_PATTERN` exits 2. Then Python creates
  `wp-cli-local-socket.php` and `wp-cli.yml` with `open(path, 'x')`, so a file or symlink already
  there is never written, prints `added  <path>` / `kept   <path>`, and a `note:` when a kept
  `wp-cli.yml` doesn't contain `wp-cli-local-socket.php`. An `OSError` creating or writing a
  file, or reading a kept `wp-cli.yml`, prints `ada-onboard: <path>: <reason>` (and the files it
  created before it) and exits 6, or 7 when a file was created; the bash `die`s naming the root,
  exit 2, with local.env untouched (`:574-610`). There is no rollback. The socket path,
  `$HOME/.config/Local/run/<ID>/mysql/mysqld.sock`, is escaped for PHP's single quotes, and the
  file sets it only `if ( file_exists( ... ) )` on the same path, so it does nothing on a host the
  site is pushed to. When the repo's real path isn't the root's or under it, `note: this repo is
  not inside <root>, so wp run here won't find the site` (`:611-619`); then `env_add
  LOCAL_WP_PATH <root>`, `skipped  LOCAL_WP` (plain `wp` from the repo can't find the site, so
  `/ada:onboard` asks for the command and gives it to `clock`) and `next: ... run wp in <root>`.
  Otherwise `env_add LOCAL_WP_PATH <root>`, `env_add LOCAL_WP wp` and `next: ... run wp from this
  repo` (`:620-629`). The two files' text is defined once (`:506-510`), for the writer and the
  manual text. It never checks that the site runs or that the socket exists.

Traps:

- `settings` crashes with a Python traceback on a `settings.json` that isn't strict JSON (comments,
  trailing commas) (`:348`), and rewrites the whole file in its own two-space format (`:403`), so
  a hand-formatted file comes back reformatted.
- `settings` sets `attribution` and the marketplace unconditionally (`:349-353`): a project's own
  values there are overwritten.
- A deleted template stays deleted only while `.template-hashes` has its line. With no line (the
  line deleted by hand, or a repo onboarded before the hashes), `files` and `refresh` read it as a
  new template and copy it back.
- `check` and `settings` assume a PHP project: `check` lists `tools/composer.json`,
  `phpcs.xml.dist`, `phpunit.xml.dist` (`:413-415`); `settings` allows `php -l`, phpcs, phpunit
  (`:375`); `gitignore` adds `.phpunit.cache/` and `tools/vendor/` (`:324`). In this repo those
  show as missing and are expected to.
- `clock`'s parser reads `KEY=   # comment` as the value `# comment`, as `ada-clock`'s and
  `presstest`'s do, so such a key is `kept`. A known gap, to be fixed in all three copies at once.
- `local-wp`'s files work only where WP-CLI looks for them: it walks up from the folder it runs
  in for `wp-load.php` and `wp-cli.yml`, and `--path` doesn't change the `wp-cli.yml` lookup. So
  plain `wp` works in the root and in a repo inside it, not in a repo elsewhere that is symlinked
  into `wp-content` (the `note:` line says so, and `LOCAL_WP` is skipped). A `wp-cli.yml` of the repo's own, nearer than the
  root's, is the one WP-CLI uses.
- `refresh` doesn't carry the clock text of the `TEST-AREAS.md` and `PROJECT.md` templates into
  projects onboarded before it: both hold `{{PROJECT_NAME}}`, so they aren't refreshable. Those
  projects adopt it by hand (CHANGELOG). The same goes for the `Kind:` and `Knowledge base:`
  lines: a product onboarded before them adds the two lines by hand and runs `ada-onboard kb`.
- The `Kind:` prompt starts with a word (`<one of ...>`) on purpose: `check` strips code spans
  before it matches a `<prompt>` (`:422`), and ``<`product` ...>`` would leave `< ` behind, which
  doesn't match, so the unfilled line wouldn't be flagged.
- `files`, `refresh` and `kb` read templates from `$(dirname "$0")/../templates/` (`:90`,
  `:260`), so the copy of the script you run decides which templates you get (see Environments).

### ada-plan: plans of several units

- The plan is the main checkout's: `ada-plan` `cd`s to `ada-worktree main`, not to
  `--show-toplevel`, so every subcommand reads and writes the main checkout's
  `.claude/handoff/plan/` (and its `PROJECT.md`) from any worktree. `ada-brief submit` takes a
  unit's draft brief and `PLAN.md` from there too, and `ada-handoff-init --archive-plan` archives
  it there.
- Reads the `## Units` table, which must have exactly the columns `ID | Unit | Task | Branch |
  Parent | Ships` (`bin/ada-plan:119-127`); rows whose cells all start `<` are the template's
  example (`:133-134`). Validates IDs, task ids, branch names, parents (two levels at most), Ships
  (`independent` or `after Unit X, ...`, same level), duplicates and cycles (`:140-184`).
- The plan file is `.claude/briefs/<epic>-plan.md`, where `<epic>` is the last run of 6+ digits in
  the `Epic:` URL (`:113-116`, `:193`). No Asana URL is a problem (`:141-142`).
- `branches` (`:250-265`) creates missing branches with `git branch --no-track`, parents first:
  from `origin/<branch>` if it exists, else the parent's branch, else `origin/<Branch from>`.
- `status` (`:267-354`) calls `gh pr list` per unit, and `ada-brief status` for a unit with an open
  PR when its brief needs approval. Whether it does comes from `ada-brief who`, run once for each
  distinct set of a unit's areas (`needs_approval()`, `:274-283`). The areas are the slugs on the
  `Areas:` line of the unit's draft in `plan/` (`unit_areas()`, `:198-217`), so a unit whose draft is
  gone or has no `Areas:` line is asked with no areas. A unit with areas has `ada-brief status`
  asked even when `who` says `not-needed` (`:309-313`). The `brief:` column and, for `waiting`
  only, `next:` end with the areas in that state, read from the `area <slug>: <state>`
  lines `ada-brief status` prints (`:314-315`, `:336-338`, `:351`). A top-level unit is "shipped"
  only if its merge commit is an ancestor of `origin/<Branch from>` (`:303-305`).

Traps:

- `Branch from` has no default: every subcommand but `init` dies with `ada-plan: .claude/team/PROJECT.md
  has no **Branch from:** line; add one under Code and branches` (`:75-91`) before any fetch, and
  `PR into` falls back to `next-release` (`:88-89`, `:111`). `branches`/`status` then die if `git fetch
  origin <it>` fails (`:95`). `ada-brief overlap` stops the same way (`branches()`).
- **Squash merges never "ship".** A squash-released unit's merge commit is never an ancestor of
  the production branch, so it stays "waiting for release" (`:325` says to ask).
- `status` is slow: two to three `gh` calls per unit plus one `ada-brief who` for each distinct set of areas.

### The release workflow

`.github/workflows/release.yml`, on every push to `main` (`:13-16`), one at a time
(`concurrency`, `:22-24`):

1. `check_for_release` (`:29-42`): `rymndhng/release-on-push-action` in dry run, no prefix, with
   `bump_version_scheme: norelease`, so only a `release:major|minor|patch` label on the merged PR
   gives a version (`:1-2`).
2. `create_release` (`:44-70`): runs `.github/scripts/release-bump.py <version> <notes>`, which
   refuses a non-`x.y.z` version (`release-bump.py:25-26`), an absent Unreleased section (`:31`),
   or one that is empty or `Nothing yet.` (`:33-34`); moves the entries under
   `## <version>, <d Mon YYYY>` (`:36-38`); replaces the one `"version"` in `plugin.json` by regex,
   keeping its layout (`:41-45`). Then commits `Release <version>` as "Github Actions", tags with
   the plain version, pushes main and the tag (`release.yml:60-67`), and creates the GitHub
   release with those notes (`:69-70`).
3. `restore_next_release` (`:73-90`): if `next-release` is gone (GitHub deletes merged head
   branches, `:9-11`), pushes `main` as the new `next-release`.

Traps:

- **A failed release leaves `next-release` deleted.** `restore_next_release` runs only if
  `create_release` didn't fail (`:75`). A labelled PR with nothing under Unreleased fails in
  `release-bump.py`, so `next-release` must then be put back by hand.
- If `next-release` survives the merge (`:85-86`), it does not get the `Release x.y.z` commit, so
  it and `main` differ in `plugin.json` and `CHANGELOG.md`, and the next release PR will conflict
  in `CHANGELOG.md`. It normally doesn't survive: the repo deletes merged head branches
  (`delete_branch_on_merge` is on, checked 16 Oct 2026).
- The version comes from the latest GitHub *release* (`DEVELOPING.md:127`), not tags: the action
  reads `releases/latest` (`rymndhng/release-on-push-action` at the pinned SHA,
  `src/release_on_push_action/github.clj:56-64`, `core.clj:57-76`). A tag without a GitHub
  release is ignored, so never delete or skip the release.
- The workflow pushes to `main` with `GITHUB_TOKEN` (`release.yml:67`). That works because `main`
  has no branch protection and the repo has no rulesets (checked 16 Oct 2026). Adding protection
  to `main` will break releases unless the workflow is allowed to bypass it.
- The date is the runner's (UTC) date (`release-bump.py:36`).

### ada-worktree: one worktree per step

- `new <branch> [<base>]`: the path is always `<main checkout>/.claude/worktrees/<slug>` (slug:
  the branch less its first `<type>/`, further `/` as `-`), even when run from a worktree, so
  worktrees never nest. Every refusal (path or branch exists, the main checkout's git doesn't
  ignore the path, or with no `<base>` the branch is missing or checked out elsewhere, bad base)
  comes before anything is created. The ignore check uses the main checkout's rules
  (`git -C <main> check-ignore`), since the worktree sits in its folder. With a base,
  `git worktree add --no-track -b`; without, `git worktree add <path> <branch>` (a plan's unit).
  It then copies the file lines of `ada-onboard gitignore --list` that exist in the current
  checkout, runs `ada-handoff-init` there, and prints the absolute path last.
- `check` reads the current checkout's `CHECKPOINT.md`, the first `Branch:` or `- Branch:` line,
  first word. Empty or missing is `none`; a value that isn't a branch name, or names no local
  branch (`git show-ref --verify refs/heads/<b>`), exits 2.
- `list` reads `git worktree list --porcelain`; one `gh pr list --head` per worktree when `gh`
  is logged in.
- `remove <path>`: all checks first (a worktree of this repo, not the main checkout or the one
  it runs in, not locked, `git status --porcelain --untracked-files=all` empty, its
  `.claude/handoff/` holds only `*.md`, the archive folder doesn't exist). Then it copies the
  `*.md` files and runs `git worktree remove` without `--force`, which deletes the folder with
  its ignored files (the handoff files, the copied local config). If `git worktree remove`
  refuses anyway (a submodule, a file that appeared since the checks), it deletes the copies and
  the archive folder, so the run can be repeated. The branch is never touched.

Traps:

- **`remove` deletes a directory.** Ignored files in the worktree (anything git-ignored, not just
  the handoff files it archives) go with it. That is why it refuses a handoff folder with
  anything but `*.md` in it (a `plan/` or `archive/` there would be lost).
- **`new` needs Python** through `ada-onboard gitignore --list`, though `ada-worktree` itself has
  none.
- The local config is copied from the checkout `new` runs in, not from the main checkout.
- A checkpoint's `Branch:` in backticks, with words after the name, or naming a deleted branch
  makes `check` exit 2: Ada writes the name alone (`/ada:begin`, Session end). Checkpoints
  written by 0.9.0 and earlier hold free text there; begin and pickup handle the exit.

## Environments and flags

- **Branches.** `main` is released and is what the marketplace installs (`DEVELOPING.md:134-136`).
  Feature PRs go into `next-release` (`DEVELOPING.md:116`); releasing is the `next-release` →
  `main` PR with a label (`DEVELOPING.md:118-123`). Feature branches are e.g.
  `add/manual-test-steps`, `dev/ada-onboard/self` (from `git branch -a`).
- **Which copy of a script runs.** `ada-brief` etc. on the PATH are the *installed* plugin's
  (`~/.claude/plugins/cache/pie/ada/<version>/bin`, `DEVELOPING.md:42,53`), not this checkout's.
  To run edited scripts, call them by path (`plugins/ada/bin/ada-brief`) or start Claude with
  `--plugin-dir` and `ada@pie` switched off in `.claude/settings.local.json`
  (`DEVELOPING.md:15-22`). Template lookups follow the script's own location (`bin/ada-onboard:90`,
  `:179`, `bin/ada-handoff-init:20`, `bin/ada-plan:39, 43`).
- **Flags.** `ADA_BRIEF_REQUIRE=1` makes everyone `required` for a dry run (`bin/ada-brief:25-26`,
  `:1255`). `prod-wp` reads `PROD_*` from `.claude/team/prod.env`, overridable by environment
  (`bin/prod-wp:19-30`). No production server exists for this repo, so `prod-wp` is never used here.
  `presstest` reads `LOCAL_URL` and `PRESSTEST_*` from `.claude/team/local.env`, likewise
  overridable, passes each `PRESSTEST_ENV_<NAME>` line to a local run as `<NAME>` (not to staging; the project's tests mustn't print the values;
  bad and reserved names refused, including any name bash won't export; `ada-clock` and `ada-onboard` ignore them), and `PRESSTEST_IMAGE_VERSION`, `PRESSTEST_SHARED_SUITES` and `PRESSTEST_STAGING_URL`
  override `PROJECT.md`. This repo's image is `none`. `ada-clock` reads `LOCAL_URL`, `LOCAL_WP_PATH` (the site's WordPress root),
  `ADA_CLOCK_ADAPTER` (`manual` or `local-linux`; unset means `manual`), `ADA_CLOCK_LOCAL_SITE` (the
  Local site ID, local-linux only; unset means the site whose `app/public` is `LOCAL_WP_PATH`) and
  `LOCAL_WP` (the command that runs WP-CLI on the site; unset means `wp --path=<LOCAL_WP_PATH>`)
  from the same file, likewise overridable, with the same parser copied in
  (`bin/ada-clock:128-151`). `ada-onboard clock` reads `ADA_CLOCK_ADAPTER`, `LOCAL_WP_PATH` and
  `LOCAL_WP` with a third copy of it (`bin/ada-onboard:137-160`), not overridable by environment,
  and appends the ones with no value; `uname -s` and `$HOME/.config/Local` pick the setup.
  `ada-onboard local-wp` reads `LOCAL_WP_PATH` the same way when given no root, and appends
  `LOCAL_WP_PATH`, and `LOCAL_WP=wp` when the repo is inside the root, when they have no value;
  `--check` reads only
  `LOCAL_WP_PATH`.
  `ada-clock` refuses any `LOCAL_URL` whose host isn't `localhost`, `127.0.0.1`, `.local` or
  `.test`, except for `ada-clock extension`, which reads no settings and runs before that
  check. It writes the Chrome extension to
  `~/.config/ada-clock/chrome-extension/`. This repo has no site.
- **Platforms** (`DEVELOPING.md:138-148`): bash 3.2+ (all scripts tested under 3.2.57), Python
  3.8+ (written for 3.8, only run on 3.12), `git`, `gh` logged in. Windows Git Bash expected but
  not tested. How the scripts cope:
  - Python is found as `python3`, `python` or `py -3`, each tried with a version check, which skips
    the Microsoft Store stub (`bin/ada-brief:211-217`; same block in `ada-onboard:91-100`,
    `ada-plan:45-52`, `ada-size:41-49`).
  - Python output has `\r` stripped (`bin/ada-brief:218-219`, `bin/ada-plan:92-93, 103`, `bin/ada-size:72`);
    files are written with `newline='\n'`.
  - No `mapfile` (bash 3.2): a `while read` loop instead (`bin/ada-brief:1247`, `:1344`); CHANGELOG
    0.3.0 records the bug this fixed (`CHANGELOG.md:191-192`).
  - Empty arrays are guarded before `"${arr[@]}"` under `set -u` (`bin/ada-brief:1257`,
    `bin/ada-size:58`), which bash before 4.4 treats as unbound.

## What `ada-clock install` changes outside the repo

Under `ADA_CLOCK_ADAPTER=local-linux` (Local on Linux), `install` changes four things outside the
repo, beside the mu-plugin and state file inside the site. Each is written only by `ada-clock`
(`STANDARDS.md`, Owning classes), and `uninstall` undoes each one. `uninstall` exits 2 while the
state file exists, so the clock file says `+0s` when it goes.

`~/.config/ada-clock/chrome-extension/` is not one of them: `ada-clock extension` writes it, under
any adapter, and nothing removes it. The wrapper and `other_clock_sites` take only files in
`~/.config/ada-clock/` for clock files, so the folder is never read as a site's clock.

| What | Where | `install` | `uninstall` | By hand |
|---|---|---|---|---|
| The site | `~/.config/Local/sites.json` | Read only: the site's ID, folder and PHP version. `ADA_CLOCK_LOCAL_SITE` overrides the match on `LOCAL_WP_PATH` | Read only | — |
| The wrapper | `~/.config/Local/lightning-services/php-<version>[+<build>]/bin/linux/sbin/php-fpm`, the folder named in the run folder's compiled `php.ini` | Local's binary is hard-linked to `php-fpm.real`, then the wrapper (`templates/clock/php-fpm-wrapper.sh`, line 2 its header) is renamed over `php-fpm`. Replaces its own wrapper and the V&Me proof's when `php-fpm.real` is Local's binary; any other script, a link, a missing file, or a wrapper whose `php-fpm.real` is missing or not Local's binary exits 2, untouched | Moves `php-fpm.real` back over the wrapper, unless another clock file's site uses the same `php-fpm` (or can't be resolved): then the wrapper stays and the IDs are named. A wrapper whose `php-fpm.real` is missing or not Local's binary exits 2, untouched. Deletes a stale `php-fpm.real` when `php-fpm` is Local's binary again and no other clock file's site uses it | `mv php-fpm.real php-fpm` in that folder |
| The pool block | `<site folder>/conf/php/php-fpm.d/www.conf.hbs` | Appends the three `env[FAKETIME_*]` lines between `{{! ada-clock: start, … }}` and `{{! ada-clock: end }}`. Replaces its own block and the proof's (`{{! ada-clock proof }}` and the same three lines). A start without its end, or two blocks, exits 2, untouched | Removes the block (and a proof block) | Delete the block's five lines |
| The clock file | `~/.config/ada-clock/<site ID>` | `+0s`, or the state's offset when a state file exists | Deleted | `rm` it, after `reset` |

How it works:

- The wrapper is shared by every Local site on that PHP build. It reads the site ID from Local's
  arguments (`…/Local/run/<id>/…`) and preloads libfaketime only when `~/.config/ada-clock/<id>`
  and the library both exist, so a site with no clock file runs `php-fpm.real` unchanged.
- php-fpm clears the environment of its workers, so the workers get the `FAKETIME_*` variables
  from the pool block; libfaketime itself is inherited from the master.
- The clock file holds an offset (`+<n>s`, `-<n>s`), the state's `timestamp − set_at`. It is
  replaced by a rename, never emptied, because `FAKETIME_NO_CACHE=1` makes each worker reread it
  on every call: `set` and `reset` take effect on the next page load, with no restart. An
  absolute `@time` is not used: libfaketime counts it from each process's start, so php-fpm
  workers drift apart.
- Local reads the wrapper and compiles the pool template only when a site starts: restart the
  site in Local after `install` and after `uninstall`. Until then `status` says
  `pool: needs restart`. A Local update that replaces `php-fpm` makes `status` say
  `wrapper: missing`; `install` puts it back.
- WP-CLI through `ada-clock wp` runs under the same four variables while the clock file exists.
  MySQL isn't faked: the mu-plugin's `SET timestamp` makes `NOW()` follow PHP. `SYSDATE()` is
  not covered.

## Known gotchas

- The scripts `cd` to the repo root (`git rev-parse --show-toplevel`) and die outside a repo
  (`bin/ada-brief:206-207` and the same in each); `ada-handoff-init` falls back to `pwd`
  (`bin/ada-handoff-init:21`). In a worktree, the root is the worktree's, so its handoff files
  are its own. The plan is the exception: `ada-plan`, `ada-brief submit`'s plan paths and
  `ada-handoff-init --archive-plan` use the main checkout's (`ada-worktree main`).
- A script that runs a sibling script works out its own folder (`here=`) before that `cd`
  (`bin/ada-brief:204-205`), because a relative `$0` resolves against the folder it was started
  from. `ada-brief` runs `"$here/ada-worktree"` and `"$here/ada-brief"`, and `ada-onboard check`
  runs `"$here/ada-brief"` (`bin/ada-onboard:408-409`, `:435`), never `$0`.
- Exit code 2 is every script's usage or precondition failure (`die`, e.g. `bin/ada-brief:203`).
  The exception is `hooks/pretooluse-git-guard`: there exit 2 means "block the command", Claude
  Code's convention for a PreToolUse hook, and a misused `--decide` exits 1.
- On Linux, WP-CLI on a Local site fails with "Error establishing a database connection": with
  `DB_HOST 'localhost'`, PHP's mysqli uses a Unix socket, and the system PHP looks in its default
  place, while Local's MySQL listens at `~/.config/Local/run/<site ID>/mysql/mysqld.sock`.
  `ada-onboard local-wp` adds `wp-cli-local-socket.php` (`ini_set( 'mysqli.default_socket', ... )`
  with the absolute path, since `ini_set` doesn't expand `~`, inside `if ( file_exists( ... ) )`
  on the same path) and a `wp-cli.yml` requiring it to the site's WordPress root.
- `ada-brief who` with no Brief approval section succeeds with `not-needed` (`bin/ada-brief:1249`):
  a missing section means no approval, not an error.
- `ada-size` counts everything under `.claude/` as docs and `tests/` as tests (`bin/ada-size:92-104`);
  `bin/` scripts have no extension, so their `#` comments count as code, not comments
  (`bin/ada-size:110-111`).
- `ada-size` prefers `origin/<base>` over the local branch (`bin/ada-size:35-38`); fetch first.
- The skills and agents are the product: wording changes in them change behaviour in every
  onboarded repo on the next release. Words that scripts parse (brief headings, `Approval:`,
  `Plan:`, status lines) are interfaces; see `API.md`.
- `.claude/handoff/DESIGN.md` always exists once `ada-handoff-init` has run, as `FINDINGS.md`
  does, so "is there a design?" is read from its `Status:` line, never from the file being
  there. The roles work to it only at `Status: agreed`; `/ada:begin` reads `draft` or `agreed` as
  a standalone `/ada:design` run only when no brief has been started (`BRIEF.md` has no Outcome
  yet). A `draft` design in a step Ada started is that step's design, not agreed yet: she doesn't
  confirm its requirements again, and its visual parts wait for a fix or a PIE waiver. The
  template's own line, `Status: draft | agreed | superseded`, means no design. When the developer
  says a standalone design isn't for this task, Ada sets it to `Status: superseded`; it stays
  until the step is archived, and the roles ignore it.
- There are two `DESIGN.md` files. `.claude/handoff/DESIGN.md` is the step's design (status,
  states, copy, contrast ratios) and names tokens (`{colors.primary}`) without their values. The
  project's `DESIGN.md`, at the repo root, holds the token values and only the format's own
  sections, so other tools can read it. `ada-handoff-init` copies only `templates/handoff/`
  (`bin/ada-handoff-init:20`), never `templates/DESIGN.md`.
- `templates/repo/` is PHP/WordPress-shaped (`phpunit.xml.dist`, `tools/composer.json`,
  `tests/unit/TestCase.php`). This repo was onboarded with them; its own knowledge files say
  where they don't apply.
