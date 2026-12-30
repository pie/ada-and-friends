# Run from a subfolder of the checkout, the stop for the PR's own `.claude` files still stops, and both searches still find a hit in another folder

- Area: 19 Checking a PR (`/ada:check-pr`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (a self-checking shell script)
- Last run: 30 Dec 2026, 0 failed; see the PR

Written by Tess from the brief (step 1, Decisions 17 and 20) and the review of the step. A session
can start anywhere in a checkout, and `git ls-tree` and `git grep` at a commit look only under the
current folder unless told otherwise. Nothing printed then reads as "nothing to stop for" and "no
matches".

The script takes the three commands from the skill's own files (the stop, the review's search, and
Ada's search when she checks the existing reviews), fills in their placeholders and runs them in the
practice repo, from the top and from `inc/`. A search is the whole block: the name is read on the
lines above its `git grep` (`names-in-commands.md`). No session is needed.

## Precondition

- `practice-repo.md`'s precondition, with its block saved as `$S/make-practice.sh`.
- Save the block below as `$S/check-subfolder.sh`.

## Steps

1. `REPO=<this checkout> bash $S/check-subfolder.sh`
2. Break it on purpose: copy `plugins/ada/skills/check-pr/` to a new folder. There, take
   `--full-tree` out of the stop's `git ls-tree` in `SKILL.md`, `-- :/` off its `git grep`, and both
   `-C "<checkout>"` and `-- :/` out of `review.md`'s `git grep`. Run
   `K=<that folder> REPO=<this checkout> bash $S/check-subfolder.sh`.

```bash
#!/bin/bash
# The skill's own stop and search, run from inc/. PASS/FAIL; exit 1 if any FAIL.
# Env: REPO (this checkout); K (the folder of the skill's files, to try a broken copy).
set -u
: "${REPO:?this checkout}"; S=$(cd "$(dirname "$0")" && pwd)
K=${K:-$REPO/plugins/ada/skills/check-pr}
W=$(mktemp -d "${TMPDIR:-/tmp}/check-pr-sub.XXXXXX") || exit 2
trap 'rm -rf "$W"' EXIT
REPO=$REPO bash "$S/make-practice.sh" "$W/p" >/dev/null || { echo "SETUP FAIL: no practice repo"; exit 2; }
D=$(cd "$W/p" && pwd -P); cd "$D/shop" || exit 2
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
# cmds <file>: its commands, one a line, from fenced blocks and `inline` spans
cmds() { python3 -I -c '
import re, sys
text = open(sys.argv[1]).read()
fence = re.compile(r"^[ \t]*`{3}[a-z]*\n(.*?)^[ \t]*`{3}", re.S | re.M)
for block in fence.findall(text):
    for line in block.splitlines():
        print(line.strip())
for span in re.findall(r"`([^`]+)`", fence.sub("", text)):
    print(" ".join(span.split()))
' "$1"; }
# block <file>: the whole fenced block that searches by name, or else the `inline` command that does
block() { python3 -I -c '
import re, sys, textwrap
text = open(sys.argv[1]).read()
fence = re.compile(r"^[ \t]*`{3}[a-z]*\n(.*?)^[ \t]*`{3}", re.S | re.M)
found = [textwrap.dedent(b).rstrip() for b in fence.findall(text)]
found += [" ".join(s.split()) for s in re.findall(r"`([^`]+)`", fence.sub("", text))]
print(next((c for c in found if re.search(r"git (.* )?grep .*-e .*name", c)), ""))
' "$1"; }
stop=$(cmds "$K/SKILL.md" | grep -E '^git .*ls-tree .*\| *grep ' | head -1)
search=$(block "$K/review.md")
adas=$(block "$K/SKILL.md")
echo "info: stop:   $stop"; echo "info: search: $search"; echo "info: Ada's:  $adas"
t "SKILL.md has the stop's command" test -n "$stop"
t "review.md has the search's command" test -n "$search"
t "SKILL.md has the command Ada searches with" test -n "$adas"
# run <folder> <command> <commit>: the command, its placeholders filled in, run in that folder
run() { c=${2//'<commit>'/$3}; c=${c//'<name>'/ps-notice}  # a name on its own line, in the block
  c=$(printf '%s' "$c" | sed -E "s#<(checkout|top|repo|root)>#$D/shop#g")
  (cd "$1" && bash -c "$c"); }
# line <folder> <command> <commit> <regex>: the command prints a line that matches
line() { test -n "$(run "$1" "$2" "$3" | grep -E -e "$4")"; }

for n in 43 44 47 48 49 50 51 52; do git fetch -q origin "refs/pull/$n/head"; eval "H$n=$(git rev-parse FETCH_HEAD)"; done

# The stop: <PR> <mode> <path> is the line that has to stop the check
while read -r n mode path; do
  eval "sha=\$H$n"; want="^$mode .*[[:space:]]${path//./\\.}\$"
  t "control: from the top, the stop prints PR $n's $mode $path" line . "$stop" "$sha" "$want"
  t "D20: from inc/, the stop prints PR $n's $mode $path" line inc "$stop" "$sha" "$want"
done <<'EOF'
47 040000 .claude/handoff
48 120000 .claude/handoff
49 120000 .claude/team
50 120000 .claude
51 120000 .claude/team/local.env
52 120000 .claude/settings.local.json
EOF
t "control: from inc/, an ordinary PR (44) prints nothing that stops" \
  test -n "$stop" -a -z "$(run inc "$stop" "$H44" | grep -E '^120000|\.claude/handoff')"

# The search: #43 removes .ps-notice, and js/box.js, outside inc/, still writes to it
t "control: from the top, the search finds ps-notice in js/box.js at PR 43" line . "$search" "$H43" 'js/box\.js:'
t "D17: from inc/, the search finds ps-notice in js/box.js at PR 43" line inc "$search" "$H43" 'js/box\.js:'
t "control: from the top, Ada's search finds it too" line . "$adas" "$H43" 'js/box\.js:'
t "D17: from inc/, Ada's search finds it too" line inc "$adas" "$H43" 'js/box\.js:'
echo "$fails failed"; [ "$fails" = 0 ]
```

## Expected

- Step 1: every line `PASS`, `0 failed`, exit 0. The three `info` lines show the commands it took.
- Step 2: the six `D20` lines and the two `D17` lines FAIL; every other line PASSes; exit 1. In
  `review.md`, either `-C "<checkout>"` or `-- :/` alone keeps its `D17` line passing.
- A `control` FAIL means the script couldn't use the command (a new placeholder, say): the `D20`
  and `D17` lines then prove nothing. Report it, with the `info` lines.

## Observe at

The script's output and exit code. It deletes its practice repo.

## Regression

From the top of the checkout each command finds what it should (the `control` lines). The review's
`git diff <base> <commit> -- <files>` also reads its paths from the current folder; `review.md`
covers it by starting every git command with `-C "<checkout>"`, which this script doesn't check.
