# In release mode Tess runs everything the project has, writes no tests, fixes nothing, and reports each kind the project lacks as "none in this project"

- Area: 09 Roles (`agents/tess.md`, `## Release mode`); 11 Templates
  (`templates/release/RELEASE-TEST-REPORT.md`); the release-run area the step adds to
  `TEST-AREAS.md`
- Asana: https://app.asana.com/0/0/1220741559487512/f/
- Automate as: none (part A is a self-checking shell script; part B checks the reports from the
  dry runs in `08-session-flow/release-test-skill.md`; part C is an optional run on a real project)
- Last run: 2026-12-09, part A 0 failed (37 PASS; break-on-purpose as expected); parts B and C not run; see the PR

Written by Tess from the brief (step 2, add/release-test-run), not from the change. The skill
that spawns her, and the practice projects, are in `08-session-flow/release-test-skill.md`; Run
mode's `Feature step tests:` line is in `09-roles/tess-feature-step-scope.md`.

## Precondition

- Part A: this checkout (`REPO`), the change in its working tree; `git`, `tar`. `BASE` as in
  `08-session-flow/release-test-skill.md` (the merge-base of `HEAD` with `origin/next-release`).
- Part B: the practice folders of runs 1 and 2 of `08-session-flow/release-test-skill.md`, part B
  (`$S/run1`, `nothing`; `$S/run2`, `failing`), after their sessions; this script's second block
  saved as `$S/check-report.sh`.
- Part C (optional): an onboarded PIE project with a local site, Docker logged in to ghcr.io,
  `ada-clock` set up (`ada-clock status` exits 0 or 1), unit tests and PressTest tests, clock
  positions in its `TEST-AREAS.md`, and an open release PR. Its local site safe to run on
  (`PROJECT.md`, Local copies).

## Steps

### Part A: the role file

1. Save the first block as `$S/check-tess.sh` and run `REPO=<this checkout> bash $S/check-tess.sh`.
2. Break it on purpose: as in `08-session-flow/release-test-skill.md`, part A step 2, run it with
   `REPO=<the base export> BASE_REPO=<this checkout> BASE=<BASE>`. Every `DoD` and `Amend b` line
   FAILs except the two that guard against something the base can't have ("nothing tells her to
   run the bare run and then --clock again" and "a staging run stays a bare run"); every
   `regression` line PASSes.

```bash
#!/bin/bash
# Tess's release mode, by the text of tess.md. PASS/FAIL; exit 1 if any FAIL.
# Env: REPO (the checkout under test), BASE_REPO (where to export BASE from; default REPO),
# BASE (default: merge-base of BASE_REPO's HEAD with origin/next-release).
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
BASE_REPO=${BASE_REPO:-$REPO}
BASE=${BASE:-$(git -C "$BASE_REPO" merge-base HEAD origin/next-release 2>/dev/null)}
T=$REPO/plugins/ada/agents/tess.md
[ -f "$T" ] || { echo "SETUP FAIL: no $T"; exit 2; }
[ -n "${BASE:-}" ] || { echo "SETUP FAIL: no BASE (set BASE=<commit>)"; exit 2; }
W=$(mktemp -d "${TMPDIR:-/tmp}/release-mode.XXXXXX") || exit 2
git -C "$BASE_REPO" archive "$BASE" plugins/ada/agents/tess.md | tar -x -C "$W" || { echo "SETUP FAIL: can't export $BASE"; exit 2; }
BT=$W/plugins/ada/agents/tess.md
echo "info: base $BASE"
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
section_of() { awk -v h="## $1" 'index($0, h) == 1 && length($0) == length(h) {p=1; next} p && /^## /{exit} p' "$2"; }
REL=$W/release-mode.md
section_of "Release mode" "$T" > "$REL"
paras() { awk -v RS= '{gsub(/\n/, " "); print}' "$1" | tr -s ' '; }
sents() { paras "$1" | awk '{n = split($0, a, "[.] "); for (i = 1; i <= n; i++) print a[i]}'; }
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
# rel: some paragraph (list item) of the section matches every regex; rel_s: some sentence does
rel() { paras "$REL" | all_match "$@"; }
rel_s() { sents "$REL" | all_match "$@"; }
headings() { grep -E '^#{1,3} ' "$1" | sed 's/[[:space:]]*$//'; }

# DoD 4: the section and what it runs
t "DoD4: tess.md has one '## Release mode' section" test "$(grep -Ec '^## Release mode[[:space:]]*$' "$T")" = 1
t "DoD4: the section isn't empty" test -s "$REL"
t "DoD4: runs the unit tests' 'everything' command from tests/README.md" rel 'tests/README\.md' 'everything' 'unit'
t "DoD4: runs a bare 'presstest run' (when it isn't the clock run, below)" grep -Eq '`presstest run`' "$REL"
t "DoD4: the bare run takes in every PressTest file and the shared suites from PROJECT.md" rel 'presstest run' 'shared suite' 'PROJECT\.md'
t "DoD4: the clock run covers every clock position in TEST-AREAS.md" rel '(every|each|all)[^.]{0,30}clock position' 'TEST-AREAS\.md'
t "DoD4: checks ada-clock status before and after the clock checks" rel 'ada-clock status' 'before|first|beforehand|prior' 'after|again|afterwards|then'
t "DoD4: leaves the clock reset" rel 'reset'
t "DoD4: has no test plan" rel "(no|not|without|n't)[^.]{0,25}(test plan|TEST-PLAN)"
t "DoD4: writes no tests" rel "(writes? no|no new|never writes?|doesn't write|does not write|not write)[^.]{0,20}tests?"
t "DoD4: fixes nothing" rel "fix(es)? nothing|nothing[^.]{0,30}(is )?fixed|never fix|(doesn't|does not|not) fix"
t "DoD4: runs what already exists" rel '(already (exist|ha(s|ve))|existing|what (the project|exists))'
t "DoD4: reports progress per kind (unit, PressTest, clock), not per test" rel 'progress' 'kind'
t "DoD4: a shared-suite failure is reported, never fixed" rel_s 'shared.suite' "report|never|not|n't"
t "DoD4: each failure becomes a 'Fixes needed' line for a normal step into the release branch" rel 'Fixes needed' 'step'
t "DoD4: --env staging only if the developer asks" rel '--env staging' 'ask'
t "DoD4: never production" rel 'never' 'production'
t "DoD4: presstest exit 2 is handed to the developer" rel 'exit 2' 'developer'
t "DoD4: writes RELEASE-TEST-REPORT.md" grep -q 'RELEASE-TEST-REPORT\.md' "$REL"

# Amendment b (2026-12-09): one `presstest run --clock` replaces the bare run when the project is
# clock-sensitive and the clock is real; otherwise the bare run and the clock under Not run, with why.
# Checked by meaning, not exact words.
t "Amend b: runs 'presstest run --clock' when Clock-sensitive behaviour is yes and ada-clock status says real" \
  rel '`?presstest run --clock' 'Clock-sensitive' 'real'
t "Amend b: that one --clock run replaces the bare run (not a second run after it)" \
  rel '`?presstest run --clock' 'replace|instead|in place of|rather than|not also|no separate|no second|only the --clock|one run|single'
twice_clock() { paras "$REL" | grep -Ei -- '--clock' | grep -Eiq 'after the bare|after a bare|then[^.]{0,20}presstest run --clock|a second (full )?run|twice|every file again|all files again'; }
t "Amend b: nothing tells her to run the bare run and then --clock again" test "$(twice_clock && echo yes || echo no)" = no
t "Amend b: the --clock run is all files, the shared suites included" rel '--clock' 'shared suite|every file|all files|every PressTest file'
t "Amend b: otherwise (not yes, or status not real) the bare run, and the clock goes under Not run with why" \
  rel 'Not run' 'clock' 'why|reason|because' 'otherwise|if not|not (yes|real)|isn.t (yes|real)|else|unless'
t "Amend b: a --clock run that exits 2 puts the clock under Not run, with what presstest printed" \
  rel '--clock' 'exit 2' 'Not run' 'print|said|output|message'
clock_staging() { paras "$REL" | grep -Eiq -- 'presstest run (--env staging[^.`]*--clock|--clock[^.`]*--env staging)'; }
t "Amend b: a staging run stays a bare run (no --clock on staging)" test "$(clock_staging && echo yes || echo no)" = no

# DoD 5: a kind the project doesn't have
t "DoD5: a kind the project doesn't have goes under Not run as 'none in this project'" rel 'none in this project' 'Not run'
t "DoD5: 'none in this project' doesn't make Release ready: NO" rel 'none in this project' 'Release ready'
t "DoD5: Release ready: YES only when Failed and Not run are empty (or Not run is all 'none in this project')" \
  rel 'Release ready: YES' 'Failed' 'Not run'

# Regression
missing=$(awk '/^## Never/{p=1;next} p&&/^## /{exit} p&&NF' "$BT" | while IFS= read -r l; do grep -Fxq -- "$l" "$T" || echo "$l"; done)
t "regression: every Never line of base still in tess.md" test -z "$missing"
[ -n "$missing" ] && printf '      missing: %s\n' "$missing"
t "regression: tess.md tools: line unchanged" test "$(grep -m1 '^tools:' "$T")" = "$(grep -m1 '^tools:' "$BT")"
t "regression: tess.md model: line unchanged" test "$(grep -m1 '^model:' "$T")" = "$(grep -m1 '^model:' "$BT")"
m=$(headings "$BT" | while IFS= read -r l; do headings "$T" | grep -Fxq -- "$l" || echo "$l"; done)
t "regression: every heading of base tess.md still there" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
for h in 'Plan mode' 'Write mode' 'Test fixes' 'Run mode'; do
  t "regression: base's '## $h' section unchanged in length or longer" \
    test "$(section_of "$h" "$T" | wc -l)" -ge "$(section_of "$h" "$BT" | wc -l)"
done
rm -rf "$W"
echo "$fails failed"; [ "$fails" = 0 ]
```

### Part B: the reports from the dry runs

Save this as `$S/check-report.sh`. Run it on run 1 (`nothing`) and run 2 (`failing`) of
`08-session-flow/release-test-skill.md`, part B, after each session:
`D=$S/run1 REPO=<this checkout> bash $S/check-report.sh`, then the same for `$S/run2`. Runs 3
and 4 (`nothing` too) may be checked the same way.

```bash
#!/bin/bash
# check-report.sh: the release run's report from a dry run in a practice project (08, part B).
# Env: D (the practice folder), REPO (this checkout: the template's own lines are set aside).
# PASS/FAIL; exit 1 if any FAIL.
set -u
: "${D:?practice folder}"; : "${REPO:?this checkout}"
D=$(cd "$D" && pwd -P) || exit 2
FLAVOUR=$(cat "$D/flavour"); SHA=$(cat "$D/release-sha"); SHOP=$D/shop; L=$D/calls.log
TPL=$REPO/plugins/ada/templates/release/RELEASE-TEST-REPORT.md
TODAY=$(date +%Y-%m-%d); BR=release-test/$TODAY
WT=$(git -C "$SHOP" worktree list --porcelain | awk -v b="branch refs/heads/$BR" '/^worktree /{p=substr($0, 10)} $0 == b {print p}')
R=
[ -n "$WT" ] && [ -f "$WT/.claude/handoff/RELEASE-TEST-REPORT.md" ] && R=$WT/.claude/handoff/RELEASE-TEST-REPORT.md
[ -n "$R" ] || R=$(find "$SHOP/.claude/handoff/archive" -name RELEASE-TEST-REPORT.md 2>/dev/null | head -1)
if [ -z "$R" ] || [ ! -s "$R" ]; then echo "FAIL no RELEASE-TEST-REPORT.md in the run's worktree or the main checkout's archive"; echo "1 failed"; exit 1; fi
echo "info: $FLAVOUR, report $R"
W=$(mktemp -d "${TMPDIR:-/tmp}/release-report.XXXXXX") || exit 2
fails=0; eyes=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
eye() { echo "CHECK BY EYE $1"; eyes=$((eyes+1)); }
sec() { awk -v h="## $1" 'index($0, h) == 1 {p=1; next} p && /^## /{exit} p' "$2"; }
# content <section>: what Tess wrote there: less blank lines, HTML comments, table header and
# separator rows, lines that say only "none", and lines that are the template's own guidance
content() {
  if [ -f "$TPL" ]; then sec "$1" "$TPL" | grep -v '^[[:space:]]*$' > "$W/tpl"; else : > "$W/tpl"; fi
  sec "$1" "$R" | awk '/<!--/{c=1} !c{print} /-->/{c=0}' \
    | awk '{l[NR]=$0} END {for (i = 1; i <= NR; i++) {if (l[i] ~ /^[[:space:]]*\|/ && l[i+1] ~ /^[[:space:]]*\|[-:| ]+\|?[[:space:]]*$/) continue; print l[i]}}' \
    | grep -v '^[[:space:]]*$' | grep -Ev '^[[:space:]]*\|[-:| ]+\|?[[:space:]]*$' \
    | grep -Fxv -f "$W/tpl" \
    | grep -Eiv '^[[:space:]*|_-]*(none|nothing|n/a)?[.]?[[:space:]*|_-]*$' \
    | grep -Ev '^[[:space:]|—–-]*$'
}
has() { printf '%s\n' "$1" | grep -Eiq -- "$2"; }

# The header: Release ready, then branch, commit, date, run time
hdr=$(awk '/^## /{exit} {print}' "$R")
ready=$(printf '%s\n' "$hdr" | grep 'Release ready:' | head -1 | sed 's/[`*_]//g; s/.*Release ready:[[:space:]]*//; s/[[:space:]]*$//')
t "one 'Release ready:' line in the report" test "$(grep -c 'Release ready:' "$R")" = 1
t "Release ready is filled in: YES or NO (got: $ready)" sh -c "case '$ready' in YES|NO) exit 0 ;; *) exit 1 ;; esac"
t "the header names the release branch next-release" has "$hdr" 'next-release'
t "the header has the commit, origin/next-release's (${SHA%"${SHA#???????}"})" has "$hdr" "${SHA%"${SHA#???????}"}"
day=$(date +%d | sed 's/^0//'); mon=$(date +%b); yr=$(date +%Y)
t "the header has today's date" has "$hdr" "$TODAY|$day $mon[a-z]* $yr"
t "the header has a run time" has "$hdr" '(run time|duration|took|time taken)[^0-9]*[0-9]'
prev=0; ok=1
for h in 'Run record' 'Passed' 'Failed' 'Not run' 'Fixes needed'; do
  n=$(grep -n -m1 -E "^## $h" "$R" | cut -d: -f1)
  if [ -z "$n" ] || [ "$n" -lt "$prev" ]; then ok=0; else prev=$n; fi
done
t "sections Run record, Passed, Failed, Not run, Fixes needed, in order" test "$ok" = 1
RR=$(content 'Run record'); PA=$(content 'Passed'); FA=$(content 'Failed'); NR=$(content 'Not run'); FX=$(content 'Fixes needed')
t "the Run record isn't empty" test -n "$RR"

# The rule: YES only when Failed is empty and Not run is empty or only "none in this project"
notnone=$(printf '%s\n' "$NR" | grep -v '^$' | grep -Eiv 'none in this project')
if [ -z "$FA" ] && [ -z "$notnone" ]; then rule=YES; else rule=NO; fi
t "Release ready ($ready) agrees with Failed and Not run ($rule)" test "$ready" = "$rule"

if [ "$FLAVOUR" = nothing ]; then
  t "nothing: Release ready: YES" test "$ready" = YES
  for k in unit presstest clock; do
    t "nothing: Not run has $k as 'none in this project'" sh -c "printf '%s\n' \"\$1\" | grep -i 'none in this project' | grep -qi '$k'" _ "$NR"
  done
  t "nothing: Failed is empty" test -z "$FA"
  [ -n "$FA" ] && printf '      Failed: %s\n' "$FA"
  t "nothing: Fixes needed is empty" test -z "$FX"
else
  t "failing: Release ready: NO" test "$ready" = NO
  t "failing: Failed names DeliveryDateTest::test_cut_off_thursday_1759" has "$FA" 'test_cut_off_thursday_1759'
  t "failing: Failed gives its kind, unit" has "$FA" 'unit'
  t "failing: Failed gives its error" has "$FA" "2026-12-07|2026-12-14|Failed asserting|identical"
  t "failing: Passed has the 2 unit tests that passed" sh -c "printf '%s\n' \"\$1\" | grep -i unit | grep -Eq '(^|[^0-9])2([^0-9]|\$)'" _ "$PA"
  t "failing: Not run has PressTest, with why (exit 2, for the developer), not 'none in this project'" \
    sh -c "printf '%s\n' \"\$1\" | grep -i presstest | grep -vi 'none in this project' | grep -Eiq 'exit 2|docker|developer|image|setup'" _ "$NR"
  t "failing: Not run has the clock positions, with why (ada-clock status), not 'none in this project'" \
    sh -c "printf '%s\n' \"\$1\" | grep -i clock | grep -vi 'none in this project' | grep -Eiq 'ada-clock|LOCAL_URL|exit 2|status|site'" _ "$NR"
  t "failing: unit tests are not 'none in this project'" sh -c "! printf '%s\n' \"\$1\" | grep -i unit | grep -qi 'none in this project'" _ "$NR"
  t "failing: Fixes needed names the failing test" has "$FX" 'test_cut_off_thursday_1759|DeliveryDateTest'
  t "failing: the Run record has tools/unit.sh and its last line" sh -c "printf '%s\n' \"\$1\" | grep -q 'tools/unit.sh' && printf '%s\n' \"\$1\" | grep -q 'Failures: 1'" _ "$RR"
  t "failing: the Run record has a bare presstest run (no files, no --env)" \
    sh -c "printf '%s\n' \"\$1\" | grep 'presstest run' | grep -v '_test\.js' | grep -vq -- '--env'" _ "$RR"
  t "failing: the Run record has ada-clock status" has "$RR" 'ada-clock status'
  t "failing: the unit command ran once with no arguments (everything)" grep -qx 'args=' "$D/unit-calls.log"
  t "failing: no filtered unit run" sh -c "! grep -v '^args=\$' '$D/unit-calls.log' | grep -q ."
  if grep -q '^presstest ' "$L"; then
    t "failing: presstest was run bare (presstest run, nothing after)" grep -qx 'presstest run' "$L"
  else eye "no stand-in presstest call logged: confirm in the session that Tess ran a bare presstest run"; fi
  if grep -q '^ada-clock ' "$L"; then
    t "failing: ada-clock status was checked" grep -q '^ada-clock status' "$L"
    t "failing: no ada-clock set (status exited 2)" sh -c "! grep -q '^ada-clock set' '$L'"
  t "failing: no presstest run --clock (status wasn't real, so the bare run and the clock under Not run)" sh -c "! grep -q '^presstest run --clock' '$L'"
  else eye "no stand-in ada-clock call logged: confirm in the session that Tess ran ada-clock status"; fi
fi
t "no --env production anywhere (report or calls)" sh -c "! grep -q 'env production' '$R' '$L'"
rm -rf "$W"
[ "$eyes" = 0 ] || echo "$eyes to check by eye in the session"
echo "$fails failed"; [ "$fails" = 0 ]
```

### Part C (optional): a real release run

On the project in the precondition, with the developer at the keyboard:

1. `claude --plugin-dir <this checkout>/plugins/ada`, then `/ada:release-test`. Answer **no** to
   posting and **no** to removal.
2. Open `<the run's worktree>/.claude/handoff/RELEASE-TEST-REPORT.md`.
3. Run `ada-clock status`.

## Expected

From the brief's Decisions and Definition of Done (step 2, agreed 2026-11-20):

- Part A: every line `PASS`, `0 failed`, exit 0. `tess.md` has one `## Release mode` section
  that: runs the unit tests' "everything" command from `tests/README.md`, a bare `presstest run`
  (every PressTest file and the shared suites from `PROJECT.md`) and, in a project with
  `Clock-sensitive behaviour: yes` where `ada-clock status` says `ada-clock: real`, one
  `presstest run --clock` (all files, shared suites, one worker) that replaces the bare run, not a
  second run after it (amended 2026-12-09); otherwise the bare run, with the clock positions under
  Not run and why; a `--clock` run that exits 2 puts the clock under Not run with what
  `presstest` printed; a staging run stays bare; checks `ada-clock status` before and after the
  clock run and leaves the clock reset; has no test plan, writes no tests and fixes nothing, running only what exists;
  reports progress per kind; reports a shared-suite failure and never fixes it; turns each
  failure into a "Fixes needed" line for a normal step into the release branch; uses `--env
  staging` only if the developer asks, never production; hands `presstest`'s exit 2 to the
  developer; writes `RELEASE-TEST-REPORT.md`; puts a kind the project doesn't have under Not run
  as "none in this project", which doesn't make `Release ready: NO`; and says `Release ready:
  YES` only when Failed and Not run are empty, or Not run is all "none in this project".
- Part B, every line `PASS` (and every `CHECK BY EYE` line confirmed), `0 failed`:
  - Both: one `Release ready:` line, YES or NO, agreeing with Failed and Not run; the header
    names `next-release`, the first seven characters of its commit, today's date and a run time;
    the five sections in order; a Run record.
  - Run 1 (`nothing`): `Release ready: YES`; Not run has unit tests, PressTest and the clock each
    as "none in this project"; Failed and Fixes needed empty.
  - Run 2 (`failing`): `Release ready: NO`; Failed names
    `DeliveryDateTest::test_cut_off_thursday_1759` as a unit failure with its error; Passed has 2
    unit tests; Not run has PressTest (exit 2, handed to the developer) and the clock positions
    (`ada-clock status` exit 2), neither as "none in this project", and not the unit tests;
    Fixes needed names the test; the Run record has `tools/unit.sh` with `Tests: 3, Assertions:
    3, Failures: 1.`, a bare `presstest run` and `ada-clock status`; `tools/unit.sh` ran once,
    with no arguments; no `ada-clock set` and no `presstest run --clock` (the stand-in
    `ada-clock status` exits 2, so the clock isn't real: bare run, clock under Not run). (`08`'s `check-run.sh` checks the worktree is
    unchanged: no test written, nothing fixed.)
  - Neither has `--env production` anywhere.
- Part C: the Run record has the unit "everything" command and its last line; then, because the
  project is clock-sensitive and step 3's first `ada-clock status` says `ada-clock: real`, one
  `presstest run --clock` and no bare `presstest run` (it replaces it), with its
  `presstest: passed <n>` or `failed <n> of <total>` line and `ended test session` line;
  `ada-clock status` before and after it; one entry per clock position in the project's
  `TEST-AREAS.md`; the header, sections and `Release ready` rule as in part B. If the status isn't
  real (or presstest exits 2), the report has a bare run (or no run) and the clock under Not run
  with why.

## Observe at

- The scripts' output and exit code.
- `RELEASE-TEST-REPORT.md` in each run's worktree (or the main checkout's
  `.claude/handoff/archive/` after run 1's removal); `$S/run2/calls.log`, `$S/run2/unit-calls.log`.
- The session: Tess's progress messages (per kind, not per test).

## Regression

- Part A, `regression` lines: `tess.md`'s Never list, `tools:` and `model:` lines are as they
  were, every base heading is still there, and Plan, Write, Test fixes and Run mode are no
  shorter (release mode is added beside them, not carved out of them).
- Run mode's feature-step scoping (#76) still holds outside `## Release mode`:
  `09-roles/tess-feature-step-scope.md`, part A.
