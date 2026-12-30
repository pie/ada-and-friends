# Ada and friends

A team of Claude Code agents for work on PIE projects. You tell Ada what you need. The team
builds it, reviews it and tests it, and gives you a pull request (PR) for PIE to review.

[Latest release](https://github.com/pie/ada-and-friends/releases/latest) ·
[What changed](CHANGELOG.md)

## The team

| Who | What they do |
|---|---|
| **Ada**, the architect | Talks to you. Writes the brief. Directs the others. Opens the PR. |
| **Bob**, the builder | Builds what the brief says, and nothing more. |
| **Claudia**, the reviewer | Reviews Bob's code against PIE's standards and the project's rules. |
| **Tess**, the tester | Writes tests from the brief. Runs them. Reports what she checked and what she didn't. |
| **Grace**, the bug hunter | Finds the cause of a problem on the live site, reading production only. Hands her findings to Ada. |
| **Iris**, the designer | Designs what people will see, as options on a Claude Design canvas, with you. Checks it meets the accessibility rules. Keeps your project's design system in `DESIGN.md`. Hands the agreed design to Ada. |

In a build you talk only to Ada. She gets the other agents to do their work. When a change needs
designing, Ada brings Iris in, and you work with Iris on the design in the same session. For a
problem on the live site, you talk to Grace first (`/ada:bughunt`).

## Get started

### 0. Check the requirements

Each developer needs:

- Claude Code 2.1.242 or later.
- `git`, and `gh` (the GitHub command line tool), logged in.
- bash 3.2 or later, and Python 3.8 or later.
- PHP and Composer, for the tests and the code checks.
- Linux or macOS. Windows with Git Bash or WSL is expected to work, but isn't tested yet.

### 1. Set up the repo: once per repo

Do this only if the repo has no `.claude/team/PROJECT.md` file. If one developer has done it,
nobody does it again.

1. Start `claude` in the repo.
2. Run `/ada:onboard`. Ada writes the team's files and drafts what the team must know about the
   project.
3. Read the files in `.claude/team/`, and correct them. The team trusts them, so they must be
   correct.
4. Merge the onboarding PR. Then every developer gets the team's files with the repo.

### 2. Set up your machine: once per developer

1. Start `claude` in the repo.
2. When Claude Code asks you to trust the folder, say yes. If you don't, the team's commands ask
   for permission each time.
3. When Claude Code asks you to install the `ada` plugin, say yes. If it doesn't ask, run:

   ```sh
   claude plugin marketplace add pie/ada-and-friends
   claude plugin install ada@pie --scope project
   ```

4. Run `composer install -d tools`. This installs the tools that run the tests and the code
   checks.
5. If the project uses a local copy of the site, put your own paths and the site's URL
   (`LOCAL_URL`) in `.claude/team/local.env`. `PROJECT.md` says what goes there. This file stays
   on your machine. If the project's dates matter, set up its clock too (A local site's clock,
   below).
6. If the project has PressTest tests (`tests/presstest/`, and `PROJECT.md`, Tests), log Docker
   in to GitHub's package registry and add the site's report token (`PRESSTEST_SECRET`) to
   `local.env`, once: PressTest tests, below, has the steps. Then `presstest run` runs the
   project's tests against your local site, for you or for Tess. No presstest.io clone is
   needed. `presstest run --env staging`
   runs it on the project's staging site, if `PROJECT.md` names one; its token goes in
   `PRESSTEST_STAGING_SECRET`. It needs Docker, and never runs on production.

## Use it

| Command | Use it to |
|---|---|
| `/ada:onboard` | Set up a repo for the team. Once per repo (see above). |
| `/ada:begin` | Start a piece of work. Give Ada the Asana task. |
| `/ada:pickup` | Continue work from where you stopped. |
| `/ada:bughunt` | Have Grace find the cause of a problem on the live site, before anything is built. |
| `/ada:design` | Have Iris design something with no build behind it yet, such as concepts for a proposal. For a build, `/ada:begin` brings her in. |
| `/ada:release-test` | Before the release PR into the production branch is merged, have Tess run every test the project has against the release branch on your computer. Ada posts her report on the release PR when you say yes. |
| `/ada:check-pr` | Check a PR the team didn't build. Give it a PR link or number, and a commit if you want the PR as it stood there (see below). |

### What happens in a step

1. **You agree the brief with Ada.** The brief says what to build and how to know it's done.
2. **An approver approves the brief**, if the project needs it (see below).
3. **The team builds it.** Tess writes the tests. Bob builds. Claudia reviews. Tess runs the tests.
4. **You agree to open the PR.** Ada gives you a summary first. Nothing is merged by the team.

Ada asks you before she changes the brief. She also asks you about anything that changes what
the customer sees or pays.

**Start a new session when Ada tells you to.** She does this at the end of each stage. Run
`/ada:pickup` in the new session. A new session uses fewer tokens than a long one.

### Check someone else's PR

`/ada:check-pr <PR link or number> [commit]` checks a PR that the team didn't build, in a project
that is set up for the team. Claudia reviews it, Tess tests it, and Ada gives you one of three
verdicts:

- **Ready to merge:** nothing wrong was found, and every check it needs was run.
- **Not ready:** the change causes a problem, a test fails, or part of what was asked isn't done.
- **Not fully checked:** nothing wrong was found, but a check it needs couldn't be run. A change to
  a page, with no local site to look at it on, gets this.

Good to know:

- **Your own work isn't touched.** The PR is checked out in its own folder. Your branch, files and
  stash stay as they are.
- **The PR's code runs on your computer**, but only after Claudia has read it and called it safe.
  If she doesn't, or the PR comes from a fork, Ada asks you first.
- **Ada may ask you to point your local site at the PR's folder**, and back again at the end.
- **Nothing is posted unless you say yes.** Ada shows you the text of one comment first. She never
  approves, requests changes or merges.
- **Nothing is fixed.** Problems go to the PR's author, or you start a step with `/ada:begin`.
- **It stops** if the project wasn't set up for the team when the PR branched off, if the commit
  isn't in the PR, if your git is older than 2.31 (it can't keep the PR's git hooks off), or if the
  PR holds files in `.claude/handoff/` or makes a symlink of `.claude`, `.claude/team`,
  `.claude/handoff`, `.claude/team/local.env` or `.claude/settings.local.json`.

### What the plugin's hooks do

The plugin runs three hooks of its own. You don't set them up, and they don't change your
project's settings.

- **Before a compaction**, the hook adds a snapshot to `.claude/handoff/CHECKPOINT.md`: the time,
  the branch, the working tree's status and the handoff files changed since Ada last wrote it. It
  tells the summary what to keep. **After a compaction**, Ada is told to re-read the checkpoint
  and the brief. Neither hook ever blocks, and both do nothing in a repo with no
  `.claude/handoff/`.
- **Before each shell command**, a guard checks git commands in an onboarded repo (one with
  `.claude/team/PROJECT.md`). It blocks `git add -A`, `git add --all`, `git add .`, `git add :/`
  and `git commit -a`, and any `git commit` on your production or release branch (`Branch from`
  and `PR into` in `PROJECT.md`). Claude sees a message naming rule P62 and what to do instead:
  stage the files by name, or commit on the step's branch. This applies to every Claude session,
  your own chats included. Your own terminal is not affected: if you mean it, run the command
  there.

The guard is a guard against accidents, not a security boundary. It reads each part of a chained
command (`&&`, `||`, `;`, `|`, new lines), `git -C <path>` and git's other options, and skips
heredoc text. It doesn't look inside aliases, scripts, `eval` or `sh -c`. It doesn't follow
`cd dir && git …` to another repo, or `--git-dir` and `--work-tree`. It doesn't know shortened
options such as `--al`. It lets `git commit .` and `git commit -- <path>` through, though they
commit every change to tracked files under the path, as `git commit -a` does. When it can't decide
(no Python 3.8, git failing, detached HEAD, no `Branch from` line), it lets the command run and
shows you a message starting `ada guard:`.

### Several steps at once

Each step gets its own worktree: a separate checkout of the repo, on the step's branch, in
`.claude/worktrees/<slug>`. Ada makes it with `ada-worktree new` when the step starts and moves
the session into it. So you can run several steps at once, each in its own session. No session
reads another step's brief, checkpoint or build log.

- **`/ada:pickup` checks the checkpoint is this branch's.** If it belongs to another step, Ada
  moves to that step's worktree, or tells you where it is and stops. If that step's PR is merged
  or closed, she asks whether to archive it, and does it once you say yes.
- **A plan stays in the main checkout.** Agree it there. Each unit is built in its own worktree.
- **A fix after a bughunt starts from Grace's findings, when she tried a fix in a worktree.**
  She writes them in the worktree she tried her fix in. `/ada:begin` asks which bughunt the fix
  is for and copies its `FINDINGS.md` into the fix's worktree.
- **Finished steps are tidied from the main checkout.** When a step's PR is merged or closed,
  `/ada:begin` in the main checkout offers to remove its worktree. It asks about each one. The
  branch stays, and the step's handoff files go to `.claude/handoff/archive/`.
- **`ada-worktree list`** shows each worktree with its branch, step and PR.
- **Your local site still runs one checkout.** To test a step on it, point the site at the
  step's worktree, as `PROJECT.md` says.

If your Claude Code can't move a session into a worktree, Ada gives you a `cd … && claude`
command to run instead. `ada-onboard gitignore` keeps `.claude/worktrees/` out of git;
`ada-worktree new` refuses until it has.

### Large pieces of work

A PR must be small enough to review in one sitting. If the work is too large, Ada makes a plan.
The plan breaks the work into units. Each unit has its own brief, branch, PR and Asana subtask.
You agree the plan before Ada writes the briefs.

### A local site's clock

Some sites behave differently by day or time: a cut-off at noon on Friday, a weekly renewal. To
test that, `ada-clock` puts your local site at a fake time, and puts it back. Tess uses it for
her date checks, and you can run it yourself. It works only on a site at `localhost`,
`127.0.0.1`, or an address ending in `.local` or `.test`.

`/ada:onboard` sets it up in a project whose `PROJECT.md` says it is clock-sensitive. On your
own machine, or in a project onboarded before `ada-clock`, run this in the repo:

```sh
ada-onboard clock LOCAL_WP_PATH="<the site's WordPress root>" LOCAL_WP="wp --path=<the same root>"
```

It writes your setup to `.claude/team/local.env`, which stays on your machine. The site's
`LOCAL_URL` goes there too. On Linux with Local, run
`ada-onboard local-wp "<the site's WordPress root>"` first, and use `LOCAL_WP=wp` unless it prints
`skipped  LOCAL_WP` (your repo isn't inside the root); then give `clock` your own command, as above.

- **Linux with Local** (the `local-linux` setup): only that site's clock moves, and your
  computer's stays real. Install libfaketime once with `sudo apt install faketime`, run
  `ada-clock install`, then restart the site in Local (Stop site, Start site).
  `ada-clock uninstall` undoes the install.
- **Mac and Windows** (the `manual` setup): run `ada-clock install` once. `ada-clock set` then
  prints the steps to change your computer's clock, and `ada-clock reset` the steps to switch
  automatic time back on.

Then:

```sh
ada-clock set "2026-11-06 12:30"   # in the site's timezone
ada-clock status                   # exits 0 when the site has that time
ada-clock reset                    # back to real time
```

For the site's own JavaScript, run `ada-clock extension` and load the folder it names in Chrome
(`chrome://extensions`, Developer mode, Load unpacked). While the clock is set, `new Date()` on
the site gives the fake time.

Test payments on real time: payment webhooks fail their signature checks while the clock is
moved.

### PressTest tests

`presstest run` runs the project's Playwright tests (`tests/presstest/`), and the shared suites
`PROJECT.md` names, against your local site. They run in the PressTest runner image,
`ghcr.io/pie/presstest-runner`, which Docker downloads the first time. You need Docker, `curl`
and `jq`, and the Presstest Companion plugin (1.3.0 or later) on the local site. Set it up once
per machine:

**1. Log Docker in to GitHub's package registry.** The image is private, so Docker needs a GitHub
login that can read packages. Your GitHub account needs read access to pie/presstest.io. Run
these in a normal terminal, not through Claude Code (step 1 waits for you in the browser):

1. `gh auth refresh -h github.com -s read:packages`. It prints a one-time code and waits. Open
   https://github.com/login/device, enter the code and approve, within a few minutes. If GitHub
   asks you to authorise SSO for `pie`, do that too.
2. `gh auth status`. Check that `read:packages` is listed under Token scopes. If it isn't, the
   approval didn't finish: run step 1 again.
3. `gh auth token | docker login ghcr.io -u "$(gh api user -q .login)" --password-stdin`. It
   prints `Login Succeeded`.
4. `docker pull ghcr.io/pie/presstest-runner:<version>`, with the version from `PROJECT.md`
   (PressTest image). It downloads the image.

Without the `gh` command: create a classic token at https://github.com/settings/tokens/new with
only `read:packages` ticked (and Configure SSO for `pie`, if it's offered), then run
`docker login ghcr.io -u <your GitHub username>` and paste the token as the password.

A `403 Forbidden` from the pull means the login can't read packages yet: check step 2, then
log in again (step 3). If `read:packages` is there and it still fails, ask for read access to
pie/presstest.io. The login lasts until the token expires or is revoked; `presstest run` says
so when it fails to pull.

**2. Add the site's report token to `local.env`.** It lets the tests create users and orders, and
the plugin removes them when the run ends. Presstest > Settings shows it masked, so read it with
WP-CLI instead. On Linux with Local, run `ada-onboard local-wp "<the site's WordPress root>"` once
in the repo, then run this in that root with plain `wp`. On a Mac or Windows, choose Open site shell
(right-click the site in Local) and run it there. Replace `<the project>` in the command with
your repo's absolute path: you are running it in the site's root, not in the repo. It adds the token
without printing it:

```sh
printf 'PRESSTEST_SECRET=%s\n' "$(wp option get presstest_companion_report_secret)" >> "<the project>/.claude/team/local.env"
```

On the same settings page, switch on "Allow Presstest to create test data".

**3. Add the project's own settings, if its tests need any.** A line
`PRESSTEST_ENV_<NAME>=value` in `local.env` reaches the tests of a local run as `<NAME>` in the
container's environment (for example `PRESSTEST_ENV_TEST_HELPER_SECRET=...` is read as
`process.env.TEST_HELPER_SECRET`). The name is capitals, digits and underscores, starting with a
capital; any other key starting `PRESSTEST_ENV_`, and names `presstest run` or bash uses itself
(`URL`, `USERNAME`, `PASSWORD`, `HOME`, `PATH`, anything starting `PRESSTEST_`, `DOCKER_` or
`BASH`, names bash won't export such as `SHELLOPTS` or `UID`, and so on) are refused. They go to local runs only, never to
staging, and never on a command line or in presstest's output. The project's tests must not print
them either, or they land in the report.

**4. Check it.** In the repo, `presstest config` shows the image, the tests, `secret: (set)` and
each project setting's name with `(set)`. Then `presstest run` should end with
`presstest: passed <n>`.

**Clock runs.** A test that needs the site at another time runs with
`presstest run --clock <file>`, on your local site only, once `ada-clock` is set up (above). The
container can't move the clock, so `presstest` runs `ada-clock set` and `ada-clock reset` on your
computer when the test asks, one request at a time, with one test worker. It starts only when
`ada-clock status` says `ada-clock: real`, and when the run ends, however it ends, it resets the
clock and prints `presstest: ada-clock reset` and `presstest: ada-clock: real`. If the clock
isn't back at real time, the run fails: run `ada-clock reset` yourself. Run any other way, the
project's clock tests skip. The project's own tests say how to write one (V&Me:
`tests/README.md`, Clock runs).

## Brief approval

On some projects, PIE approves each brief before the team builds anything. This makes sure that
PIE agrees with the work before time is spent on it.

The **Brief approval** section of `PROJECT.md` says who approves what. It has an Approvers line
and a Trusted line, and it can have a table of **areas**: the kinds of change a brief can touch,
each with its approvers. For example:

| Area | Slug | Approved by |
|---|---|---|
| Wording and content | content | @client |
| Design and UI | design | @client |
| System behaviour (catch-all) | system | Approvers |

`Approvers` in the table means the logins on the Approvers line. One row is the catch-all: it
covers anything no other area does. `/ada:onboard` offers a starter set of seven areas for you to
edit, and the `PROJECT.md` template has them in a comment. A project with no table has one area,
everything, approved by the Approvers. A project that has neither a table nor an
`- **Areas:** defaults kept` line is offered the starter set once, by `/ada:begin`: say yes to set
the areas up, or no, and `/ada:begin` adds the `defaults kept` line so the note doesn't return.

Ada writes the areas a brief touches on its `Areas:` line, e.g. `Areas: content`, and your
GitHub login on its `Author:` line. Who needs approval:

| Who | Needs approval? | Can approve? |
|---|---|---|
| An area's approvers | Not for that area | That area |
| **Trusted** developers | No | Every area, when the project has a table |
| **All other developers** | Yes | No |

So an author needs no approval for the areas they approve, and Trusted approves every area. A
new developer is in the last group until someone adds them to a list. If the Approvers list is
`none` and there is no table, nobody needs approval.

When your brief needs approval:

1. Ada tells you which areas need approval and who approves them. She opens a draft PR that
   contains the brief. Then she stops.
2. Give the PR link to those approvers.
3. Each approver reads the brief on GitHub, and does one of these:
   - **Approve:** add their area's `approved:<slug>` label to the PR, e.g. `approved:content`.
     In a project with no table, add the `brief-approved` label.
   - **Ask for changes:** add review comments to the PR.
4. Run `/ada:pickup`. Once every area is approved, the build starts. If an approver asked for
   changes, Ada goes through them with you, changes the brief, and sends it for approval again.

Only a label added after the last change to the brief counts, by someone who approves that area.
The draft PR becomes the PR for the work. You need `gh`, logged in.

### Changing the areas

- **Editing.** Change the table in `PROJECT.md`'s Brief approval section: rename a row, change who
  approves it, add or drop rows. One row stays the catch-all. Run `ada-brief areas` to check the
  table.
- **New labels.** A new slug's `approved:<slug>` label is created on the next `ada-brief submit`
  that needs it.
- **Renamed or dropped slugs.** A brief's open PR keeps the labels it has, and a label for a slug
  that no longer exists counts for nothing. `ada-brief status` on an open PR whose brief names a
  renamed or dropped area stops (exit 2, nothing on stdout) with `ada-brief: the brief names area
  <slug>, which PROJECT.md doesn't list`, whatever the Approvers line says, until the brief's
  `Areas:` line names slugs the table lists and the brief is submitted again. Only then does it
  wait for the new areas' labels.
- **Back to one area.** Delete the table, and add `- **Areas:** defaults kept (<name>, <date>)` to
  the section so `/ada:begin` doesn't offer the starter set again. An open PR whose brief has an
  `Areas:` line then stops in `ada-brief status` the same way (unless `Approvers: none`, when it
  prints `not-needed`), until that line is removed and the brief submitted again; it is then
  approved as a whole with the `brief-approved` label. A brief with no `Areas:` line is unaffected.

**Changes after approval.** A change to an approved brief needs approving again only when it hits
a re-approval trigger (`/ada:begin` lists them), and then only by the areas it touches. Ada
records it as `needed: <area>`, e.g. `needed: content` for new wording, or the catch-all for a
reversed decision. Only those areas' labels are removed; the others stay. In a project with no
table, the whole brief goes back for `brief-approved`.

Link each PR to its Asana task: on the task, open **Apps**, then **GitHub**, then
**Add GitHub pull request**.

## For PIE developers

To change the plugin or make a release, see [DEVELOPING.md](DEVELOPING.md).

## Licence

MIT. The team's structure and the token-optimisation rules in the `efficiency` skill are adapted from
Three Man Team (MIT, Russell Aaron). Both notices are in [LICENSE](LICENSE). How Ada pins down
requirements and sizes the units of a plan draws on Matt Pocock's skills (mattpocock/skills, MIT);
the wording is our own. A project's `DESIGN.md` follows Google's
[DESIGN.md format](https://github.com/google-labs-code/design.md), the one Stitch uses.

The code-quality standards (P42 to P46) draw on three MIT-licensed sources: Ponytail (minimum
code and saying what was skipped), Cursor's thermo-nuclear review (restructuring over bolting
on, file size, simplifying and deleting) and pstack's no-comments (constraint comments become
checks). The wording is our own.

The interface standards (P50 to P61: forms, states, interactions and loading) draw on Vercel's
Web Interface Guidelines (MIT). The wording is our own.
