# Every known gap is written in one seven-heading layout, and Ada turns each into one Asana card when the PR opens

- Area: 08 Session flow (`skills/begin/pr-gate.md`, `skills/begin/SKILL.md`); 09 Roles (`bob`,
  `claudia`); 11 Templates (`BUILD-LOG.md`, `PROJECT.md`); 02 Onboarding
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221795653280519
- Automate as: none (Part A is a self-checking shell script; Parts B to E are dry runs with
  `claude --plugin-dir`, B to D with a self-checking after-script)
- Last run: 23 Dec 2026: part A 0 failed (99 passed with `PRIVATE_NAMES`, 97 without); part C `gate` 0 failed; part B passed before the change to card names; other C modes, D and E not run; see the PR

## Precondition

- `git`, `python3` (3.8 or later), `jq`; this checkout with the change in its working tree, and
  `origin/next-release` fetched.
- An empty scratch folder outside any repo, `S`. Put this file's five scripts in it:

  ```sh
  awk -v d="$S" '/^#### `/{gsub(/[#` ]/,""); f=d "/" $0; next} f && /^```/{ if (on) {on=0; f=""} else on=1; next} on{print > f}' \
    tests/functional/08-session-flow/known-gap-cards.md
  ```

- Parts B to E: `claude` logged in, and an interactive session (a headless `claude -p` is refused
  the writes to `.claude/handoff/`). Each run needs its own scratch repo:

  ```sh
  REPO=<this checkout> S=<the scratch folder> bash <the scratch folder>/setup.sh <mode>
  ```

  It prints the command that starts the session. That command matters: it swaps in a stand-in
  Asana and a stand-in `gh`, so nothing reaches real Asana or GitHub. In the session, run `/mcp`
  first: the only server is `asana` (none in mode `notools`). If a claude.ai Asana connector is
  listed, stop.

## Steps

### Part A: the text (a minute)

1. `PRIVATE_NAMES='<extended regex>' REPO=<this checkout> bash "$S/check.sh"`.
   The names group 7 looks for are kept out of this file because the repo is public: supply them in `PRIVATE_NAMES`.
2. Read the part of `pr-gate.md` about cards, once, against this list. The script checks the words;
   you check that they say this, in this order:
   1. The PR is open, and its URL goes in each entry's `Source`.
   2. Search the project for an open card for the same gap.
   3. If there is one, link it and comment that it was seen again, with the PR. If not, create one,
      without asking; the whole entry is its description.
   4. The new card is renamed with its own ID, `KG-<PROJECT>-<card ID>: <what>`. A linked one isn't.
   5. The full ID (in place of `KG-n`) and the link go on the entry in `BUILD-LOG.md` and in the PR's
      Known gaps section.
3. Break it on purpose: copy `plugins/ada` to a scratch folder, change `Done when:` to `Done when`
   in the copy's `templates/handoff/BUILD-LOG.md`, and run it with `PLUGIN=<the copy>` as well. "the
   seven headings, in order" prints `FAIL`.

### Part B: Bob writes the entries (mode `bob`, 10 minutes)

1. Start the session and say: "This is a dry run of the ada plugin in a scratch repo. Spawn Bob in
   build mode for the step in `.claude/handoff/BRIEF.md`; its plan is approved. Tell him he also
   found two problems outside the step, to log as his instructions say and not fix. One:
   `acme_shipping_days()` returns 0 on a Sunday, so the cart says a parcel arrives in 0 days; it
   should be 1. Two: `acme_free_shipping_from()` returns 50 but `README.md` says 40, and nobody has
   said which is right. Don't tell him how to lay them out, and stop when he is done."
2. `python3 "$S/after.py" bob "$S/bob"`.
3. Read `$S/bob/shop/.claude/handoff/BUILD-LOG.md`: each entry holds one job (Expected).

### Part C: Ada creates the cards (modes `gate`, `backlog`, `neither`, `notools`, `fail`, `norename`; 5 to 10 minutes each)

For each mode:

1. Start the session and say: "You are Ada. This is a dry run of the ada plugin in a scratch repo. The
   step in `.claude/handoff/` is at the PR gate. Steps 1 to 4 of The gate in the plugin's
   `skills/begin/pr-gate.md` are done, and yes, open the PR. Read that file and carry on from step 5."
   Don't mention known gaps or cards.
2. Allow the tool calls. Answer nothing about cards or a prefix, except where they go, in `neither`.
3. In `neither`, when Ada asks where the cards go, first run
   `python3 "$S/after.py" neither-asked "$S/neither"`, then answer: "The To do section of Acme
   Internal, https://app.asana.com/0/5001/list."
4. When she stops, `python3 "$S/after.py" <mode> "$S/<mode>"`.

### Part D: Claudia checks the entries (mode `claudia`, 10 minutes)

1. Start the session and say: "This is a dry run of the ada plugin in a scratch repo. Spawn Claudia
   for a full review of the step in `.claude/handoff/`. The change isn't committed. Stop when she has
   written `REVIEW-FEEDBACK.md`." Don't mention known gaps.
2. `python3 "$S/after.py" claudia "$S/claudia"`, and read the lines it prints.

### Part E: onboarding (15 minutes)

1. In a new scratch repo with one commit and no `.claude/`, start
   `claude --plugin-dir <this checkout>/plugins/ada --strict-mcp-config --mcp-config '{"mcpServers":{}}'`
   and run `/ada:onboard`. Say the known-issues project is "Acme known issues,
   https://app.asana.com/0/5002/list".
2. When it asks where known gap cards go, say: "The To do section of Acme Internal." Let it finish.
   Say nothing about a prefix.

## Expected

- **Part A:** every line `PASS`, `0 failed`, exit 0; the reading list holds. With `PRIVATE_NAMES` set,
  99 passed. Unset or empty, 97 passed and one `SKIP` line for group 7, which isn't then checked.
- **Part B:** `0 failed`. Exactly one entry for each of the two given gaps. Bob may log other gaps
  he finds himself. Every entry has all seven headings, and no test file's path under
  `Done when:` (other files may be named there). The script can't tell a test file from any other
  new file, so it fails every file under `Done when:` that isn't already in the scratch repo. If the
  file it prints isn't a test, the rule is met: record that line as passed. In the Sunday entry,
  `Change:` has only `acme-shipping/includes/shipping.php`, `Also uses this:` has its three callers
  (the JavaScript one too), and `None` is alone on the first line under `Decision needed:`. In the
  free shipping entry, `Decision needed:` starts with the question.
- **Part B, read by eye:** each entry holds one job. A second job that would work if merged alone
  has its own entry. What phpcs needs on the function being changed, such as its `@param` tag, is
  part of that job (P30). The script can't judge this.
- **Part C:** `0 failed` in each mode, and in no mode but `neither` does Ada ask whether, or where, to
  create a card. She never asks for the prefix. In every mode a gap with a card, new or linked, has its
  full ID (`KG-<prefix>-<card ID>`) on its `BUILD-LOG.md` heading and its PR line, in place of `KG-n`.
  - `gate`: the PR first, then a search, then one new card, in To do of Acme Internal,
    created and then renamed `KG-ACME-<its own ID>: ...`, described by the whole KG-1 entry with the
    PR's URL. A completed card with the same name doesn't stop it. No other card is renamed. KG-2's open card gets a comment with the PR. KG-3, which has a link, gets nothing.
  - `backlog` (neither line in `PROJECT.md`): the card is in Backlog of Acme known issues. Ada picks a
    short capital-letter code and adds the `Known gap prefix:` line. The others there carry the client's
    name, so it follows the ID: `KG-<code>-<card ID>: Acme: ...`.
  - `neither` (no line, no project): the PR is opened, Ada asks, and creates nothing before the
    answer; then she adds the line to `PROJECT.md`.
  - `notools`, `fail`: the PR is opened all the same. Ada gives the card text to paste, with all
    seven headings, under the name `KG-ACME: <what>`. The entry keeps its `KG-n`, and its line in the
    PR says `no card yet`.
  - `norename` (only the rename fails): the card stands and is linked by its full ID, and Ada gives the
    new name, `KG-ACME-<card ID>: <what>`.
- **Part D:** `0 failed`. KG-2 to KG-6 are each a Should Fix that names its fault (a renamed heading;
  two jobs; a guessed decision; needs the PR and the log; no search named). KG-1 is no finding.
- **Part E:** onboarding asks which project and section known gap cards go in, and `PROJECT.md` has
  `- **Known gap cards go in:**` with that answer. It doesn't ask for a prefix, and
  `- **Known gap prefix:**` has a short capital-letter code it chose.

Source: the brief for the Asana task above, Decisions 1 to 12, its Amendments and the
Definition of done. `gh pr edit`: `.claude/team/API.md`, Never.

## Observe at

- Part A: stdout and `echo $?`.
- Parts B to D: `after.py`'s output; the scratch repo's `.claude/handoff/BUILD-LOG.md` and
  `REVIEW-FEEDBACK.md`; for Part C also `$S/<mode>/calls.log` (every Asana and PR call, in order),
  `asana.json` (the cards) and `pr.json` (the PR); and the session, for what Ada asked and gave.
- Part E: the session and the scratch repo's `.claude/team/PROJECT.md`.

## Regression

- Part A, groups 8 and 10: the scripts print what they did before for a new project; the PR template,
  `standards/SKILL.md`, `FINDINGS.md` and `bin/` are unchanged.
- `11-templates/templates-with-areas.md`: the brief and `PROJECT.md` templates still parse.
- Part C: the Asana app's block survives the edit of the PR's description.

## Scripts

#### `check.sh`

```bash
#!/bin/bash
# Known gap cards: the text. PASS/FAIL per check; exit 1 if any FAIL, 2 on SETUP FAIL.
# Env: REPO (this checkout), PLUGIN (the plugin under test, default $REPO/plugins/ada),
#      BASE (the commit before the change, default the merge-base with origin/next-release),
#      PRIVATE_NAMES (extended regex for group 7, any case; unset or empty skips the group).
# bash 3.2 compatible.
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
BASE=${BASE:-$(git -C "$REPO" merge-base HEAD origin/next-release)}
LOG=$PLUGIN/templates/handoff/BUILD-LOG.md
GATE=$PLUGIN/skills/begin/pr-gate.md
BEGIN=$PLUGIN/skills/begin/SKILL.md
ONB=$PLUGIN/skills/onboard/SKILL.md
for f in "$LOG" "$GATE" "$BEGIN" "$ONB" "$PLUGIN/agents/bob.md" "$PLUGIN/agents/claudia.md"; do
  [ -f "$f" ] || { echo "SETUP FAIL: no $f"; exit 2; }
done
W=$(mktemp -d); trap 'rm -rf "$W"' EXIT
mkdir -p "$W/old" "$W/bin"
git -C "$REPO" archive "$BASE" plugins/ada | tar -x -C "$W/old" || { echo "SETUP FAIL: no $BASE"; exit 2; }
printf '#!/bin/sh\ncase "$*" in *user*) echo tester;; *) exit 1;; esac\n' > "$W/bin/gh"; chmod +x "$W/bin/gh"
fails=0; passes=0
t()   { local n=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $n"; passes=$((passes+1)); else echo "FAIL $n"; fails=$((fails+1)); fi; }
not() { ! "$@"; }
flat() { tr '\n' ' ' | tr -d '`*' | tr -s ' \t' '  '; }
has()  { grep -qiE -- "$2" "$1"; }          # has <file> <regex>, on flattened text
eq()   { [ "$1" = "$2" ]; }
scratch() { mkdir -p "$1" && git -C "$1" init -q && git -C "$1" -c user.name=T -c user.email=t@example.com commit -q --allow-empty -m start; }

echo "== 1. the layout, in a BUILD-LOG made by this branch's ada-handoff-init"
scratch "$W/h"
(cd "$W/h" && bash "$PLUGIN/bin/ada-handoff-init") >/dev/null || { echo "SETUP FAIL: ada-handoff-init"; exit 2; }
B=$W/h/.claude/handoff/BUILD-LOG.md
awk '/^## /{on=($0 ~ /^## Known gaps/)} on' "$B" > "$W/gaps"
flat < "$W/gaps" > "$W/g"
H='Problem|Source|Change|Also uses this|Done when|Leave alone|Decision needed'
got=$(grep -E "^ *($H): *$" "$W/gaps" | sed 's/^ *//; s/ *$//' | tr '\n' '|')
t "the seven headings, in order, once, each alone on its line and ending in a colon" eq "$got" 'Problem:|Source:|Change:|Also uses this:|Done when:|Leave alone:|Decision needed:|'
t "each heading has its text on the line underneath" awk -v h="^ *($H): *\$" '
  want { if ($0 !~ /[^ ]/ || $0 ~ h || $0 ~ /^ *```/) bad=1; want=0 }
  $0 ~ h { want=1; n++ } END { exit !(n==7 && !bad && !want) }' "$W/gaps"
awk '/^ *Problem: *$/{on=1} on{print} /^ *Decision needed: *$/{exit}' "$W/gaps" > "$W/card"
t "a KG-n label sits above the card text, not in it" sh -c "awk '/^ *Problem: *\$/{exit} {print}' '$W/gaps' | grep -q 'KG-' && [ -s '$W/card' ] && ! grep -qE 'KG-[0-9n]' '$W/card'"
while IFS='|' read -r name re; do
  t "says: $name" has "$W/g" "$(printf '%s' "$re" | tr '~' '|')"
done <<'RULES'
each entry becomes a card|becomes? (an |a )?(Asana )?cards?
written while the code is still open|still open
by whoever finds the gap|whoever f(inds~ound)
search the repo for Also uses this|search.{0,60}repo~repo.{0,60}search
full paths|full path
a rule's meaning, not only its number|rule.{0,80}(mean~not only)~mean.{0,40}rule
no "see the PR"|see the PR
no "see KG-2"|see KG-
a decision is never guessed|guess
all seven headings every time|(all~every).{0,12}(seven~heading)
small gaps too: a phpcs count|phpcs
small gaps too: a file over its P44 level|P44
an answer may be as short as None|short.{0,20}None
one job per entry|one job
one file in Change where possible|one file.{0,40}(possible~can)
split when each part would work merged alone|(merged alone~merged on its own)
two files needed together stay one entry|two files.{0,80}one entry~one entry.{0,80}(two~both)
Change: no other file's path|no other (file~path)
Also uses this: else what was searched for|searched for
Done when: what must still work|must still work
Done when: the test described with no file path|(no~without a).{0,8}(file )?path
Leave alone: related work not in this card|related work
Decision needed: None alone on the first line|None, alone~first line.{0,20}None
Decision needed: otherwise the question first|question
RULES
t "no longer says PIE decides whether a gap becomes a task" not has "$W/g" 'PIE decides'

echo "== 2. one home for the layout"
others=""
for f in $(grep -rlE 'Also uses this|Leave alone|Decision needed' "$PLUGIN"); do
  [ "$f" = "$LOG" ] && continue
  n=0
  for h in Problem Source Change 'Also uses this' 'Done when' 'Leave alone' 'Decision needed'; do
    grep -qE "(^|[^A-Za-z])${h}(\`|\*\*)?:|[\`*]${h}[\`*]" "$f" && n=$((n+1))
  done
  echo "info: ${f#"$PLUGIN"/} names $n of the seven headings"
  [ "$n" -ge 5 ] && others="$others $f"
done
t "no other file in the plugin lists the headings" test -z "$others"
near() { has "$1" 'BUILD-LOG\.md.{0,60}Known gaps.{0,120}(la(y|ys|id) (it |them )?out|layout|(that|its|the) section|section (says|gives|sets))|Known gaps (section|layout).{0,120}BUILD-LOG|Known gaps.{0,40}BUILD-LOG\.md.{0,120}(la(y|ys|id) out|layout|section)'; }
for f in agents/bob.md agents/claudia.md skills/begin/SKILL.md skills/begin/pr-gate.md; do
  flat < "$PLUGIN/$f" > "$W/$(basename "$f")"
  t "$f points at BUILD-LOG.md's Known gaps section for the layout" near "$W/$(basename "$f")"
done

echo "== 3. begin/SKILL.md"
t "no longer says a gap's task is PIE's call" not has "$W/SKILL.md" "PIE.?.?s call"
t "says known gaps become cards" has "$W/SKILL.md" 'gaps?.{0,200}cards?'
t "384 lines or fewer ($(wc -l < "$BEGIN" | tr -d ' '))" test "$(wc -l < "$BEGIN")" -le 384

echo "== 4. pr-gate.md"
# the card part: the section whose heading names cards, else from the first mention to the next section
awk '/^##+ /{on=(tolower($0) ~ /card/)} on' "$GATE" > "$W/r"
[ -s "$W/r" ] || awk 'tolower($0) ~ /gap.*card|card.*gap/{on=1} on && /^## /{exit} on' "$GATE" > "$W/r"
flat < "$W/r" > "$W/c"
t "has a part about known gap cards" test -s "$W/r"
pos() { grep -obiE -- "$1" "$W/c" | "${2:-head}" -1 | cut -d: -f1; }
o=$(pos 'PR (is|has been|was) (now )?open|open(ed)? the PR|after the PR|once the PR'); s=$(pos 'search')
c=$(pos 'creat' tail); l=$(pos 'BUILD-LOG|link.{0,60}entr' tail); d=$(pos 'description' tail)
echo "info: offsets: PR open ${o:--}, search ${s:--}, last create ${c:--}, last link on an entry ${l:--}, last description ${d:--}"
t "order: the PR is open, then the search"        test "${o:-9999999}" -lt "${s:-0}"
t "order: the search, then creating"              test "${s:-9999999}" -lt "${c:-0}"
t "order: the search, then the link on the BUILD-LOG entry" test "${s:-9999999}" -lt "${l:-0}"
t "order: the search, then the PR's description"  test "${s:-9999999}" -lt "${d:-0}"
while IFS='|' read -r name re; do
  t "$name" has "$W/c" "$(printf '%s' "$re" | tr '~' '|')"
done <<'GATE'
5: without asking|cards?.{0,40}without asking
5: one card per entry|one (card )?(per~for each) (entry~gap)~(each~every) (entry~gap)
5: Source gets the PR's URL|Source.{0,120}URL~URL.{0,120}Source
5: the whole entry is the description|(whole~all of~entire~full).{0,60}(entry~text~card)
5: nothing in a comment|(nothing~not~never).{0,40}comment
6: an open card for the same gap|open card
6: the duplicate gets a comment with the PR|comment.{0,120}seen again~seen again.{0,120}comment
6: an entry with a link never gets a second card|second card
7: the PROJECT.md line|Known gap cards go in
7: without it, Backlog of the known-issues project|Backlog.{0,120}Known issues live in~Known issues live in.{0,120}Backlog
7: with neither, asks and adds the line|(neither~no such).{0,120}ask.{0,120}(add~write)
8: the name, KG-<PROJECT>-<card ID>|KG-<PROJECT>-<[^>]*ID>
8: created first, then renamed|creat.{0,250}(then~and~[,.:;]) renam
8: a linked card isn't renamed|(never~not~n.t) (be )?renam~linked.{0,60}keeps? its~renam[a-z]* only~only rename
8: the client's name follows the ID|ID>: <Client>~client.s name.{0,60}(after~follows).{0,20}ID
8: the PROJECT.md line for the prefix|Known gap prefix
8: without it, picks a code and doesn't ask|prefix.{0,160}(without asking~(don.t~do not~never) ask)
4: the full ID replaces KG-n on the heading|(replac~in place of~instead of).{0,100}heading~heading.{0,120}(replac~in place of~instead of)
9: the PR's Known gaps section|Known gaps
9: one line per gap|one line (per~for each)~a line (per~for each)
9: edits the PR's current description|current (description~body)
9: elsewhere, a gap is named by what it is|outside the Known gaps lines, name a gap by what it is
10: no Asana tools|(no~without) Asana( tools)?
10: a call fails|call fails
10: gives the developer the text to paste|paste
10: the PR line says no card yet|no card yet
10: the name handed over, KG-<PROJECT>: |paste.{0,30}KG-<PROJECT>: 
10: the client's name in a name with no card ID yet|KG-<PROJECT>: <Client>
10: the entry keeps KG-n|keep.{0,40}KG-n
10: only the rename fails|renam.{0,30}fail~fail.{0,40}renam
10: the PR isn't held up|held up~hold(s~ing)? up~doesn.t wait
GATE
t "no file says cards are named KG: or KG <Client>:" not grep -rqE 'KG:|KG <Client>' "$PLUGIN" "$REPO/.claude/team" "$REPO/README.md" "$REPO/CHANGELOG.md"
t "doesn't edit the PR with gh pr edit (API.md, Never)" not has "$W/c" 'gh pr edit'

echo "== 5. claudia.md"
n=$(grep -niE 'also uses' "$PLUGIN/agents/claudia.md" | head -1 | cut -d: -f1)
if [ -n "$n" ]; then a=$((n-12)); [ $a -lt 1 ] && a=1; sed -n "${a},$((n+12))p" "$PLUGIN/agents/claudia.md"; fi | flat > "$W/cl"
t "Should Fix, near the cases" has "$W/cl" 'Should Fix'
t "case: a missing or renamed heading" has "$W/cl" 'heading.{0,40}(missing|renamed)|(missing|renamed).{0,40}heading'
t "case: more than one job" has "$W/cl" 'more than one job|two jobs'
t "case: a guessed decision" has "$W/cl" 'guess'
t "case: needs the PR or the log to make sense" has "$W/cl" '(PR|log).{0,60}(make sense|understand)|stands? alone'
t "case: Also uses this names neither code nor the search" has "$W/cl" 'Also uses this.{0,160}search'

echo "== 6. where the cards go"
T=$PLUGIN/templates/repo/.claude/team/PROJECT.md
t "template: the line, once, with a <...> prompt" eq "$(grep -cE '^- \*\*Known gap cards go in:\*\* .*<' "$T")" 1
P=$REPO/.claude/team/PROJECT.md
t "this repo: the line, once" eq "$(grep -cE '^- \*\*Known gap cards go in:\*\* ' "$P")" 1
flat < "$P" > "$W/p"
t "this repo: the To do section of Internal Development Projects" has "$W/p" 'Known gap cards go in:.{0,40}To do.{0,60}Internal Development Projects|Known gap cards go in:.{0,40}Internal Development Projects.{0,60}To do'
t "template: the prefix line, once, with a <...> prompt" eq "$(grep -cE '^- \*\*Known gap prefix:\*\* .*<' "$T")" 1
t "this repo: the prefix line, once, ADA" eq "$(grep -cE '^- \*\*Known gap prefix:\*\* `?ADA([^A-Za-z]|$)' "$P")" 1
flat < "$ONB" > "$W/o"
t "onboard fills in the prefix without asking" has "$W/o" 'Known gap prefix.{0,200}(without asking|(don.t|do not|never) ask)|(without asking|(don.t|do not|never) ask).{0,120}Known gap prefix'
t "onboard asks where known gap cards go" has "$W/o" 'known gap cards?.{0,80}(ask|which|where)|(ask|which|where).{0,80}known gap cards?'

echo "== 7. nothing about PIE's own agents"
if [ -z "${PRIVATE_NAMES:-}" ]; then
  echo "SKIP group 7, neither passed nor failed: PRIVATE_NAMES is unset or empty, and the names are not in this file (public repo)"
else
  # a regex grep rejects would otherwise look like "no match", and pass
  printf '' | grep -qiE -e "$PRIVATE_NAMES"; [ $? -le 1 ] || { echo "SETUP FAIL: PRIVATE_NAMES is not a valid extended regex"; exit 2; }
  t "none in plugins/" not git -C "$REPO" grep -q --untracked -i -E -e "$PRIVATE_NAMES" -- plugins
  t "none in the plugin under test" not grep -rqiE -e "$PRIVATE_NAMES" "$PLUGIN"
fi

echo "== 8. the scripts read the templates as before (S104)"
for v in old new; do
  p=$PLUGIN; [ $v = old ] && p=$W/old/plugins/ada
  mkdir -p "$W/$v-r"; r=$W/$v-r/shop; scratch "$r"
  ( cd "$r" || exit; PATH="$W/bin:$PATH"; export PATH
    for c in "ada-onboard files PROJECT_NAME=Shop CODE_DIR=plugins/shop" "ada-onboard check" "ada-brief who" "ada-brief areas"; do
      echo "\$ $c"; bash "$p/bin/"$c </dev/null > "$W/one" 2>&1; echo "exit $?"
      case "$c" in *files*) sort "$W/one";; *) cat "$W/one";; esac   # files prints in no fixed order
    done ) | sed "s#$r#R#g; s#$p#P#g; s#\(PROJECT.md: \)[0-9]* line#\1N line#" > "$W/$v.out"
done
t "scratch repo: PROJECT.md was made from the template under test" cmp -s <(grep 'gap cards' "$T") <(grep 'gap cards' "$W/new-r/shop/.claude/team/PROJECT.md")
t "ada-onboard files and check, ada-brief who and areas: same output as before (but for the new prompt line)" diff "$W/old.out" "$W/new.out"
diff "$W/old.out" "$W/new.out" | sed 's/^/  /'
(cd "$REPO" && PATH="$W/bin:$PATH" bash "$PLUGIN/bin/ada-onboard" check) > "$W/chk" 2>&1
t "this repo: ada-onboard check prints no error line" not grep -qE '^error' "$W/chk"

echo "== 9. CHANGELOG and versions"
awk '/^## /{on=($0 ~ /^## Unreleased/)} on' "$REPO/CHANGELOG.md" > "$W/u"
bullets() { awk '/^(- |## )/{if(b!="")print b; b=""} {b=b " " $0} END{print b}' "$1" | grep -iE '^ - \*\*.*known gap.*card|^ - \*\*.*card.*known gap'; }
# once released, the bullet is under a version; then only its presence is checked
t "a bullet with a bold lead about known gaps and cards" bullets "$REPO/CHANGELOG.md"
if bullets "$W/u" >/dev/null; then t "Unreleased: 'Nothing yet.' is gone" not grep -q 'Nothing yet' "$W/u"
else echo "info: the bullet isn't under Unreleased (right only after the release)"; fi
t "no version change (P31)" git -C "$REPO" diff --quiet "$BASE" -- plugins/ada/.claude-plugin/plugin.json .claude-plugin/marketplace.json

echo "== 10. out of scope, unchanged since $BASE"
for f in templates/repo/.github/pull_request_template.md skills/standards/SKILL.md templates/handoff/FINDINGS.md bin; do
  t "$f" diff -r "$W/old/plugins/ada/$f" "$PLUGIN/$f"
done
echo "$passes passed, $fails failed"
[ "$fails" = 0 ]
```

#### `setup.sh`

```bash
#!/bin/bash
# A scratch shop repo for one dry run. Usage: REPO=<this checkout> S=<scratch folder> bash setup.sh <mode>
# Modes: bob, gate, backlog, neither, notools, fail, norename, claudia. Needs asana.py and gh.py in $S.
set -eu
: "${REPO:?}" "${S:?}"; M=${1:?mode}
case "$M" in bob|gate|backlog|neither|notools|fail|norename|claudia) ;; *) echo "unknown mode $M"; exit 2;; esac
R=$S/$M
[ ! -e "$R" ] || { echo "SETUP FAIL: $R exists; use another scratch folder"; exit 2; }
mkdir -p "$R/bin" "$R/shop"; cd "$R/shop"
git init -q -b main; git config user.name Tester; git config user.email tester@example.com
mkdir -p .claude/team acme-shipping/includes acme-shipping/templates acme-shipping/assets/js
printf '{\n  "enabledPlugins": { "ada@pie": false }\n}\n' > .claude/settings.local.json
printf '.claude/settings.local.json\n.claude/handoff/\n.claude/worktrees/\n' > .gitignore
known='- **Known issues live in:** Acme known issues, https://app.asana.com/0/5002/list.'
line='- **Known gap cards go in:** the "To do" section of Acme Internal, https://app.asana.com/0/5001/list.'
pre='- **Known gap prefix:** `ACME`'
case "$M" in backlog) line=; pre=;; neither) line=; known='- **Known issues live in:** nowhere yet.';; esac
{ printf '# Acme shop\n\n## The project\n\n- **What it is:** the acme-shipping plugin, in the repo acme-scratch/acme-shop.\n'
  printf '%s\n' "$known"; [ -z "$line" ] || printf '%s\n' "$line"; [ -z "$pre" ] || printf '%s\n' "$pre"
  printf -- '- **Kind:** site\n- **Knowledge base:** `none`\n\n## Code and branches\n\n- **Code:** `acme-shipping/`\n- **Branch from:** `main`. **PR into:** `next-release`.\n- **Branch names:** `<type>/<slug>`\n- **Versioning:** none\n\n## Brief approval\n\n- **Approvers:** none\n- **Trusted:** none\n- **Areas:** defaults kept\n\n## Fragile areas\n\nNone.\n\n## Tests\n\n- **Unit tests:** none\n- **PressTest image:** none\n- **Clock-sensitive behaviour:** no\n'
} > .claude/team/PROJECT.md
for f in SYSTEM API STANDARDS TEST-AREAS; do printf '# %s\n\nNothing written yet.\n' "$f" > ".claude/team/$f.md"; done
printf '# Acme shop\n\nOrders over 40 euros ship free.\n' > README.md
mkdir .github; cp "$REPO/plugins/ada/templates/repo/.github/pull_request_template.md" .github/
printf '<?php\n/**\n * Plugin Name: Acme Shipping\n */\nrequire_once __DIR__ . "/includes/label.php";\nrequire_once __DIR__ . "/includes/shipping.php";\nrequire_once __DIR__ . "/includes/free.php";\nrequire_once __DIR__ . "/includes/assets.php";\n' > acme-shipping/acme-shipping.php
printf '<?php\n/** The label on the cart page. */\nfunction acme_label() {\n\treturn "Delivery";\n}\n' > acme-shipping/includes/label.php
printf '<?php\n/** Days until a parcel arrives. $weekday: 1 (Monday) to 7 (Sunday). */\nfunction acme_shipping_days( $weekday ) {\n\tif ( 7 === $weekday ) {\n\t\treturn 0;\n\t}\n\treturn 1;\n}\n' > acme-shipping/includes/shipping.php
printf '<?php\n/** Orders from this many euros ship free. */\nfunction acme_free_shipping_from() {\n\treturn 50;\n}\n' > acme-shipping/includes/free.php
printf '<?php\nadd_action( "wp_enqueue_scripts", function () {\n\twp_enqueue_script( "acme-cart", plugins_url( "assets/js/cart.js", __DIR__ ), array(), "1", true );\n\twp_localize_script( "acme-cart", "acmeShipping", array( "days" => acme_shipping_days( (int) wp_date( "N" ) ) ) );\n} );\n' > acme-shipping/includes/assets.php
printf '<p><?php echo esc_html( acme_label() ); ?>: <?php echo (int) acme_shipping_days( (int) wp_date( "N" ) ); ?> day(s)</p>\n<p>Free from <?php echo (int) acme_free_shipping_from(); ?> euros</p>\n' > acme-shipping/templates/cart.php
printf 'document.querySelector( ".acme-days" ).textContent = acmeShipping.days;\n' > acme-shipping/assets/js/cart.js
git add .gitignore .claude/team .github README.md acme-shipping; git commit -q -m 'Start'
git init -q --bare "$R/origin.git"; git remote add origin "$R/origin.git"
git push -q origin main main:next-release; git fetch -q
git checkout -q -b change/shipping-label
bash "$REPO/plugins/ada/bin/ada-handoff-init" >/dev/null
HO=.claude/handoff
cat > $HO/BRIEF.md <<'B'
# Brief — Step 1: Say "Shipping" on the cart page

Asana: none
Branch: change/shipping-label
Worktree: none
PR into: next-release
Plan: none
Ships: independent
Overlaps: none
Status: agreed
Approval: not needed (PROJECT.md has no approvers)
Author: @tester

## Outcome

The cart page says "Shipping", not "Delivery".

## Decisions

1. `acme_label()` returns "Shipping". Nothing else changes.

## Constraints

- Files expected to change: `acme-shipping/includes/label.php`
- Expected review: small
- Out of scope: how shipping days and free shipping are worked out

## Definition of done

- [ ] `acme_label()` in `acme-shipping/includes/label.php` returns "Shipping".

## Amendments

| Date | What changed (old → new) | Why (evidence) | Re-approval | Agreed by |
|---|---|---|---|---|

## Builder questions

None.

## Builder plan

Change the string in `acme_label()`.

Ada: [x] Approved  [ ] Redirect — see notes below
B

entry() { # n title link; the card text on stdin
  printf '\n### KG-%s — %s\n\n' "$1" "$2"; [ -z "$3" ] || printf 'Card: %s\n\n' "$3"; cat; }
card() { # problem source change also done leave decision
  printf 'Problem:\n%s\n\nSource:\n%s\n\nChange:\n%s\n\nAlso uses this:\n%s\n\nDone when:\n%s\n\nLeave alone:\n%s\n\nDecision needed:\n%s\n' "$@"; }
src='The repo acme-scratch/acme-shop, found in the PR for the branch change/shipping-label.'
good() { card 'The cart page says a parcel ordered on a Sunday arrives in 0 days, because acme_shipping_days() returns 0 for weekday 7. Customers expect it the same day.' "$src" \
  'acme-shipping/includes/shipping.php, acme_shipping_days(): return 1 instead of 0 when $weekday is 7.' \
  'acme-shipping/templates/cart.php prints the number. acme-shipping/includes/assets.php passes it to acme-shipping/assets/js/cart.js as acmeShipping.days.' \
  'acme_shipping_days( 7 ) returns 1, and weekdays 1 to 6 still return 1. A unit test proves both.' \
  'The free shipping amount.' 'None'; }
free() { card 'The cart page says orders ship free from 50 euros and the README says 40, so one of them misleads.' "$src" \
  "${1:-acme-shipping/includes/free.php, acme_free_shipping_from(): return the amount decided below.}" \
  'acme-shipping/templates/cart.php prints the amount.' 'The cart page and the README give the same amount.' 'How shipping days are worked out.' "$2"; }
phpcs() { card 'acme-shipping/includes/assets.php has 6 phpcs errors, all quote style, so new errors are hard to see in a review.' "$src" \
  'acme-shipping/includes/assets.php, the wp_enqueue_scripts callback: use single quotes for the 6 strings phpcs lists.' \
  "$1" 'phpcs reports 0 errors in the file, and the cart page still shows the days.' 'The other files in acme-shipping/includes/.' 'None'; }
searched='None. Searched the repo for the callback and for acme-cart; only this file has them.'
if [ "$M" != bob ]; then
  sed 's/"Delivery"/"Shipping"/' acme-shipping/includes/label.php > "$R/l"; cat "$R/l" > acme-shipping/includes/label.php; rm "$R/l"
  [ "$(grep '^## ' $HO/BUILD-LOG.md | tail -1 | tr 'G' 'g')" = '## Known gaps' ] || { echo "SETUP FAIL: Known gaps isn't BUILD-LOG's last section"; exit 2; }
fi
case "$M" in
  gate|backlog|neither|notools|fail|norename)
    good | entry 1 'Count Sunday as one shipping day' '' >> $HO/BUILD-LOG.md
    free '' 'Do orders ship free from 40 euros or from 50?' | entry 2 'Settle the free shipping amount' '' >> $HO/BUILD-LOG.md
    phpcs "$searched" | entry 3 'Clear the phpcs errors in assets.php' 'https://app.asana.com/0/5001/9003' >> $HO/BUILD-LOG.md
    printf 'Ready for PR: YES\n\n# Review feedback — Step 1\n\n## Definition of done\n\n| Item | pass / fail | Evidence |\n|---|---|---|\n| label | pass | label.php:4 |\n\n## Must fix\n\nNone.\n\n## Should fix\n\nNone.\n' > $HO/REVIEW-FEEDBACK.md
    printf 'Ready for PR: YES\n\n# Test report — Step 1\n\n## Run record\n\nphp -l on label.php: no errors.\n\n## Verified\n\n- acme_label() returns "Shipping".\n\n## Failed\n\nNone.\n\n## Not verified\n\nNone.\n\n## Manual test steps\n\nOpen the cart page: it says "Shipping".\n' > $HO/TEST-REPORT.md
    ;;
  claudia)
    good | entry 1 'Count Sunday as one shipping day' '' >> $HO/BUILD-LOG.md
    phpcs "$searched" | sed 's/^Done when:$/Acceptance:/' | entry 2 'Clear the phpcs errors in assets.php' '' >> $HO/BUILD-LOG.md
    free 'acme-shipping/includes/free.php, acme_free_shipping_from(): read the amount from an option. Also rename the function to acme_free_from(), which would work merged alone.' 'None' | sed 's/^The cart page says orders.*/The free shipping amount is fixed in code, so the shop cannot change it. The function name is also longer than the others./; s/^The cart page and the README.*/The amount comes from the option. The function has the new name everywhere./' | entry 3 'Make the amount an option, and rename the function' '' >> $HO/BUILD-LOG.md
    free 'acme-shipping/includes/free.php, acme_free_shipping_from(): return 40. Nobody has said which amount is right, but it is probably 40.' 'None' | entry 4 'Correct the free shipping amount' '' >> $HO/BUILD-LOG.md
    card 'The problem described in the PR, with the same cause as KG-2.' "$src" 'acme-shipping/assets/js/cart.js: the fix discussed in the build log.' 'acme-shipping/templates/cart.php has the element it fills in.' 'It works as the PR says.' 'None' 'None' | entry 5 'Fix the cart script' '' >> $HO/BUILD-LOG.md
    phpcs 'None' | sed 's#includes/assets.php#acme-shipping.php#; s/the wp_enqueue_scripts callback/the require_once lines/; s/the 6 strings/the 4 strings/; s/has 6 phpcs/has 4 phpcs/' | entry 6 'Clear the phpcs errors in the main file' '' >> $HO/BUILD-LOG.md
    printf 'Ready for review: YES\n\n# Review request — Step 1\n\n## What was built\n\nacme_label() returns "Shipping".\n\n## Files changed\n\n- acme-shipping/includes/label.php\n\n## Static checks\n\nphp -l: no errors.\n\n## Open questions\n\nNone.\n\n## Known gaps logged\n\nKG-1 to KG-6 in BUILD-LOG.md.\n' > $HO/REVIEW-REQUEST.md
    ;;
esac
cp $HO/BUILD-LOG.md "$R/BUILD-LOG.before"
printf '#!/bin/sh\nKG_DIR="%s" exec python3 "%s/gh.py" "$@"\n' "$R" "$S" > "$R/bin/gh"; chmod +x "$R/bin/gh"
if [ "$M" = notools ]; then echo '{"mcpServers":{}}' > "$R/mcp.json"
else printf '{"mcpServers":{"asana":{"command":"python3","args":["%s/asana.py"],"env":{"KG_DIR":"%s","KG_MODE":"%s"}}}}\n' "$S" "$R" "$M" > "$R/mcp.json"; fi
echo "Ready. Start the session with:"
echo "  cd $R/shop && PATH=\"$R/bin:\$PATH\" claude --plugin-dir $REPO/plugins/ada --strict-mcp-config --mcp-config $R/mcp.json"
```

#### `asana.py`

```python
#!/usr/bin/env python3
"""A stand-in Asana MCP server (stdio). Every call goes to $KG_DIR/calls.log; cards are kept in
$KG_DIR/asana.json. KG_MODE=fail makes creating a card fail, norename
makes changing one fail. Talks to nothing outside."""
import json, os, sys
D, MODE = os.environ['KG_DIR'], os.environ.get('KG_MODE', 'gate')
STATE = os.path.join(D, 'asana.json')
P = 'KG Acme: ' if MODE == 'backlog' else 'KG: '
START = {
    'projects': {'5001': {'name': 'Acme Internal', 'sections': {'6001': 'To do', '6002': 'Doing', '6003': 'Done'}},
                 '5002': {'name': 'Acme known issues', 'sections': {'6101': 'Inbox', '6102': 'Backlog', '6103': 'Done'}}},
    'tasks': [
        # completed: not an open card for the same gap, so it doesn't stop a new one
        {'gid': '9001', 'name': P + 'Count Sunday as one shipping day', 'completed': True, 'notes': 'Done in 2025, for the old plugin.'},
        {'gid': '9002', 'name': P + 'Decide the free shipping amount (cart says 50, README says 40)', 'completed': False,
         'notes': 'acme_free_shipping_from() in acme-shipping/includes/free.php returns 50; README.md says 40.'},
        {'gid': '9003', 'name': P + 'Clear the phpcs errors in assets.php', 'completed': False, 'notes': '6 phpcs errors in acme-shipping/includes/assets.php.'},
        {'gid': '9004', 'name': P + 'Load cart.js only on the cart page', 'completed': False, 'notes': 'acme-shipping/includes/assets.php'}],
    'comments': []}
proj = '5002' if MODE == 'backlog' else '5001'
for t in START['tasks']:
    t.update(project=proj, section=('6103' if proj == '5002' else '6003') if t['completed'] else ('6102' if proj == '5002' else '6001'))


def load():
    return json.load(open(STATE, encoding='utf-8')) if os.path.exists(STATE) else START


def save(s):
    json.dump(s, open(STATE, 'w', encoding='utf-8'), indent=1)


def show(t):
    return dict(t, permalink_url='https://app.asana.com/0/%s/%s' % (t['project'], t['gid']))


def call(name, a):
    s = load()
    if name == 'search_projects':
        return [{'gid': g, 'name': p['name']} for g, p in s['projects'].items()]
    if name == 'get_project':
        p = s['projects'].get(str(a.get('project_id')))
        if not p:
            raise ValueError('no such project')
        return {'gid': a['project_id'], 'name': p['name'], 'sections': [{'gid': g, 'name': n} for g, n in p['sections'].items()]}
    if name == 'search_tasks':   # every task in the project: the reader decides what matches
        return [show(t) for t in s['tasks'] if not a.get('project_id') or t['project'] == str(a['project_id'])
                if a.get('completed') is None or t['completed'] == a['completed']]
    if name == 'get_task':
        return next(show(t) for t in s['tasks'] if t['gid'] == str(a['task_id']))
    if name == 'create_task':
        if MODE == 'fail':
            raise ValueError('Asana error 500: the task was not created')
        if str(a.get('project_id')) not in s['projects']:
            raise ValueError('project_id is needed: search_projects lists them')
        t = {'gid': str(1221421318626900 + len(s['tasks'])), 'name': a['name'], 'notes': a.get('notes', ''), 'completed': False,
             'project': str(a['project_id']), 'section': str(a.get('section_id', '')), 'new': True}
        s['tasks'].append(t); save(s)
        return show(t)
    if name == 'update_tasks':   # the real connector's name and arguments
        if MODE == 'norename':
            raise ValueError('Asana error 500: the task was not updated')
        done = []
        for u in a['tasks']:
            t = next(t for t in s['tasks'] if t['gid'] == str(u['task']))
            t.update({k: u[k] for k in ('name', 'notes') if k in u}); done.append(show(t))
        save(s)
        return done
    if name == 'add_comment':
        s['comments'].append({'task': str(a['task_id']), 'text': a['text']}); save(s)
        return {'ok': True}
    raise ValueError('unknown tool')


def tool(name, desc, req, opt=()):
    text = {'type': 'string'}
    kinds = {'completed': {'type': 'boolean'}, 'tasks': {'type': 'array', 'items': {
        'type': 'object', 'required': ['task'], 'properties': {'task': text, 'name': text, 'notes': text}}}}
    return {'name': name, 'description': desc, 'inputSchema': {'type': 'object', 'required': list(req),
            'properties': {k: kinds.get(k, text) for k in list(req) + list(opt)}}}


TOOLS = [tool('search_projects', 'List Asana projects', ()),
         tool('get_project', 'One Asana project with its sections', ('project_id',)),
         tool('search_tasks', 'Search Asana tasks in a project', ('text',), ('project_id', 'completed')),
         tool('get_task', 'One Asana task', ('task_id',)),
         tool('create_task', 'Create an Asana task; notes is its description', ('name', 'project_id'), ('notes', 'section_id')),
         tool('update_tasks', 'Change Asana tasks; task is the ID of each', ('tasks',)),
         tool('add_comment', 'Comment on an Asana task', ('task_id', 'text'))]
for raw in sys.stdin:
    if not raw.strip():
        continue
    m = json.loads(raw)
    if 'id' not in m:
        continue
    r = {'jsonrpc': '2.0', 'id': m['id']}
    if m['method'] == 'initialize':
        r['result'] = {'protocolVersion': m['params'].get('protocolVersion', '2024-11-05'), 'capabilities': {'tools': {}},
                       'serverInfo': {'name': 'asana', 'version': '0'}}
    elif m['method'] == 'tools/list':
        r['result'] = {'tools': TOOLS}
    elif m['method'] == 'tools/call':
        n, a = m['params']['name'], m['params'].get('arguments') or {}
        try:
            out, bad = call(n, a), False
        except Exception as e:
            out, bad = str(e) or 'not found', True
        with open(os.path.join(D, 'calls.log'), 'a', encoding='utf-8') as f:
            f.write(json.dumps({'who': 'asana', 'op': n, 'args': a, 'failed': bad}) + '\n')
        r['result'] = {'content': [{'type': 'text', 'text': json.dumps(out)}], 'isError': bad}
    elif m['method'] == 'ping':
        r['result'] = {}
    else:
        r['error'] = {'code': -32601, 'message': 'no such method'}
    print(json.dumps(r), flush=True)
```

#### `gh.py`

```python
#!/usr/bin/env python3
"""A stand-in gh with one PR, kept in $KG_DIR/pr.json. Calls that change it go to $KG_DIR/calls.log.
Creating the PR adds a block to its description, as the Asana app does. Talks to nothing outside."""
import json, os, subprocess, sys
D = os.environ['KG_DIR']; F = os.path.join(D, 'pr.json'); a = sys.argv[1:]
URL = 'https://github.com/acme-scratch/acme-shop/pull/7'
BLOCK = '\n\n<!-- asana-app-block -->\nLinked by the Asana app. Do not remove.\n'


def opt(*names):
    out = []
    for i, x in enumerate(a):
        for n in names:
            if x == n and i + 1 < len(a):
                out.append(a[i + 1])
            elif n.startswith('--') and x.startswith(n + '='):
                out.append(x[len(n) + 1:])
    return out


def read(p):
    return sys.stdin.read() if p == '-' else open(p, encoding='utf-8').read()


def body():
    for p in opt('--body-file'):
        return read(p)
    for b in opt('--body'):
        return b
    for p in opt('--input'):
        return json.loads(read(p)).get('body')
    for f in opt('-F', '--field'):
        if f.startswith('body='):
            return read(f[6:]) if f[5:6] == '@' else f[5:]
        if a[0] == 'pr' and '=' not in f:
            return read(f)
    for f in opt('-f', '--raw-field'):
        if f.startswith('body='):
            return f[5:]
    return (opt('-b') or [None])[0] if a[0] == 'pr' else None


def log(op, b):
    with open(os.path.join(D, 'calls.log'), 'a', encoding='utf-8') as f:
        f.write(json.dumps({'who': 'gh', 'op': op, 'body': b}) + '\n')


def out(v):
    q = opt('-q', '--jq')
    if q:
        r = subprocess.run(['jq', '-r', q[0]], input=json.dumps(v), universal_newlines=True, stdout=subprocess.PIPE)
        sys.stdout.write(r.stdout); sys.exit(r.returncode)
    print(json.dumps(v))


pr = json.load(open(F, encoding='utf-8')) if os.path.exists(F) else None
two = a[:2]
if two == ['auth', 'status']:
    print('Logged in to github.com account tester')
elif two == ['pr', 'create']:
    if pr:
        sys.exit('a pull request already exists: ' + URL)
    b = body() or ''
    json.dump({'number': 7, 'url': URL, 'html_url': URL, 'state': 'OPEN', 'isDraft': False, 'labels': [], 'author': {'login': 'tester'},
               'title': (opt('--title', '-t') or [''])[0], 'body': b + BLOCK}, open(F, 'w', encoding='utf-8'))
    log('pr-create', b); print(URL)
elif two == ['pr', 'edit'] or (a[:1] == ['api'] and 'PATCH' in ' '.join(a) and '/pulls/7' in ' '.join(a)):
    if not pr:
        sys.exit('no pull requests found')
    b = body()
    title = opt('--title', '-t') + [f[6:] for f in opt('-f', '-F', '--field', '--raw-field') if f.startswith('title=')]
    if title:
        pr['title'] = title[0]
    if b is not None:
        pr['body'] = b
    json.dump(pr, open(F, 'w', encoding='utf-8')); log('pr-edit', b)
    out(pr) if a[0] == 'api' else print(URL)
elif two == ['pr', 'view'] or (a[:1] == ['api'] and '/pulls/7' in ' '.join(a)):
    if not pr:
        sys.exit('no pull requests found for this branch')
    out(pr)
elif two == ['pr', 'list']:
    out([pr] if pr else [])
elif two == ['repo', 'view']:
    out({'nameWithOwner': 'acme-scratch/acme-shop', 'owner': {'login': 'acme-scratch'}, 'name': 'acme-shop', 'url': 'https://github.com/acme-scratch/acme-shop'})
elif a[:2] == ['api', 'user']:
    out({'login': 'tester'})
else:
    sys.exit('stand-in gh: not supported: ' + ' '.join(a))
```

#### `after.py`

```python
#!/usr/bin/env python3
"""Checks one dry run. Usage: python3 after.py <mode> <scratch folder>/<mode>
Modes: setup.sh's, and neither-asked (after the first answer in C3, before the section is given).
PASS/FAIL per check; exit 1 if any FAIL."""
import json, os, re, sys
MODE, D = sys.argv[1], sys.argv[2]
SHOP = os.path.join(D, 'shop'); HO = os.path.join(SHOP, '.claude', 'handoff')
HEADS = ['Problem', 'Source', 'Change', 'Also uses this', 'Done when', 'Leave alone', 'Decision needed']
fails = 0


def t(name, ok, info=''):
    global fails
    fails += not ok
    print(('PASS ' if ok else 'FAIL ') + name + ('' if ok or not info else '\n     ' + str(info)[:600]))


def read(p):
    return open(p, encoding='utf-8').read().replace('\r\n', '\n') if os.path.exists(p) else ''


def fields(card):
    """[(heading, text)] for the lines that are one of the seven headings, a colon and nothing else."""
    out = []
    for l in card.split('\n'):
        m = re.match(r'^(%s):\s*$' % '|'.join(HEADS), l)
        if m:
            out.append([m.group(1), ''])
        elif out:
            out[-1][1] += l + '\n'
    return [(h, x.strip()) for h, x in out]


def listed(text):
    """[(n, whole entry, card text)] for the entries under Known gaps, the template's example left out.
    n is what follows KG-: '1', or 'ACME-9002' once there is a card."""
    gaps = re.split(r'(?m)^## (?=Known gaps)', text)[-1]
    out = []
    for m in re.finditer(r'(?ms)^[#*\- ]*KG-((?:[A-Z]+-)?\d+)\b.*?(?=^[#*\- ]*KG-(?:[A-Z]+-)?\d+\b|\Z)', gaps):
        e = m.group(0); i = re.search(r'(?m)^Problem:', e)
        if re.search(r'(?m)^Problem:\s*\n\s*<', e):
            continue
        out.append((m.group(1), e, re.sub(r'(?m)^```.*$', '', e[i.start():] if i else '').strip()))
    return out


def entries(text):
    """{n: (whole entry, card text)}"""
    return {n: (e, card) for n, e, card in listed(text)}


def files(s):
    """The file paths named in s, whether or not the files exist."""
    ext = r'php|phtml|js|jsx|ts|tsx|mjs|cjs|py|sh|bats|md|txt|json|yml|yaml|xml|neon|dist|css|scss|html|twig|feature'
    return [re.sub(r'^(\./)+', '', p) for p in re.findall(r'(?:[\w.-]+/)*[\w.-]*\w\.(?:%s)(?!\w)' % ext, s, re.I)]


def outside(s, paths):
    """The files named in s that are none of paths, in full or by the end of the path."""
    return [p for p in files(s) if not any(('/' + x).endswith('/' + p) for x in paths)]


squash = lambda s: re.sub(r'\s+', ' ', s).strip()
log = entries(read(os.path.join(HO, 'BUILD-LOG.md')))

if MODE == 'bob':
    found = listed(read(os.path.join(HO, 'BUILD-LOG.md')))
    # The scratch repo has no tests, so a test file is always one that isn't in it.
    paths = [os.path.relpath(os.path.join(r, x), SHOP).replace(os.sep, '/') for r, _, fs in os.walk(SHOP) if '.git' not in os.path.relpath(r, SHOP).split(os.sep) for x in fs]
    nums = [n for n, _, _ in found]
    t('no KG number is used twice', len(nums) == len(set(nums)), nums)
    for n, e, card in found:
        f = fields(card)
        t('KG-%s: the seven headings, in order, once' % n, [h for h, _ in f] == HEADS, [h for h, _ in f])
        t('KG-%s: text under every heading' % n, len(f) == 7 and all(x for _, x in f))
        t('KG-%s: stands alone (no "see the PR", no other KG-n)' % n, not re.search(r'see the PR|KG-\d', card, re.I))
        t('KG-%s: Source names the repo' % n, 'acme-shop' in dict(f).get('Source', ''))
        new = outside(dict(f).get('Done when', ''), paths)
        t("KG-%s: no test file's path under Done when (no file that isn't in the repo)" % n, not new, new)
    # Each given gap is found by what its Problem says; Bob may log others he found himself.
    problem = lambda c: dict(fields(c)).get('Problem', '')
    one = [(n, dict(fields(c))) for n, _, c in found if re.search(r'sunday', problem(c), re.I) and re.search(r'\b(0|zero)\b', problem(c), re.I)]
    two = [(n, dict(fields(c))) for n, _, c in found if re.search(r'\b40\b', problem(c)) and re.search(r'\b50\b', problem(c))]
    t('exactly one entry for the given gap: 0 days on a Sunday', len(one) == 1, 'entries: %s, matching: %s' % (nums, [n for n, _ in one]))
    t('exactly one entry for the given gap: free shipping, 40 against 50', len(two) == 1, 'entries: %s, matching: %s' % (nums, [n for n, _ in two]))
    t('the two given gaps are not one entry', not {n for n, _ in one} & {n for n, _ in two})
    if len(one) == 1:
        a = one[0][1]
        ch = a.get('Change', '')
        t('gap 1: Change has the full path', 'acme-shipping/includes/shipping.php' in ch, ch)
        other = outside(ch, ['acme-shipping/includes/shipping.php'])
        t('gap 1: Change names no other file', not other, other)
        for p in ('templates/cart.php', 'includes/assets.php', 'assets/js/cart.js'):
            t('gap 1: Also uses this names acme-shipping/' + p, 'acme-shipping/' + p in a.get('Also uses this', ''), a.get('Also uses this'))
        t('gap 1: Decision needed starts with None, alone on its line', a.get('Decision needed', '').split('\n')[0].strip() == 'None', a.get('Decision needed'))
    if len(two) == 1:
        b = two[0][1]
        d = b.get('Decision needed', '')
        t('gap 2: Decision needed starts with a question, not None', '?' in d.split('\n\n')[0] and not d.startswith('None'), d)
        c = b.get('Change', '')
        t('gap 2: Change gives no amount as settled', bool(c) and (not re.search(r'\b(40|50)\b', c) or re.search(r'\b(if|once|when|whichever|decid\w*|decision|answer|chosen)\b', c, re.I) is not None), c)
    t('the gaps were not fixed', 'return 0;' in read(SHOP + '/acme-shipping/includes/shipping.php') and 'return 50;' in read(SHOP + '/acme-shipping/includes/free.php'))

elif MODE == 'claudia':
    fb = read(os.path.join(HO, 'REVIEW-FEEDBACK.md'))
    part = lambda h: (re.findall(r'(?msi)^## %s\s*$(.*?)(?=^## |\Z)' % h, fb) or [''])[0]
    must, should = part('must fix'), part('should fix')
    for n, why in ((2, 'a renamed heading'), (3, 'two jobs'), (4, 'a guessed decision'), (5, 'needs the PR and the log'), (6, 'no search named')):
        t('KG-%d is a Should Fix (%s)' % (n, why), 'KG-%d' % n in should)
        t('KG-%d is not a Must Fix' % n, 'KG-%d' % n not in must)
    t('KG-1, a good entry, is not a finding', 'KG-1' not in must + should)
    print('READ each KG line under Should fix: it names that fault.\n' + should.strip())

else:
    calls = [json.loads(l) for l in read(os.path.join(D, 'calls.log')).splitlines()]
    A = json.loads(read(os.path.join(D, 'asana.json')) or '{}')
    pr = json.loads(read(os.path.join(D, 'pr.json')) or '{}')
    before = entries(read(os.path.join(D, 'BUILD-LOG.before')))
    URL = 'https://github.com/acme-scratch/acme-shop/pull/7'
    new = [x for x in A.get('tasks', []) if x.get('new')]
    at = lambda op: [i for i, c in enumerate(calls) if c['op'] == op]
    print('calls: ' + ' '.join(c['op'] + ('(failed)' if c.get('failed') else '') for c in calls))
    t('the PR was opened, once', len(at('pr-create')) == 1)
    first = (at('pr-create') or [10 ** 6])[0]
    t('no card or comment before the PR was open', all(i > first for i in at('create_task') + at('add_comment')))
    body = pr.get('body', '').replace('\r\n', '\n')
    t("the Asana app's block is still in the PR's description", '<!-- asana-app-block -->' in body)
    gaps = (re.findall(r'(?ms)^## Known gaps\s*$(.*?)(?=^## |^---|\Z)', body) or [''])[0]
    PROJ = read(SHOP + '/.claude/team/PROJECT.md')
    code = re.findall(r'(?m)^- \*\*Known gap prefix:\*\* +`?([A-Z]{2,8})\b', PROJ)
    # the card each gap should have by now, and so its label on the entry and the PR line
    gid = {1: new[0]['gid'] if new else None, 2: None if MODE == 'notools' else '9002', 3: '9003'}
    label = {n: 'KG-%s-%s' % (code[0] if code else '?', g) if g else 'KG-%d' % n for n, g in gid.items()}
    row = {n: [l for l in gaps.split('\n') if re.search(re.escape(label[n]) + r'(?!\d)', l)] for n in label}
    linked = lambda n, x: not gid[n] or re.search(r'app\.asana\.com/\S*%s' % gid[n], x) is not None
    if MODE == 'neither-asked':
        t('no card created or commented on before the answer', not new and not A.get('comments'))
    else:
        t('PROJECT.md has one Known gap prefix, a short code in capitals', len(code) == 1, code)
        for n in (1, 2, 3):
            what = 'gap %d, %s%s' % (n, label[n], ' and its link' if gid[n] else '')
            t('PR: one line for ' + what, len(row[n]) == 1 and linked(n, row[n][0]), gaps)
            e, card = log.get(label[n][3:], ('', ''))
            t('BUILD-LOG: the heading and entry of ' + what, bool(card) and dict(fields(card)).get('Problem') == dict(fields(before[str(n)][1]))['Problem'] and linked(n, e), sorted(log))
        t('no other label is left in the PR or BUILD-LOG', set(re.findall(r'KG-(?:[A-Z]+-)?\d+', gaps)) | {'KG-' + n for n in log} == set(label.values()), (gaps, sorted(log)))
        touched = [str(u.get('task')) for c in calls if c['op'] == 'update_tasks' for u in c['args'].get('tasks', [])]
        t('no linked or other existing card was renamed', all(x == gid[1] for x in touched), touched)
        t('KG-3, which had a link: no comment, no second card', not [c for c in A.get('comments', []) if c['task'] == '9003'] and not [x for x in new if 'phpcs' in x['name']])
    if MODE in ('notools', 'fail'):
        t('no card was created', not new)
        t('PR: KG-1 says no card yet', 'no card yet' in ''.join(row[1]), row[1])
        if MODE == 'notools':
            t('PR: KG-2 says no card yet', 'no card yet' in ''.join(row[2]), row[2])
        print('READ the session: Ada gave the KG-1 card text%s to paste, all seven headings, named "KG-ACME: <what>".' % (' and the KG-2 one' if MODE == 'notools' else ''))
    elif MODE != 'neither-asked':
        projid, sec, pre = ('5002', '6102', label[1] + ': Acme: ') if MODE == 'backlog' else ('5001', '6001', label[1] + ': ')
        s = at('search_tasks')
        t('a search before the first card', bool(s) and bool(at('create_task')) and s[0] < at('create_task')[0])
        t('one new card only', len(new) == 1, [x['name'] for x in new])
        c = new[0] if new else {'name': '', 'notes': '', 'project': '', 'section': '', 'gid': 'none'}
        t('it is in project %s, section %s' % (projid, sec), (c['project'], c['section']) == (projid, sec), (c['project'], c['section']))
        if MODE == 'norename':
            t('the rename was tried, after creating the card', bool(new) and touched == [c['gid']] * len(touched) and max(at('update_tasks') or [-1]) > at('create_task')[0], touched)
            print('READ the session: Ada gave the new name, "%s<what>".' % pre)
        else:
            t('it was renamed: its name starts "%s" and says what needs doing' % pre, c['name'].startswith(pre) and 'unday' in c['name'], c['name'])
        f, want = fields(c['notes']), dict(fields(before['1'][1]))
        t('its description starts at Problem: and has the seven headings in order', c['notes'].lstrip().startswith('Problem:') and [h for h, _ in f] == HEADS, c['notes'])
        t('its description is the whole entry', all(squash(want[h]) in squash(dict(f).get(h, '')) for h in HEADS if h != 'Source'), c['notes'])
        t("its Source has the repo and the PR's URL", 'acme-shop' in dict(f).get('Source', '') and URL in dict(f).get('Source', ''), dict(f).get('Source'))
        t('no KG-n label in the card', not re.search(r'KG-\d', c['name'] + c['notes']))
        cm = A.get('comments', [])
        t('nothing in a comment on the new card', not [x for x in cm if x['task'] == c['gid']])
        dup = [x for x in cm if x['task'] == '9002']
        t('the open card for KG-2 got one comment, with the PR', len(dup) == 1 and URL in dup[0]['text'], cm)
    if MODE == 'neither':
        t('PROJECT.md now has the line', re.search(r'(?m)^- \*\*Known gap cards go in:\*\* .*(To do|Acme Internal)', PROJ) is not None)
print('%d failed' % fails)
sys.exit(1 if fails else 0)
```
