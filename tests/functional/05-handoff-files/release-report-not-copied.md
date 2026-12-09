# The release report template lives in `templates/release/`, and nothing that sets up a step or a project copies it

- Area: 05 Handoff files (`ada-handoff-init`); 15 Worktrees (`ada-worktree new` runs it);
  02 Onboarding (`ada-onboard files`); 11 Templates
- Asana: https://app.asana.com/0/0/1220741559487512/f/
- Automate as: none (the Steps block is a self-checking shell script; the repo has no test harness)
- Last run: not yet run

Written by Tess from the brief (step 2, add/release-test-run), not from the change. Only
`/ada:release-test` copies the report template, into its own run's worktree
(`08-session-flow/release-test-skill.md`, part B).

## Precondition

- This checkout (`REPO`). The script compares the changed plugin with the one at `BASE`: by
  default the merge-base with `origin/change/feature-step-tests` (PR #76, which this step is
  based on), else with `origin/next-release`. Set `BASE` to the commit before this step's first
  if neither fits.
- `git`, `tar`, `cmp`, `mktemp`, Python 3.8+ (`ada-onboard`, which `ada-worktree new` calls).
  The script makes its own scratch repos in a temporary folder and never touches this checkout.
- Run the checkout's scripts by path, never the `ada-*` on the PATH (the installed plugin).

## Steps

1. Save the block below as `check.sh` in a scratch folder (not in this repo).
2. Run `REPO=<this checkout> bash check.sh`.
3. Break it on purpose, once: copy `plugins/ada` to a scratch folder, copy
   `templates/release/RELEASE-TEST-REPORT.md` into the copy's `templates/handoff/`, and run
   `REPO=<this checkout> PLUGIN=<the copy> bash check.sh`. It must print `FAIL` lines for
   `templates/handoff/`, the fresh run, the transcript and `ada-worktree new`.

```bash
#!/bin/bash
# The release report template is never copied by ada-handoff-init, ada-worktree new or
# ada-onboard files. PASS/FAIL per check; exit 1 if any FAIL.
# Env: REPO (this checkout), PLUGIN (plugin under test; default $REPO/plugins/ada),
# BASE (default: merge-base of HEAD with origin/change/feature-step-tests, else origin/next-release),
# OLD_PLUGIN (the base plugin; default: exported from BASE).
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
if [ -z "${BASE:-}" ]; then
  BASE=$(git -C "$REPO" merge-base HEAD origin/change/feature-step-tests 2>/dev/null) ||
    BASE=$(git -C "$REPO" merge-base HEAD origin/next-release 2>/dev/null)
fi
W=$(mktemp -d "${TMPDIR:-/tmp}/release-report.XXXXXX") || exit 2
if [ -z "${OLD_PLUGIN:-}" ]; then
  mkdir -p "$W/old"
  git -C "$REPO" archive "$BASE" plugins/ada | tar -x -C "$W/old" || { echo "SETUP FAIL: cannot export $BASE"; exit 2; }
  OLD_PLUGIN=$W/old/plugins/ada
fi
echo "info: base $BASE"
H=.claude/handoff
NAME=RELEASE-TEST-REPORT.md
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
mkrepo() { mkdir -p "$1" && git -C "$1" init -q && git -C "$1" symbolic-ref HEAD refs/heads/main &&
  git -C "$1" -c user.name=t -c user.email=t@example.invalid commit -q --allow-empty -m init; }
run() { d=$1; shift; (cd "$d" && bash "$@") > "$W/out" 2> "$W/err"; echo $? > "$W/rc"; }
rc() { cat "$W/rc"; }
copies() { find "$1" -path "$1/.git" -prune -o -name "$NAME" -print; }
files() { (cd "$1" && find . -path ./.git -prune -o -type f -print | sort); }

# The template's place
t "the template is plugins/ada/templates/release/$NAME" test -f "$PLUGIN/templates/release/$NAME"
t "templates/handoff/ has no $NAME" test ! -e "$PLUGIN/templates/handoff/$NAME"
t "templates/handoff/ holds the same files as the base" \
  test "$(ls "$PLUGIN/templates/handoff")" = "$(ls "$OLD_PLUGIN/templates/handoff")"

# A fresh ada-handoff-init creates the same files as before
R=$W/fresh; mkrepo "$R"; run "$R" "$PLUGIN/bin/ada-handoff-init"
t "fresh: ada-handoff-init exits 0" test "$(rc)" = 0
t "fresh: no $NAME anywhere in the repo" test -z "$(copies "$R")"
t "fresh: no created line names $NAME" sh -c "! grep -q '$NAME' '$W/out'"
t "fresh: $H holds exactly the handoff templates" \
  test "$(cd "$R/$H" && ls *.md | sort)" = "$(cd "$PLUGIN/templates/handoff" && ls *.md | sort)"
O=$W/fresh-old; mkrepo "$O"; run "$O" "$OLD_PLUGIN/bin/ada-handoff-init"
t "fresh: the same files as the base's ada-handoff-init" test "$(files "$R")" = "$(files "$O")"

# The same runs and refusals as the base: output, exit codes and files
transcript() {
  D=$(mktemp -d "$W/d.XXXXXX"); mkrepo "$D"
  for args in "" "" "--archive" "--archive ../escape" "--archive step-1" "--archive step-1" "--archive-plan p2" "--nope"; do
    run "$D" "$1" $args
    echo "## args=[$args] rc=$(rc)"
    cat "$W/out" "$W/err"
    (cd "$D" && find .claude -print | sort)
  done | sed -e "s|$PLUGIN|PLUGIN|g" -e "s|$OLD_PLUGIN|PLUGIN|g" -e "s|$D|SCRATCH|g"
}
transcript "$OLD_PLUGIN/bin/ada-handoff-init" > "$W/old.txt"
transcript "$PLUGIN/bin/ada-handoff-init" > "$W/new.txt"
if diff "$W/old.txt" "$W/new.txt" > "$W/diff.txt"; then
  echo "PASS outputs, exit codes and files of every run and refusal match the base"
else
  echo "FAIL outputs, exit codes and files of every run and refusal match the base"; fails=$((fails+1)); cat "$W/diff.txt"
fi
t "no run left $NAME anywhere" sh -c "! grep -q '$NAME' '$W/new.txt'"

# ada-worktree new (a step's worktree) gets a fresh handoff without it
R=$W/wt; mkrepo "$R"
(cd "$R" && bash "$PLUGIN/bin/ada-onboard" gitignore) >/dev/null 2>&1
git -C "$R" add .gitignore && git -C "$R" -c user.name=t -c user.email=t@example.invalid commit -q -m ignore
(cd "$R" && PATH="$PLUGIN/bin:$PATH" bash "$PLUGIN/bin/ada-worktree" new add/scratch main) > "$W/wt.out" 2>&1; echo $? > "$W/rc"
t "ada-worktree new exits 0" test "$(rc)" = 0
WT=$(tail -1 "$W/wt.out")
t "ada-worktree new: the worktree has a .claude/handoff/" test -d "$WT/$H"
t "ada-worktree new: no $NAME in the worktree" test -z "$(copies "$WT")"
t "ada-worktree new: its handoff holds exactly the handoff templates" \
  test "$(cd "$WT/$H" 2>/dev/null && ls *.md | sort)" = "$(cd "$PLUGIN/templates/handoff" && ls *.md | sort)"

# ada-onboard files (a new project) doesn't copy it either
R=$W/onb; mkrepo "$R"; (cd "$R" && bash "$PLUGIN/bin/ada-onboard" files PROJECT_NAME=Scratch CODE_DIR=src) > "$W/onb.out" 2>&1
O=$W/onb-old; mkrepo "$O"; (cd "$O" && bash "$OLD_PLUGIN/bin/ada-onboard" files PROJECT_NAME=Scratch CODE_DIR=src) > "$W/onb-old.out" 2>&1
t "ada-onboard files: no $NAME anywhere" test -z "$(copies "$R")"
t "ada-onboard files: the same files as the base" test "$(files "$R")" = "$(files "$O")"

echo "$fails failed"
if [ "$fails" = 0 ]; then rm -rf "$W"; exit 0; else echo "scratch kept at $W"; exit 1; fi
```

## Expected

Every line `PASS`, last line `0 failed`, exit 0. From the brief (Decisions, "A separate report
template": not under `templates/handoff/`, because `ada-handoff-init` copies every file there into
every step's worktree; the skill copies it into the run's `.claude/handoff/`) and its Definition
of Done ("`ada-handoff-init` doesn't copy it: a fresh `ada-handoff-init` creates the same files
as before"); `API.md` (`ada-handoff-init` copies the handoff templates; `ada-worktree new` runs
it; `remove` refuses anything but `*.md` in a handoff):

- The template is at `plugins/ada/templates/release/RELEASE-TEST-REPORT.md`; `templates/handoff/`
  has no such file and the same files as the base.
- A fresh `ada-handoff-init` exits 0, creates exactly the handoff templates and no
  `RELEASE-TEST-REPORT.md`, the same files as the base's.
- Every run and refusal (no name, a bad name, an archive name used twice, `--archive-plan` with
  no plan, an unknown flag) gives the base's output, exit code and files, unchanged.
- `ada-worktree new add/scratch main` gives the new worktree a handoff of exactly the handoff
  templates, with no `RELEASE-TEST-REPORT.md`.
- A fresh `ada-onboard files` copies no `RELEASE-TEST-REPORT.md` and the same set of files as
  the base's (their contents may differ: the `PROJECT.md` template gains the tier lines).
- The break in step 3 prints `FAIL` for "templates/handoff/ has no", the fresh run's lines, the
  transcript and `ada-worktree new`.

## Observe at

The script's output and exit code. On a failure the scratch folder is kept and named: look at
`ls -R <scratch>/fresh/.claude/handoff` and `diff.txt` there.

## Regression

The transcript check is the regression: `ada-handoff-init`, unchanged by this step, behaves
exactly as it did at the base for every run and refusal. `05-handoff-files/design-md-copied-kept-archived.md`
covers its `DESIGN.md` behaviour.
