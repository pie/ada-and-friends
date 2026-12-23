---
name: onboard
description: Set a project repo up for the ada team. Copies the templates, writes the settings and drafts the .claude/team/ knowledge files from the code. Use once per repo, before the first /ada:begin.
---

# Onboarding a repo

You set this repo up so Ada, Bob, Claudia and Tess can work in it. The mechanical parts are done
by `ada-onboard` (on your PATH), so they're the same in every repo. Your part is the knowledge.
The team is only as good as `SYSTEM.md`: a thin or wrong one gives confident, wrong work. So
**draft from evidence, mark what you couldn't confirm, and hand it to the developer to correct**.
Never invent a fact to fill a gap.

**Load the `ada:efficiency` skill** (Skill tool) and work to it. Drafting the knowledge means
surveying a whole codebase: send each broad survey (the layout, the hooks, the data model, the
deploys) to an Explore agent and keep its findings with their file references, rather than
reading the code into this session.

## 1. Check before you start

- You're at the root of a git repo, and the working tree is clean. If not, stop and say so.
- `.claude/team/PROJECT.md` doesn't exist yet. If it does, the repo is already onboarded: run
  `ada-onboard check` and help with whatever it lists, rather than starting again.
- **The layout.** The team expects deployable code under folders (e.g. `themes/<theme>/`,
  `plugins/`), so the repo root can hold `tools/`, `tests/` and `.claude/`. If the repo root *is*
  the theme or plugin, say so and stop. Moving it is its own PR: `git mv` into `themes/<theme>/`,
  repoint the deploy workflows, and update the local setup. Offer to plan it, then onboard
  afterwards.
- Create a branch for the onboarding: `dev/ada-onboard/<task>`, from the branch the developer says
  work starts from. Ask them for the task link, if there is one.

## 2. Gather the facts

Read what you can before asking. Then put **one short list** to the developer for what you
couldn't find or aren't sure of, and wait for answers:

| Fact | Where to look first |
|---|---|
| Project name, client, people | git log authors, README, `style.css` / plugin headers |
| Code directory (`CODE_DIR`) | the repo layout |
| Text domain, package, namespace | `style.css`, plugin headers, `namespace` lines, `phpcs.xml.dist`. The unit tests live in `<NAMESPACE>\Tests`, so a project with no namespace gets one for its tests from its name, e.g. `AscottAnalytical`; never `none` |
| Timezone | ask (WordPress's own setting is in the database) |
| Branches, environments, deploys | `.github/workflows/`, branch names on the remote |
| Known-issues project | ask |
| Known gap cards | ask: "Which Asana project and section should known gap cards go in?" Suggest the `Backlog` section of the known-issues project |
| Known gap prefix | don't ask: pick a short code from the project's name, 2 to 8 capital letters and no digits. Known gap card names carry it |
| Kind | ask: "Is this a plugin or theme PIE sells and supports, or a client's website?" The first is `product`, the second `site`. For a product, also ask for the Asana project for its support tickets (its name and GID). Step 5 puts them in the knowledge base's `config.json` |
| Brief approval | ask both, whatever the first answer: "Will anyone outside PIE write code here?" and "Who decides what?" (a client may approve wording or design when PIE writes all the code). If nobody's briefs need approving, write `Approvers: none`, leave the template's areas table in its comment and add `- **Areas:** defaults kept (<name>, <date>)` after the `Trusted:` line (name from `git config user.name`, today's date written like `4 Nov 2026`). Otherwise, for who decides what, offer the starter areas as a table to edit, never imposed (if they keep one area, write the same `defaults kept` line, so `/ada:begin` never offers the note): Wording and content `content`; Design and UI `design`; Price `price`; System behaviour (catch-all) `system`; Fragile areas `fragile`; Security, auth and payments `security`; New dependency, data repair or migration `dependencies`. The developer may drop, rename or add rows; one row stays the catch-all. Ask for each row's approvers (Approved by: `Approvers`, `@logins`, both, or `none`), naming a client developer where they own the area. Then the GitHub logins of the PIE people who approve briefs (`Approvers:`, which `Approvers` in the table stands for), and, if anyone outside PIE writes code, any client developers trusted to build without approval (`Trusted:`; Trusted approves every area). Collaborator logins: `gh api repos/<owner>/<repo>/collaborators -q '.[].login'`. Move the agreed table out of the comment in `PROJECT.md`'s Brief approval section, then run `ada-brief areas`: it exits 0 and prints each slug with its approvers. If briefs need approval, ask whether any change on this project should always be approved again, beyond the defaults in `/ada:begin` (its `approval.md`), and which area each goes back to; list them on `Re-approval triggers:`, else leave `none` |
| Budget | ask: "Is this a project where a slip costs little (a brochure site, no payments or subscriptions)?" Yes → `lean`; otherwise `standard`. Say they can change it at any time, and that a step in a fragile area should run on `standard` |
| Fragile areas | ask, and look for the code that's changed most and broken most (git log, reverts, "fix" commits) |
| Clock-sensitive behaviour | look for date and weekday logic, cut-off times and scheduled actions; then ask: yes (with the times to test, e.g. Friday after noon) or no |
| Production SSH, table prefix, logs path | ask; WP Engine is `<install>@<install>.ssh.wpengine.net` and `sites/<install>/wp-content/uploads/wc-logs` |
| Expensive or sensitive tables, classes whose constructors write | ask, and grep for views, `CREATE VIEW` and constructors that save |
| How local copies are made safe | ask |
| PressTest image | the latest runner image version: `gh api repos/pie/presstest.io/contents/VERSION -q .content \| base64 -d`. If `gh` can't read it, ask |
| PressTest shared suites | `wordpress-core`, and `woocommerce-core` if the site runs WooCommerce; confirm with the developer, or `none` |
| Existing PressTest tests | whether pie/presstest.io has a folder for this project under `all-tests/` (`gh api repos/pie/presstest.io/contents/all-tests -q '.[].name'`). If it does, its tests move into `tests/presstest/` as a separate step, not during onboarding |
| PressTest staging site | ask: the staging URL PressTest may run against, or `none` if there's no staging or Cloudflare's bot challenge blocks PressTest there. Never production |
| Design guide (what Iris designs within) | if the repo has a root `DESIGN.md`, `Design guide: DESIGN.md`; else a style guide or pattern library in the repo (e.g. under `docs/`, a `styleguide` folder), or a link to one in the README; else `none`, for the developer to correct with a URL or a design system artifact link |

## 3. Copy the templates and write the settings

```sh
ada-onboard files PROJECT_NAME="..." PACKAGE=... NAMESPACE=... TEXT_DOMAIN=... TIMEZONE=... \
    CODE_DIR=... PROD_SSH=... PROD_PREFIX=... PROD_LOGS=...
ada-onboard gitignore
ada-onboard settings
```

- `files` never overwrites. Anything it reports as `kept` already existed: merge the template's
  intent into it by hand, if it's needed at all. It records a hash of each file it copies in
  `.claude/team/.template-hashes`; commit that with the templates. When a later plugin version
  changes the PR template, `/ada:begin` refreshes it from there (`ada-onboard refresh`).
  A template the project deletes stays deleted: `files` and `refresh` print `removed` and don't
  copy it back. To bring one back, delete its line from `.template-hashes` and run `files`.
- `settings` changes what Claude may run in this repo. **Show the developer the printed result and
  get their yes before you commit it.** It enables the plugin, allows the read-only and lint
  commands, and denies pushes to the production and release branches and direct SSH to
  production.
- If the project has no production access to set up, leave `PROD_SSH` out. `prod-wp` then says so
  instead of guessing.

If briefs need approval, suggest a `.github/CODEOWNERS` line, `/.claude/ @<an approver>`, so a
change to the approval lists and areas table (or any team file) needs a PIE review. It only
takes effect with branch protection requiring code-owner review; say so, and leave turning that
on to PIE.

Commit the onboarding with the trailer `Co-Authored-By: Ada (Claude Code) <ada@ada.pie.co.de>`.

Then `composer install -d tools`. Run `tools/vendor/bin/phpunit` to check the harness loads; with
no tests yet, a "no tests executed" result is expected. Edit `tests/unit/bootstrap.php` to load the
first file worth testing, if there's an obvious one: a file of pure business rules.

## 4. Draft the knowledge

Fill the templates in `.claude/team/` and the root `CLAUDE.md` from the code, its history and any
existing docs:

- **`PROJECT.md`:** the facts from step 2. Fill every section; write "none" rather than leaving a
  prompt. Fill the `Design guide:` line under The project (add it if `PROJECT.md` was there
  before and has none): `DESIGN.md` for a root `DESIGN.md`, another path in the repo, a URL, a
  design system artifact link, or `none`. Iris reads it when she designs (`ada:design`, Look
  first). Write the `PressTest image:` line as the version in a code span, first on the line
  (`` `1.0.0` ``), the `PressTest shared suites:` line as one code span per suite
  (`` `wordpress-core`, `woocommerce-core` ``), and the `PressTest staging:` line as the staging
  URL in a code span, or `none` for any of them: `presstest run` reads them. `ada-onboard files`
  copies a first test, `tests/presstest/site_test.js`; keep it unless PressTest is `none`. Write
  the `Kind:` line as `` `product` `` or `` `site` `` in a code span, and leave `Knowledge base:`
  as `` `none` ``: step 5 sets it for a product.
- **`SYSTEM.md`:** the model, what fires when (hooks, scheduled actions, webhooks, cron), each
  fragile area, the environments, and the gotchas. Trace each claim to code and cite it
  (`file:line`). Mark anything you inferred but couldn't trace with *(unverified)*.
- **`API.md`:** the classes and helpers that already exist, with signatures, and a "Never" list.
- **`STANDARDS.md`:** the project's own rules from S100 onwards, its logging sources, and its
  owning classes. Leave the P rules to the plugin; don't copy them in.
- **`TEST-AREAS.md`:** the areas, numbered; where to observe results; the clock positions, if
  anything depends on time. If nothing does, Dates and the clock says "none" and nothing else:
  delete its `ada-clock` steps and rules. The PressTest column names each area's files under
  `tests/presstest/` (`site_test.js` to start with), or `none`.
- **`CLAUDE.md`:** short. The layout, the team commands, and the project's one or two hard rules.
- **`prod.env`:** add the never-query list (`PROD_FORBIDDEN`) once you know it.

Depth matters most where the fragile areas are. A shallow line about a stable area is fine; a
shallow line about the area that breaks is not.

## 5. The knowledge base

Only when `PROJECT.md`'s Kind line says `product`. When it says `site`, skip this step: don't run
`ada-onboard kb`, and leave `Knowledge base:` as `` `none` ``.

A product's knowledge base holds its past support issues. Ada and Grace add to it as they work
support cards, and Grace searches it when she investigates a bug.

1. **Create the folder.** Run `ada-onboard kb`. It copies the plugin's knowledge-base template
   into `knowledge-base/`, never overwriting a file that exists, and prints `created` or `kept`
   per file. If the developer wants the folder somewhere else in the repo, give its path:
   `ada-onboard kb docs/kb`.
2. **Fill `config.json`** in the folder from the step 2 answers: `{{ASANA_PROJECT_NAME}}` and
   `{{ASANA_PROJECT_GID}}` with the Asana project for support tickets.
3. **Set the `Knowledge base:` line** in `PROJECT.md` to the folder's path in a code span
   (`` `knowledge-base/` ``). `ada-onboard check` reads it, and reports the folder if it's
   missing or `config.json` still holds a `{{KEY}}`.

The folder is committed with the drafted knowledge (step 7).

## 6. The local clock

Only when `PROJECT.md`'s Clock-sensitive behaviour line says yes. When it says no, skip this
step: don't run `ada-onboard clock` or any `ada-clock` command, and don't ask about the clock.

`ada-clock` (on your PATH) moves the local site's clock for date checks, so nobody changes the
computer's clock to test a date. Each developer's setup is in `.claude/team/local.env`, which
`ada-onboard gitignore` keeps out of git (step 3): nothing in this step is committed. Read only
the lines of `local.env` named here; the file also holds the developer's secrets.

1. **Write the setup.** Ask the developer for the site's WordPress root (on Local, the site's
   `app/public`, as an absolute path), unless you have it. On a Local site, first run
   `ada-onboard local-wp "<the root>"`, which sets plain `wp` up to reach the site's database.
   When it ends with its `next:` line and didn't print `skipped  LOCAL_WP`, run
   `ada-onboard clock` with `LOCAL_WP=wp`:

   ```sh
   ada-onboard clock LOCAL_WP_PATH="<the root>" LOCAL_WP=wp
   ```

   Otherwise (it printed `manual` or `skipped  LOCAL_WP`, or refused), give the developer what
   it printed and ask for the command that runs WP-CLI on the site (`PROJECT.md`, Running WP-CLI
   on the local site; else `wp --path=<the root>`). Then run `ada-onboard clock` with both, quoted:

   ```sh
   ada-onboard clock LOCAL_WP_PATH="<the root>" LOCAL_WP="<the command>"
   ```

   It picks the setup, `local-linux` on Linux with Local installed and `manual` anywhere else,
   and writes `ADA_CLOCK_ADAPTER`, `LOCAL_WP_PATH` and `LOCAL_WP` to `local.env`, keeping any
   value already there. Tell the developer the setup (its `setup:` line) and which keys it kept.
2. **`LOCAL_URL`.** Every `ada-clock` command but `extension` needs the local site's address in
   `local.env`. Check for that line only:
   `grep -E '^[[:space:]]*LOCAL_URL[[:space:]]*=' .claude/team/local.env`. If it's missing, ask
   the developer to add `LOCAL_URL=<the site's address>` (its host `localhost`, `127.0.0.1`, or
   ending in `.local` or `.test`), and wait before step 3.
3. **Ask before `ada-clock install`.** It changes the site, and under `local-linux` Local's own
   files outside this repo, so ask the developer first, saying what it changes, and run it only
   on their yes:
   - Either setup: it copies a mu-plugin into the site's `wp-content/mu-plugins/` and, when the
     site is inside this repo, adds two lines to `.git/info/exclude`.
   - `local-linux`, outside the repo: Local's `php-fpm` for the site's PHP build is wrapped, and
     that wrapper is shared by every Local site on the same build (the others stay on real
     time); three lines are added to the site's pool template
     (`conf/php/php-fpm.d/www.conf.hbs`); and a clock file is written in
     `~/.config/ada-clock/`. `ada-clock uninstall` undoes each of them.
   - `local-linux` needs libfaketime first: the developer runs `sudo apt install faketime`
     themselves. Never run `sudo` yourself.
   - `local-linux`: afterwards the developer restarts the site in Local (Stop site, then Start
     site), so the wrapper and the pool lines load.
   - Then run `ada-clock status`. Exit 0 with the first line `ada-clock: real` means it works;
     otherwise show the developer what it printed.
4. **Offer the Chrome extension only once `ada-clock install` is done.** The extension takes the
   fake time from the `ada_clock` cookie that the installed mu-plugin sets, so without the
   install it does nothing.
   - If the developer declined `ada-clock install`, don't offer it. Tell them the Chrome
     extension comes with the install: once they've run `ada-clock install`, they can run
     `ada-clock extension`.
   - If the install is done, offer it for date checks in the browser. While the clock is set, it
     gives the site's own JavaScript the fake time. On the developer's yes, run
     `ada-clock extension`; it copies the extension to `~/.config/ada-clock/chrome-extension/` and
     prints how to load it in Chrome (`chrome://extensions`, Developer mode, Load unpacked).

## 7. Hand over

1. Run `ada-onboard check` and fix what it lists, except the prompts only the developer can
   answer.
2. Commit on the onboarding branch: the templates and settings in one commit, the drafted
   knowledge in another (with the knowledge-base folder, for a product), so the knowledge can be
   reviewed on its own.
3. Tell the developer, in a short list:
   - what you drafted, and how many lines are marked *(unverified)*;
   - what you couldn't find out;
   - that **they must read and correct `SYSTEM.md` and `PROJECT.md` before the first
     `/ada:begin`**;
   - that each developer adds their PressTest logins and the site's report token, the
     `PRESSTEST_*` lines, to `.claude/team/local.env` (`PROJECT.md`, Local copies), checks them
     with `presstest config`, logs Docker in to ghcr.io once (the runner image is private:
     the ada README's PressTest tests section has the steps), and runs `presstest run` once against their local site;
   - if pie/presstest.io has tests for this project, that moving them into `tests/presstest/` is
     its own step;
   - if the project is a product, where its knowledge base is, that it starts empty, and
     that Ada and Grace add entries as they work support cards;
   - if the project is clock-sensitive, the clock setup `ada-onboard clock` chose, and what is
     still to do for it (`LOCAL_URL`, `sudo apt install faketime`, `ada-clock install`, the
     restart in Local). Each other developer runs `ada-onboard clock` and `ada-clock install`
     on their own machine.
4. Open the PR as `PROJECT.md` says, with `gh` if it's available. The PR description lists the
   unverified claims so the reviewer can check them.
5. Tell them how teammates get the plugin. When they open the repo, they accept the folder trust
   prompt, then run `claude plugin install ada@pie --scope project` once. Their machine needs git
   access to `pie/ada-and-friends`.

## Never

- Invent a fact about the system to fill a section. "Not known yet" is a valid entry.
- Overwrite an existing file. `ada-onboard` won't, and you don't by hand either.
- Commit `settings.json` changes the developer hasn't seen.
- Move the code layout as part of onboarding.
