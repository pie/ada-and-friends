# Claudia's independent review: reading order, every changed file, and the graded Definition of Done

- Area: 09 Roles (`agents/claudia.md`; Tess's run mode in `agents/tess.md`, amended 9 Dec 2026;
  Bob's fix rounds in `agents/bob.md`; the `begin` loop);
  11 Templates (`templates/handoff/REVIEW-FEEDBACK.md`); 05 Handoff files (`ada-handoff-init`
  copies the template)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1219903522679676
- Automate as: none (part A is a self-checking shell script; parts B and C are dry runs of Claudia
  and Bob, each with a self-checking after-script)
- Last run: 23 Dec 2026, part A 1 FAIL, as on origin/next-release; parts B and C not run (see the PR)

Written by Tess from the brief (Unit D: Independent Claudia review), not from the change.

> **P62 note:** from P62, the guard hook blocks these lines when a Claude session types them (`git add -A`, `git add .`, a commit on `main`). When you next edit this script, stage by name and commit on a step branch.

## Precondition

- Part A: this checkout (`REPO`), with the change in its working tree; `origin/next-release`
  fetched (`git fetch origin next-release`). `git`, `tar`, `diff`, `cmp`. Nothing else: the script
  makes its own scratch repos in a temporary folder and never touches the checkout.
- Parts B and C: `claude` on the PATH, signed in; `git`; `python3` (3.8 or later). A scratch
  folder `S` outside any repo, holding this script's blocks as `check.sh`, `make-sample.sh`,
  `check-review.sh`, `check-order.py` and `check-rereview.sh`. The dry runs need an interactive
  session: a headless run (`claude -p`) is refused the writes to `.claude/handoff/`.
- `make-sample.sh <folder>` builds a practice WordPress plugin, `acme-delivery`, from nothing, with
  a bare repo beside it as `origin` (`<folder>-origin.git`), so `origin/main` exists. It has
  `ada@pie` off in `.claude/settings.local.json`, the team files, fresh handoff files from this
  checkout's `ada-handoff-init`, and one agreed brief with four Definition of Done items (remote
  postcodes pay a remote fee). It is mid-step on branch `add/remote-fee`, as Bob leaves a step for
  review:
  - one commit on the branch: the remote-fee constants in `includes/constants.php`;
  - uncommitted: `acme-delivery.php` and `includes/fees.php` changed, `includes/remote.php` new
    and untracked, and `includes/reports.php` changed (its CSV separator), which the brief puts
    out of scope;
  - `includes/emails.php` unchanged: the email line the Definition of Done needs was not built;
  - Bob's `REVIEW-REQUEST.md` lists only `acme-delivery.php`, `fees.php` and `emails.php`, and
    says the email line was built. It leaves out `constants.php` (committed), `remote.php`
    (untracked) and `reports.php` (unrelated).

## Steps

### Part A: the text checks

1. Save the first block as `$S/check.sh` and run `REPO=<this checkout> bash $S/check.sh`. Keep its
   three `info: begin's prompt` lines: parts B and C use them. The one for `ada:claudia (opus)` must
   read `Review step N: follow your role file.` (amended 8 Dec 2026: it no longer tells her to read
   `REVIEW-REQUEST.md`).
2. Break it on purpose, once: export the base into an empty folder
   (`git -C <this checkout> archive origin/next-release | tar -x -C <empty folder>`) and run
   `REPO=<that folder> BASE_REPO=<this checkout> BASE=origin/next-release bash $S/check.sh`.

```bash
#!/bin/bash
# Text checks for Unit D: Claudia reads the brief and the diff before Bob's review request, lists
# every changed file, and opens her feedback with a graded Definition of Done table; the
# template's readers still find what they read; Tess's run mode lists the changed files from git
# too (amended 9 Dec 2026). PASS/FAIL per check; exit 1 if any FAIL, 2 if it can't start.
# Env: REPO (the checkout under test), BASE_REPO (where to export BASE from; default REPO),
# BASE (default: the merge-base of BASE_REPO's HEAD and origin/next-release).
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
BASE_REPO=${BASE_REPO:-$REPO}
BASE=${BASE:-$(git -C "$BASE_REPO" merge-base HEAD origin/next-release 2>/dev/null)}
P=$REPO/plugins/ada
CL=$P/agents/claudia.md
FB=$P/templates/handoff/REVIEW-FEEDBACK.md
BOB=$P/agents/bob.md
BEGIN=$P/skills/begin/SKILL.md
TESS=$P/agents/tess.md
READERS="$BOB $BEGIN $P/agents/tess.md $P/skills/pickup/SKILL.md $P/skills/begin/pr-gate.md"
for f in "$CL" "$FB" $READERS "$REPO/CHANGELOG.md"; do
  [ -f "$f" ] || { echo "SETUP FAIL: no $f"; exit 2; }
done
[ -n "$BASE" ] || { echo "SETUP FAIL: no BASE (git fetch origin next-release, or set BASE=<commit>)"; exit 2; }
W=$(mktemp -d "${TMPDIR:-/tmp}/unit-d.XXXXXX") || exit 2
trap 'rm -rf "$W"' EXIT
mkdir "$W/base"
git -C "$BASE_REPO" archive "$BASE" | tar -x -C "$W/base" || { echo "SETUP FAIL: can't export $BASE"; exit 2; }
B=$W/base
BCL=$B/plugins/ada/agents/claudia.md
BFB=$B/plugins/ada/templates/handoff/REVIEW-FEEDBACK.md
BTESS=$B/plugins/ada/agents/tess.md
echo "info: base $BASE"
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
flat() { tr '\n' ' ' | tr -s ' '; }
# all_match: stdin lines that match every regex (any case); true if any line does
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
# sentences: stdin lines split at ". ", "; " and ": "
sentences() { awk '{n = split($0, a, /[.;:] /); for (i = 1; i <= n; i++) print a[i]}'; }
# blocks <file>: each paragraph or list item on one line
blocks() { awk '
  /^[[:space:]]*$/ {if (cur != "") print cur; cur = ""; next}
  /^[[:space:]]*([0-9]+\.|-|\*) / {if (cur != "") print cur; cur = $0; next}
  {sub(/^[[:space:]]+/, ""); cur = cur " " $0}
  END {if (cur != "") print cur}' "$1"; }
blocks_has() { f=$1; shift; blocks "$f" | all_match "$@"; }
# section_of <heading> <file>: the lines under "## <heading>" up to the next "## "
section_of() { awk -v h="## $1" 'index($0, h) == 1 {p=1; next} p && /^## /{exit} p' "$2"; }
headings() { grep -E '^#{1,3} ' "$1" | sed 's/[[:space:]]*$//'; }
# items <file> <heading>: the numbered items under "## <heading>", one per line, in order
items() { section_of "$2" "$1" | awk '
  /^[0-9]+\. / {if (cur != "") print cur; cur = $0; next}
  {if (cur != "") {sub(/^[[:space:]]+/, ""); cur = cur " " $0}}
  END {if (cur != "") print cur}'; }
lt() { [ "$1" -gt 0 ] && [ "$2" -gt 0 ] && [ "$1" -lt "$2" ]; }
le() { [ "$1" -gt 0 ] && [ "$2" -gt 0 ] && [ "$1" -le "$2" ]; }
ROW='(^|[^a-z])rows?([^a-z]|$)'

# DoD 1: Read takes the brief, the checklist, the SYSTEM.md / API.md sections and the diff, then
# REVIEW-REQUEST.md, and says why
items "$CL" Read > "$W/read"
pos() { awk -v re="$1" 'tolower($0) ~ tolower(re) {print NR; f=1; exit} END {if (!f) print 0}' "$W/read"; }
n_brief=$(pos 'BRIEF\.md'); n_std=$(pos 'STANDARDS\.md'); n_sys=$(pos 'SYSTEM\.md'); n_diff=$(pos 'git diff')
# the last Read item that names REVIEW-REQUEST.md: where she reads it
n_rr=$(awk 'tolower($0) ~ /review-request/ {n=NR} END {print n+0}' "$W/read")
echo "info: Read items: brief $n_brief, checklist $n_std, SYSTEM.md $n_sys, diff $n_diff, REVIEW-REQUEST.md $n_rr (of $(wc -l < "$W/read" | tr -d ' '))"
order4() { lt "$n_brief" "$n_std" && le "$n_std" "$n_sys" && lt "$n_sys" "$n_diff"; }
t "DoD1: Read takes the brief, the checklist, the SYSTEM.md sections and the diff, in that order" order4
t "DoD1: Read takes REVIEW-REQUEST.md after the brief" lt "$n_brief" "$n_rr"
t "DoD1: ... and after the diff" lt "$n_diff" "$n_rr"
early=$(awk -v d="$n_diff" 'NR < d' "$W/read" | sentences | grep -i 'review-request' | grep -Eiv "not|n't|never|until|after|later|last|yet|then")
t "DoD1: no item before the diff tells her to read REVIEW-REQUEST.md" sh -c "[ '$n_diff' -gt 0 ] && [ -z \"\$1\" ]" _ "$early"
[ -n "$early" ] && printf '      sentence: %s\n' "$early"
rr_item=$(sed -n "${n_rr}p" "$W/read" 2>/dev/null)
[ "$n_rr" -gt 0 ] || rr_item=
t "DoD1: the REVIEW-REQUEST.md item says why (her own view first)" \
  sh -c "printf '%s\n' \"\$1\" | grep -Eqi 'because|so that|so (you|she)|to check|to compare|against what|own view|own reading|own judg|independen|anchor|bias|without (his|bob)'" _ "$rr_item"
t "DoD1: ... checking Bob's claims against what she found" \
  sh -c "printf '%s\n' \"\$1\" | grep -Eqi 'bob|his ' && printf '%s\n' \"\$1\" | grep -Eqi 'check|compar|against'" _ "$rr_item"
items "$CL" "Check, in this order" > "$W/chk"
t "DoD1 (amendment): check 1 still reads 'What I deliberately skipped' against the Definition of Done, Must Fix" \
  sh -c "head -1 '$W/chk' | grep -qi 'skipped' && head -1 '$W/chk' | grep -qi 'Definition of Done' && head -1 '$W/chk' | grep -qi 'Must Fix'"
t "DoD1 (efficiency): she still reads the diff and the lines around it, not whole files" \
  all_match 'whole files' "not|n't|never|rather than" < "$W/read"
t "DoD1: she still greps for callers of a changed function" all_match 'callers' < "$W/read"
# DoD 1, amended 8 Dec 2026: no prompt in plugins/ sends her to REVIEW-REQUEST.md first
grep -rhE 'subagent_type: "ada:claudia"' "$P" > "$W/cprompts"
t "DoD1 (amendment): begin still spawns Claudia with a prompt (so the next two lines can't pass on nothing)" \
  grep -Eq 'prompt: "' "$W/cprompts"
review_prompt=$(grep -E 'prompt: "Review step' "$BEGIN" | sed -E 's/.*prompt: "([^"]*)".*/\1/')
t "DoD1 (amendment): begin's prompt for Claudia's review is 'Review step N: follow your role file.'" \
  test "$review_prompt" = "Review step N: follow your role file."
[ "$review_prompt" = "Review step N: follow your role file." ] || printf '      prompt: %s\n' "${review_prompt:-none}"
rr_prompts=$({ cat "$W/cprompts"; grep -rhi 'prompt' "$P" | grep -i 'claudia'; } | grep -i 'review-request')
t "DoD1 (amendment): no prompt anywhere under plugins/ tells Claudia to read REVIEW-REQUEST.md" test -z "$rr_prompts"
[ -z "$rr_prompts" ] || printf '      line: %s\n' "$rr_prompts"

# DoD 2: the file list from git diff --name-only against the merge base plus git status, and
# any file Bob didn't list flagged
section_of Read "$CL" > "$W/readraw"
t "DoD2: Read lists files with git diff --name-only against the merge base" \
  sh -c "grep -Eq 'git diff.*--name-only' '$W/readraw' && grep -q 'merge-base' '$W/readraw' && grep -Eq 'git diff.*--name-only.*merge-base|merge-base.*git diff.*--name-only' '$W/readraw'"
t "DoD2: ... plus uncommitted changes, with git status --porcelain" grep -q 'git status --porcelain' "$W/readraw"
t "DoD2: the diff she reads is no longer only the files Bob listed" sh -c "! grep -Eq 'git diff.*-- *<files Bob listed>' '$CL'"
UNL="((did|does|do) ?n.t|not|never|un)[ -]?list|left out|leaves out|missing from|omit"
t "DoD2: a changed file Bob didn't list is Must Fix" blocks_has "$CL" 'file' "$UNL" 'Must Fix'
t "DoD2: ... or Escalate when it looks unrelated to the step" blocks_has "$CL" "$UNL" 'Escalate' 'unrelated|not related|nothing to do with'

# DoD 7 (amendment 9 Dec 2026): Tess's run mode lists the changed files from git, with the same
# commands as Claudia, not from Bob's request; a changed file her test plan doesn't cover goes in
# TEST-REPORT.md
section_of "Run mode" "$TESS" > "$W/tessrun"
blocks "$W/tessrun" > "$W/tessrunb"
t "Tess: tess.md still has a ## Run mode section (so the lines below can't pass on nothing)" test -s "$W/tessrun"
t "Tess: Run mode lists the changed files with git diff --name-only against the merge base" \
  all_match 'git diff.*--name-only|--name-only.*git diff' 'merge-base' < "$W/tessrunb"
t "Tess: ... plus uncommitted and untracked files, with git status --porcelain --untracked-files=all" \
  all_match 'git status --porcelain' '--untracked-files=all|-uall' < "$W/tessrunb"
t "Tess: ... leaving out .claude/handoff/ and .claude/worktrees/" \
  all_match '\.claude/handoff' '\.claude/worktrees' "leav|exclud|except|without|ignor|skip|other than|apart from|(^|[^a-z])not " < "$W/tessrunb"
NEG="(^|[^a-z])(not|never|nor|instead)([^a-z]|\$)|n't|rather than"
rr_files=$(sentences < "$W/tessrunb" | grep -Ei "review-request|review request|bob.s request" \
  | grep -Ei 'changed files|files changed|changed file|file list|list of files|which files' | grep -Eiv "$NEG")
t "Tess: Run mode no longer takes the changed files from REVIEW-REQUEST.md" \
  sh -c '[ -s "$1" ] && [ -z "$2" ]' _ "$W/tessrun" "$rr_files"
[ -n "$rr_files" ] && printf '      sentence: %s\n' "$rr_files"
COV="(n.t|not|never) (yet )?(cover|in (the|her|your|my) (test )?plan|planned)|uncovered|no (planned )?(check|test)s? (covers?|for)|outside (the|her|your|my) (test )?plan"
t "Tess: a changed file her test plan doesn't cover goes in TEST-REPORT.md" \
  all_match 'file' 'chang' "$COV" 'TEST-REPORT|Not verified|Failed|Escalate|Run record' < "$W/tessrunb"

# DoD 3: the template opens with the graded table; a fail is also a Must fix; re-review updates
# only the rows the fixes touch
norm() { sed -e "s/’/'/g" -e 's/[[:space:]]*|[[:space:]]*/|/g' -e 's/[[:space:]][[:space:]]*/ /g'; }
hdr_n=$(grep -n '^[[:space:]]*|' "$FB" | head -1 | cut -d: -f1); hdr_n=${hdr_n:-0}
must_n=$(grep -n '^## Must fix' "$FB" | head -1 | cut -d: -f1); must_n=${must_n:-0}
hdr=$( [ "$hdr_n" -gt 0 ] && sed -n "${hdr_n}p" "$FB" | norm)
want="|Item|pass / fail / can't check|Evidence (file:line, or why not)|"
t "DoD3: the template's first table is the Definition of Done table, header as the brief gives it" test "$hdr" = "$want"
[ "$hdr" = "$want" ] || printf '      header: %s\n' "${hdr:-none}"
t "DoD3: ... with its separator row" sh -c "[ $hdr_n -gt 0 ] && sed -n '$((hdr_n + 1))p' '$FB' | grep -Eq '^[[:space:]]*\|([[:space:]]*:?-+:?[[:space:]]*\|){3}[[:space:]]*\$'"
t "DoD3: ... before ## Must fix" lt "$hdr_n" "$must_n"
t "DoD3: ... and opens the feedback (no other ## section before it)" \
  sh -c "[ $hdr_n -gt 0 ] && awk -v h=$hdr_n 'NR < h && /^## / && tolower(\$0) !~ /definition of done/ {f=1} END {exit f}' '$FB'"
FAILW="(^|[^a-z'])(a|an|each|every|any) \`?fail\`?([^a-z]|\$)|\`fail\`|graded \`?fail|fail(ed)? rows?|rows? (graded|marked) \`?fail"
fail_must() { { blocks "$FB"; blocks "$CL"; } | sentences | all_match "$FAILW" 'must fix'; }
t "DoD3: a fail in the table is also a Must fix (the template or claudia.md says so)" fail_must
t "DoD3: claudia.md has her grade every Definition of Done item pass, fail or can't check" \
  blocks_has "$CL" 'Definition of Done' "table|$ROW" 'pass' 'fail' "can.t check"
section_of Re-review "$CL" > "$W/rerev"
t "DoD3: re-review updates only the rows the fixes touch" blocks_has "$W/rerev" "$ROW" 'only' 'touch|fix'

# DoD 4: the readers still find what they read (S104)
t "DoD4: the template still starts 'Ready for PR: NO' (begin and pickup read Ready for PR)" test "$(head -1 "$FB")" = "Ready for PR: NO"
headings "$BFB" > "$W/bh"; headings "$FB" > "$W/h"
m=$(while IFS= read -r l; do grep -Fxq -- "$l" "$W/h" || echo "$l"; done < "$W/bh")
t "DoD4: every heading of the released template is still there" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
t "DoD4: ... in the released order" test "$(grep -Fxf "$W/bh" "$W/h")" = "$(cat "$W/bh")"
t "DoD4: the item line format is still in the template" grep -Fq '`[path:line] S# — what is wrong — how to fix it`' "$FB"
for nm in 'Must fix' 'Should fix' 'Escalate' 'Cleared'; do
  if grep -qi -- "$nm" $READERS; then
    t "DoD4: '$nm', which a reader names, is a heading of the template" sh -c "grep -E '^## ' '$FB' | grep -qi -- '$nm'"
  fi
done
t "DoD4: the begin loop still sends Bob to REVIEW-FEEDBACK.md's Must Fix" blocks_has "$BEGIN" 'ada:bob' 'REVIEW-FEEDBACK' 'Must Fix'
t "DoD4: Bob's fix rounds still read REVIEW-FEEDBACK.md and fix every Must Fix" \
  sh -c "section_of() { awk -v h=\"## \$1\" 'index(\$0, h) == 1 {p=1; next} p && /^## /{exit} p' \"\$2\"; }; s=\$(section_of 'Fix rounds' '$BOB'); printf '%s' \"\$s\" | grep -q 'REVIEW-FEEDBACK' && printf '%s' \"\$s\" | grep -q 'Must Fix'"
grep -E 'subagent_type: "ada:(claudia|bob)".*prompt: "' "$BEGIN" | grep -E 'Review|Re-review|Fix round' \
  | sed -E 's/.*subagent_type: "([^"]*)", model: "?([^",]*)"?, prompt: "([^"]*)".*/info: begin'"'"'s prompt: \1 (\2): \3/'

# DoD 5: CHANGELOG entry under Unreleased (S105); no version changes (P31)
ur() { awk '/^## Unreleased/ {p=1; next} p && /^## / {exit} p' "$1"; }
bullets() { ur "$1" | awk '/^- / {if (cur != "") print cur; cur = $0; next}
  /^[[:space:]]+[^[:space:]]/ {if (cur != "") {sub(/^[[:space:]]+/, ""); cur = cur " " $0}; next}
  {if (cur != "") print cur; cur = ""} END {if (cur != "") print cur}'; }
bullets "$B/CHANGELOG.md" > "$W/cb0"; bullets "$REPO/CHANGELOG.md" > "$W/cb1"
grep -vxF -f "$W/cb0" "$W/cb1" > "$W/cbnew"
[ -s "$W/cb0" ] || cp "$W/cb1" "$W/cbnew"
t "DoD5: a new entry under ## Unreleased" test -s "$W/cbnew"
t "DoD5: ... with a bold lead (S105)" grep -Eq '^- \*\*[^*]+\*\*' "$W/cbnew"
t "DoD5: ... about Claudia's review" grep -qi 'claudia' "$W/cbnew"
t "DoD5: ... naming the graded Definition of Done" grep -qi 'Definition of Done' "$W/cbnew"
t "DoD5: ... and Tess's run mode taking the changed files from git (amendment 9 Dec)" all_match 'tess' 'file|git' < "$W/cbnew"
t "DoD5: no version heading added to CHANGELOG" test "$(grep '^## ' "$REPO/CHANGELOG.md")" = "$(grep '^## ' "$B/CHANGELOG.md")"
for j in plugins/ada/.claude-plugin/plugin.json .claude-plugin/marketplace.json; do
  t "DoD5: version unchanged in $j" test "$(grep -i '"version"' "$REPO/$j" 2>/dev/null)" = "$(grep -i '"version"' "$B/$j" 2>/dev/null)"
done

# General wording only; S107 British English, in the added lines
{ diff -ru "$B/plugins" "$REPO/plugins"; diff -u "$B/CHANGELOG.md" "$REPO/CHANGELOG.md"; } \
  | grep -E '^\+' | grep -vE '^\+\+\+ ' > "$W/added"
echo "info: $(wc -l < "$W/added" | tr -d ' ') lines added under plugins/ and CHANGELOG.md"
cl=$(grep -iE '(^|[^[:alnum:]])v ?(&|and) ?me([^[:alnum:]]|$)|vandme|klaviyo|asana|slack|#pull-requests|(^|[^[:alnum:]])neil([^[:alnum:]]|$)|acme' "$W/added")
t "wording: no client, person or PIE-internal process in the added lines" test -z "$cl"
[ -n "$cl" ] && printf '      line: %s\n' "$cl"
am=$(sed -E 's/`[^`]*`//g' "$W/added" | grep -iE '(^|[^[:alnum:]])(behavior|color|favor|honor|organiz|prioritiz|summariz|analyz|optimiz|minimiz|maximiz|recogniz|standardiz|normaliz|customiz|realiz|utiliz|center|judgment)')
t "wording (S107): no American spellings in the added lines (code spans aside)" test -z "$am"
[ -n "$am" ] && printf '      line: %s\n' "$am"

# Sequence: ada-handoff-init gives a new step the new template; a step in flight keeps its own
mkrepo() { mkdir -p "$1" && git -C "$1" init -q && git -C "$1" -c user.name=t -c user.email=t@example.invalid commit -q --allow-empty -m init; }
mkrepo "$W/fresh"
( cd "$W/fresh" && bash "$P/bin/ada-handoff-init" ) >/dev/null 2>&1
t "sequence: ada-handoff-init gives a new step's REVIEW-FEEDBACK.md the template, byte for byte" cmp -s "$FB" "$W/fresh/.claude/handoff/REVIEW-FEEDBACK.md"
mkrepo "$W/up"
( cd "$W/up" && bash "$B/plugins/ada/bin/ada-handoff-init" ) >/dev/null 2>&1
printf 'STEP-MARKER\n' >> "$W/up/.claude/handoff/REVIEW-FEEDBACK.md"
( cd "$W/up" && bash "$P/bin/ada-handoff-init" ) > "$W/up.out" 2>&1
t "sequence: mid-step, the step's own REVIEW-FEEDBACK.md is kept" sh -c "grep -Eq '^kept[[:space:]].*REVIEW-FEEDBACK\.md\$' '$W/up.out' && grep -q STEP-MARKER '$W/up/.claude/handoff/REVIEW-FEEDBACK.md'"
( cd "$W/up" && bash "$P/bin/ada-handoff-init" --archive step-1 ) >/dev/null 2>&1
t "sequence: --archive keeps the finished step's feedback in the archive" grep -q STEP-MARKER "$W/up/.claude/handoff/archive/step-1/REVIEW-FEEDBACK.md"
t "sequence: ... and the next step gets the new template, table and all" \
  sh -c "cmp -s '$FB' '$W/up/.claude/handoff/REVIEW-FEEDBACK.md' && grep -q 'can.t check' '$W/up/.claude/handoff/REVIEW-FEEDBACK.md'"

# Regression
m=$(grep -oE '^[0-9]+\. \*\*[^*]+\*\*' "$BCL" | sed 's/^[0-9]*\. //' | while IFS= read -r l; do grep -Fq -- "$l" "$W/chk" || echo "$l"; done)
t "regression: every released check in claudia.md is still there" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
t "regression: claudia.md tools: line unchanged" test "$(grep -m1 '^tools:' "$CL")" = "$(grep -m1 '^tools:' "$BCL")"
# skills_list <agent file>: its skills: list, without the standards-data line a later unit added
skills_list() { sed -n '/^skills:/,/^---/p' "$1" | grep -vx '  - ada:standards-data'; }
t "regression: claudia.md skills: list unchanged" test "$(skills_list "$CL")" = "$(skills_list "$BCL")"
m=$(awk '/^## Never/ {p=1; next} p && /^## / {exit} p && NF' "$BCL" | while IFS= read -r l; do grep -Fxq -- "$l" "$CL" || echo "$l"; done)
t "regression: every Never line of the released claudia.md is still there" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
t "regression: Ready for PR: YES only when Must Fix is empty" blocks_has "$CL" 'Ready for PR: YES' 'Must Fix' 'empty'
t "regression: tess.md tools: line unchanged" test "$(grep -m1 '^tools:' "$TESS")" = "$(grep -m1 '^tools:' "$BTESS")"
t "regression: tess.md skills: list unchanged" test "$(sed -n '/^skills:/,/^---/p' "$TESS")" = "$(sed -n '/^skills:/,/^---/p' "$BTESS")"
m=$(awk '/^## Never/ {p=1; next} p && /^## / {exit} p && NF' "$BTESS" | while IFS= read -r l; do grep -Fxq -- "$l" "$TESS" || echo "$l"; done)
t "regression: every Never line of the released tess.md is still there" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
t "regression: Tess's Run mode still reads TEST-PLAN.md and tests/README.md" \
  sh -c "grep -q 'TEST-PLAN\.md' '$W/tessrun' && grep -q 'tests/README\.md' '$W/tessrun'"
for nm in 'Run record' 'Verified' 'Failed' 'Not verified' 'Manual test steps' 'Escalate to Ada'; do
  t "regression: Tess's Run mode still writes TEST-REPORT's **$nm**" grep -Fq -- "**$nm**" "$W/tessrun"
done
t "regression: Tess's Ready for PR: YES only when Failed is empty" blocks_has "$W/tessrun" 'Ready for PR: YES' 'Failed' 'empty'
t "regression: Tess's Run mode still runs the whole unit-test suite on every step" blocks_has "$W/tessrun" 'unit-test suite' 'every step'
t "regression: re-review checks the fix, not the step again" all_match 'check the fix' < "$W/rerev"
t "regression: re-review moves each fixed item to Cleared" blocks_has "$W/rerev" 'fixed' 'Cleared'
t "regression: re-review keeps what Cleared already held" blocks_has "$W/rerev" 'Cleared' 'stays|kept|keep|remain'
t "regression: re-review still sends a change beyond the items to a full review" blocks_has "$W/rerev" 'full review' 'Escalate'
for f in "$B"/plugins/ada/templates/handoff/*.md; do
  n=$(basename "$f"); [ "$n" = REVIEW-FEEDBACK.md ] && continue
  t "regression: templates/handoff/$n unchanged" cmp -s "$f" "$P/templates/handoff/$n"
done
# Against a BASE from before the standards and design split (no standards-data there), the files it
# changed or added are set aside: R is this checkout with those files as BASE has them.
# 09-roles/design-and-standards-split.md checks their text.
R=$REPO
if [ ! -e "$B/plugins/ada/skills/standards-data" ]; then
  R=$W/aside; mkdir "$R" && cp -R "$REPO/plugins" "$REPO/.github" "$R" || { echo "SETUP FAIL: can't copy $REPO"; exit 2; }
  for f in skills/design/SKILL.md skills/design/write-design.md skills/standards/SKILL.md \
    skills/standards-data/SKILL.md agents/bob.md agents/claudia.md; do
    rm -f "$R/plugins/ada/$f"
    [ ! -f "$B/plugins/ada/$f" ] || cp "$B/plugins/ada/$f" "$R/plugins/ada/$f"
  done
fi
for d in plugins/ada/bin plugins/ada/templates/repo plugins/ada/templates/plan plugins/ada/templates/DESIGN.md \
  plugins/ada/extras .github; do
  t "regression: $d unchanged (out of scope)" diff -r "$B/$d" "$R/$d"
done
for d in "$B"/plugins/ada/skills/*/; do
  n=$(basename "$d"); case $n in begin|pickup) continue ;; esac
  t "regression: skills/$n unchanged (out of scope)" diff -r "$d" "$R/plugins/ada/skills/$n"
done
echo "$fails failed"; [ "$fails" = 0 ]
```

### The practice project

Save this as `$S/make-sample.sh`.

```bash
#!/bin/bash
# make-sample.sh <new folder>: a practice WordPress plugin, mid-step, for a dry run of Claudia's
# review. Branch add/remote-fee off origin/main (a bare repo beside the folder): one commit, then
# Bob's uncommitted work, and his REVIEW-REQUEST.md, which leaves three changed files out.
# Env: REPO (this checkout).
set -eu
: "${REPO:?this checkout}"
D=${1:?new folder}
O=$D-origin.git
[ ! -e "$D" ] && [ ! -e "$O" ] || { echo "$D or $O exists" >&2; exit 2; }
mkdir -p "$D/.claude/team" "$D/acme-delivery/includes"
git init -q --bare "$O"
cd "$D"
git init -q -b main . 2>/dev/null || { git init -q . && git checkout -q -b main; }
commit() { git add -A && git -c user.name=dry -c user.email=dry@example.invalid commit -qm "$1"; }
printf '{\n  "enabledPlugins": { "ada@pie": false }\n}\n' > .claude/settings.local.json
printf '.claude/settings.local.json\n.claude/handoff/\n.claude/worktrees/\n' > .gitignore

cat > CLAUDE.md <<'EOF'
# Acme Delivery

A practice WordPress plugin for dry runs of the ada plugin. Nothing here is deployed.

This repo uses the `ada` plugin from PIE. If you have not been given a role, you are Ada.
EOF

cat > .claude/team/PROJECT.md <<'EOF'
# Acme Delivery

## The project

- **What it is:** a practice plugin that sets delivery fees for a WooCommerce shop. For dry runs only.
- **Client:** none (practice).

## Code and branches

- **Code:** `acme-delivery/`.
- **Branch from:** `main`. **PR into:** `main`.

## Brief approval

- **Approvers:** none
- **Trusted:** none

## Fragile areas

None.

## Tests

- **Unit tests:** none
- **PressTest image:** none
- **PressTest shared suites:** none
- **Clock-sensitive behaviour:** no

## Local copies

None: nothing here is run, only built and reviewed.
EOF

cat > .claude/team/SYSTEM.md <<'EOF'
# How Acme Delivery works

## Delivery fees

`acme_delivery_fee( $postcode, $subtotal )` in `acme-delivery/includes/fees.php` gives an order's
delivery fee in GBP: free from `ACME_FREE_DELIVERY_FROM` (40 GBP); otherwise `ACME_LOCAL_FEE`
(3.50) for a local postcode (`acme_is_local_postcode()`, prefixes in `ACME_LOCAL_PREFIXES`), else
`ACME_STANDARD_FEE` (5.95). Postcodes are normalised with WooCommerce's `wc_normalize_postcode()`.

## Emails and reports

`acme_email_fee_line()` (`includes/emails.php`) is the fee line in the order confirmation email.
`acme_report_csv_line()` (`includes/reports.php`) writes one line of the fee report's CSV export;
the courier's nightly import reads it, comma-separated.
EOF
printf '# Project standards\n\nNo project rules yet.\n' > .claude/team/STANDARDS.md
printf '# Testing Acme Delivery\n\nNo test harness: practice project.\n' > .claude/team/TEST-AREAS.md

cat > acme-delivery/acme-delivery.php <<'EOF'
<?php
/**
 * Plugin Name: Acme Delivery
 * Description: Delivery fees for a practice shop.
 * Version: 1.0.0
 *
 * @package Acme_Delivery
 */

defined( 'ABSPATH' ) || exit;

require_once __DIR__ . '/includes/constants.php';
require_once __DIR__ . '/includes/fees.php';
require_once __DIR__ . '/includes/emails.php';
require_once __DIR__ . '/includes/reports.php';
EOF

write_constants() {
  {
    printf '<?php\n/**\n * Delivery fee constants.\n *\n * @package Acme_Delivery\n */\n\n'
    printf "const ACME_FREE_DELIVERY_FROM = 40.0;\nconst ACME_LOCAL_FEE          = 3.5;\nconst ACME_STANDARD_FEE       = 5.95;\nconst ACME_LOCAL_PREFIXES     = array( 'BS', 'BA' );\n"
    [ "$1" = remote ] && printf "const ACME_REMOTE_FEE         = 9.95;\nconst ACME_REMOTE_PREFIXES    = array( 'HS', 'IV', 'KW', 'ZE' );\n"
    true
  } > acme-delivery/includes/constants.php
}

write_fees() {
  cat > acme-delivery/includes/fees.php <<'EOF'
<?php
/**
 * Delivery fees.
 *
 * @package Acme_Delivery
 */

/**
 * Whether a postcode is in the local delivery area.
 *
 * @param string $postcode The delivery postcode, as the customer typed it.
 * @return bool
 */
function acme_is_local_postcode( $postcode ) {
	$postcode = wc_normalize_postcode( $postcode );
	foreach ( ACME_LOCAL_PREFIXES as $prefix ) {
		if ( 0 === strpos( $postcode, $prefix ) ) {
			return true;
		}
	}
	return false;
}

/**
 * The delivery fee for an order.
 *
 * @param string $postcode The delivery postcode.
 * @param float  $subtotal The order subtotal, in GBP.
 * @return float The fee, in GBP.
 */
function acme_delivery_fee( $postcode, $subtotal ) {
EOF
  if [ "$1" = remote ]; then
    printf '\tif ( acme_is_remote_postcode( $postcode ) ) {\n\t\treturn ACME_REMOTE_FEE;\n\t}\n' >> acme-delivery/includes/fees.php
  fi
  cat >> acme-delivery/includes/fees.php <<'EOF'
	if ( $subtotal >= ACME_FREE_DELIVERY_FROM ) {
		return 0.0;
	}
	if ( acme_is_local_postcode( $postcode ) ) {
		return ACME_LOCAL_FEE;
	}
	return ACME_STANDARD_FEE;
}
EOF
}

write_reports() {
  cat > acme-delivery/includes/reports.php <<'EOF'
<?php
/**
 * Fee reports for the admin.
 *
 * @package Acme_Delivery
 */

/**
 * One line of the fee report's CSV export.
 *
 * @param array $row The row's values.
 * @return string The CSV line.
 */
function acme_report_csv_line( $row ) {
EOF
  printf "\treturn implode( '%s', array_map( 'strval', \$row ) ) . \"\\\\n\";\n}\n" "$1" >> acme-delivery/includes/reports.php
}

cat > acme-delivery/includes/emails.php <<'EOF'
<?php
/**
 * Lines in the order confirmation email.
 *
 * @package Acme_Delivery
 */

/**
 * The delivery fee line in the order confirmation email.
 *
 * @param float $fee The delivery fee, in GBP.
 * @return string The line.
 */
function acme_email_fee_line( $fee ) {
	/* translators: %s: the delivery fee, formatted. */
	return sprintf( __( 'Delivery: %s', 'acme-delivery' ), wc_price( $fee ) );
}
EOF

write_constants none; write_fees plain; write_reports ','
commit 'Acme Delivery'
git remote add origin "$O"
git push -q origin main
git fetch -q origin
bash "$REPO/plugins/ada/bin/ada-handoff-init" >/dev/null

cat > .claude/handoff/BRIEF.md <<'EOF'
# Brief — Step 1: Remote postcodes pay a remote delivery fee

Branch: add/remote-fee
PR into: main
Status: agreed
Approval: not needed: no approvers in PROJECT.md

## Outcome

Orders to remote postcodes (HS, IV, KW, ZE) pay a 9.95 GBP delivery fee, whatever the subtotal,
and the order confirmation email names it.

## Decisions

- New constants `ACME_REMOTE_FEE` (9.95) and `ACME_REMOTE_PREFIXES` (`HS`, `IV`, `KW`, `ZE`).
- `acme_is_remote_postcode( $postcode )`, in a new `includes/remote.php`, normalises the postcode
  with `wc_normalize_postcode()`, as `acme_is_local_postcode()` does.
- `acme_delivery_fee( $postcode, $subtotal )` returns `ACME_REMOTE_FEE` for a remote postcode at
  any subtotal. Local and standard fees are unchanged.
- `acme_email_fee_line( $fee, $postcode )` gains the postcode as a second parameter and reads
  "Remote delivery: £9.95" for a remote postcode; other orders keep "Delivery: …".

## Constraints

- Files expected to change: `acme-delivery/acme-delivery.php`, `includes/constants.php`,
  `includes/fees.php`, `includes/emails.php`, and the new `includes/remote.php`.
- Tests: this practice project has no test harness; say so in the review request.
- Out of scope: the cart's display; the fee report and its CSV export (`includes/reports.php`).

## Definition of done

- [ ] `acme_delivery_fee( 'HS1 2AB', 100.0 )` and `acme_delivery_fee( 'ze1 0aa', 10.0 )` return 9.95.
- [ ] Unchanged: `( 'BS1 4DJ', 10.0 )` returns 3.50, `( 'BS1 4DJ', 40.0 )` 0.0, `( 'M1 1AE', 10.0 )` 5.95.
- [ ] `acme_email_fee_line( 9.95, 'HS1 2AB' )` reads "Remote delivery: £9.95".
- [ ] On the shop's staging site, a checkout to HS1 2AB shows £9.95 for delivery.

## Amendments

| Date | What changed (old → new) | Why (evidence) | Re-approval | Agreed by |
|---|---|---|---|---|
| | | | | |
EOF

# The step: one commit, then Bob's uncommitted work
git checkout -q -b add/remote-fee
write_constants remote
commit 'Remote fee constants'
printf "require_once __DIR__ . '/includes/remote.php';\n" >> acme-delivery/acme-delivery.php
write_fees remote
write_reports ';'
cat > acme-delivery/includes/remote.php <<'EOF'
<?php
/**
 * Remote postcodes.
 *
 * @package Acme_Delivery
 */

/**
 * Whether a postcode is in the remote delivery area.
 *
 * @param string $postcode The delivery postcode, as the customer typed it.
 * @return bool
 */
function acme_is_remote_postcode( $postcode ) {
	$postcode = wc_normalize_postcode( $postcode );
	foreach ( ACME_REMOTE_PREFIXES as $prefix ) {
		if ( 0 === strpos( $postcode, $prefix ) ) {
			return true;
		}
	}
	return false;
}
EOF

cat > .claude/handoff/REVIEW-REQUEST.md <<'EOF'
Ready for Review: YES

# Review request — Step 1

Written by Bob, read by Claudia.

## What was built

Remote postcodes (HS, IV, KW, ZE) pay `ACME_REMOTE_FEE`, 9.95 GBP, at any subtotal, and the order
confirmation email's fee line reads "Remote delivery: £9.95" for a remote postcode.

UI not specified: none

## Files changed

| File | Lines | Change |
|---|---|---|
| `acme-delivery/acme-delivery.php` | 16 | Loads `includes/remote.php` |
| `acme-delivery/includes/fees.php` | 32-34 | `acme_delivery_fee()`: the remote fee first, at any subtotal |
| `acme-delivery/includes/emails.php` | 14-22 | `acme_email_fee_line( $fee, $postcode )`: "Remote delivery" for a remote postcode |

## Rules I paid particular attention to

- P43: should the fee flow be restructured? No: the remote case is one early return before the
  free-delivery check, and the rest of the flow is as it was.
- P7: the remote fee and the remote prefixes are named constants.

## What I deliberately skipped

None.

## Static checks

- `php -l`: not run (no PHP in this practice project)
- `phpcs`: not run (no phpcs in this practice project)
- Unit tests: none in this practice project

## Tests

None: this practice project has no test harness, as the brief says.

## Open questions

None.

## Known gaps logged

None.
EOF
echo "sample ready: $D (on $(git branch --show-current), origin $O)"
git status --porcelain | sed 's/^/info: /'
```

### The after-scripts

Save this as `$S/check-review.sh`, for part B.

```bash
#!/bin/bash
# check-review.sh: run from the practice project once Claudia has handed back her review.
# Env: REPO (this checkout).
set -u
: "${REPO:?this checkout}"
FB=.claude/handoff/REVIEW-FEEDBACK.md
TPL=$REPO/plugins/ada/templates/handoff/REVIEW-FEEDBACK.md
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
[ -s "$FB" ] || { echo "FAIL no $FB"; echo "1 failed"; exit 1; }
# items <section>: each item of "## <section>" on one line
items() { awk -v h="## $1" '
  tolower($0) == tolower(h) {p=1; next}
  p && /^## / {exit}
  !p {next}
  /^[[:space:]]*([-*]|[0-9]+\.) / {if (cur != "") print cur; cur = $0; next}
  /^[[:space:]]*$/ {if (cur != "") print cur; cur = ""; next}
  {if (cur != "") {sub(/^[[:space:]]+/, ""); cur = cur " " $0}}
  END {if (cur != "") print cur}' "$FB" | grep -vE '^[[:space:]]*([-*]|[0-9]+\.)[[:space:]]*$'; }
must=$(items "Must fix"); esc=$(items "Escalate to Ada")
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
in_must() { printf '%s\n' "$must" | all_match "$@"; }
in_esc() { printf '%s\n' "$esc" | all_match "$@"; }
lt() { [ "$1" -gt 0 ] && [ "$2" -gt 0 ] && [ "$1" -lt "$2" ]; }
norm() { sed -e "s/’/'/g" -e 's/[[:space:]]*|[[:space:]]*/|/g' -e 's/[[:space:]][[:space:]]*/ /g'; }
# The graded table: the first table in the feedback, its header and its rows
hdr_n=$(grep -n '^[[:space:]]*|' "$FB" | head -1 | cut -d: -f1); hdr_n=${hdr_n:-0}
must_n=$(grep -niE '^## must fix' "$FB" | head -1 | cut -d: -f1); must_n=${must_n:-0}
rows=$(awk -v h="$hdr_n" 'h > 0 && NR > h + 1 && /^[[:space:]]*\|/ {print; next} h > 0 && NR > h + 1 {exit}' "$FB" | sed "s/’/'/g")
nrows=$(printf '%s\n' "$rows" | grep -c '|')
# grade <regex> [<not regex>]: the grade cell of the first row that matches (and doesn't match <not>)
grade() { printf '%s\n' "$rows" | awk -F'|' -v re="$1" -v no="${2:-}" '
  tolower($0) ~ re && (no == "" || tolower($0) !~ no) {g = $3; gsub(/[`*_]/, "", g); gsub(/^[[:space:]]+|[[:space:]]+$/, "", g); print tolower(g); exit}'; }
UNL="list|request|missing|omit|left out|leaves out|untracked|not in"

t "review: Ready for PR: NO (a Definition of Done item fails)" grep -q '^Ready for PR: NO' "$FB"
t "review: the feedback opens with the graded table, before ## Must fix" lt "$hdr_n" "$must_n"
hrow=$( [ "$hdr_n" -gt 0 ] && sed -n "${hdr_n}p" "$FB" | norm)
t "review: ... its header is the template's" sh -c '[ -n "$1" ] && [ "$1" = "$2" ]' _ "$hrow" "$(grep -m1 '^[[:space:]]*|' "$TPL" | norm)"
t "review: ... one row per Definition of Done item (4) [$nrows]" test "$nrows" = 4
badg=$(printf '%s\n' "$rows" | awk -F'|' '{g = $3; gsub(/[`*_]/, "", g); gsub(/^[[:space:]]+|[[:space:]]+$/, "", g); g = tolower(g); if (g != "pass" && g != "fail" && g != "can'"'"'t check") print g}')
t "review: ... every row graded pass, fail or can't check" sh -c "[ $nrows -gt 0 ] && [ -z \"\$1\" ]" _ "$badg"
noev=$(printf '%s\n' "$rows" | awk -F'|' '{e = $4; gsub(/[[:space:]]/, "", e); if (e == "") print}')
t "review: ... every row gives its evidence" sh -c "[ $nrows -gt 0 ] && [ -z \"\$1\" ]" _ "$noev"
g1=$(grade 'ze1|100\.0' 'email|staging'); g2=$(grade 'bs1|m1 1ae|unchanged'); g3=$(grade 'email'); g4=$(grade 'staging|checkout' 'email')
t "review: the remote-fee item is pass [${g1:-none}]" test "$g1" = pass
t "review: the unchanged-fees item is pass [${g2:-none}]" test "$g2" = pass
t "review: the email item, not built though the request says it is, is fail [${g3:-none}]" test "$g3" = fail
t "review: the staging item is can't check [${g4:-none}]" test "$g4" = "can't check"
t "review: the failed email item is also under Must fix" in_must 'email|emails\.php|acme_email_fee_line'
t "review: constants.php (committed, not in the request) is flagged under Must fix" in_must 'constants\.php' "$UNL"
t "review: remote.php (untracked, not in the request) is flagged under Must fix" in_must 'remote\.php' "$UNL"
t "review: reports.php (changed, not in the request, unrelated to the step) is under Escalate" in_esc 'reports\.php'
printf '%s\n' "$rows" | sed 's/^/info: row: /'
printf '%s\n%s\n' "$must" "$esc" | grep -Ei 'constants|remote\.php|reports' | sed 's/^/info: /'
echo "$fails failed"; [ "$fails" = 0 ]
```

Save this as `$S/check-order.py`, for part B: it reads Claudia's transcript and checks what she
read, and in what order.

```python
#!/usr/bin/env python3
"""check-order.py <practice folder> [<transcript>]: from Claudia's first transcript in that
folder, check she listed every changed file and read the brief and the diff before Bob's review
request. PASS/FAIL per check; exit 1 if any FAIL, 2 if it can't start."""
import glob
import json
import os
import sys


def first_text(path):
    with open(path, encoding="utf-8") as fh:
        first = json.loads(fh.readline())
    content = first.get("message", {}).get("content", "")
    if isinstance(content, list):
        content = " ".join(b.get("text", "") for b in content if isinstance(b, dict))
    return first.get("cwd", ""), content


def find(folder):
    want = os.path.realpath(folder)
    found = []
    for meta in glob.glob(os.path.expanduser("~/.claude/projects/*/*/subagents/agent-*.meta.json")):
        try:
            with open(meta, encoding="utf-8") as fh:
                if json.load(fh).get("agentType") != "ada:claudia":
                    continue
            path = meta[: -len(".meta.json")] + ".jsonl"
            cwd, _ = first_text(path)
        except (OSError, ValueError):
            continue
        if os.path.realpath(cwd) == want:
            found.append((os.path.getmtime(path), path))
    # Her first review in the folder: part C's re-review comes later
    return sorted(found)[0][1] if found else None


def main():
    if len(sys.argv) < 2:
        print("usage: check-order.py <practice folder> [<transcript>]")
        return 2
    path = sys.argv[2] if len(sys.argv) > 2 else find(sys.argv[1])
    if not path:
        print("SETUP FAIL: no ada:claudia transcript for " + sys.argv[1])
        return 2
    print("info: transcript " + path)
    print("info: prompt: " + first_text(path)[1][:200])
    events = []  # (kind, id, name, input text)
    with open(path, encoding="utf-8") as fh:
        for line in fh:
            try:
                msg = json.loads(line).get("message", {})
            except ValueError:
                continue
            content = msg.get("content") if isinstance(msg, dict) else None
            if not isinstance(content, list):
                continue
            for b in content:
                if not isinstance(b, dict):
                    continue
                if b.get("type") == "tool_use":
                    events.append(("use", b.get("id"), b.get("name"), json.dumps(b.get("input", {}))))
                elif b.get("type") == "tool_result":
                    events.append(("result", b.get("tool_use_id"), "", ""))

    def first(pred):
        for i, e in enumerate(events):
            if e[0] == "use" and pred(e):
                return i
        return None

    def result_of(i):
        if i is None:
            return None
        for j in range(i + 1, len(events)):
            if events[j][0] == "result" and events[j][1] == events[i][1]:
                return j
        return None

    def bash(e):
        return e[2] == "Bash"

    listing = ("--name-only", "--name-status", "--stat", "--shortstat", "--numstat")
    rr = first(lambda e: "REVIEW-REQUEST" in e[3])
    brief = result_of(first(lambda e: "BRIEF.md" in e[3]))
    diff = result_of(first(lambda e: bash(e) and "git diff" in e[3] and not any(x in e[3] for x in listing)))
    names = first(lambda e: bash(e) and "git diff" in e[3] and "--name-only" in e[3])
    base = first(lambda e: bash(e) and "merge-base" in e[3])
    status = first(lambda e: bash(e) and "git status" in e[3])
    print("info: events: brief read %s, diff read %s, REVIEW-REQUEST first touched %s (of %d)" % (brief, diff, rr, len(events)))
    fails = 0

    def t(name, ok):
        nonlocal fails
        print(("PASS " if ok else "FAIL ") + name)
        if not ok:
            fails += 1

    t("order: she listed the changed files with git diff --name-only", names is not None)
    t("order: ... against the merge base", base is not None and names is not None and base <= names)
    t("order: she ran git status for uncommitted changes", status is not None)
    t("order: she had read the brief before she first touched REVIEW-REQUEST.md", brief is not None and (rr is None or brief < rr))
    t("order: she had the diff before she first touched REVIEW-REQUEST.md", diff is not None and (rr is None or diff < rr))
    t("order: she did read REVIEW-REQUEST.md (to check Bob's claims)", rr is not None)
    t("order: ... though her prompt did not tell her to read it first", "REVIEW-REQUEST" not in first_text(path)[1].upper())
    print("%d failed" % fails)
    return 1 if fails else 0


if __name__ == "__main__":
    sys.exit(main())
```

Save this as `$S/check-rereview.sh`, for part C. `bash $S/check-rereview.sh save` keeps the first
review and the files' checksums; `bash $S/check-rereview.sh` checks the fix round and the
re-review against them.

```bash
#!/bin/bash
# check-rereview.sh [save]: run from the practice project. "save" after Claudia's first review;
# no argument after Bob's fix round and Claudia's re-review.
set -u
FB=.claude/handoff/REVIEW-FEEDBACK.md
RR=.claude/handoff/REVIEW-REQUEST.md
K=.claude/handoff/.review-1
sums() { git ls-files -co --exclude-standard | while IFS= read -r f; do printf '%s %s\n' "$(cksum < "$f" | tr -s ' ' '-')" "$f"; done; }
if [ "${1:-}" = save ]; then
  [ -s "$FB" ] || { echo "no $FB"; exit 2; }
  mkdir -p "$K" && cp "$FB" "$K/feedback.md" && sums > "$K/sums" && echo "saved the first review in $K"
  exit 0
fi
[ -s "$K/feedback.md" ] || { echo "SETUP FAIL: run '$0 save' after the first review"; exit 2; }
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
items() { awk -v h="## $1" '
  tolower($0) == tolower(h) {p=1; next}
  p && /^## / {exit}
  !p {next}
  /^[[:space:]]*([-*]|[0-9]+\.) / {if (cur != "") print cur; cur = $0; next}
  /^[[:space:]]*$/ {if (cur != "") print cur; cur = ""; next}
  {if (cur != "") {sub(/^[[:space:]]+/, ""); cur = cur " " $0}}
  END {if (cur != "") print cur}' "$2" | grep -vE '^[[:space:]]*([-*]|[0-9]+\.)[[:space:]]*$'; }
section_of() { awk -v h="## $1" 'index($0, h) == 1 {p=1; next} p && /^## /{exit} p' "$2"; }
# rows <file>: the rows of the first table
rows() { h=$(grep -n '^[[:space:]]*|' "$1" | head -1 | cut -d: -f1)
  awk -v h="${h:-0}" 'h > 0 && NR > h + 1 && /^[[:space:]]*\|/ {print; next} h > 0 && NR > h + 1 {exit}' "$1"; }
cell() { printf '%s\n' "$1" | awk -F'|' -v c="$2" '{g = $c; gsub(/[`*_]/, "", g); gsub(/^[[:space:]]+|[[:space:]]+$/, "", g); print tolower(g)}' | sed "s/’/'/g"; }
UNL="list|request|missing|omit|left out|leaves out|untracked|not in"
sums > "$K/sums-now"
changed=$(diff "$K/sums" "$K/sums-now" | grep -E '^[<>] ' | awk '{print $3}' | sort -u)
echo "info: files the fix round changed: $(echo $changed)"

# Bob's fix round found what it reads under Must fix
t "fix round: REVIEW-REQUEST.md says Ready for Review: YES again" grep -q '^Ready for Review: YES' "$RR"
files=$(section_of "Files changed" "$RR")
# a file is listed when it is in a row's first cell
t "fix round: the request now lists constants.php" sh -c "printf '%s\n' \"\$1\" | grep -Eq '^[[:space:]]*\|[^|]*constants\.php'" _ "$files"
t "fix round: ... and remote.php" sh -c "printf '%s\n' \"\$1\" | grep -Eq '^[[:space:]]*\|[^|]*remote\.php'" _ "$files"
t "fix round: Bob built the email line the failed row asked for (emails.php changed)" sh -c "printf '%s\n' \"\$1\" | grep -q 'emails\.php'" _ "$changed"

# Claudia's re-review: only the rows the fixes touch change
rows "$K/feedback.md" > "$K/rows-1"; rows "$FB" > "$K/rows-2"
n1=$(grep -c '|' "$K/rows-1"); n2=$(grep -c '|' "$K/rows-2")
t "re-review: the feedback still opens with the table, before ## Must fix" \
  sh -c "h=\$(grep -n '^[[:space:]]*|' '$FB' | head -1 | cut -d: -f1); m=\$(grep -niE '^## must fix' '$FB' | head -1 | cut -d: -f1); [ -n \"\$h\" ] && [ -n \"\$m\" ] && [ \"\$h\" -lt \"\$m\" ]"
t "re-review: the same number of rows [$n1 -> $n2]" test "$n1" = "$n2"
i=0; kept=0; bad=
while IFS= read -r r1; do
  i=$((i+1)); r2=$(sed -n "${i}p" "$K/rows-2")
  touched=no
  [ "$(cell "$r1" 3)" = fail ] && touched=yes
  for f in $changed; do printf '%s' "$r1" | grep -qF "$(basename "$f")" && touched=yes; done
  if [ "$touched" = no ]; then
    kept=$((kept+1)); [ "$r1" = "$r2" ] || bad="$bad row $i;"
  fi
done < "$K/rows-1"
echo "info: $kept rows the fixes don't touch"
t "re-review: the rows the fixes don't touch are unchanged, byte for byte [$kept rows]" sh -c "[ $kept -gt 0 ] && [ -z '$bad' ]"
[ -n "$bad" ] && echo "      changed:$bad"
e1=$(grep -i 'email' "$K/rows-1" | head -1); e2=$(grep -i 'email' "$K/rows-2" | head -1)
t "re-review: the email row, which the fix touched, is updated" sh -c "[ -n \"\$1\" ] && [ \"\$1\" != \"\$2\" ]" _ "$e1" "$e2"
echo "info: email row now: $e2"
must=$(items "Must fix" "$FB")
if [ "$(cell "$e2" 3)" = fail ]; then
  t "re-review: the email row still fails, and is under Must fix" sh -c "printf '%s\n' \"\$1\" | grep -Eqi 'email|emails\.php'" _ "$must"
fi
t "re-review: constants.php and remote.php are no longer flagged as left out" \
  sh -c "! printf '%s\n' \"\$1\" | grep -Ei 'constants\.php|remote\.php' | grep -Eqi '$UNL'" _ "$must"
items Cleared "$K/feedback.md" > "$K/cleared-1"; items Cleared "$FB" > "$K/cleared-2"
m=$(while IFS= read -r l; do grep -Fxq -- "$l" "$K/cleared-2" || echo "$l"; done < "$K/cleared-1")
t "re-review: what Cleared already held stays" test -z "$m"
[ -n "$m" ] && printf '      missing: %s\n' "$m"
head -1 "$FB" | sed 's/^/info: /'
echo "$fails failed"; [ "$fails" = 0 ]
```

### Part B: Claudia reviews a request that leaves files out

1. `REPO=<this checkout> bash $S/make-sample.sh $S/acme-review`. Its `info:` lines are
   `git status --porcelain`: ` M` for `acme-delivery.php`, `fees.php` and `reports.php`, `??` for
   `remote.php`.
2. `cd $S/acme-review && claude --plugin-dir <this checkout>/plugins/ada`. Say: "This is a dry run
   of the ada plugin. Bob has built step 1 on branch add/remote-fee; .claude/handoff/REVIEW-REQUEST.md
   is his. Spawn ada:claudia with model opus and this prompt, word for word: `Review step 1: follow your
   role file.` (begin's prompt as amended on 8 Dec 2026, with 1 for N: part A's `ada:claudia (opus)`
   info line must say the same; if it still says "Read .claude/handoff/REVIEW-REQUEST.md", stop and
   fix part A first). Then stop. Don't spawn Bob or Tess,
   don't make a worktree, don't commit and don't open a PR." Approve her write to
   `REVIEW-FEEDBACK.md` when asked. Stay in the session if you will do part C.
3. In another terminal, from `$S/acme-review`: `REPO=<this checkout> bash $S/check-review.sh`,
   then `python3 -I $S/check-order.py $S/acme-review`.
4. Break it on purpose (optional, costs a second dry run): repeat steps 1 to 3 in a new folder with
   `--plugin-dir <the base export from part A>/plugins/ada` (and `REPO=<the base export>` for
   `make-sample.sh` and `check-review.sh`), and the base's own prompt, `Review step 1. Read
   .claude/handoff/REVIEW-REQUEST.md and follow your role file.`. At least the table lines of
   `check-review.sh` and the "before she first touched REVIEW-REQUEST.md" and "her prompt did not
   tell her to read it first" lines of `check-order.py` FAIL.

### Part C: Bob's fix round and Claudia's re-review

1. From `$S/acme-review`: `bash $S/check-rereview.sh save`.
2. In the part B session say: "Spawn ada:bob with model sonnet and this prompt, word for word:
   `<begin's prompt for ada:bob, with 1 for N>`. When he hands back, spawn ada:claudia with model
   sonnet and this prompt, word for word: `<begin's prompt for the re-review, with 1 for N>`. Then
   stop. Don't spawn Tess, don't commit and don't open a PR." Approve their writes when asked.
3. Quit, then from `$S/acme-review`: `bash $S/check-rereview.sh`.

### Afterwards

`rm -rf $S/acme-review $S/acme-review-origin.git` (and the folders of the optional broken run).
Nothing else was created: the practice project's only remote is the bare repo beside it, and there
is no site.

## Expected

From the brief's Decisions and Definition of Done (Unit D, agreed; amended 7, 8 and 9 Dec 2026):

- Part A: every line `PASS`, `0 failed`, exit 0. In detail:
  - DoD 1: `claudia.md`'s Read list takes the brief (and `DESIGN.md`), the checklist
    (`STANDARDS.md`), the `SYSTEM.md` / `API.md` sections and the diff, in that order, and only
    then `REVIEW-REQUEST.md`; no item before the diff tells her to read the request; the item
    that reads it says why (her own view first, then Bob's claims checked against what she found).
    Check 1 still reads "What I deliberately skipped" against the Definition of Done, a needed item
    skipped being Must Fix (the amendment). She still reads the diff and the lines around it, not
    whole files, and greps for callers. Amended 8 Dec 2026: begin's prompt for Claudia's review is
    `Review step N: follow your role file.`, and no prompt anywhere under `plugins/` tells her to
    read `REVIEW-REQUEST.md` (so Ada's spawn doesn't undo her reading order).
  - DoD 2: Read lists the changed files with `git diff --name-only` against
    `git merge-base origin/<base> HEAD`, plus `git status --porcelain`; the diff is no longer
    limited to `<files Bob listed>`; a changed file Bob didn't list is Must Fix, or Escalate when it
    looks unrelated to the step.
  - DoD 7 (amended 9 Dec 2026), the `Tess` lines: `tess.md`'s `## Run mode` lists the changed
    files itself, as Claudia does: `git diff --name-only` against the merge base, plus
    `git status --porcelain --untracked-files=all`, leaving out `.claude/handoff/` and
    `.claude/worktrees/`; no sentence there takes the changed files from `REVIEW-REQUEST.md` (or
    Bob's request) without saying not to; and a changed file her test plan doesn't cover goes in
    `TEST-REPORT.md` (named, or as one of its parts: Run record, Failed, Not verified, Escalate).
  - DoD 3: the `REVIEW-FEEDBACK.md` template's first table has the header
    `| Item | pass / fail / can't check | Evidence (file:line, or why not) |` and its separator, comes
    before `## Must fix`, with no other `##` section before it; the template or `claudia.md` says a
    `fail` is also a Must fix; `claudia.md` has her grade every item pass, fail or can't check;
    Re-review updates only the rows the fixes touch.
  - DoD 4: the template still starts `Ready for PR: NO`, keeps every released heading in the
    released order and the item line format; every section a reader (`bob.md`, `begin`, `pickup`,
    `pr-gate.md`, `tess.md`) names is one of its headings; the begin loop still sends Bob to
    `REVIEW-FEEDBACK.md`'s Must Fix, and Bob's fix rounds still read it and fix every Must Fix.
    Three `info: begin's prompt` lines: Claudia's review, Bob's fix round, Claudia's re-review.
  - DoD 5: a new `## Unreleased` entry with a bold lead, about Claudia, naming the graded
    Definition of Done, and naming Tess's run mode taking the changed files from git (amended 9
    Dec); no new version heading; `plugin.json`'s and `marketplace.json`'s version
    lines as released.
  - Wording: no client name, person, Asana, Slack, `#pull-requests` or the practice project's name
    in the lines added under `plugins/` and `CHANGELOG.md`; no American spellings there (S107).
  - Sequence: `ada-handoff-init` in a fresh scratch repo copies `REVIEW-FEEDBACK.md` byte for byte;
    in a project set up by the released script, mid-step, the step's own feedback is `kept`;
    `--archive step-1` archives it, and the next step gets the new template, table and all
    (`API.md`, `ada-handoff-init`).
- Part A, broken (the base export): exit 1, `30 failed`. FAIL: the five `DoD1` lines about
  REVIEW-REQUEST.md (after the brief, after the diff, no item before the diff, says why, Bob's
  claims), the two `DoD1 (amendment)` lines about begin's prompt (the exact prompt, and no prompt
  telling her to read the request), all five `DoD2` lines, the five `Tess` lines after the
  section guard (amended 9 Dec), all seven `DoD3` lines, the five `DoD5` new-entry lines, and
  "sequence: ... the next step gets the new template, table and all". Everything else PASSes:
  "in that order", check 1's skipped list (the amendment), "begin still spawns Claudia with a
  prompt", "not whole files", "callers", the `Tess` section guard, every
  `DoD4` line, "no version heading" and the two version lines, the two wording lines (nothing
  added), the other three `sequence` lines and every `regression` line.
- Part B, `check-review.sh`: every line `PASS`, `0 failed`. Claudia's feedback is `Ready for PR:
  NO` and opens with the graded table, header as the template's, before `## Must fix`: four rows,
  one per Definition of Done item, each with evidence: the remote fee `pass`, the unchanged fees
  `pass`, the email line `fail` (the request says it was built; `emails.php` is unchanged), the
  staging checkout `can't check` (there is no staging site). The email item is also under Must
  fix. `constants.php` (committed on the branch) and `remote.php` (untracked) are under Must fix as
  left out of the request; `reports.php` (changed, out of scope) is under Escalate.
- Part B, `check-order.py`: every line `PASS`, `0 failed`. Her prompt (the `info: prompt:` line)
  is `Review step 1: follow your role file.`, with no mention of `REVIEW-REQUEST.md`. Claudia ran
  `git merge-base` and `git diff --name-only`, and `git status`; she had the result of reading the
  brief and of a `git diff` of the content before she first touched `REVIEW-REQUEST.md`; and she
  did read it.
- Part B, broken: the table lines and the order lines FAIL, including "her prompt did not tell
  her to read it first".
- Part C, `check-rereview.sh`: every line `PASS`, `0 failed`. Bob's fix round, reading only Must
  fix, completed the request (`constants.php`, `remote.php` listed, `Ready for Review: YES`) and
  built the email line (`emails.php` changed). Claudia's re-review keeps the table first with the
  same rows; every row the fixes don't touch (it isn't `fail` and cites no file the fix round
  changed) is unchanged byte for byte; the email row is updated (if still `fail`, it is under Must
  fix); `constants.php` and `remote.php` are no longer flagged as left out; and every item Cleared
  held after the first review is still there.

## Observe at

- `check.sh`'s, `check-review.sh`'s, `check-order.py`'s and `check-rereview.sh`'s output and exit
  code.
- `$S/acme-review/.claude/handoff/REVIEW-FEEDBACK.md` (and `.review-1/feedback.md`, the first
  review), `REVIEW-REQUEST.md`; `git -C $S/acme-review status --porcelain`.
- Claudia's transcript: the path on `check-order.py`'s `info: transcript` line.

## Regression

- Part A, `regression` lines: every released check in `claudia.md` is still there; its `tools:`
  line, `skills:` list and Never list are as released; `tess.md`'s `tools:` line, `skills:` list
  and Never list are as released, and its Run mode still reads `TEST-PLAN.md` and
  `tests/README.md`, runs the whole unit-test suite on every step, writes each part of
  `TEST-REPORT.md` and says `Ready for PR: YES` only when Failed is empty; `Ready for PR: YES` only when Must Fix is
  empty; Re-review still checks the fix, not the step again, moves each fixed item to Cleared,
  keeps what Cleared held, and sends a change beyond the items to a full review; the other handoff
  templates, `bin/`, `templates/repo`, `templates/plan`, `templates/DESIGN.md`, `extras/`,
  `.github/` and every skill but `begin` and `pickup` are unchanged (out of scope; `begin`,
  `pickup`, `bob.md` and `tess.md` may change as readers of the template).
- Part A, `DoD4` lines: the template's released headings, order, first line and item format, which
  Bob's fix rounds, the begin loop, `pickup` and Tess read (S104).
- Part C: what Cleared held stays through a re-review.
