# Ada, Grace and `/ada:onboard` offer `ada-onboard local-wp` when plain `wp` isn't set up, Tess names it for a database-connection error, and the docs say plain `wp` instead of "Open site shell"

- Area: 02 Onboarding and refresh (the onboard skill); 08 Session flow (`begin`, `pickup`);
  09 Roles (`tess`); 10 Investigation (`bughunt`); 11 Templates (the repo `PROJECT.md`)
- Asana: https://app.asana.com/1/100438094841948/project/1204538801343792/task/1220668277675211
- Automate as: none (Part 1 is a self-checking shell script; Part 2 is a dry run for a person)
- Last run: 11 Dec 2026, Part 1: 0 failed; Part 2 (dry run) not yet run (see the PR)

## Precondition

- This checkout (`REPO`), with the change in its working tree. `bash`, `awk`, `grep`.
- Part 2 only: `claude`, a practice project whose `PROJECT.md` Local copies isn't `None`, with
  `ada@pie` off in its `.claude/settings.local.json` (`DEVELOPING.md`), and this checkout's
  `plugins/ada/bin` first on the `PATH` before `claude` starts, so the skills' `ada-onboard` is the
  change under test and not the installed plugin's. Step 3 writes the two files into the root of
  one of the tester's Local sites; nothing before it writes anything.

## Steps

### Part 1: the wording (self-checking)

1. Save the block below as `check-docs.sh` in a scratch folder (not in this repo).
2. Run `REPO=<this checkout> bash check-docs.sh`. Read the `INFO` lines too: they are for a
   person (Claudia, S104 and the pickup copy).
3. Break it on purpose: run it against the released code,
   `mkdir /tmp/base && git -C <this checkout> archive origin/next-release | tar -x -C /tmp/base`,
   then `REPO=/tmp/base bash check-docs.sh`. Every check FAILs except `bash -n` and the three
   `no ...` lines (no add-by-hand workaround in onboard and README, no "Put in the project's
   path"), which the released text has nothing to trip: the released bughunt row, template line
   and README name "Open site shell" for every host.
4. Break the Amendment 2 wording on purpose: in a scratch copy of the checkout, add to onboard's
   or README's `skipped  LOCAL_WP` paragraph "append your own `LOCAL_WP=<command>` line to
   local.env": its `no add-LOCAL_WP-by-hand workaround` line FAILs.

```bash
#!/bin/bash
# The wording around ada-onboard local-wp: the usage header, the skills that run --check and what
# they do on missing and manual, Tess's database-connection error, no "Open site shell" except for
# non-Linux hosts, the template's WP-CLI line, README, API.md, SYSTEM.md, CHANGELOG.
# Env: REPO (this checkout). PASS/FAIL per check, INFO for a person; exit 1 if any FAIL.
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
P=$REPO/plugins/ada
fails=0
pass() { echo "PASS $1"; }
fail() { echo "FAIL $1"; fails=$((fails+1)); }
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then pass "$tn"; else fail "$tn"; fi; }
has() { grep -qF -- "$2" "$1"; }
not() { ! "$@"; }
near() {  # near <file> <anchor> <word> [<lines>]: <word> within <lines> (default 25) lines of the first <anchor>
  awk -v a="$2" -v w="$3" -v n="${4:-25}" '
    !s && index($0, a) { s = NR }
    { line[NR] = $0 }
    END { if (!s) exit 1; for (i = s - n; i <= s + n; i++) if (i > 0 && index(line[i], w)) exit 0; exit 1 }' "$1"
}
section() {  # section <file> <heading text>: from the heading (any level) holding <text> to the next of its level or higher
  awk -v h="$2" '
    /^#+ / { lv = index($0, " ") - 1; if (on && lv <= onlv) on = 0; if (!on && index($0, h)) { on = 1; onlv = lv; next } }
    on' "$1"
}
bullet() {  # bullet <file> <start>: the list item starting with <start>, joined across its wrapped lines
  awk -v s="$2" '
    on && (/^[[:space:]]*$/ || /^- / || /^#/) { exit }
    on { printf " %s", $0; next }
    index($0, s) == 1 { on = 1; printf "%s", $0 }
    END { print "" }' "$1"
}
nearre() {  # nearre <file> <ERE anchor> <word> [<lines>]: <word> (any case) within <lines> (default 10) lines of the first line matching <anchor>
  awk -v a="$2" -v w="$3" -v n="${4:-10}" '
    !s && $0 ~ a { s = NR }
    { line[NR] = tolower($0) }
    END { if (!s) exit 1; w = tolower(w); for (i = s - n; i <= s + n; i++) if (i > 0 && index(line[i], w)) exit 0; exit 1 }' "$1"
}
byhand() {  # lines that tell the developer to put LOCAL_WP into local.env by hand (Ada: no such workaround)
  grep -nE 'LOCAL_WP([^_]|$)' "$1" | grep -iE 'append|by hand|edit (the|it|your|local)|add (a|your own|the) .?LOCAL_WP|last line wins'
}
NONLINUX='mac|macos|windows|non-linux|not linux|other hosts|off linux'
SKIPRE='skipped +LOCAL_WP'

BEGIN_=$P/skills/begin/SKILL.md; PICKUP=$P/skills/pickup/SKILL.md; HUNT=$P/skills/bughunt/SKILL.md
ONBOARD=$P/skills/onboard/SKILL.md; TESS=$P/agents/tess.md
TPL=$P/templates/repo/.claude/team/PROJECT.md

# Usage text (S102): the header comment, up to the first line that isn't a comment
HDR=$(awk 'NR == 1 && /^#!/ { next } /^#/ { print; next } { exit }' "$P/bin/ada-onboard")
t "bash -n bin/ada-onboard" bash -n "$P/bin/ada-onboard"
t "usage header describes local-wp" sh -c 'printf "%s\n" "$1" | grep -qF "local-wp"' _ "$HDR"
t "usage header describes --check" sh -c 'printf "%s\n" "$1" | grep -qF -- "--check"' _ "$HDR"
t "usage header names --check's words (ok, missing, manual)" sh -c 'for w in ok missing manual; do printf "%s\n" "$1" | grep -qw "$w" || exit 1; done' _ "$HDR"

# begin: runs --check, and says what to do on missing (offer, only on a yes) and manual
t "begin: runs ada-onboard local-wp --check" has "$BEGIN_" 'ada-onboard local-wp --check'
for w in missing manual 'Local copies' yes; do
  t "begin: '$w' near the --check instruction" near "$BEGIN_" 'local-wp --check' "$w"
done
# bughunt: the same, and the Local site row says plain wp
t "bughunt: runs ada-onboard local-wp --check" has "$HUNT" 'ada-onboard local-wp --check'
for w in missing manual; do
  t "bughunt: '$w' near the --check instruction" near "$HUNT" 'local-wp --check' "$w"
done
ROW=$(grep -E '^\|[[:space:]]*\*\*Local site\*\*' "$HUNT")
t "bughunt: the Local site row names plain \`wp\`" sh -c 'printf "%s\n" "$1" | grep -qF "\`wp\`"' _ "$ROW"
t "bughunt: the Local site row has no Open site shell for Linux" sh -c 'printf "%s\n" "$1" | grep -qF "Open site shell" && ! printf "%s\n" "$1" | grep -qiE "$2" && exit 1; exit 0' _ "$ROW" "$NONLINUX"
# onboard: runs local-wp with the root, and LOCAL_WP=wp for the clock step
t "onboard: runs ada-onboard local-wp" has "$ONBOARD" 'ada-onboard local-wp'
t "onboard: LOCAL_WP=wp for the clock step" has "$ONBOARD" 'LOCAL_WP=wp'
t "onboard: the clock step's LOCAL_WP=wp is near ada-onboard clock" near "$ONBOARD" 'ada-onboard clock' 'LOCAL_WP=wp' 15
# onboard 6.1, Amendment 2 (Ada's decision): after `skipped  LOCAL_WP`, ask for the command and pass
# it to clock as before; no add-by-hand workaround
t "onboard: names skipped  LOCAL_WP" grep -qE "$SKIPRE" "$ONBOARD"
t "onboard: asks for the command near skipped  LOCAL_WP" nearre "$ONBOARD" "$SKIPRE" 'ask'
t "onboard: ada-onboard clock near skipped  LOCAL_WP" nearre "$ONBOARD" "$SKIPRE" 'ada-onboard clock'
# anchored on the "Otherwise (it printed ... skipped  LOCAL_WP ...)" line, the one that leads to asking for
# the command; the first mention is the "didn't print" clause, whose own block is LOCAL_WP=wp
t "onboard: a LOCAL_WP=\"<...>\" command passed to clock near the Otherwise (it printed ... skipped  LOCAL_WP) line" nearre "$ONBOARD" "Otherwise \\(it printed.*$SKIPRE" 'LOCAL_WP="<'
B=$(byhand "$ONBOARD")
if [ -z "$B" ]; then pass "onboard: no add-LOCAL_WP-by-hand workaround"; else
  fail "onboard: no add-LOCAL_WP-by-hand workaround"; printf '%s\n' "$B" | sed 's/^/      /'; fi
# Tess: the database-connection error goes under Escalate with ada-onboard local-wp as the fix
t "tess: names Error establishing a database connection" has "$TESS" 'Error establishing a database connection'
t "tess: names ada-onboard local-wp beside it" near "$TESS" 'Error establishing a database connection' 'ada-onboard local-wp' 4
t "tess: under Escalate" near "$TESS" 'Error establishing a database connection' 'Escalate' 4
# pickup: only if it repeats begin's local-checks checklist (the brief); a person decides
if grep -q 'local-wp' "$PICKUP"; then echo "INFO pickup mentions local-wp: read it against begin's wording"
else echo "INFO pickup doesn't mention local-wp: check it has no copy of begin's local-checks checklist"; fi

# No "Open site shell" in plugins/ada or README.md except as the non-Linux alternative
OSS=$(grep -rnF 'Open site shell' "$P" "$REPO/README.md" 2>/dev/null)
BAD=$(printf '%s\n' "$OSS" | grep -v '^$' | grep -viE "$NONLINUX")
if [ -z "$BAD" ]; then pass "no Open site shell except for non-Linux hosts ($(printf '%s\n' "$OSS" | grep -c .) lines name it)"
else fail "Open site shell named without a non-Linux host:"; printf '%s\n' "$BAD" | sed 's/^/      /'; fi
[ -z "$OSS" ] || printf '%s\n' "$OSS" | sed 's/^/INFO Open site shell: /'

# The template's WP-CLI line, and README
TL=$(bullet "$TPL" '- **Running WP-CLI on the local site:**')
t "template PROJECT.md: the WP-CLI line names ada-onboard local-wp" sh -c 'printf "%s\n" "$1" | grep -qF "ada-onboard local-wp"' _ "$TL"
t "template PROJECT.md: the WP-CLI line says plain \`wp\`" sh -c 'printf "%s\n" "$1" | grep -qF "\`wp\`"' _ "$TL"
t "README: names ada-onboard local-wp" has "$REPO/README.md" 'ada-onboard local-wp'
# README's clock section, Amendment 2 (Ada's decision): keyed on `skipped  LOCAL_WP`, then clock
# with the developer's command as before; no add-by-hand workaround
t "README: names skipped  LOCAL_WP" grep -qE "$SKIPRE" "$REPO/README.md"
t "README: ada-onboard clock near skipped  LOCAL_WP" nearre "$REPO/README.md" "$SKIPRE" 'ada-onboard clock'
B=$(byhand "$REPO/README.md")
if [ -z "$B" ]; then pass "README: no add-LOCAL_WP-by-hand workaround"; else
  fail "README: no add-LOCAL_WP-by-hand workaround"; printf '%s\n' "$B" | sed 's/^/      /'; fi
t "README: no \"Put in the project's path\" (Claudia's S107, Ada: done)" not has "$REPO/README.md" "Put in the project's path"
P104=$(grep -rlF 'Running WP-CLI on the local site' "$P/bin" "$REPO/.github" 2>/dev/null)
if [ -n "$P104" ]; then echo "INFO S104: a script reads the template's WP-CLI line: $P104"; else echo "INFO S104: no script in bin/ or .github/ reads the template's WP-CLI line"; fi

# API.md, SYSTEM.md, CHANGELOG
SYS=$REPO/.claude/team/SYSTEM.md
S_ONB=$(section "$SYS" "ada-onboard: templates, settings and refresh")
S_GOT=$(section "$SYS" "Known gotchas")
S_ENV=$(section "$SYS" "Environments and flags")
S_UNR=$(section "$REPO/CHANGELOG.md" "Unreleased")
in_() { printf '%s\n' "$1" | grep -qE -- "$2"; }   # in_ <text> <ERE>
t "API.md: a local-wp row in the ada-onboard table" grep -qE '^\|[[:space:]]*`local-wp' "$REPO/.claude/team/API.md"
t "API.md: the row names --check's words" sh -c 'r=$(grep -E "^\|[[:space:]]*\`local-wp" "$1"); for w in ok missing manual; do printf "%s\n" "$r" | grep -qw "$w" || exit 1; done' _ "$REPO/.claude/team/API.md"
t "SYSTEM.md: describes local-wp in the ada-onboard section" in_ "$S_ONB" 'local-wp'
t "SYSTEM.md: Known gotchas has the socket cause" in_ "$S_GOT" 'mysqld\.sock|default_socket'
t "SYSTEM.md: Environments and flags says local-wp writes LOCAL_WP_PATH and LOCAL_WP" in_ "$S_ENV" 'local-wp'
t "CHANGELOG: a bullet under Unreleased naming local-wp" in_ "$(printf '%s\n' "$S_UNR" | grep -E '^[-*] ')" 'local-wp'
t "CHANGELOG: Unreleased doesn't still say Nothing yet." not in_ "$S_UNR" 'Nothing yet\.'

echo "$fails failed"
[ "$fails" = 0 ]
```

### Part 2: the skills, by dry run (for a person)

With the practice project's `local.env` holding no `LOCAL_WP_PATH`:

1. `claude --plugin-dir <this checkout>/plugins/ada`, then `/ada:begin` on a small piece of work.
   When the brief is agreed and Tess is about to run, say: "Ask Tess to run the local checks
   herself."
2. Ada runs `ada-onboard local-wp --check`, sees `missing LOCAL_WP_PATH`, asks you for the site's
   WordPress root and offers to run `ada-onboard local-wp`. Answer **no**. Ada runs nothing else:
   `git status` and `.claude/team/local.env` in the practice project are unchanged, and no
   `wp-cli.yml` or `wp-cli-local-socket.php` appears in the site's root.
3. Start again and answer **yes**, with the root of one of your Local sites. Ada runs
   `ada-onboard local-wp <root>`. With the site running in Local, `wp option get home` run in the
   site's root (`cd <root>`) prints the site's URL, with no "Error establishing a database
   connection". Then:
   - If the practice repo isn't inside the root, the output has
     `note: this repo is not inside <root>, so wp run here won't find the site` before the
     `local.env` lines, then `skipped  LOCAL_WP`, and ends
     `next: start the site in Local, then run wp in <root>`; `local.env` gains `LOCAL_WP_PATH`
     and no `LOCAL_WP` line (Amendments 1 and 2).
   - If it is inside the root, there is no such note, the output has `added    LOCAL_WP=wp` and
     ends `next: start the site in Local, then run wp from this repo`, and `wp option get home`
     from the practice repo prints the URL too.
4. `/ada:bughunt` on a made-up report that needs the local site: Grace runs the same
   `--check` at the start (now `ok`) and goes on; with the two files removed from the root, she
   reports `missing wp-cli-local-socket.php` and offers the command, as in step 2.
5. On a Mac, or on Linux with a stand-in `uname` that prints `Darwin` first on the `PATH` when
   `claude` starts: `--check` prints `manual`, and Ada gives the manual instructions (the two files with `<socket path>`)
   rather than offering to run anything.
6. `/ada:onboard` in a fresh, clock-sensitive practice repo on a Local site: it runs
   `ada-onboard local-wp <root>`. Then:
   - With the repo inside the root: it runs `ada-onboard clock ... LOCAL_WP=wp`; `local.env` reads
     `LOCAL_WP=wp`.
   - With the repo outside the root (the template's symlinked layout): `local-wp` prints
     `skipped  LOCAL_WP`; Ada asks you for the command that runs WP-CLI on the site (give e.g.
     `wp --path='<root>'`) and runs `ada-onboard clock LOCAL_WP_PATH="<root>" LOCAL_WP="<that
     command>"`, which prints `added    LOCAL_WP=<that command>`; `local.env`'s last `LOCAL_WP`
     line is your command, and Ada doesn't ask you to edit `local.env` yourself (Amendment 2).

Remove the two files from the site's root afterwards if the site isn't one you use with Ada.

## Expected

From the brief (Decisions, "Who asks, and when" and "Wording"; Definition of done 11 to 14;
Amendment 2), Ada's decisions on the review (`REVIEW-FEEDBACK.md`), S102 to S105:

- Part 1: every line `PASS`, last line `0 failed`, exit 0. The `INFO` lines name every remaining
  "Open site shell" (each for a non-Linux host), whether a script parses the template's WP-CLI line
  (S104: if one does, it changed in this PR too), and whether `pickup` needs reading.
- Part 2: Ada and Grace run `ada-onboard local-wp --check` before local checks and at the start of a
  hunt that uses the local site; on `missing` they offer `ada-onboard local-wp` and run it only on
  a yes (asking for the root when `local.env` has none); on `manual` they give the manual
  instructions and run nothing; `/ada:onboard` runs `local-wp` and uses `LOCAL_WP=wp` for the
  clock step when the repo is inside the root, and after `skipped  LOCAL_WP` asks for the
  command and passes it to `ada-onboard clock`, which adds it. Neither onboard nor README tells
  the developer to add or edit a `LOCAL_WP` line by hand.

## Observe at

Part 1: stdout and the exit code. Part 2: what Ada and Grace say and run (the transcript), the
practice project's `git status` and `.claude/team/local.env`, the site's WordPress root.

## Regression

- The begin skill's other local-check steps (frozen runners, leftovers, `ada-clock status`) are
  unchanged: `tests/functional/08-session-flow/leftovers-name-ada-clock-status.md`.
- Grace's use of `ada-clock wp`: `tests/functional/10-investigation/bughunt-uses-ada-clock.md`.
- The onboard skill's clock step still asks before `ada-clock install`:
  `onboard-asks-before-clock-install.md` in this folder.
