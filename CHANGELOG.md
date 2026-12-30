# Changelog

Entries go under Unreleased. The version is chosen when next-release goes into main (see
Releasing in DEVELOPING.md).

## Unreleased

Nothing yet.

## 0.21.0, 30 Dec 2026

- **Check someone else's PR with `/ada:check-pr`.** Give it a PR link or number, and a commit if you
  want the PR as it stood there. Claudia reviews the change and searches the whole project for what
  it breaks, Tess runs the tests, and Ada gives a verdict with evidence: `Ready to merge`,
  `Not ready` or `Not fully checked`. The PR is checked in its own worktree, so your branch and
  files stay as they are. The PR's code runs only after Claudia has called it safe, or you have
  said to go ahead; for a PR from a fork, Ada always asks you first. Nothing is fixed. Ada posts
  one comment on the PR, and only when you say yes to its text. Claudia and Tess have a new mode
  for this; how they work on a step hasn't changed.

## 0.20.0, 23 Dec 2026

- **Every known gap becomes an Asana card, in one layout.** `BUILD-LOG.md`'s Known gaps section now
  gives seven headings and the rules for an entry, so a person or an agent can work from the card
  alone. When the PR opens, Ada creates one card per gap without asking, or links an open card for
  the same gap, and adds the links to the PR. A new card is named
  `KG-<PROJECT>-<card ID>: <what needs doing>`, and that ID replaces the temporary `KG-n` in the
  build log and the PR. Claudia checks the entries. Cards go where `PROJECT.md`'s new
  `Known gap cards go in:` line says, and `/ada:onboard` asks for it. Without the line, they go to
  the `Backlog` section of the known-issues project. `<PROJECT>` is a short code on a new
  `Known gap prefix:` line, which `/ada:onboard`, or Ada at the PR gate, fills in without asking.
- **Two long skills are split.** The data and boundaries rules (P24 to P28 and P41) are in a new
  `standards-data` skill, preloaded into Bob and Claudia. Iris's steps for writing the two
  `DESIGN.md` files are in `write-design.md`, which she reads when she needs them. No rule changes.

## 0.19.0, 18 Dec 2026

- **Claude can't sweep the working tree into a commit, or commit on a protected branch.** A new
  rule, P62: stage files by name, and commit only on a step's branch. The plugin's new PreToolUse
  hook (`hooks/pretooluse-git-guard`) enforces it in every Claude session in an onboarded repo,
  developers' own chats included. It blocks `git add -A`, `--all`, `.`, `:/` and `git commit -a`,
  and any `git commit` on the `Branch from` or `PR into` branch, with a message naming P62 and
  what to do instead. A developer's own terminal is not affected. Repos without
  `.claude/team/PROJECT.md` see nothing. When the hook can't decide, it lets the command run and
  shows you an `ada guard:` message. The README lists what it does and doesn't inspect.
- **Skill and agent descriptions are shorter.** Every session with Ada installed loads the
  `description` of each skill and agent, so the 14 of them are trimmed from 3,977 to 2,389
  characters (40% fewer). Each still says what it is and when to use it, with a "not for" clause
  where a neighbour could be picked by mistake. Each skill that is only preloaded is one short
  sentence. The detail removed was already in each body. The credit to Three Man Team for the
  token-optimisation rules moves from the `efficiency` skill to the README's Licence section.
- **The checkpoint now survives compaction.** The plugin has its first hooks
  (`plugins/ada/hooks/hooks.json`). Before a compaction, `CHECKPOINT.md` gets a `Snapshot before
  compaction` section (the time, the branch, the working tree's status and the handoff files
  changed since Ada last wrote it), and the compaction summary is told to keep the step, the
  decisions, the open questions and the next action. After a compaction, Ada is told to re-read the
  checkpoint and the brief and bring the checkpoint up to date. Both hooks write and print nothing in a
  project with no `.claude/handoff/`, and neither blocks compaction. Ada now also updates the
  checkpoint as decisions are made, not only at session end.

## 0.18.0, 16 Dec 2026

- **Ada pins down requirements by asking in rounds, and plans size units as tracer bullets.** In
  Direction mode Ada reads the new `requirements.md` (in the `begin` skill) before she writes the
  Outcome, Definition of Done and Out of scope. She asks every question whose prerequisites are
  settled, numbered, about 7 at most a round, each with a recommended answer that "yes" accepts.
  Facts about the code are looked up, not asked: the developer is asked only intent, priorities
  and trade-offs. No brief is drafted while an assumption is open: each is answered or explicitly
  accepted, and accepted ones are marked as assumptions in the brief's Decisions. Iris uses the
  same method for standalone `/ada:design`, and the same round format for her questions within a
  step. In `ada:planning`, "additive first, callers next, what the customer sees last" is
  replaced: each unit is a thin vertical slice through every layer it touches, behind a setting
  that is off until it is whole where it would change what a customer sees or what other projects
  get. A wide refactor splits as expand / migrate / contract. A unit fits one fresh session when
  its brief's `Expected review:` is small or medium (up to 45 minutes on `ada-size`); a large one
  is split.
- **Ada writes a product's knowledge-base entry after the design check.** In `/ada:begin`, Direct
  Bob, Claudia and Tess, item 3 now runs in order: the `UI not specified:` check first, then the
  knowledge-base entry, then Claudia. If the check sends the work back to design or to Bob, item 3
  starts again from the top on the next `Ready for Review: YES`, so the entry never describes a
  build the design check sends back. What the entry contains is unchanged.
- **New `ada-onboard local-wp`: plain `wp` on a Local site on Linux.** WP-CLI there couldn't find
  Local's MySQL socket, so it needed Local's "Open site shell". `ada-onboard local-wp "<the site's
  WordPress root>"` adds two small files to that root, never changing ones already there, and
  `LOCAL_WP_PATH` to your `local.env`, with `LOCAL_WP=wp` when your repo sits inside the root.
  Then `wp` works in the root, and in your repo when it sits inside the root. The socket setting
  only applies on a computer where that socket exists, so the files do nothing if the site is
  pushed to a host. `/ada:begin` and `/ada:bughunt` check for it before using the
  local site, with `ada-onboard local-wp --check`, and offer to run it; `/ada:onboard` runs it. On
  a Mac or Windows it prints what to set up by hand.

## 0.17.0, 10 Dec 2026

- **New `/ada:release-test`: the release run before the release PR.** Ada makes a throwaway
  worktree from the release branch, and Tess, in a new release mode, runs every test the project
  has there: the whole unit suite, every PressTest file with the shared suites, and every clock
  position. She fixes nothing; each failure becomes a line under Fixes needed in
  `RELEASE-TEST-REPORT.md`, which starts `Release ready: YES` or `NO`. A kind the project doesn't
  have is `none in this project` and doesn't block a YES. On your yes, Ada posts the report as a
  comment on the open release PR; she never opens, labels, merges or pushes anything. The
  `PROJECT.md` template has two new lines in Tests, `Feature step tests:` and `Release run
  tests:`. Tess follows a `Feature step tests:` line on every step: one wider than the default
  (say, with the shared suites), or one narrower, whose test report names what it left out.
  Existing projects don't get the lines: without one, Tess keeps the default.
- **Brief approval by area.** A project can list its areas of concern, each with its approvers,
  in a table in `PROJECT.md`'s Brief approval section (`| Area | Slug | Approved by |`, one row
  marked `(catch-all)`). `ada-brief areas` prints the areas in effect with their approvers, and the
  Trusted logins, without `gh`. `ada-brief who <area>...` says whether a brief touching those areas
  needs approval for you, and after `required` lists the areas you can't approve and who can. A
  bad table stops `ada-brief` with a message saying what is wrong. `ada-brief who` with no areas
  is unchanged.
  `ada-brief` reads two new header lines in a brief, `Areas: <slug>,
  ...` (the approval areas the brief touches) and `Author: @<login>`, and an amendment's
  Re-approval `needed: <area>, ...`. When an amended brief needs approving again,
  `ada-brief compare` adds a second line, `areas: <slug>, ...`, naming the areas it goes back to
  (`catch-all` for a change to an approved section with no Amendments row). A brief without an
  `Areas:` line gets exactly the output it got before.
  A brief with an `Areas:` line is approved area by area: an approver of an area approves it by
  adding the `approved:<slug>` label to the draft PR (a Trusted login's label counts too).
  `ada-brief status` then prints one `area <slug>: …` line per area, and its first line is
  `approved` only when every area is approved or needs no approval. An area needs none when it
  has no approvers, or when the PR's opener approves it and the brief's `Author:` line names
  them. A change to an approved section with no Amendments row sends the brief back to the
  catch-all area's approvers.
  `ada-brief submit` creates the `approved:<slug>` labels of the areas a brief touches, and the
  draft PR lists each label with its approvers. When an amended brief is submitted, only the
  labels of the areas it sends back are removed; the others stay. Submit then prints
  `updated  <url> (approval reset: <slug>, ...)`, naming every area still to approve, and posts
  one PR comment saying which labels were removed and why, or which areas now need approving.
  To set up areas, run `/ada:onboard`, which asks who decides what and offers a starter set of
  seven areas to edit; or add the table to the Brief approval section of
  `.claude/team/PROJECT.md` (the plugin's template has it in a comment) and fill in Approved by.
  A project with neither a table nor a `- **Areas:** defaults kept` line gets a one-time note
  offering the starter set in `/ada:begin`: the answer is written into `PROJECT.md` (the table, or
  the `defaults kept` line, which `/ada:onboard` also writes when the developer keeps one area),
  and `ada-onboard check` prints `missing  areas table …` until it is.
  `/ada:begin` always checks for the note before it drafts a brief.
  Ada then writes the areas each brief touches on its
  `Areas:` line and your login on `Author:`, and asks only those areas' approvers, naming them.
  `ada-brief submit` commits the step's uncommitted `.claude/team/PROJECT.md` with the brief
  (printing `with     .claude/team/PROJECT.md`), so the draft PR carries the areas the brief was
  judged against.
  You need no approval for the areas you approve, and Trusted approves every area. If you
  approve an area, add its `approved:<slug>` label to the draft PR. An amendment comes back to
  you only when it touches your area, and Iris's designs go to the design area's approvers.
  Without a table, approval works as before, with `brief-approved`.
  `ada-plan status` decides each unit's approval from the `Areas:` line of its draft brief
  (`.claude/handoff/plan/<task>.md`), asking `ada-brief who <areas>` once for each distinct set of
  areas. A unit with areas always has `ada-brief status` asked for its open PR, so a unit whose
  areas need no approval from you shows `not-needed`. For a brief waiting or with changes
  requested, the areas in that state follow it: `brief: waiting (design, content)`,
  `brief: changes-requested (design)`, and `next: waiting for the brief to be approved (design,
  content)`. A plan whose units have no `Areas:` prints as before.
  The PR template's `Brief:` line records approval area by area (`approved by area: design by @x
  on <date>, content not needed (@y approves it)`), and Ada fills it from the brief's `Approval:`
  line. `/ada:begin` offers the new PR template: an untouched copy is refreshed, and an edited
  copy shows the diff so you can take it, merge it by hand or keep yours.
- **Claudia reviews the whole branch, and forms her own view first.** She now reads the brief, the
  checklist and the diff before Bob's `REVIEW-REQUEST.md`, then checks his account against what she
  found. She lists every file the branch changed (`git diff --name-only` against the merge base,
  plus uncommitted work), so a changed file Bob left out of his request is Must Fix. Her
  `REVIEW-FEEDBACK.md` opens with a Definition of Done table, one graded row for each item in the
  brief, and a `fail` also appears under Must fix. In a re-review she updates only the rows the
  fixes touch. Ada's spawn prompt no longer sends her to `REVIEW-REQUEST.md` first. Tess's run
  lists the changed files from git the same way, and reports any her test plan doesn't cover.
- **New standards P42 to P46: less custom code, and a reviewer who looks for more.** Bob builds
  to them and Claudia reviews against them, on every project. P42: use WordPress core or WooCommerce,
  then the project's own code, then an installed plugin, before writing custom code, and never cut
  validation, error handling, security or accessibility to do it. P43: a condition added to an
  existing flow needs the answer to "should this flow be restructured?" in the review request.
  P44: a touched file over its warning level (500 lines of code, 800 of CSS, 300 of instruction
  Markdown) is flagged, never blocked. P45: prefer simplifying and deleting to adding. P46: a
  constraint comment on fragile code becomes a check where that is cheap; comments that explain
  why stay. The review request template has a new section, "What I deliberately skipped", that
  Bob fills in and Claudia reads against the Definition of Done: a skipped item the Definition
  of Done needs is Must Fix. Claudia's checks gain a new item 15 for P42 to P45.
- **New standards P50 to P61: forms, states, interactions and loading.** They sit beside P32 to
  P39 in the accessibility standards, now "accessibility and interface". Each WCAG criterion is
  named on the part it covers, and what goes further is marked PIE. Forms: every field labelled
  with the right type, paste never blocked, errors beside the field with focus on the error
  summary or the first field in error (the GOV.UK pattern), a form sent only once (submit isn't
  disabled before it is pressed), a warning before unsaved changes are lost (not once the form
  is submitted, and never at checkout). WooCommerce core's own forms aren't flagged under the
  label, error and unsaved-changes rules. States: empty, error and very long content each
  designed, empty and error screens with a next step or a way to recover, money and dates
  formatted for the locale. Interactions: a busy button keeps its label, destructive actions are
  confirmed or can be undone, filters, tabs and pagination live in the URL. Loading: images with
  dimensions, lazy loading below the fold, preloaded fonts. Claudia checks every change to a
  form or a screen against them, and Iris's design sign-off checks the States rules: a design
  with no empty state is sent back.

## 0.16.0, 23 Nov 2026

- **A feature step tests less; the release run covers the rest.** On a step, Tess always runs
  the project's whole unit-test suite, runs only the PressTest files for what the step changes
  (never the shared suites; the old "or everything if the step touches checkout" is gone), and
  adds clock positions only when the step changes date or time logic, not when it only displays
  a date. Her plan has a new `## Left to the release run` section (the PressTest files, shared
  suites and clock positions the step could reach but doesn't run), which `TEST-REPORT.md`
  carries into Not verified, so the PR shows it. The onboarded `tests/README.md` template says
  what a step runs and what the release run runs. The release run itself comes in a later change.
- **New standard P41: outbound HTTP goes through the WordPress HTTP API.** Bob builds to it and
  Claudia reviews against it, on every project. A project's own PHP sends server-side requests
  with `wp_remote_*`, and `wp_safe_remote_*` when the URL or host comes from outside the code. A
  third-party SDK or library that brings its own HTTP client isn't made to comply; it is recorded
  in the project's `STANDARDS.md` as an S rule that says what it bypasses and how it is kept from
  sending locally. Giving it a handler that sends through the HTTP API is optional advice.
  Third-party plugins that send around the HTTP API are recorded the same way. Guzzle,
  `curl_init()`, `file_get_contents()` on a URL and sockets are Must fix in the project's own code.
- **A template the project deleted stays deleted.** `ada-onboard files` and `refresh` no longer
  copy back a template that `.claude/team/.template-hashes` lists but the repo doesn't have. They
  print `removed` and record the line as `removed`. `/ada:begin` says nothing about it. To bring
  one back, run `ada-onboard refresh --force` for the PR template, or delete the template's line
  from `.template-hashes` and run `ada-onboard files`. A template the file doesn't list, such as
  a new one from a plugin update, is still copied.

## 0.15.0, 19 Nov 2026

- **Onboarding sets up a product's knowledge base.** `PROJECT.md` takes a `- **Kind:**` line,
  `product` (a plugin or theme PIE sells and supports) or `site`, and a `- **Knowledge base:**`
  line. For a product, `/ada:onboard` asks for the Asana project for support tickets, then
  runs the new `ada-onboard kb [<path>]`, which creates the folder (default `knowledge-base/`)
  from the plugin's template, never overwriting a file.
  `ada-onboard check` reports the folder if it's missing, or if its `config.json` isn't filled
  in. A site, or a project onboarded before this, works as before. To set one up by hand, add the
  two lines and run `ada-onboard kb`.
- **The knowledge base says when to write an entry.** Its README has a "When to write an entry"
  section: every bughunt and every support card worked by the team records its card in an entry,
  new or updated, so the knowledge base keeps a record of all of them for reporting; an existing
  entry is updated rather than duplicated.
- **Grace uses a product's knowledge base in `/ada:bughunt`.** In a project whose `PROJECT.md`
  says `Kind: product` with a `Knowledge base:` folder, Intake checks the knowledge base first,
  and an entry with a fix or workaround that fits the report ends the hunt. Otherwise the hunt
  goes on as before. Every bughunt then ends with an entry written or updated (also when an
  entry ended the hunt at Intake, and for a "not a bug" result), in the main checkout's folder
  and never a `bughunt/<slug>` worktree, uncommitted for the developer to commit. `FINDINGS.md`
  "Known issue?" names the entry that matched and the file written or updated. A site, or a project
  with no `Kind:` line, works as before.
- **The PR template has a `Knowledge base:` line, and a product's PRs record their
  knowledge-base entry.** In a product, when a step works a card from the support project
  (its Asana projects include `config.json` `asana.projectGid`; Ada asks the developer when she
  can't check), Ada writes or updates its entry in the step's worktree before Claudia's review,
  following the README's "No customer data", and commits it in the PR. Claudia's "Docs still
  true" check makes customer data in an entry Must Fix, and a missing entry, or one whose Cause,
  Solution or status doesn't match the fix, Should Fix (`fixed-in-release` with `fixed_in` only
  once that version is in the changelog; until then `open-bug`, as the knowledge-base README's
  Statuses and "To write one" now say too). The PR gate's summary and the PR's `## Built` say
  which entry was written or updated, or why none was needed. Onboarded repos will be offered the
  new PR template by `ada-onboard refresh`: `refreshed` if theirs is untouched, `edited` with a
  diff if they changed it. A site deletes the line, and otherwise works as before, as does a
  project with no `Kind:` line.

## 0.14.1, 15 Nov 2026

- **A `PROJECT.md` line whose first word is `none` means none**, even if an explanation after it
  names a suite or a site in a code span. `presstest` used to read V&Me's shared suites line as
  `wordpress-core` and its staging line as `vmestg`.
- **`presstest run --clock` lets a project's tests move the local site's clock.** The wrapper
  runs `ada-clock` on your computer when a test asks (through request files in
  `.claude/presstest/run/clock/`, with `set "YYYY-MM-DD HH:MM"` and `reset` the only requests it
  accepts), runs Playwright with one worker, and resets the clock when the run ends, however it
  ends, before the test session ends. It prints a line for each request, then
  `presstest: ada-clock reset` and the status, and fails the run if the clock isn't back at real
  time. Local only: with `--env staging` it stops with exit 2, and it won't start unless
  `ada-clock status` says `ada-clock: real`. Runs without `--clock` are unchanged. With no command
  or an unknown one, `presstest` now prints its commands.
- **`ada-clock`'s mu-plugin keeps PressTest test sessions open across a clock jump.** On a local
  site it adds ten years to each PressTest Companion test session's lifetime, clock real or fake,
  as it already does for logins, so a test that moves the clock forward isn't refused by the
  Companion. Run `ada-clock install` again to get it. A session that a killed run leaves open is
  no longer cleaned up by the Companion's hourly task; Settings > Test sessions still removes it.

## 0.14.0, 12 Nov 2026

- **Onboarding allows `ada-clock status`, `ada-clock set` and `ada-clock reset`**, so Tess can
  read and move the clock without a permission prompt. `ada-clock install`, `uninstall`, `wp` and
  `extension` still ask. A repo that is already onboarded gets the rules the next time
  `ada-onboard settings` runs.
- **`/ada:bughunt` names the `ada-clock` commands.** When a bug depends on the time, Grace moves
  the local site's clock with `ada-clock set`, checks it with `ada-clock status`, runs WP-CLI
  through `ada-clock wp` and finishes with `ada-clock reset` and a `status` that says
  `ada-clock: real`. She hands the steps to the developer under the `manual` setup, records the
  fake time in `FINDINGS.md`, and reports a clock that couldn't be reset. Projects onboarded before
  `ada-clock` no longer depend on their `TEST-AREAS.md` for the commands.
- **`ada-plan` and `ada-brief overlap` stop when PROJECT.md has no `**Branch from:**` line.**
  They used to assume a branch called `production` and fail later with "couldn't fetch
  production". Now they say PROJECT.md has no `**Branch from:**` line and to add one under Code and
  branches. Only `ada-plan init` runs without it. With the line present nothing changes.
- **`presstest run` passes a project's own settings into the tests, locally.** Each
  `PRESSTEST_ENV_<NAME>=value` line in `.claude/team/local.env` reaches a local run as `<NAME>` in the
  container's environment (for a project's test helper secret, say). The value goes in through the
  environment, never on a command line or in output; `presstest config` shows the name with
  `(set)`. Not passed to staging. A key starting `PRESSTEST_ENV_` whose name isn't capitals, digits and
  underscores, or a name that presstest or bash uses itself (`URL`, `HOME`, `PATH`, anything
  starting `PRESSTEST_`, `DOCKER_` or `BASH`, `EXECIGNORE`, or any name bash won't export, such as
  `SHELLOPTS` or `UID`), stops a local run with exit 2, before Docker runs; `config` shows it as
  `(invalid name)` or `(reserved)`. The project's tests must not print the values.

## 0.13.0, 9 Nov 2026

- **PressTest tests live in the project, and run without a presstest.io clone.** `presstest run`
  runs the project's own Playwright tests, in `tests/presstest/`, in the PressTest runner image
  (`ghcr.io/pie/presstest-runner`), with the shared suites the project names. Docker pulls the
  image the first time a version is used. The image is private: each developer logs Docker in
  to ghcr.io once, with a GitHub account that can read pie/presstest.io. The README's new
  PressTest tests section has the steps, and how to read the site's report token.
  - Two lines in `PROJECT.md` replace `PressTest suite:`: `PressTest image:` (the version the
    tests are pinned to, such as `1.0.0`) and `PressTest shared suites:` (such as
    `wordpress-core`, `woocommerce-core`). `PRESSTEST_DIR` is no longer used.
  - `presstest run` starts the site's test session and always ends it, even when a test fails,
    and prints what the session removed. If the site couldn't clean up yet, it says so, with the
    command that finishes it, and Tess reports it. It needs curl and jq, and the Presstest
    Companion plugin 1.3.0 or later on the site. The report token never goes on a command line.
  - The report and the screenshots of failed tests go to `.claude/presstest/`, which
    `ada-onboard gitignore` ignores.
- **Tess writes PressTest tests**, in `tests/presstest/`, instead of functional scripts marked
  `Automate as: presstest`, and runs them in run mode. She uses the browser only for what a
  PressTest test can't do: visual checks, exploring a page, and looking into a failure.
- **Onboarding sets up PressTest**: the image and shared suites lines, a first test
  (`tests/presstest/site_test.js`), the PressTest column in `TEST-AREAS.md`, and the test logins
  each developer adds to `local.env`.
- **In a repo onboarded earlier:** run `ada-onboard gitignore`, and replace the `PressTest suite:`
  line in `PROJECT.md` with the two new lines (`ada-onboard check` says so until it's done). If
  the project's tests are still in pie/presstest.io, `presstest run` doesn't reach them: run
  them from presstest.io (`local-test.sh`) or the companion plugin until the project's own step
  moves them into `tests/presstest/`.
- **`prod-wp` enforces read-only instead of trusting a marker.** Before, an inspector only had to
  say `READ-ONLY` in a comment, so one that called `update_option()` still ran on production.
  - `prod-wp inspect` refuses a script whose code (not its comments) calls a known write, send or
    shell function, and lists the lines. `tools/bughunt/README.md` has the rules.
  - On production every inspector now runs after a guard that makes the database session
    `READ ONLY`, drops any `$wpdb` query that isn't SELECT, SHOW, DESCRIBE or EXPLAIN, and stops
    email and outgoing HTTP requests, printing `prod-wp: blocked …` for each.
  - `prod-wp sql` runs in a `READ ONLY` session too.
  - While `PROD_FORBIDDEN` is set, a query on `posts` or `postmeta` must name its post types or
    IDs. A `post_content LIKE` search across every post type used to return the rows of a
    forbidden post type, because the query never named it.
- **Onboarding templates fit any project** (Copilot's review of the Ascott onboarding): the PR
  and test plan templates cite the test rule as P29, not S29; `PROJECT.md` says that Approvers
  `none` means no brief needs approval; the unit test examples work without a namespace or
  WooCommerce; the functional test template and `phpcs.xml.dist` no longer describe V&Me.
  `ada-onboard files` refuses `NAMESPACE=none`, which made `namespace none\Tests`.

## 0.12.0, 4 Nov 2026

- **Ada costs less to run.** Measured over 215 Ada sessions, over half the cost was Ada's own
  context being re-read on every turn, and about a sixth was work meant for Sonnet running on
  Opus.
  - `/ada:begin` is split: the core playbook stays in its `SKILL.md`, and the parts a step needs
    only sometimes are read when it needs them: `checkpoint.md` (a checkpoint that isn't this
    step's, or is finished), `design-step.md`, `approval.md` (brief approval and amending an
    approved brief) and `pr-gate.md` (the PR gate and commit credit). The playbook Ada carries on
    every turn is about 40% smaller. `/ada:pickup` reads `pr-gate.md` in the PR gate session.
  - Every Agent call names its model, from a table in `/ada:begin`: Opus for Tess's plan and
    write, Bob and Claudia's full review; Sonnet for Tess's run (including a partial or continued
    run), her test fixes, Claudia's re-review, and any Explore or general-purpose agent reading
    for Ada, Grace or Iris. Without `model:` those had been running on Opus.
- **Bob builds small steps on Sonnet.** When the brief's `Expected review:` is small and it names
  no fragile area, Ada spawns Bob on Sonnet, keeps him there for the fix rounds, and moves him up
  to Opus if Claudia's review shows the step was harder than the brief said. Medium and large
  steps, and anything in a fragile area, stay on Opus. Claudia's full review stays on Opus.
- **A project can run lean.** `PROJECT.md` takes a `- **Budget:**` line, `standard` or `lean`. On
  `lean`, Bob, Claudia and Tess's Opus work runs at medium effort instead of high. Onboarding asks
  which; a project without the line is `standard`. Both ideas are adapted from pstack's per-role
  models and reasoning budget (cursor/plugins).

## 0.11.0, 30 Oct 2026

- **New standard P40: a local asset's version is its file's modified time.** Stylesheets and
  scripts stored or built in the project are enqueued with `filemtime()` of the served file, never
  with no version. An asset on another server gets the version its URL carries, or `null` (Google
  Fonts), defined next to its URL so that a change of URL brings a change of version. Claudia
  cites it in reviews from the next release.
- **`ada-clock` puts your local WordPress site at a fake time.** Add `LOCAL_WP_PATH` (and, if
  WP-CLI needs a wrapper, `LOCAL_WP`) to `.claude/team/local.env`, run `ada-clock install` once,
  then `ada-clock set "2026-11-06 11:55"` (the site's timezone) or an ISO time with an offset. It
  records the time in `wp-content/ada-clock.json` and prints the steps to change your computer's
  clock; it never runs `sudo`. The mu-plugin it installs makes the database's `NOW()` follow
  PHP's clock, keeps logins for ten years, and gives the site's time at
  `/wp-json/ada-clock/v1/time`. `ada-clock status` checks the site has the time, `ada-clock reset`
  undoes it. It only works on sites on `localhost`, `127.0.0.1`, `.local` or `.test`.
- **`ada-clock` moves one Local site's clock on Linux without touching the computer's.** Set
  `ADA_CLOCK_ADAPTER=local-linux` in `.claude/team/local.env`, install libfaketime
  (`sudo apt install faketime`), run `ada-clock install` and restart the site in Local once. Then
  `ada-clock set` and `reset` move that site's PHP, WP-CLI and database time at once, with no
  restart and no `sudo`; other Local sites stay on real time. `install` wraps Local's `php-fpm`
  and adds three lines to the site's pool template; the new `ada-clock uninstall` undoes both.
  `status` also says when Local has replaced the wrapper or the site needs a restart. Payment
  webhooks fail their signature checks while the clock is moved, so test payments on real time.
- **A Chrome extension shows the local site's own JavaScript the fake time.** Run
  `ada-clock extension` and load the folder it names in Chrome (`chrome://extensions`, Developer
  mode, Load unpacked). While the clock is set, `new Date()` and `Date.now()` on the site give the
  site's time; dates built from explicit values are unchanged. It runs only on `localhost`,
  `127.0.0.1`, `.local` and `.test`, and asks for no permissions. `performance.now()`, timers
  and `Intl` are not shifted. Run `ada-clock extension` again after a plugin update, then press
  the extension's reload button.
- **Onboarding sets `ada-clock` up, and Tess moves the local site's clock herself.** In a project
  whose `PROJECT.md` says it is clock-sensitive, `/ada:onboard` runs the new
  `ada-onboard clock`, which writes `ADA_CLOCK_ADAPTER` (`local-linux` on Linux with Local,
  `manual` otherwise), `LOCAL_WP_PATH` and `LOCAL_WP` to `.claude/team/local.env`, keeping any
  value already there. It then asks before running `ada-clock install`, saying what that changes,
  and once it's installed offers the Chrome extension, which needs the install to work. When you
  ask Tess to run the local checks herself, she sets the clock with `ada-clock set`, runs
  `ada-clock status` before each date check, resets it at cleanup and records the fake times in
  her report, instead of asking you to change the computer's clock. Only runs with date checks
  call `ada-clock`; a local suite run without them checks the site's time through WP-CLI as
  before. The date-check steps Tess gives you follow your `TEST-AREAS.md`, Dates and the clock.
  `/ada:begin` and `/ada:pickup` name a clock left set (`ada-clock status`) among the leftovers.
  Projects already onboarded keep their own `TEST-AREAS.md` and `PROJECT.md`. To adopt it there: run
  `ada-onboard clock LOCAL_WP_PATH=<path> LOCAL_WP=<command>`, replace the clock steps in your
  `TEST-AREAS.md` with the "Dates and the clock" section of the plugin's template
  (`templates/repo/.claude/team/TEST-AREAS.md`), and run `ada-clock install`.
- **`ada-onboard settings` allows only read-only git, and no longer allows `sed`.** `git branch*`
  also allowed `git branch -D`, `-f` and `-m` without a prompt, and `git reflog*` allowed
  `reflog delete` and `expire`, which wipe the history used to recover lost commits. `sed -n *`
  allowed `sed -n -i`, and `gh api user*` allowed writes to the user endpoints. Each is replaced
  by read-only forms (`git branch --show-current`, `--list`, `--contains`, `-a`, `-r`, `-vv`;
  `git reflog`, `git reflog -5`, `reflog show`; `gh api user -q .login`); files are read with
  the Read tool. Running `ada-onboard settings` again takes the old rules out of a project's
  `.claude/settings.json`, so every onboarded repo should run it once.

## 0.10.0, 28 Oct 2026

- **Amending an approved brief no longer always waits for the approver.** Ada checks each
  amendment against the re-approval triggers: the defaults in `/ada:begin` (a fragile area the
  brief didn't name, something the customer sees or pays, a new dependency or migration, a
  security or payment path, a higher Expected review, a reversed Decision) and any your project
  adds on a new optional `Re-approval triggers:` line in `PROJECT.md`. She records `not needed`
  or `needed: <trigger>` in the brief's Amendments table, which has a new Re-approval column.
  `ada-brief submit` keeps the approval when no trigger is hit and posts a PR comment listing the
  amendments; `ada-brief status` then says `amended since approval; no re-approval needed`. A new
  `ada-brief compare` makes the decision offline. Resubmitting an unchanged brief no longer
  resets its approval.
- **One worktree per step.** Each new step now gets its own git worktree in
  `.claude/worktrees/`, made by the new `ada-worktree` script, and Ada moves the session into
  it. You can run several steps at once, each in its own session, and no session reads another
  step's brief, checkpoint or build log. `/ada:pickup` checks the checkpoint belongs to the
  branch it's on; a checkpoint from an earlier version, whose `Branch:` isn't a plain name, is
  confirmed with you first, and one for a finished step elsewhere is archived once you say yes.
  A plan stays in the main checkout. When a step's PR is merged or closed, `/ada:begin` in the
  main checkout offers to remove its worktree, one at a time, archiving its handoff files and
  keeping the branch. A fix after a bughunt starts from the findings in Grace's worktree, when
  she tried a fix in one: `/ada:begin` asks which bughunt it's for and copies its
  `FINDINGS.md` into the fix's worktree. Run `ada-onboard gitignore` (adds `.claude/worktrees/`; until then
  `ada-worktree new` refuses) and `ada-onboard settings` (allows `ada-worktree check`, `list`
  and `main`) once in each onboarded project.
- **`ada-brief submit` and `ada-onboard check` work when started by a relative path from a
  subfolder.** Before, `submit` of a brief whose base branch has a PR stopped with "No such file
  or directory", and `check` reported `error brief approval`.

## 0.9.0, 27 Oct 2026

- **`presstest`**: runs the project's PressTest suite against your local site, or with
  `--env staging` the project's staging site. Never production. It ends with one line saying
  how many passed or failed. Needs Docker and a presstest.io clone (`PRESSTEST_DIR` in
  `.claude/team/local.env`).
  If the site is password-protected (Basic auth, such as a host's staging protection), it stops
  before the run and says so, instead of failing every test.
- **Tess runs the suite checks herself** with `presstest run`, instead of handing them to the
  developer. She runs on staging only if you ask.
- **Onboarding asks for the suite and the staging site**, on two lines in `PROJECT.md`. In a repo
  onboarded earlier, add a `PressTest staging:` line (a URL or `none`) and run
  `ada-onboard settings` to allow `presstest`.
- **Overlap check for briefs** (`ada-brief overlap`): before a brief is confirmed, Ada lists the
  work waiting to ship and the open PRs, marks any that change the brief's files, and reads their
  titles against the task. On any overlap she stops and asks whether to build on top of it, fold
  the work into that PR, narrow the scope or go ahead independently, and records the answer on
  the brief's new `Overlaps:` line, which the draft brief PR shows. She checks again at the PR
  gate with `ada-brief overlap --gate`, which takes the files the branch changed itself. Without
  `gh`, or with more open PRs or files than `gh` lists, the open PRs show as unknown and the
  rest still works.
- **Iris keeps the project's `DESIGN.md`**, at the repo root, in the DESIGN.md format that
  Stitch uses (README, Licence), so Stitch and other agents can use your design system. She
  reads it first. When a design is agreed, she creates it or adds the new tokens. She changes or
  removes an existing token only when you say yes, and lints the file with `npx` when it's
  available. The step's design stays in `.claude/handoff/DESIGN.md`, which now names the
  project's tokens instead of repeating their values. Bob, Claudia and Tess take token values
  from the project's file. Onboarding sets `Design guide: DESIGN.md` when the repo has one.

## 0.8.0, 22 Oct 2026

- **P20 and squash commit messages**: P20 now lets a PR's squash commit message leave what was
  verified to the PR description, so the shorter squash message meets the standard. Branch commits
  and PR descriptions still say what changed and what was verified, and whatever a squash message
  does say must still be true.
- **Shorter squash commit messages**: the message in each PR's Squash commit section holds only
  what the change does and why, the Asana link and the credit lines. The functions and tests
  paragraph and the `Verified:` and `Not verified:` paragraphs are gone; what was verified stays
  in the PR description. `ada-onboard refresh` offers the new PR template to onboarded repos.
- **Iris, the designer** (`/ada:design`): when work changes what a person sees or does, Ada now
  offers a design step once "done" is pinned down. Iris designs options with you on a Claude
  Design canvas, checks the chosen one against P32 to P39, and writes `DESIGN.md`. She starts
  from the project's design guide, then any designs you supply, then the local site; with none
  of these, from the spec and your brand, and a PDF is designed to its page size. Onboarding now
  writes a `Design guide:` line in `PROJECT.md`; in a repo onboarded earlier, add one (a path, a
  URL, a design system artifact link, or `none`) or Iris asks. Ada finishes
  the brief from it; Bob builds to it, Claudia reviews against it, and Tess compares the built
  page with it in Chrome. UI nobody specified is stopped and sent back to design. Without the
  Design type, the design is written as text. `/ada:design` also runs on its own, and the PR
  template gains a `Design:` line, which `ada-onboard refresh` offers to onboarded repos.

## 0.7.0, 21 Oct 2026

- **Grace, the bug hunter**: `/ada:bughunt` now runs as Grace, named after Grace Hopper. The
  command is unchanged. The README introduces her with the team, and `FINDINGS.md` is signed by
  her.
- **Accessibility standards (P32 to P39)**: a new `ada:standards-accessibility` skill sets the
  visual rules to WCAG 2.2 AA: text contrast, contrast for controls and focus, colour never the
  only signal, text size and spacing, reflow to 320px, target size, motion and pop-ups, and
  images of text. It also adds PIE's own floors, such as 16px body text and 44px touch
  controls. Preloaded into Bob and Claudia, so reviews can cite the rules.
- **Last run stays one line**: a functional script's `Last run` is the date, the result in a few
  words and a pointer to the detail, overwritten each run. Tess puts the full record (clock time,
  site, IDs, commits before and after, row counts, checks not run) in a new Run record section of
  TEST-REPORT.md, and never writes commit hashes or working-tree state into a script. Ada copies
  the Run record into the PR description (new line under Tested in the PR template).
- **Manual test steps in every PR:** the PR template has a section of numbered browser steps
  (where to go, what to do, what to see, and any day or time they depend on). Tess ends
  TEST-REPORT.md with them and Ada copies them into the PR. `ada-onboard refresh` offers the new
  template to onboarded repos.
- **Tess can check the local site in Chrome:** when the developer asks her to run the local
  checks and Claude in Chrome is connected, she opens the local site (`LOCAL_URL` in
  `.claude/team/local.env`), carries out the steps and records what she saw. The developer logs
  in to the admin first; for a customer's view she uses the User Switching plugin's "Switch To"
  and switches back after. She never types a password or opens another host. Without Chrome or
  User Switching, those checks go back to the developer as manual steps. Tess alone has Chrome.

## 0.6.0, 15 Oct 2026

- **Squash commit in the PR**: Ada writes the squash-merge title and message, with the role
  credits, into a new section of the PR description, so whoever merges can paste them.
- **The PR template stays current**: `/ada:begin` runs `ada-onboard refresh`, which replaces a
  project's PR template with the plugin's newer one if it hasn't been edited, and shows the
  developer the diff and asks if it has. `ada-onboard files` now records template hashes for this.

## 0.5.1, 14 Oct 2026

- **The README is for users**: what the team is for, how to install it, the commands, what
  happens in a step, brief approval and setting up a project, in short, simple sentences.
- **DEVELOPING.md is for PIE developers**: how the plugin fits together, trying a local checkout,
  the layout, the plugin mechanics, the scripts behind approval, plans and PR size, credit in
  commits, releasing and platforms.

## 0.5.0, 14 Oct 2026

- **README brought up to date:** the draft PR format, Asana linking and the dry-run switch under
  Brief approval; `ada-plan` and `ada-size` among the pre-allowed commands; the release workflow
  and CHANGELOG in the layout; bash 3.2 tested for all the scripts, Python so far only on 3.12; a
  broken sentence in Releasing fixed. The finished "Work to 0.1.0" list is gone: the CHANGELOG
  has that history.
- **Each step uses fewer usage credits.** Every role still runs and every gate still applies.
  Measured on the V&Me dry run (12 Oct 2026): Ada's one long session was 40% of the cost, review
  and fix rounds about a quarter, and every role turn started from 37k tokens before reading
  anything. Output, thinking included, was about 1%: the cost is re-reading context.
  - **A fresh session per phase.** Ada ends the session once the brief is agreed and once Claudia
    and Tess both say `Ready for PR: YES`, and the developer carries on with `/ada:pickup`.
  - **An hour's prompt cache for Ada.** `ada-onboard settings` sets `promptCacheTtl` to `1h`
    unless the project sets it. On usage credits the default is five minutes, and Ada's waits for
    the roles and the developer were re-caching up to 150k tokens at a time.
  - **Fix rounds are focused.** Bob is spawned fresh to read only the feedback and the code it
    names. Claudia has a re-review mode, on Sonnet, that checks the fixed items and the functions
    around them, and asks for a full review if the fix went further. Ada continues a role with
    `SendMessage` only when she comes back to it at once, while its cache is still warm.
  - **Review items on the tests go to Tess**, on Sonnet, in a new Test fixes mode. Bob mustn't
    edit tests, so before this a Should Fix on a test could reach `Ready for PR: YES` unfixed.
  - **Each role has only the tools it needs** (`tools:` in its agent file): read, write, Bash and
    search, with Edit for Bob. The connectors (Gmail, Asana, Chrome and the rest) are no longer
    loaded into them.
  - **Fewer turns.** The efficiency skill asks for independent calls in one turn, since each turn
    re-reads the whole context. Tess, running local checks herself, scripts each check and runs
    it in one call.
  - **Claudia's effort is `high`, not `xhigh`.** Her first full review of a step stays on Opus.
  - **Tess plans and writes the tests in one spawn**, reading the brief and `TEST-AREAS.md` once.
    It still runs alongside Bob's plan.
  - **The plan playbook is its own skill, `ada:planning`**, loaded only when work is too big for
    one PR or a plan is under way. `ada:begin`, which stays in Ada's context for the whole
    session, is about a fifth shorter.
  - **P29 is in its own skill, `ada:standards-tests`.** Tess is preloaded with only that. Bob and
    Claudia get both. The rule's number and wording are unchanged.

## 0.4.1, 13 Oct 2026

- **P31: shared software gets its version number at release, not before.** For PIE software used
  in more than one place and versioned with semantic versioning, feature PRs change no version
  (headers, `plugin.json`, changelog headings, titles); entries go under Unreleased, and the
  release decides Major, Minor or Patch and tags main. Single-instance client projects aren't
  versioned this way. The `PROJECT.md` template says which kind a project is (Versioning).
- **This repo follows it:** a Releasing section in the README, and 0.3.2, which was never
  released on its own, is folded into 0.4.0 below.
- **Tags drop the `v`**, to match PIE's other repos: `0.4.1`, not `v0.4.1`. The earlier tags were
  replaced (`v0.1.0` to `v0.4.0` are now `0.1.0` to `0.4.0`, on the same commits).
- **Releases are made by a workflow**, as on PIE's other repos: label the next-release → main PR
  `release:major`, `release:minor` or `release:patch`. `.github/workflows/release.yml` sets the
  version in `plugin.json`, moves the Unreleased entries under it, tags `main` and creates a
  GitHub release with those entries as notes, then recreates `next-release`. No zip or
  `update.json`: the marketplace installs from `main`. Its actions are pinned to commit SHAs.
- The README's Status line no longer carries a version; it points to the latest release.

## 0.4.0, 13 Oct 2026

Small PRs make the PIE review short. Work too big for one PR is now planned as several, each
with its own brief, branch and PR.

- **Plans.** Ada decides whether work fits one PR by what the reviewer has to hold in their
  head: one behaviour change or concern, a short description to check the diff against, a small
  set of functions, at most one fragile area. Not by a line count: there's no code yet at
  planning time, and lines differ in what they cost to review. If not, she recommends breaking the Epic into **units**, each shippable on
  its own: a branch from production and a PR into next-release. A unit too big for one PR but
  only useful whole is a **feature**: its branch holds its brief, and its **parts** branch from it
  and PR back into it, then the feature PRs into next-release after a functional smoke test. Two
  levels at most. Each unit ships `independent` or `after` others: after a top-level unit means
  once it's in production; after a part means once it's in the feature branch. Units and parts
  are Asana subtasks of the Epic.
- **New `ada-plan`:** `init`, `check` (validates the Units table: IDs, tasks, branches, two
  levels, order without cycles), `briefs` (drafts a brief per unit with its branch, base, plan
  and order filled in), `branches` (creates every branch without a checkout) and `status` (each
  unit's PR, approval, whether it has shipped, and what's ready next).
- **`ada-brief submit <task> <base> <branch>`** commits a planned brief to its branch without
  checking it out, and takes the plan with it: committed as `.claude/briefs/<Epic id>-plan.md`
  and shown under the brief in the draft PR. A part's brief is refused until its feature's brief
  is approved. `ada-brief status <branch>` checks any branch's brief.
- **New `ada-size <base>`** estimates how long a step takes to review: small (up to 15
  minutes), medium (45), large (90), or too big for one sitting. It weighs lines by what they
  cost to read: changed code most (about 300 lines an hour), then removals, comments and docs,
  then tests (skimmed: the reviewer relies on Tess's report); moved code (git's
  `--color-moved`) almost nothing, generated files nothing. The rates
  are in one place in the script, to be tuned against real reviews. It shows Ada the breakdown
  and includes the working tree and new files, through a throwaway index. At the PR gate Ada
  raises the estimate for a fragile area, checks it against the brief's new `Expected review:`
  level, and asks the developer before opening a PR that came out a level bigger. The PR
  template's "For the reviewer" opens with the estimate and says where the review is, and asks
  the reviewer for the actual review time, so the rates can be tuned.
- **The draft PR shows what the approver checks**, not the whole brief: what to check and the
  expected review level, the unit's place (Unit B of 6, ships after Unit A, with PR links), then
  the Outcome, Decisions, Out of scope and Definition of done in full. The builder's constraints
  and build order, and the plan (its outcome, a short units table with PR links, and why this
  breakdown), are folded away. No template guidance, empty sections or team-only lines; the full
  brief stays committed. `ada-brief body <task-id> [<branch>]` prints it.
- **Units are always "Unit D", never "D" alone**, in the plan, briefs, PRs, Asana and talk. The
  draft PRs link each mention of another unit ("Unit C", "Unit A's", "Units B and C", "**Unit A**")
  to its PR. The scripts' own output says "Unit A" too, and Ships accepts `after Unit A, Unit B`
  (or the short `after A, B`).
- **Asana links.** A PR is linked to its card with the Asana app for GitHub: on the task, Apps,
  GitHub, "Add GitHub pull request". The Asana tools can't do it, so Ada asks the developer, with
  each task and its PR URL, and checks the link is there: the task gets an attachment whose URL
  is the PR. The app may also append a block to the PR's description; `ada-brief` keeps it
  whenever it replaces the description (submit again, ready).
- **Branches are updated twice:** by merge when a unit's build starts, and before it's merged.
- The brief template has `PR into:`, `Plan:` and `Ships:` lines; the checkpoint and PR template
  say which unit of which plan. `ada-handoff-init --archive` leaves a plan in place;
  `--archive-plan` archives it when every unit has shipped. `ada-onboard settings` allows
  `ada-plan` and `ada-size`.

### Also in 0.4.0: stop on a refused tool call (12 Oct)

From V&Me, 12 Oct: auto mode's safety check refused Bob's shell edit to a docblock as "audit
tampering". Bob then made the same edit with the Edit tool and only said so in his report. The
change was one the developer had agreed, and Claudia confirmed the diff, but nothing in the role
files said a refusal means stop.

- **Bob, Claudia and Tess** never work around a refused or denied tool call (a declined prompt, a
  blocking hook, a safety check). They stop, record what was refused, and hand back to Ada.
- **Claudia** escalates any refused action that was made another way, and checks the change is
  only what the brief asked.
- **Ada** never performs a refused action herself or tells a role to retry it. She takes it to the
  developer, and tells them when a role worked around one.

## 0.3.1, 12 Oct 2026

From the review of the first full `/ada:begin` dry run (V&Me, 12 Oct).

- **New `efficiency` skill**, preloaded into Bob, Claudia and Tess, and loaded by Ada, the bug hunter
  and onboarding: grep before
  read, one read per file, no speculative calls, simple commands, docs first and code to confirm,
  conclusions not working, and Ada hands anything long to a subagent. Adapted from Three Man
  Team's token-optimisation rules.
- **Bob** no longer "matches the style" of the code around him: conventions yes, formatting per
  phpcs and P30. phpcs findings are counted from `--report=summary`'s total.
- **Commits:** a P30 reformat keeps its own commit, before the build commit (it was folded into
  the build commit by one rule and kept separate by another). Cite PIE rules as P, project rules
  as S.
- **Finished steps are archived:** `ada-handoff-init --archive <name>`. Ada archives a finished
  step's handoff files at session start instead of stopping on its checkpoint. The build log is
  per step; the checkpoint lists leftovers on the local site.
- **Tess can run the local checks herself** when the developer asks: preconditions she checks,
  no branch switching in a shared checkout, no logging in as a customer in the browser, and a
  cleanup list by ID. Customers are referred to by ID only.
- **Claudia checks the docs are still true:** a `SYSTEM.md`/`API.md` statement the diff makes
  untrue, or a missing `API.md` entry, is Should Fix.
- **Ada:** rules the developer sets for the team go to `STANDARDS.md` in a PR, never memory;
  decisions go where unit tests can reach them; the gate says whether the docs were updated.
- **Local site:** the `PROJECT.md` template says how to run WP-CLI there, puts each developer's
  paths in a git-ignored `.claude/team/local.env`, adds frozen runners, a sane clock and no
  leftovers to the safety checks, and says how to point the site at a worktree.
- **Permissions:** `ada-onboard settings` pre-allows common read-only commands and edits under
  `.claude/handoff/` and `tests/`. The first dry run ran in auto mode; the next one runs in
  default mode to find what's still missing.
- The PR template opens with "For the reviewer"; the checkpoint's resume prompt is `/ada:pickup`
  (it named a file that no longer exists); the `CLAUDE.md` template aims for about 50 lines.

## 0.3.0, 12 Oct 2026

- **Mac fix.** `ada-brief` used `mapfile`, which macOS's bash 3.2 doesn't have, so brief approval
  failed on a stock Mac in 0.2.x. All the scripts are now tested under bash 3.2.57.
- **Windows.** The scripts find Python as `python3`, `python` or `py -3` (skipping the Microsoft
  Store shortcut), strip CRLF from its output, and write files with LF endings.
- **P30: bring each function you touch up to standard, whole.** Formatting-only reformat in its
  own commit; legacy files go in Known Gaps with their phpcs count, not into the PR. Bob, Claudia
  and the brief's Definition of Done follow it.
- **Working-tree safety.** Ada checks the working tree is hers before switching branches and
  sends the developer to a worktree if someone else's work is there; the team stages files by
  name, never `git add -A` or `commit -a`. `/ada:bughunt` checks before its scratch branch and
  before replicating on a shared local site. `PROJECT.md` says which checkout the local site runs.

## 0.2.1, 12 Oct 2026

- Each role is credited by name. Ada commits the team's work (Bob and Tess no longer may), with
  `Co-Authored-By: Bob / Tess / Ada (…, Claude Code)` trailers and `Reviewed-by: Claudia`; the
  developer stays the author. `ada-onboard settings` switches off Claude Code's default
  attribution, and the PR template ends with the team's credit line.

## 0.2.0, 12 Oct 2026

- Brief approval. `PROJECT.md` gets a "Brief approval" section (Approvers, Trusted). When the
  developer's briefs need approval, Ada commits the brief to `.claude/briefs/`, opens a draft PR
  and stops until an approver adds the `brief-approved` label. Amendments are approved again.
- New `bin/ada-brief` (`who`, `submit`, `status`), allowed by `ada-onboard settings`.
- `/ada:onboard` asks who approves; `ada-onboard check` checks the section.
- The brief template has an `Approval:` line and the PR template a `Brief:` line.

## 0.1.0, 12 Oct 2026

- First public release, published to `pie/ada-and-friends` with a single clean commit.
- `ada-onboard check` ignores `<...>` inside code spans and fences, so syntax like
  `<type>/<slug>` is no longer reported as a draft prompt.
- Smoke-tested: `/ada:onboard` and `/ada:begin` on a scratch repo with `--plugin-dir`.

## 0.0.4, 10 Oct 2026

- New `/ada:onboard` skill and `bin/ada-onboard` (`files`, `gitignore`, `settings`, `check`).
- Skeleton templates for the project knowledge files, the root `CLAUDE.md`, `tests/README.md` and
  `tools/bughunt/README.md`.

## 0.0.3, 10 Oct 2026

- `/ada:bughunt` is generic: it reads `PROJECT.md` and uses `prod-wp`.
- `bin/prod-wp` takes its settings from the project's `.claude/team/prod.env` (parsed, not
  executed; values checked) and its inspectors from the project's `tools/bughunt/`. New
  `prod-wp config` command. The never-query list is per project (`PROD_FORBIDDEN`).
- Repo templates no longer name V&Me. They carry `{{PLACEHOLDERS}}` for `/ada:onboard`, plus a
  `prod.env` template.

## 0.0.2, 10 Oct 2026

- `/ada:begin` holds Ada's playbook, generalised: she reads `.claude/team/PROJECT.md`, checks her
  model, runs `ada-handoff-init`, spawns `ada:tess`/`ada:bob`/`ada:claudia`, and starts Tess's run
  mode on Sonnet. `/ada:pickup` loads it.
- New `standards` skill: the PIE rules P1–P29 (numbers kept from V&Me's S rules), preloaded into
  the agents.
- Bob, Claudia and Tess are generic and set their effort; Tess moves to Opus.
- New `bin/ada-handoff-init` and a `PROJECT.md` template.
- Removed `reference/`: its contents now live in the skills.

## 0.0.1, 10 Oct 2026

- Imported the team from pie/vandme as it stood after its first full `/begin` run (PR #545)
  and the lessons from it (PR #547). Not yet generalised; that came in 0.0.2 to 0.1.0 above.
