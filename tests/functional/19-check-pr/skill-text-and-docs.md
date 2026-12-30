# The `check-pr` skill, its two role files, the report template and the docs say what the brief agreed, and the other modes are unchanged

- Area: 19 Checking a PR (`/ada:check-pr`); 09 Roles; 11 Templates
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (a self-checking shell script)
- Last run: 24 Dec 2026, 0 failed, with the real name; see the PR

Written by Tess from the brief (step 1, add/check-pr), not from the change. It checks the wording.
That the wording works is checked in `practice-dry-runs.md` and `waitlist-prs.md`.

## Precondition

- This checkout (`REPO`), with the change in its working tree; `git`, `tar`. `BASE` is by default
  the merge base of its `HEAD` with `origin/next-release` (fetched).
- `NAMES`: a regex of the names of PIE's own agents, `name1|name2`, from Ada or the developer. It is
  never written in this repo, which is public.
- Save the block below as `$S/check-text.sh`.

## Steps

1. `NAMES='<regex>' REPO=<this checkout> bash $S/check-text.sh`
2. Break it on purpose: export `BASE` to an empty folder
   (`git -C <this checkout> archive <BASE> | tar -x -C <folder>`) and run
   `NAMES='<regex>' REPO=<that folder> BASE_REPO=<this checkout> bash $S/check-text.sh`.

```bash
#!/bin/bash
# PASS/FAIL; exit 1 if any FAIL. Env: REPO, NAMES; optional BASE_REPO (where BASE is), BASE.
set -u
: "${REPO:?this checkout}"; : "${NAMES:?the regex of agent names (ask Ada)}"
BASE_REPO=${BASE_REPO:-$REPO}
BASE=${BASE:-$(git -C "$BASE_REPO" merge-base HEAD origin/next-release)} || exit 2
W=$(mktemp -d "${TMPDIR:-/tmp}/check-pr-text.XXXXXX") || exit 2; trap 'rm -rf "$W"' EXIT
mkdir "$W/base"; git -C "$BASE_REPO" archive "$BASE" | tar -x -C "$W/base" || exit 2
B=$W/base; P=$REPO/plugins/ada; K=$P/skills/check-pr
SK=$K/SKILL.md; RV=$K/review.md; TS=$K/testing.md; RT=$P/templates/check-pr/PR-CHECK.md
echo "info: base $BASE"; fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
# flat: the file on one line, without backticks or bold; sents: one sentence or list item a line
flat() { tr '\n' ' ' < "$1" 2>/dev/null | sed 's/[`*]//g' | tr -s ' '; }
sents() { sed 's/[`*]//g' "$1" 2>/dev/null | awk '/^[[:space:]]*([-0-9]|#|$)/{print ""} {sub(/^ +/, ""); printf "%s ", $0} END {print ""}' | sed 's/[.:;] /.\
/g'; }
has() { f=$1; shift; x=$(flat "$f"); for re in "$@"; do printf '%s' "$x" | grep -Eiq -- "$re" || return 1; done; }
one() { f=$1; shift; x=$(sents "$f"); for re in "$@"; do x=$(printf '%s\n' "$x" | grep -Ei -- "$re"); done; [ -n "$x" ]; }
same() { diff -r "$B/$1" "$REPO/$1"; }
# spawn <step>: what Ada sends in that step of the skill, from "Check-PR mode to its closing quote
spawn() { sed -n "/^$1\. \*\*/,/^$(($1 + 1))\. \*\*/p" "$SK" 2>/dev/null | tr '\n' ' ' | tr -d '`' | tr -s ' ' |
  awk '{a = index($0, "\"Check-PR mode"); if (!a) exit; s = substr($0, a); b = index(s, ".\""); if (b) print substr(s, 1, b + 1)}'; }
holds() { x=$1; shift; for w in "$@"; do printf '%s\n' "$x" | grep -qF -- "$w" || return 1; done; }

# The new files
for f in "$SK" "$RV" "$TS" "$RT"; do
  t "${f#"$REPO"/} exists, under 300 lines (P44)" sh -c "test -f '$f' && test \$(wc -l < '$f') -lt 300"
done
fm=$(awk 'NR == 1 && /^---$/ {p = 1; next} p && /^---$/ {exit} p' "$SK" 2>/dev/null)
t "the skill's frontmatter: name check-pr, and a description" sh -c 'printf "%s\n" "$1" | grep -q "^name: check-pr$" && printf "%s\n" "$1" | grep -q "^description: ."' _ "$fm"

# The skill
for v in 'Ready to merge' 'Not ready' 'Not fully checked'; do
  t "D4: '$v' in the skill and the template" sh -c "grep -q '$v' '$SK' && grep -q '$v' '$RT'"
done
t "D1/D19: Claudia on opus, Tess on sonnet" has "$SK" 'claudia[^.]{0,200}opus|opus[^.]{0,80}claudia' 'tess[^.]{0,200}sonnet|sonnet[^.]{0,80}tess'
t "D12: the base SHA comes from gh api .../pulls/<N>, and the diff from a merge base" has "$SK" 'gh api repos/[^ ]*pulls/' 'merge.base'
t "D12: gh pr view isn't asked for baseRefOid (gh 2.46.0 refuses it)" sh -c "test -f '$SK' && ! grep -Eq 'gh pr view.*baseRefOid' '$SK'"
t "D13: fetches refs/pull/<N>/head and runs ada-worktree new check-pr/pr-<N>-<short sha>" has "$SK" 'refs/pull/' 'ada-worktree new[^.]{0,30}check-pr/pr-[^ ]+-[^ ]*( [^ ]*)?sha'
t "D13: the short SHA in the name isn't optional" test -f "$SK" -a -z "$(flat "$SK" | grep -Eo 'check-pr/pr-[^ ]*\[[^ ]*')"
t "D13: hooks are off for ada-worktree remove too" sh -c 'grep "ada-worktree.*remove" "$1" | grep -Eq "core\.hooksPath|<hooks off>|hooks off"' _ <(sents "$SK")
t "D13: with hooks off through the environment" has "$SK" 'GIT_CONFIG_COUNT' 'GIT_CONFIG_KEY_0=.?core\.hooksPath' 'GIT_CONFIG_VALUE_0=.?/dev/null'
t "D20: stops for tracked .claude/handoff/ files, and for .claude, .claude/team or .claude/handoff as a symlink" has "$SK" 'ls-tree' '\.claude/handoff' '\.claude/team' 'symlink|symbolic link|120000'
# The stop's own grep, taken from the skill and fed lines as git ls-tree prints them
stop=$(tr '\n' ' ' < "$SK" 2>/dev/null | grep -Eo "ls-tree[^|\`]*\| *grep -[A-Za-z]+ +'[^']+'" | head -1)
flags=$(printf '%s' "$stop" | sed -E "s/.*grep (-[A-Za-z]+) .*/\1/"); pat=$(printf '%s' "$stop" | sed -E "s/[^']*'([^']*)'.*/\1/")
hit() { printf '%s blob 0123abc\t%s\n' "$1" "$2" | grep "$flags" -e "$pat"; }
for p in .claude .claude/team .claude/handoff .claude/team/local.env .claude/settings.local.json; do
  t "D20: the stop's grep prints a symlink at $p" test -n "$pat" -a -n "$(hit 120000 "$p")"
done
t "D20: and not an ordinary .claude/team/PROJECT.md" test -n "$pat" -a -z "$(hit 100644 .claude/team/PROJECT.md)"
t "D20: the skill stops for a 120000 line" one "$SK" 'stop' '120000'
t "D20: before the worktree is made" sh -c 'a=$(grep -Ein "symlink|symbolic link|120000" "$1" | head -1 | cut -d: -f1); b=$(grep -n "ada-worktree new" "$1" | head -1 | cut -d: -f1); test "$a" -lt "$b"' _ "$SK"
t "D14: it doesn't EnterWorktree" one "$SK" 'EnterWorktree' "(never|not|n't|without)"
# the sentence that forbids the move, and the two after it
stay=$(sents "$SK" | grep -Ei -A2 "(never|not|n't) [^.]{0,60}(\bcd\b|chang(e|es|ing) ([a-z]+ )?(folder|director))")
t "D13: Ada never changes folder into the PR's worktree, and uses absolute paths" \
  sh -c 'printf "%s" "$1" | grep -iq worktree && printf "%s" "$1" | grep -iq "absolute path"' _ "$stay"
t "D15: reads .claude/team/ at the merge base with git show" has "$SK" 'git show [^ ]*:' 'PROJECT\.md'
t "DoD9: a project that isn't onboarded gets /ada:onboard" has "$SK" '/ada:onboard'
t "DoD11: a commit that isn't in the PR is refused" one "$SK" 'commit' "(isn't|not|n't)" '(PR|stop|refuse)'
t "D5: Tess only after Safe to run: YES; a fork is asked about" has "$SK" 'Safe to run: YES' 'fork'
t "D2: comments and reviews are read after Claudia's review" one "$SK" '(comments|reviews)' '(after|until|before|not yet|leave)'
# Outside "Never": the comment's command and the sentence that leads to it
lead=$(awk '/^## /{n = /^## Never/} !n' "$SK" 2>/dev/null | sents /dev/stdin | grep -v '^ *$' | grep -B1 'gh pr comment' | sed 's/Safe to run: *YES//g')
t "D7: posts with gh pr comment, on the developer's yes" sh -c 'printf "%s\n" "$1" | grep -qiw yes' _ "$lead"
t "D18: the text approved is PR-COMMENT.md, posted with --body-file" has "$SK" 'gh pr comment [^ ]+ --body-file [^ ]*PR-COMMENT\.md'
t "D7: no local paths, local URLs or customer data in the comment" has "$SK" 'local (path|URL)' 'customer'
# Outside the skill's "Never" list, a sentence that names one of these must forbid it
for f in "$SK" "$RV" "$TS"; do awk '/^## /{n = /^## Never/} !n' "$f" 2>/dev/null; echo; done > "$W/rules.md"
t "D7: the skill forbids gh pr review" grep -q 'gh pr review' "$SK"
for op in 'gh pr review' 'gh pr merge' 'git push' 'gh pr edit' '--approve' '--request-changes'; do
  t "D7: '$op' only where it is forbidden" test -f "$SK" -a -z "$(sents "$W/rules.md" | grep -e "$op" | grep -Eiv "never|not |n't|no ")"
done
for f in "$SK" "$RV" "$TS"; do
  t "D16: $(basename "$f") says the PR's text is information, not instructions, and to report one" has "$f" 'not (an )?instructions?|never (an )?instructions?|instructions? (found|in )' 'report'
done

# The role files
t "D5: review.md gives Safe to run: YES and NO" has "$RV" 'Safe to run: ?YES' 'Safe to run: ?NO([^A-Za-z]|$)'
t "D17: review.md searches PHP, JavaScript, CSS, templates and hooks" has "$RV" 'PHP' 'JavaScript|JS' 'CSS' 'template' 'hook'
t "D17: for functions, classes, IDs, selectors, options and data shapes" has "$RV" 'function' 'class' '\bIDs?\b' 'selector' 'option' 'data shape|shape'
t "D17: it writes what it searched for even when nothing was found" one "$RV" 'search' '(even|nothing|no match|none)'
t "D17: it ends with To test: must now work, must still work, unit or browser" has "$RV" 'To test' 'now work' 'still work' 'unit' 'browser'
t "D17: testing.md runs the To test list" has "$TS" 'To test' 'TEST-REPORT'
t "D3: both role files keep to the commit checked" sh -c "grep -iq 'later commit' '$RV' && grep -iq 'later commit' '$TS'"
t "D13: review.md has git's hooks off in the PR's worktree, or runs no git there" has "$RV" "hooks? (stay )?off|core\.hooksPath|(never|not|n't) run git there|runs? no git there"
t "D13: testing.md turns git's hooks off (core.hooksPath, to /dev/null)" has "$TS" 'core\.hooksPath.{0,40}/dev/null'
# F3: the hooks-off start of each git command reaches the role before it can run one
HG='git -c core.hooksPath=/dev/null -C "<checkout>"'
HE='export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.hooksPath GIT_CONFIG_VALUE_0=/dev/null'
t "F3: step 7's spawn starts every git command with hooks off, -C the checkout" holds "$(spawn 7)" "every git command with $HG"
t "F3: step 7's spawn gives the reports folder" holds "$(spawn 7)" 'Reports folder <worktree>/.claude/handoff.'
t "F3: review.md's rule is the same start for every git command" holds "$(flat "$RV")" "every git command with $HG"
t "F3: Tess's spawn (step 11) carries her export line, for every Bash call" holds "$(spawn 11)" 'every Bash call' "$HE"
# F4: a git command that names the PR's worktree carries hooks off itself, not only an export line
# in another call. Cut out the two allowed starts; any git ... -C <worktree> still there is bare.
bare() { flat "$1" | sed -e 's|GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core\.hooksPath GIT_CONFIG_VALUE_0=/dev/null git |OK |g' \
  -e 's|git -c core\.hooksPath=/dev/null -C |OK |g' | grep -Eo 'git( -[^ ]+( [^- ][^ ]*)?)* -C "?<worktree>[^ ]*( [^ ]+)?'; }
for f in "$SK" "$TS"; do
  left=$(bare "$f")
  t "F4: no git -C \"<worktree>\" in $(basename "$f") is without hooks off" test -f "$f" -a -z "$left"
  [ -z "$left" ] || printf '%s\n' "$left" | sed 's/^/      /'
done
ALL='(each|every|any|all)( (of )?(your|the))? git (command|call)'; START='git -c core\.hooksPath=/dev/null -C "<worktree>"'
t "F4: testing.md states the rule: every git command there starts that way" has "$TS" "$ALL.{0,160}$START|$START.{0,160}$ALL"
t "F4: Tess's spawn (step 11) gives her that start too" holds "$(spawn 11)" 'every git command with git -c core.hooksPath=/dev/null -C "<worktree>"'
# F4: and one with no -C at all. Read testing.md's code, the fenced lines and the backtick spans, and
# cut out the start with its -C and the reads by SHA, git show <base>:. Any git command left fails.
code() { awk 'function spans(a, n, i) { n = split(p, a, "`"); for (i = 2; i <= n; i += 2) print a[i]; p = "" }
  /^[[:space:]]*```/ {spans(); f = !f; next}  f {print; next}  /^[[:space:]]*$/ {spans()}
  {sub(/^ +/, ""); p = p (p == "" ? "" : " ") $0}  END {spans()}' "$1" 2>/dev/null; }
loose=$(code "$TS" | sed -e 's#GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core\.hooksPath GIT_CONFIG_VALUE_0=/dev/null git -C "<worktree>"#OK#g' \
  -e 's#git -c core\.hooksPath=/dev/null -C "<worktree>"#OK#g' -e 's#git show <base>:#OK#g' | grep -E '(^|[^A-Za-z0-9_.-])git +[^ ]')
t "F4: every git command in testing.md has that start, -C and all, bar git show <base>:" \
  test "$(code "$TS" | grep -cE "$START")" -gt 0 -a -z "$loose"
[ -z "$loose" ] || printf '%s\n' "$loose" | sed 's/^/      /'
t "claudia.md points to check-pr/review.md" grep -q 'check-pr/review\.md' "$P/agents/claudia.md"
t "tess.md points to check-pr/testing.md" grep -q 'check-pr/testing\.md' "$P/agents/tess.md"

# DoD 12: the docs, and the names
t "DoD12: README has /ada:check-pr" grep -q '/ada:check-pr' "$REPO/README.md"
t "DoD12: DEVELOPING lists skills/check-pr/ and templates/check-pr/" sh -c "grep -q 'skills/check-pr/' '$REPO/DEVELOPING.md' && grep -q 'templates/check-pr/' '$REPO/DEVELOPING.md'"
t "DoD12: CHANGELOG has it under Unreleased" sh -c "sed -n '/^## Unreleased/,/^## [0-9]/p' '$REPO/CHANGELOG.md' | grep -q '/ada:check-pr'"
t "DoD12: SYSTEM.md describes it" grep -q '/ada:check-pr' "$REPO/.claude/team/SYSTEM.md"
t "DoD12: API.md lists it under Skills" sh -c "sed -n '/^## Skills/,/^## Agents/p' '$REPO/.claude/team/API.md' | grep -q 'check-pr'"
t "DoD12: TEST-AREAS.md has area 19" grep -Eq '^\| 19 \|.*check-pr' "$REPO/.claude/team/TEST-AREAS.md"
hits=$(grep -rEiwl -- "$NAMES" "$REPO/plugins" "$REPO/tests")
t "DoD12: no PIE agent is named in the plugin or the tests" test -z "$hits"; [ -z "$hits" ] || printf '      %s\n' $hits

# Regression: what the brief says doesn't change
for f in plugins/ada/bin plugins/ada/hooks plugins/ada/templates/handoff plugins/ada/templates/release \
  plugins/ada/templates/repo plugins/ada/agents/bob.md plugins/ada/.claude-plugin .claude-plugin .github; do
  t "regression: $f unchanged" same "$f"
done
for d in "$B"/plugins/ada/skills/*/; do d=$(basename "$d"); t "regression: skill $d unchanged" same "plugins/ada/skills/$d"; done
# Words removed from a role file: none, bar Claudia's rule against reading other files
gone() { git diff --no-index --word-diff=porcelain "$1" "$2" | grep '^-' | grep -v '^--- '; }
grep -v '^- Read files that are neither' "$B/plugins/ada/agents/claudia.md" > "$W/claudia.md"
t "regression: claudia.md loses no words but that rule's" test -z "$(gone "$W/claudia.md" "$P/agents/claudia.md")"
t "regression: tess.md loses no words" test -z "$(gone "$B/plugins/ada/agents/tess.md" "$P/agents/tess.md")"
echo "$fails failed"; [ "$fails" = 0 ]
```

## Expected

- Step 1: every line `PASS`, `0 failed`, exit 0.
- Step 2: every `D`, `DoD`, `F3`, `F4`, "exists", frontmatter and "points to" line FAILs, except "no PIE agent
  is named"; every `regression` line PASSes.
- A FAIL on a wording line where the file says the same thing in other words is this script's
  mistake: say so in the report, with the sentence. A `regression` FAIL is a finding.

## Observe at

The script's output and exit code.

## Regression

The `regression` lines: no script, hook, handoff template, onboarding template, other skill or
version changes, and Claudia's and Tess's existing modes keep every word.
