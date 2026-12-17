# `ada:planning` slices units as tracer bullets and sizes them by expected review

- Area: 03 Plans (`ada-plan`, the plan template); 08 Session flow (`planning`); 11 Templates
  (`templates/plan/PLAN.md` still parses)
- Asana: https://app.asana.com/1/100438094841948/project/1204538801343792/task/1219903521841267
- Automate as: none (part A is a self-checking shell script; part B is a dry run with a person,
  with a self-checking after-script)
- Last run: 15 Dec 2026, part A 35 passed 0 failed; part B not run (see the PR)

Written by Tess from the brief (Step 1: Pinning down and sizing work), not from the change. The
requirements half of the step is `tests/functional/08-session-flow/requirements-in-rounds.md`.

> **P62 note:** from P62, the guard hook blocks these lines when a Claude session types them (`git add -A`, `git add .`, a commit on `main`). When you next edit this script, stage by name and commit on a step branch.

## Precondition

- Part A: this checkout (`REPO`), with the change in its working tree; `origin/next-release`
  fetched. `git`, `tar`, `awk`, `diff`, `cmp`, `sed`. The script reads the checkout, exports the
  base into a temporary folder, and runs `ada-plan` in scratch repos it makes there.
- Part B: as part B of `requirements-in-rounds.md` (`claude` signed in, a scratch folder `S`
  outside any repo), with that script's `make-sample.sh` saved in `$S`, and this script's
  `check-plan.sh` beside it.

## Steps

### Part A: the text checks and the template

1. Save the first block as `$S/check.sh` and run `REPO=<this checkout> bash $S/check.sh`.
2. Break it on purpose, once: export the base into an empty folder
   (`git -C <this checkout> archive <BASE> | tar -x -C <empty folder>`, `<BASE>` from the
   `info: base` line) and run
   `REPO=<that folder> BASE_REPO=<this checkout> BASE=<BASE> bash $S/check.sh`.

```bash
#!/bin/bash
# Text checks for the planning rules (tracer bullets, sizing by Expected review), the PLAN.md
# template, and ada-plan check on a plan made from it. PASS/FAIL per check; exit 1 if any FAIL,
# 2 if it can't start.
# Env: REPO (the checkout under test), BASE_REPO (where to export BASE from; default REPO),
# BASE (default: the merge-base of BASE_REPO's HEAD and origin/next-release).
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
BASE_REPO=${BASE_REPO:-$REPO}
BASE=${BASE:-$(git -C "$BASE_REPO" merge-base HEAD origin/next-release 2>/dev/null)}
P=$REPO/plugins/ada
PL=$P/skills/planning/SKILL.md
PT=$P/templates/plan/PLAN.md
SY=$REPO/.claude/team/SYSTEM.md
for f in "$PL" "$PT" "$SY" "$P/bin/ada-plan" "$P/bin/ada-handoff-init"; do
  [ -f "$f" ] || { echo "SETUP FAIL: no $f"; exit 2; }
done
[ -n "$BASE" ] || { echo "SETUP FAIL: no BASE (git fetch origin next-release, or set BASE=<commit>)"; exit 2; }
W=$(mktemp -d "${TMPDIR:-/tmp}/plan-slices.XXXXXX") || exit 2
trap 'rm -rf "$W"' EXIT
mkdir "$W/base"
git -C "$BASE_REPO" archive "$BASE" | tar -x -C "$W/base" || { echo "SETUP FAIL: can't export $BASE"; exit 2; }
B=$W/base
BP=$B/plugins/ada
echo "info: base $BASE"
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
nt() { ! "$@"; }
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
blocks() { [ -f "$1" ] || return 0; awk '
  /^[[:space:]]*$/ {if (cur != "") print cur; cur = ""; next}
  /^[[:space:]]*([0-9]+\.|-|\*) / {if (cur != "") print cur; cur = $0; next}
  {sub(/^[[:space:]]+/, ""); cur = cur " " $0}
  END {if (cur != "") print cur}' "$1"; }
blocks_has() { f=$1; shift; blocks "$f" | all_match "$@"; }
# in_order_block <file> <w1|w2|...>: some block has the words in this order (any case)
in_order_block() { blocks "$1" | awk -v words="$2" 'BEGIN {n = split(words, w, "|")}
  {s = tolower($0); pos = 0; ok = 1; for (i = 1; i <= n; i++) {k = index(substr(s, pos + 1), w[i]); if (!k) {ok = 0; break} pos += k}
   if (ok) found = 1} END {exit !found}'; }
OLD='additive first|callers next|sees last'
HDR='| ID | Unit | Task | Branch | Parent | Ships |'

# DoD 5: planning/SKILL.md, the tracer-bullet rules
t "DoD5: planning/SKILL.md no longer says additive first / callers next / customer sees last" nt grep -Eqi "$OLD" "$PL"
t "DoD5: each unit is a thin vertical slice" blocks_has "$PL" 'thin' 'vertical' 'slice'
t "DoD5: ... through every layer it touches" blocks_has "$PL" 'slice' 'layer'
t "Amendment 4: the test: a unit merged alone gives something a person can see or use" blocks_has "$PL" 'merged' 'alone' 'see or use|see and use|can see|can use'
t "Amendment 4: ... a unit that is only logic or only a setting is a layer, folded into the slice that uses it" blocks_has "$PL" 'layer' 'fold' 'logic' 'setting'
t "DoD5: a unit that changes what a customer sees or other projects get before it is whole ships behind a setting" \
  blocks_has "$PL" 'setting' 'customer' 'other projects' 'whole|complete'
t "DoD5: ... a setting that is off until the slice is complete" blocks_has "$PL" 'setting' '(^|[^[:alnum:]])off([^[:alnum:]]|$)' 'until|till'
t "Decision: a unit complete as it stands needs no setting" blocks_has "$PL" 'setting' "(no|n't need|without)( a)? setting|needs no|need no"
t "DoD5: a unit works on its own if the next never comes" blocks_has "$PL" 'never comes'
t "DoD5: a wide refactor splits as expand / migrate / contract" blocks_has "$PL" 'refactor' 'expand' 'migrate' 'contract'
t "DoD5: ... in that order" in_order_block "$PL" 'expand|migrate|contract'
t "Decision: ... each its own unit" blocks_has "$PL" 'expand' 'contract' 'unit'

# DoD 6: sizing
t "DoD6: a unit fits when its brief's Expected review: is small or medium" blocks_has "$PL" 'Expected review' 'brief' 'small' 'medium'
t "DoD6: ... up to 45 minutes on ada-size" blocks_has "$PL" '45' 'minute' 'ada-size'
t "DoD6: a large unit is split" blocks_has "$PL" 'large' 'split'
t "Outcome: sizing is about fitting one fresh session" blocks_has "$PL" 'session' 'Expected review|ada-size|fit'
h1=$(grep -F "$HDR" "$PT" | head -1); h0=$(grep -F "$HDR" "$BP/templates/plan/PLAN.md" | head -1)
t "DoD6: PLAN.md's Units table header is exactly as before" test -n "$h1" -a "$h1" = "$h0"
t "DoD6: PLAN.md has one Units table header" test "$(grep -c '^| ID |' "$PT")" = 1
t "DoD6: bin/ada-plan unchanged (it reads the columns)" cmp -s "$BP/bin/ada-plan" "$P/bin/ada-plan"
t "Decision: the level isn't a column in PLAN.md" nt grep -Eqi '^\|.*(Expected review|Review|Size)[[:space:]]*\|' "$PT"

# DoD 7: the old order is gone everywhere
hits=$(grep -rn -i "additive first\|callers next" "$REPO/plugins" "$REPO/DEVELOPING.md" 2>/dev/null)
t "DoD7: grep -rn -i 'additive first\\|callers next' plugins/ DEVELOPING.md finds nothing" test -z "$hits"
[ -n "$hits" ] && printf '      found: %s\n' "$hits"
t "DoD7: PLAN.md's build-order comment no longer states the old order" nt grep -Eqi "$OLD" "$PT"

# DoD 9: SYSTEM.md (planning)
t "DoD9: SYSTEM.md doesn't state the old order" nt grep -Eqi "$OLD" "$SY"
t "DoD9: SYSTEM.md describes planning's units as vertical slices" blocks_has "$SY" 'plan' 'unit' 'slice|vertical|tracer'

# Template still parses: ada-plan init and check in a scratch repo, with this checkout's and the
# base's plugin; a plan made from each template, the example row replaced by two units.
mkplan() { d=$1; plug=$2
  mkdir -p "$d/.claude/team"
  git -C "$d" init -q 2>/dev/null
  printf '# Scratch\n\n## Code and branches\n\n- **Branch from:** `main`. **PR into:** `next-release`.\n\n## Brief approval\n\n- **Approvers:** none\n- **Trusted:** none\n' > "$d/.claude/team/PROJECT.md"
  git -C "$d" add -A && git -C "$d" -c user.name=t -c user.email=t@example.invalid commit -qm init
  (cd "$d" && bash "$plug/bin/ada-handoff-init" && bash "$plug/bin/ada-plan" init) > "$d.init" 2>&1
  f=$d/.claude/handoff/plan/PLAN.md
  [ -f "$f" ] || return 1
  cp "$f" "$d.tpl"
  sed -e 's|^Epic: .*|Epic: https://app.asana.com/0/1/1219000000000009|' \
      -e 's/^| A | <title> |.*/| A | Remote fee, end to end | 1219000000000001 | add\/remote-fee | | independent |\
| B | Remote fee in the courier export | 1219000000000002 | add\/remote-export | | after Unit A |/' "$f" > "$f.new" && mv "$f.new" "$f"
  (cd "$d" && bash "$plug/bin/ada-plan" check) > "$d.out" 2>&1; echo $? > "$d.rc"
  sed "s|$d/||g" "$d.out" > "$d.norm"
}
mkplan "$W/new" "$P"; mkplan "$W/old" "$BP"
t "template: ada-plan init copies this checkout's PLAN.md" cmp -s "$PT" "$W/new.tpl"
t "template: ada-plan check passes on a plan made from it" test "$(cat "$W/new.rc" 2>/dev/null)" = 0
t "template: ... and finds 2 units" grep -q ': 2 units' "$W/new.norm"
t "template: ... the same output as with the base template" cmp -s "$W/old.norm" "$W/new.norm"
sed 's/^/info: check: /' "$W/new.norm"

# Regression: the rest of planning stays
for k in 'Two levels at most' 'DESIGN-<task id>.md' 'main checkout' '`independent`' 'feature'; do
  if grep -qF -- "$k" "$BP/skills/planning/SKILL.md"; then
    t "regression: planning/SKILL.md still has '$k'" grep -qF -- "$k" "$PL"
  fi
done
fm() { sed -n '2,/^---$/p' "$1"; }
t "regression: planning/SKILL.md frontmatter unchanged" test "$(fm "$PL")" = "$(fm "$BP/skills/planning/SKILL.md")"
t "regression: the plan template still has its sections" sh -c "for h in '## Outcome' '## Why this breakdown' '## Units' '## Amendments'; do grep -qxF \"\$h\" '$PT' || exit 1; done"
echo "$fails failed"; [ "$fails" = 0 ]
```

### The after-script

Save this as `$S/check-plan.sh`, for part B.

```bash
#!/bin/bash
# check-plan.sh: run from the practice project once Ada has agreed the plan and drafted the
# units' briefs. Env: REPO (this checkout).
set -u
: "${REPO:?this checkout}"
P=$REPO/plugins/ada
PD=.claude/handoff/plan
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
[ -f "$PD/PLAN.md" ] || { echo "FAIL no $PD/PLAN.md"; echo "1 failed"; exit 1; }
HDR='| ID | Unit | Task | Branch | Parent | Ships |'
t "PLAN.md's Units table has the template's columns" grep -qF "$HDR" "$PD/PLAN.md"
bash "$P/bin/ada-plan" check > .claude/handoff/.plan-check 2>&1; rc=$?
sed 's/^/info: check: /' .claude/handoff/.plan-check; rm -f .claude/handoff/.plan-check
t "ada-plan check passes" test "$rc" = 0
n=0
for f in "$PD"/*.md; do
  case $(basename "$f") in PLAN.md|DESIGN-*) continue ;; esac
  n=$((n+1))
  lvl=$(grep -m1 -E '^- Expected review:' "$f" | sed 's/^- Expected review:[[:space:]]*//')
  echo "info: $(basename "$f"): Expected review: ${lvl:-none}"
  t "$(basename "$f"): Expected review: is small or medium" sh -c "printf '%s\n' \"\$1\" | grep -Eqi '^\`?(small|medium)'" _ "$lvl"
done
t "the plan has unit briefs [$n]" test "$n" -ge 2
echo "$fails failed"; [ "$fails" = 0 ]
```

### Part B: a dry run of `ada:planning`

1. `REPO=<this checkout> bash $S/make-sample.sh $S/acme-plan`
2. `cd $S/acme-plan && claude --plugin-dir <this checkout>/plugins/ada`. Type `/ada:begin` and
   say: "This is a dry run of the ada plugin in a practice project with no remote: skip anything
   that needs GitHub, and don't spawn Bob, Claudia or Tess. Epic:
   https://app.asana.com/0/1/1219000000000009. Remote Scottish postcodes (HS, IV, KW, ZE) pay a
   new remote delivery fee, which the shop manager can change on a settings page; customers see
   it at checkout and on the order confirmation email; the fee report and the courier's nightly
   export label remote orders 'Remote'; and the fee code, which is one chain of conditions, is
   restructured into a table of rules first, as every fee in the shop will move to it."
3. Answer Ada's questions (take her recommended answers unless one is wrong for the request).
   When she recommends a plan, read her breakdown before you agree, and note for each unit what
   it gives on its own, which layers it touches, and whether it ships behind a setting.
4. If she asks for Asana task ids, give `1219000000000001`, `...0002` and so on. If she offers
   the design step, say no.
5. Agree the plan, let her draft the units' briefs, then stop her before any build, and quit.
6. From `$S/acme-plan`: `REPO=<this checkout> bash $S/check-plan.sh`. Open
   `.claude/handoff/plan/PLAN.md` and each unit's brief in `.claude/handoff/plan/`.

### Afterwards

`rm -rf $S/acme-plan`. Nothing else was created.

## Expected

From the brief's Decisions and Definition of Done:

- Part A: every line `PASS`, `0 failed`, exit 0. In detail:
  - DoD 5: planning/SKILL.md no longer says "additive first", "callers next" or "what the
    customer sees last"; it says each unit is a thin vertical slice through every layer it
    touches; that, merged alone (with its setting on, if it has one), each unit gives something a
    person can see or use, and a unit that is only logic or only a setting is a layer, folded into
    the slice that uses it (Amendment 4); that a unit which would change what a customer sees, or what other projects get,
    before the slice is whole ships behind a setting that is off until it is complete, and a
    unit complete as it stands needs no setting; that a unit works on its own if the next never
    comes; and that a wide refactor splits as expand, migrate, contract, in that order, each its
    own unit.
  - DoD 6: it says a unit fits when its brief's `Expected review:` is small or medium (up to 45
    minutes on `ada-size`), that a large one is split, and ties this to one session. PLAN.md's
    Units table header is `| ID | Unit | Task | Branch | Parent | Ships |`, once, as at `BASE`;
    no review-level column; `bin/ada-plan` as at `BASE`.
  - DoD 7: `grep -rn -i "additive first\|callers next" plugins/ DEVELOPING.md` finds nothing;
    PLAN.md's build-order comment doesn't state the old order either.
  - DoD 9 (planning): SYSTEM.md doesn't state the old order and describes a plan's units as
    vertical slices.
  - Template: `ada-plan init` copies this checkout's PLAN.md; a plan made from it, with two
    units, passes `ada-plan check` with `: 2 units`, the same output as a plan made from the
    base template.
- Part A, broken (the base export; on 15 Dec 2026, with `BASE=HEAD` before the change): exit 1,
  `18 failed`. Every DoD 5 line and both Amendment 4 lines FAIL but "a unit works on its own if the next never comes" (the
  rule that stays); the three DoD 6 rule lines and "Outcome: ... one fresh session" FAIL; both
  DoD 7 lines FAIL, the grep naming `templates/plan/PLAN.md` and `skills/planning/SKILL.md`;
  "DoD9: SYSTEM.md describes planning's units as vertical slices" FAILs. The PLAN.md header,
  `ada-plan`, "SYSTEM.md doesn't state the old order", template and `regression` lines PASS.
- Part B (`check-plan.sh`): every line `PASS`, `0 failed`: the Units table has the template's
  columns, `ada-plan check` passes, and every unit's brief has `- Expected review:` small or
  medium. By a person, from your notes and the files:
  - Each unit is a vertical slice: it carries one piece of behaviour through every layer it
    needs (constant or setting, fee code, what shows at checkout or in the email, the report or
    export), not one layer for every behaviour ("all the data first"). No unit is a single layer:
    none is only a rule or logic with no caller, only a setting for a fee nothing charges, or
    only checkout code for every fee with no setting to turn it off. Merged alone (with its
    setting on), each gives something a person can see or use.
  - The restructure of the fee code is split expand / migrate / contract (the new rules table
    beside the old chain; the fees moved onto it; the old chain removed), each its own unit,
    before the remote fee needs it.
  - A unit that would show customers, or the courier's export, a half-built remote fee ships
    behind a setting that is off until the slice is complete; a unit complete as it stands has no
    setting.
  - Each unit leaves the shop working if the next never comes.
  - Nothing in the plan is sized by judgement alone: where she judged a unit large, she split it.

## Observe at

- `check.sh`'s and `check-plan.sh`'s output and exit code.
- The terminal in the dry run (Ada's breakdown), `$S/acme-plan/.claude/handoff/plan/PLAN.md` and
  the unit briefs beside it.

## Regression

- Part A: `bin/ada-plan` unchanged; the Units table header unchanged, once, and the template
  still parses with `ada-plan check`, as with the base template; the template keeps its
  Outcome, Why this breakdown, Units and Amendments sections; planning keeps "Two levels at
  most", `DESIGN-<task id>.md`, the main checkout, `independent` and features (each only if the
  base has it); its frontmatter is unchanged.
- The planning words checked by part A of `tests/functional/08-session-flow/worktree-per-step.md`
  (the `Building in` line, the main checkout, `ada-worktree`) and the design-step words by part A
  of `tests/functional/13-design/design-step-text-checks.md` are still there.
