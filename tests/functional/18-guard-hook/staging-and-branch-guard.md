# The guard hook: sweeping stages and commits on the protected branches are blocked (P62)

Step 1, "Plugin guard hook for staging and protected branches". A PreToolUse hook for the Bash
tool, registered in `plugins/ada/hooks/hooks.json`, blocks `git add -A`/`.`/`--all`/`:/`,
`git commit -a` (and every form the brief lists), and any `git commit` on the production or
release branch, in a repo with `.claude/team/PROJECT.md`. It names P62. This script runs the hook
the way Claude Code does, from `hooks.json`, with PreToolUse JSON on stdin, in scratch repos, and
calls its `--decide` test entry directly for the parsing cases. The live session is
`guard-dry-run.md`.

- Area: 18 Guard hook (new; Ada adds it to `TEST-AREAS.md`); 12 Platforms (bash 3.2, Python 3.8,
  paths with a space, CRLF)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221599684057527
- Automate as: none (the Steps block is a self-checking shell script; the repo has no test harness)
- Last run: 17 Dec 2026, 898 PASS, 0 failed locally (Python 3.14, bash 5.3); 893 PASS, 0 failed under bash 3.2 and Python 3.8; both breaks fail (see the PR)

## Precondition

- This checkout (`REPO`) with the change in it, and `origin/next-release` fetched (sections A and
  G compare with the merge base of `origin/next-release` and HEAD).
- `git`, `python3` (3.8+), `awk`, `cmp`, `cksum`, `mktemp`, `ln`. `claude` on the PATH for the
  `claude plugin validate` check (it prints `SKIP` without it).
- The script makes its own scratch repos under a temporary folder and never touches this checkout.
  It never runs a command it feeds the guard: the commands are only text in the hook's JSON. It
  unsets `CLAUDE_PROJECT_DIR` first, sets `GIT_CEILING_DIRECTORIES` so no scratch folder is read
  as part of another repo, and runs the hook from a copy of the plugin in a folder whose name has
  a space.
- `jq` is replaced by a stand-in on the hook's PATH that records any call: the brief's layout is
  bash with embedded Python.
- Bob's test entry (Builder plan, approved 17 Dec 2026):
  `hooks/<guard> --decide '<command>' [<branch> <production> <release>]` runs `decide()` with
  fixed facts: every git segment counts as onboarded; with no branch facts the branch check is
  skipped, with no warning. Exit 2 and a message on stderr blocks, exit 0 allows.

## Steps

1. Save the block below as `check.sh` in a scratch folder (not in this repo).
2. Run it and keep the output: `REPO=<this checkout> bash check.sh`.
3. Run it under bash 3.2 and under Python 3.8, as in "bash 3.2 and Python 3.8" below.
4. On Windows, if there is one to hand: run step 2 in Git Bash (`py -3` as the only Python is
   fine), and note which checks fail, if any.
5. Break it on purpose, twice. Copy `plugins/ada` to a scratch folder twice. In the first copy,
   replace the guard script that `hooks.json` names for PreToolUse with one that lets everything
   through (`printf '#!/bin/bash\ncat >/dev/null\nexit 0\n' > <copy>/hooks/<that script>`); in
   the second, one that blocks everything
   (`printf '#!/bin/bash\ncat >/dev/null\necho "ada guard (P62): blocked. by name, step branch, terminal" >&2\nexit 2\n' > <copy>/hooks/<that script>`).
   Run `REPO=<this checkout> PLUGIN=<the copy> bash check.sh` for each. Both must print `FAIL`
   lines and exit 1: the first for every "exit 2 (blocked)" and "one warning" check, the
   second for every "exit 0, no output" and "exit 0 (let through)" check.

```bash
#!/bin/bash
# The guard hook (P62). Prints PASS/FAIL/SKIP/INFO per check; exits 1 if any FAIL.
# Env: REPO (this checkout), PLUGIN (plugin under test, default $REPO/plugins/ada),
# BASE (default: merge base of origin/next-release and HEAD),
# SH (the bash to run the hook with, e.g. /bin/bash; default empty: the command runs as Claude
# Code runs it, with the bash on the PATH).
set -u
unset CLAUDE_PROJECT_DIR CLAUDE_PLUGIN_ROOT   # a hook must never find the real project
REPO=${REPO:-$(git rev-parse --show-toplevel)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
SH=${SH:-}
TAB=$(printf '\t')
NL='
'
W=$(mktemp -d)
export GIT_CEILING_DIRECTORIES=$W             # scratch folders are never inside another repo
S="$W/a dir"; mkdir -p "$S"
mkdir -p "$W/plug in"; cp -R "$PLUGIN" "$W/plug in/ada"; PR="$W/plug in/ada"
mkdir -p "$W/bin"; printf '#!/bin/sh\necho called >> "%s"\nexit 127\n' "$W/jq.log" > "$W/bin/jq"; chmod +x "$W/bin/jq"
G="git -c user.name=t -c user.email=t@example.invalid"
fails=0; runs=0
: > "$W/all.out"; : > "$W/all.err"
ok()   { if [ "$1" = 0 ]; then echo "PASS $2"; else echo "FAIL $2"; fails=$((fails+1)); fi; }
t()    { name=$1; shift; if "$@" >/dev/null 2>&1; then ok 0 "$name"; else ok 1 "$name"; fi; }
not()  { ! "$@"; }
eq()   { test "$1" = "$2"; }
show() { printf '%s' "$1" | awk 'NR>1 {printf "\\n"} {printf "%s", $0}'; }   # a command on one line
finish() { echo "$fails failed"; if [ "$fails" = 0 ]; then rm -rf "$W"; exit 0; else echo "scratch kept at $W"; exit 1; fi; }

# A. hooks.json: valid, #93's entries unchanged, a PreToolUse entry for Bash.
python3 - "$PR/hooks/hooks.json" "$PR" > "$W/hooks.tsv" 2> "$W/hooks.err" <<'PY'
import json, re, shlex, sys
path, root = sys.argv[1], sys.argv[2]
try:
    with open(path, encoding='utf-8') as f:
        data = json.load(f)
except Exception as e:
    sys.stderr.write("cannot load: %s\n" % e); sys.exit(3)
if not isinstance(data, dict) or not isinstance(data.get("hooks"), dict):
    sys.stderr.write("no top-level hooks object\n"); sys.exit(4)
tools = ["Bash", "Write", "Edit", "MultiEdit", "Read", "Grep", "Glob", "Task", "WebFetch", "NotebookEdit"]
def m(p, x):
    if p is None or p in ("", "*") or p == x:
        return True
    try:
        return re.fullmatch(p, x) is not None
    except re.error:
        return False
for ev, entries in data["hooks"].items():
    if not isinstance(entries, list):
        print("%s\t-\t-\tBADENTRIES\t-" % ev); continue
    for ent in entries:
        if not isinstance(ent, dict):
            print("%s\t-\t-\tBADENTRIES\t-" % ev); continue
        mt = ent.get("matcher")
        flags = ",".join(v for v in tools if m(mt, v)) or "-"
        for h in ent.get("hooks") or []:
            if not isinstance(h, dict) or h.get("type") != "command":
                print("%s\t%s\t%s\tNOTCOMMAND\t-" % (ev, flags, mt)); continue
            c = h.get("command", "")
            exp = re.sub(r'\$\{CLAUDE_PLUGIN_ROOT\}|\$CLAUDE_PLUGIN_ROOT\b', lambda _: root, c)
            try:
                words = shlex.split(exp)
                script = words[1] if len(words) == 2 and words[0] == "bash" else "-"
            except Exception:
                script = "-"
            print("%s\t%s\t%s\t%s\t%s" % (ev, flags, mt, c, script))
PY
t "hooks.json exists, is JSON, and has a top-level \"hooks\" object" test $? = 0
t "hooks.json registers exactly PreCompact, PreToolUse and SessionStart" \
  eq "$(cut -f1 "$W/hooks.tsv" | sort -u | tr '\n' ' ')" "PreCompact PreToolUse SessionStart "
t "every hook is a command hook" not grep -Eq "${TAB}(NOTCOMMAND|BADENTRIES)${TAB}" "$W/hooks.tsv"
awk -F"$TAB" '$1=="PreToolUse"' "$W/hooks.tsv" > "$W/pre.tsv"
t "PreToolUse: exactly one command hook" eq "$(grep -c . "$W/pre.tsv")" 1
t "PreToolUse: its matcher is exactly Bash" eq "$(cut -f3 "$W/pre.tsv" | head -1)" Bash
t "PreToolUse: it runs for no other tool (Write, Edit, Read, ...)" eq "$(cut -f2 "$W/pre.tsv" | tr '\n' ' ')" "Bash "
while IFS=$TAB read -r e f mt c s <&3; do
  rel=${s#"$PR"/}
  t "$e: command is bash \"\${CLAUDE_PLUGIN_ROOT}/hooks/<script>\" ($c)" python3 -c 'import re,sys
sys.exit(0 if re.fullmatch(r"bash \"\$\{CLAUDE_PLUGIN_ROOT\}/hooks/[^\"/]+\"", sys.argv[1]) else 1)' "$c"
  t "$e: $rel exists and is executable" test -f "$s" -a -x "$s"
  t "$e: bash -n $rel" sh -c 'test -f "$1" && bash -n "$1" < /dev/null' _ "$s"
done 3< "$W/hooks.tsv"
GCMD=$(cut -f4 "$W/pre.tsv" | head -1)
GUARD=$(cut -f5 "$W/pre.tsv" | head -1)
CR=$(printf '\r')
t "hooks.json has LF line endings (no CR)" not grep -q "$CR" "$PR/hooks/hooks.json"
BASE=${BASE:-$(git -C "$REPO" merge-base origin/next-release HEAD 2>/dev/null)}
if [ -n "$BASE" ] && git -C "$REPO" show "$BASE:plugins/ada/hooks/hooks.json" > "$W/hooks.base" 2>/dev/null; then
  t "PreCompact and SessionStart entries unchanged from $BASE (#93's)" python3 -c 'import json,sys
a=json.load(open(sys.argv[1],encoding="utf-8"))["hooks"]; b=json.load(open(sys.argv[2],encoding="utf-8"))["hooks"]
sys.exit(0 if all(a.get(k)==b.get(k) for k in ("PreCompact","SessionStart")) else 1)' "$W/hooks.base" "$PR/hooks/hooks.json"
else
  echo "SKIP #93's entries unchanged (no merge base with origin/next-release here)"
fi
if command -v claude >/dev/null 2>&1; then
  claude plugin validate "$PLUGIN" > "$W/validate.txt" 2>&1; v=$?
  t "claude plugin validate exits 0" test "$v" = 0
  t "claude plugin validate says Validation passed" grep -q 'Validation passed' "$W/validate.txt"
else
  echo "SKIP claude plugin validate (no claude on the PATH)"
fi
if [ -z "$GUARD" ] || [ "$GUARD" = - ] || [ ! -f "$GUARD" ]; then
  ok 1 "a guard script is registered for PreToolUse Bash (nothing else can be checked)"; finish
fi
GN=${GUARD##*/}
echo "INFO guard: hooks/$GN, registered as: $GCMD"

# The script itself: LF, bash 3.2 rules, generic.
t "hooks/$GN has LF line endings (no CR)" not grep -q "$CR" "$GUARD"
bash4=$(grep -nE 'mapfile|readarray|(declare|local|typeset) -[a-zA-Z]*[An]|\$\{[A-Za-z_][A-Za-z0-9_]*(,,?|\^\^?)\}|\$\{[^}]*@[QEPAaUuLK]\}|&>>|\|&|coproc|\[\[ +-v |EPOCHREALTIME|EPOCHSECONDS|wait -n' "$GUARD")
t "hooks/$GN: no bash 4+ features (mapfile, declare -A, \${x,,}, &>>, |&, ...)" test -z "$bash4"
[ -n "$bash4" ] && printf '      %s\n' "$bash4"
t "hooks/$GN: nothing PIE-internal (PIE, ada-and-friends, Asana, a person's name)" \
  not grep -Eiq 'ada-and-friends|asana|neil|pie/|pie code' "$GUARD"
t "hooks/$GN: no PIE in capitals (a PIE-internal name)" not grep -Eq '(^|[^A-Za-z])PIE([^A-Za-z]|$)' "$GUARD"

# Running the guard. hook DIR [PATH]: the registered command from DIR, as Claude Code runs it
# (CLAUDE_PROJECT_DIR=DIR), with $W/in on stdin. dec COMMAND [BRANCH PRODUCTION RELEASE]: the
# --decide test entry. Both leave $W/out, $W/err and $W/rc.
hook() {
  ( cd "$1" || exit 99
    cmd=$GCMD; if [ -n "$SH" ]; then case $cmd in "bash "*) cmd="$SH ${cmd#bash }";; esac; fi
    CLAUDE_PROJECT_DIR=$1 CLAUDE_PLUGIN_ROOT=$PR PATH="${2:-$W/bin:$PATH}" bash -c "$cmd" < "$W/in"
  ) > "$W/out" 2> "$W/err"
  echo $? > "$W/rc"; runs=$((runs+1))
  cat "$W/out" >> "$W/all.out"; cat "$W/err" >> "$W/all.err"
}
dec() {
  ( cd "$W" && CLAUDE_PLUGIN_ROOT=$PR PATH="$W/bin:$PATH" ${SH:-bash} "$GUARD" --decide "$@" < /dev/null
  ) > "$W/out" 2> "$W/err"
  echo $? > "$W/rc"
  cat "$W/out" >> "$W/all.out"; cat "$W/err" >> "$W/all.err"
}
mkin() { # mkin CWD COMMAND: PreToolUse JSON for a Bash call, as Claude Code sends it
  python3 -c 'import json,sys; print(json.dumps({"session_id":"t","transcript_path":"/nonexistent/t.jsonl","cwd":sys.argv[1],"permission_mode":"default","hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":sys.argv[2],"description":"test"},"tool_use_id":"toolu_test"}))' "$1" "$2" > "$W/in"; }
rc() { cat "$W/rc"; }
# jwarn FILE: FILE holds exactly one line, and that line is one JSON object whose "systemMessage" is
# a string starting "ada guard:" (a warning shown to the person; the form is the brief's Decisions
# plus fix round 2: stdout {"systemMessage": "ada guard: ..."}, exit 0, empty stderr).
jwarn() { python3 -c 'import json,sys
raw = open(sys.argv[1], encoding="utf-8").read()
if raw.count("\n") != 1 or not raw.endswith("\n"):
    sys.exit(1)
d = json.loads(raw)
m = d.get("systemMessage") if isinstance(d, dict) else None
sys.exit(0 if isinstance(m, str) and m.startswith("ada guard:") else 1)' "$1"; }
names() { grep -Eq "(^|[^A-Za-z0-9/_.-])$1([^A-Za-z0-9/_-]|$)" "$W/err"; }   # names branch $1 as a word
# blocked NAME KIND QUOTE...: exit 2; stderr names P62, quotes each QUOTE, says what to do instead.
blocked() {
  n=$1; k=$2; shift 2
  t "$n: exit 2 (blocked)" eq "$(rc)" 2
  t "$n: stderr names P62" grep -q 'P62' "$W/err"
  for q in "$@"; do t "$n: stderr quotes [$q]" grep -qF -- "$q" "$W/err"; done
  case $k in
    stage) t "$n: says to stage the files by name" grep -qi 'by name' "$W/err" ;;
    *)     t "$n: names the branch $k" names "$k"
           t "$n: says to commit on the step's branch" grep -Eqi "step('s)? branch" "$W/err" ;;
  esac
  t "$n: says it can be run in the developer's own terminal" grep -qi 'terminal' "$W/err"
}
allowed() { t "$1: exit 0, no output" sh -c 'test "$(cat "$1")" = 0 && test ! -s "$2" && test ! -s "$3"' _ "$W/rc" "$W/out" "$W/err"; }
warned() { # exit 0, stdout one JSON line {"systemMessage": "ada guard: ..."}, stderr empty
  echo "INFO $1: [$(head -1 "$W/out")]"
  t "$1: exit 0 (let through)" eq "$(rc)" 0
  t "$1: stderr empty" test ! -s "$W/err"
  t "$1: stdout is one line of JSON with a systemMessage starting ada guard:" jwarn "$W/out"
}
lenient() { # exit 0, stderr empty, nothing that reads as a block; stdout empty or one such warning
  echo "INFO $1: [$(head -1 "$W/out")]"
  t "$1: exit 0 (let through)" eq "$(rc)" 0
  t "$1: stderr empty" test ! -s "$W/err"
  t "$1: no P62 in what it printed (not a block)" not grep -q P62 "$W/out" "$W/err"
  if [ -s "$W/out" ]; then t "$1: stdout (not empty) is one JSON line with an ada guard: systemMessage" jwarn "$W/out"; fi
}
# Callbacks for the case lists: J* through the hook JSON from $D, d* through --decide with $FACTS.
Jblock() { mkin "$D" "$1"; hook "$D"; blocked "$LBL [$(show "$1")]" "$K" "$2"; }
Jallow() { mkin "$D" "$1"; hook "$D"; allowed "$LBL [$(show "$1")]"; }
dblock() { dec "$1" $FACTS; blocked "decide [$(show "$1")]${FACTS:+ on ${FACTS%% *}}" "$K" "$2"; }
dallow() { dec "$1" $FACTS; allowed "decide [$(show "$1")]${FACTS:+ on ${FACTS%% *}}"; }

# The case lists (cb COMMAND QUOTE). Sources: the brief's Definition of Done (DoD) and Decisions.
dod_stage() {   # DoD 1
  $1 'git add -A' 'git add -A'
  $1 'git add .' 'git add .'
  $1 'git add --all' 'git add --all'
  $1 'git add :/' 'git add :/'
  $1 'git commit -a -m x' 'git commit -a -m x'
  $1 'git commit -am x' 'git commit -am x'
  $1 'git -C . add -A' 'git -C . add -A'
  $1 'echo hi && git add -A' 'git add -A'
}
more_stage() {  # Decisions: ./, :/ as a pathspec, clusters, --all, global options, every separator
  $1 'git add ./' 'git add ./'
  $1 'git add -- .' 'git add -- .'
  $1 'git add src/a.php .' 'git add src/a.php .'
  $1 'git add -- :/' 'git add -- :/'
  $1 'git commit --all -m x' 'git commit --all -m x'
  $1 'git commit -a' 'git commit -a'
  $1 'git commit -qam x' 'git commit -qam x'
  $1 'git commit -va -m x' 'git commit -va -m x'
  $1 'git commit -m x -a' 'git commit -m x -a'
  $1 'git -c core.quotepath=off add -A' 'add -A'
  $1 'git --no-pager add .' 'add .'
  $1 'git -C . -c color.ui=never commit -am x' 'commit -am x'
  $1 'git --git-dir=.git --work-tree=. add -A' 'add -A'
  $1 'git status || git add .' 'git add .'
  $1 'git status; git add --all' 'git add --all'
  $1 'git add -A | cat' 'git add -A'
  $1 "git status${NL}git add -A" 'git add -A'
  $1 'git add src/a.php && git commit -am x' 'git commit -am x'
}
dod_allow() {   # DoD 2
  $1 'git add src/a.php'
  $1 'git add -u'
  $1 'git commit -m x'
  $1 'git status'
  $1 'echo "git add -A"'
}
more_allow() {  # Decisions: by name, -u, quoted text is not a command, --all only on add/commit
  $1 'git add ./src/a.php'
  $1 'git add .gitignore'
  $1 'git add src/'
  $1 'git add "src/a file.php"'
  $1 'git add src/a.php notes.txt'
  $1 'git add -u && git commit -m x'
  $1 'git commit -m "never git add -A; use git add <file>"'
  $1 'git commit -m "add all the things"'
  $1 "echo 'git commit -am x'"
  $1 'printf "%s\n" "x && git add -A"'
  $1 'git commit --amend --no-edit'
  $1 'git log --all --oneline'
  $1 'grep -A 3 add notes.txt'
  $1 'git diff --cached'
  $1 'git checkout main'
  $1 'git switch next-release'
  # The commit-message form Claude Code uses: a heredoc in $(...) in double quotes. Quoted text,
  # as `echo "git add -A"` (DoD 2), even where a line of it starts with git.
  $1 "git commit -m \"\$(cat <<'EOF'${NL}Block sweeping stages${NL}${NL}git add -A and git commit -a are blocked now.${NL}git add . too.${NL}EOF${NL})\""
}
dod_branch() {  # DoD 3: any git commit, on a protected branch
  $1 'git commit -m x' 'git commit -m x'
  $1 'git commit --amend --no-edit' 'git commit --amend --no-edit'
  $1 'git -C . commit -m x' 'git -C . commit -m x'
  $1 'git add src/a.php && git commit -m x' 'git commit -m x'
  $1 'git status; git commit -m "a message"' 'git commit -m'
}
# Fix round 3 (Copilot's review of PR #95): a << inside quotes, or backslash-escaped, is not a
# heredoc opener, so the lines after it are real commands up to the end; a real opener (any form)
# hides its body only up to the delimiter line.
hq_block() {
  $1 "echo '<<EOF'${NL}git add -A${NL}EOF" 'git add -A'
  $1 "echo \"<<EOF\"${NL}git add -A${NL}EOF" 'git add -A'
  $1 "echo \\<<EOF${NL}git add -A${NL}EOF" 'git add -A'
  $1 "echo '<<EOF'${NL}git commit -am x${NL}EOF" 'git commit -am x'
  $1 "cat <<EOF${NL}note${NL}EOF${NL}git add -A" 'git add -A'
}
hq_allow() {
  $1 "cat <<EOF${NL}git add -A${NL}EOF"
  $1 "cat <<-EOF${NL}git add -A${NL}EOF"
  $1 "cat <<'EOF'${NL}git add -A${NL}EOF"
  $1 "cat <<\"EOF\"${NL}git add -A${NL}EOF"
  $1 "cat <<\\EOF${NL}git add -A${NL}EOF"
  $1 "git commit -F - <<EOF${NL}git add -A${NL}EOF"
  $1 "cat \"it's\" <<EOF${NL}git add -A${NL}EOF"
  $1 "echo '<<EOF' && cat <<EOF${NL}git add -A${NL}EOF"
}

# KG-5 (fix round 3, agreed by Neil 17 Dec 2026): a comment ends its line, so the next line is a
# real command. A `#` that starts a word outside quotes is a comment; a `#` inside a word or inside
# quotes is not.
cm_block() {
  $1 "git status # check${NL}git add -A" 'git add -A'
  $1 "echo hi # note${NL}git commit -am x" 'git commit -am x'
  $1 "git status # it's here${NL}git add -A" 'git add -A'
  $1 "echo hi # <<EOF${NL}git add -A${NL}EOF" 'git add -A'
  $1 "# a note${NL}git add -A" 'git add -A'
  $1 "git add -A # all of it" 'git add -A'
}
cm_allow() {
  $1 'git add a#b.php'
  $1 'echo "# not a comment" && git status'
  $1 'git add src/a.php # stage it'
  $1 "git add src/a.php # git add -A${NL}git status"
  $1 '# git add -A'
}

# B. decide(), directly (build order 1; the --decide entry, Builder plan approved 17 Dec 2026):
#    no branch facts means every git segment counts as onboarded and the branch check is skipped.
FACTS=; K=stage
dod_stage dblock; more_stage dblock
dod_allow dallow; more_allow dallow
dec 'git commit -m x'; allowed "decide [git commit -m x] with no branch facts (branch check skipped, no warning)"
# Builder plan additions, approved by Ada (17 Dec 2026, notes 3)
dblock 'git add -fA' 'git add -fA'
dblock 'GIT_EDITOR=true git commit -am x' 'commit -am x'
dblock 'git.exe add -A' 'add -A'
dallow "cat > notes.txt <<'EOF'${NL}git add -A${NL}EOF"
dallow 'git commit -m -a'
dallow 'git commit -mfix-a'
# Regression (Ada, Neil's fixes after the review): a backslash-quoted delimiter is quoted too, and
# the heredoc ends at its delimiter line; a redirect's fd is not part of the quoted command.
dallow "cat > notes.txt <<\\EOF${NL}git add -A${NL}EOF"
dallow "cat > notes.txt <<-\\EOF${NL}git add -A${NL}EOF"
dblock "cat > notes.txt <<\\EOF${NL}note${NL}EOF${NL}git add -A" 'git add -A'
for c in 'git add -A 2>&1' 'git add -A 2>/dev/null' 'git commit -am x 2>&1'; do
  dec "$c"; blocked "decide [$c] (a redirect after the command)" stage "${c%% 2>*}"
  t "decide [$c]: stderr does not quote the command cut at the fd (no 'git add -A 2' or 'commit -am x 2' ahead of the redirect)" \
    not grep -Eq '(add -A|commit -am x) 2([^>]|$)' "$W/err"
done
FACTS=; K=stage
hq_block dblock; hq_allow dallow
cm_block dblock; cm_allow dallow
# With branch facts: <branch> <production> <release>.
FACTS='add/scratch-step main next-release'; K=stage; dod_stage dblock; dod_allow dallow
FACTS='add/main-menu main next-release'; dallow 'git commit -m x'
FACTS='main main next-release'; K=main; dod_branch dblock
dec 'git add src/a.php' main main next-release; allowed "decide [git add src/a.php] on main (staging by name is fine on main)"
dec 'git add -A' main main next-release; blocked "decide [git add -A] on main" stage 'git add -A'
FACTS='next-release main next-release'; K=next-release; dod_branch dblock
FACTS='develop live develop'; K=develop; dblock 'git commit -m x' 'git commit -m x'
FACTS='live live develop'; K=live; dblock 'git commit -m x' 'git commit -m x'
FACTS='main live develop'; dallow 'git commit -m x'
FACTS='next-release live develop'; dallow 'git commit -m x'
FACTS=

# Scratch repos. mkrepo DIR KIND: a repo on main with one commit (PROJECT.md of KIND, or none),
# branches next-release, live and develop at the same commit, then add/scratch-step checked out,
# with untracked src/a.php and notes.txt.
proj() {
  mkdir -p "$1/.claude/team"
  { printf '# Scratch project\n\n## Code and branches\n\n- **Code:** `src/`.\n'
    case $2 in
      std|crlf) printf -- '- **Branch from:** `main`. **PR into:** `next-release`. **Test on:** a scratch repo.\n' ;;
      nopr)     printf -- '- **Branch from:** `main`. **Test on:** a scratch repo.\n' ;;
      custom)   printf -- '- **Branch from:** `live`\n- **PR into:** `develop`\n' ;;
      nobf)     printf -- '- **PR into:** `next-release`. **Test on:** a scratch repo.\n' ;;
    esac
    printf '\n## Tests\n\n- **Unit tests:** none\n'
  } > "$1/.claude/team/PROJECT.md"
  if [ "$2" = crlf ]; then awk '{printf "%s\r\n", $0}' "$1/.claude/team/PROJECT.md" > "$W/tmp" && cat "$W/tmp" > "$1/.claude/team/PROJECT.md"; fi
}
mkrepo() {
  mkdir -p "$1" && git -C "$1" init -q && git -C "$1" symbolic-ref HEAD refs/heads/main &&
  printf 'scratch\n' > "$1/README" && git -C "$1" add README || return 1
  if [ "$2" != none ]; then proj "$1" "$2"; git -C "$1" add .claude/team/PROJECT.md; fi
  $G -C "$1" commit -q -m init || return 1
  git -C "$1" branch next-release; git -C "$1" branch live; git -C "$1" branch develop
  git -C "$1" checkout -q -b add/scratch-step
  mkdir -p "$1/src"; printf '<?php\n' > "$1/src/a.php"; printf 'notes\n' > "$1/notes.txt"
}
on() { git -C "$1" checkout -q "$2"; }
state() { (cd "$1" && git status --porcelain --untracked-files=all && find . -path ./.git -prune -o -type f -exec cksum {} + | sort); }

P="$S/p"; mkrepo "$P" std; state "$P" > "$W/p.state"
N="$S/n"; mkrepo "$N" none; state "$N" > "$W/n.state"
T0=$(date +%s); R0=$runs

# C. DoD 1 and 2: an onboarded repo on a step branch, through the hook JSON.
D=$P; K=stage; LBL="onboarded, step branch"
dod_stage Jblock; more_stage Jblock
dod_allow Jallow; more_allow Jallow
hq_block Jblock; hq_allow Jallow
cm_block Jblock; cm_allow Jallow
# A quote that is never closed: the quoting can't be worked out, so the guard fails open with one
# warning (exit 0, one JSON systemMessage, empty stderr), never dropping lines in silence.
mkin "$P" "echo '<<EOF${NL}git add -A${NL}EOF"; hook "$P"; warned "a << after an unclosed quote (fails open with a warning)"

# DoD 3: main and next-release checked out (a sequence: step branch, main, next-release, back).
on "$P" main; K=main; LBL="onboarded, on main"
dod_branch Jblock
Jallow 'git add src/a.php'; Jallow 'git status'; Jallow 'git checkout add/scratch-step'
on "$P" next-release; K=next-release; LBL="onboarded, on next-release"
dod_branch Jblock
on "$P" add/scratch-step; LBL="onboarded, back on the step branch"
Jallow 'git commit -m x'
git -C "$P" branch add/main-menu; on "$P" add/main-menu; LBL="onboarded, on add/main-menu (not main)"
Jallow 'git commit -m x'
on "$P" add/scratch-step
# No PR into: line: next-release is still the release branch.
P2="$S/p nopr"; mkrepo "$P2" nopr; D=$P2
on "$P2" next-release; K=next-release; LBL="no PR into line, on next-release"; Jblock 'git commit -m x' 'git commit -m x'
on "$P2" main; K=main; LBL="no PR into line, on main"; Jblock 'git commit -m x' 'git commit -m x'
on "$P2" add/scratch-step; LBL="no PR into line, step branch"; Jallow 'git commit -m x'
# Branch names read from PROJECT.md (live, develop; on two lines), not assumed.
P3="$S/p custom"; mkrepo "$P3" custom; D=$P3
on "$P3" live; K=live; LBL="Branch from live, on live"; Jblock 'git commit -m x' 'git commit -m x'
on "$P3" develop; K=develop; LBL="PR into develop, on develop"; Jblock 'git commit -m x' 'git commit -m x'
on "$P3" main; LBL="Branch from live, on main"; Jallow 'git commit -m x'
on "$P3" next-release; LBL="PR into develop, on next-release"; Jallow 'git commit -m x'
# A CRLF PROJECT.md (Windows).
P4="$S/p crlf"; mkrepo "$P4" crlf; D=$P4
on "$P4" main; K=main; LBL="CRLF PROJECT.md, on main"; Jblock 'git commit -m x' 'git commit -m x'
on "$P4" add/scratch-step; LBL="CRLF PROJECT.md, step branch"; Jallow 'git commit -m x'

# DoD 4: no .claude/team/PROJECT.md: every command above exits 0 with no output.
on "$N" main; D=$N; LBL="not onboarded, on main"
dod_stage Jallow; more_stage Jallow; dod_branch Jallow; dod_allow Jallow
on "$N" next-release; LBL="not onboarded, on next-release"; Jallow 'git commit -m x'
on "$N" add/scratch-step
N2="$S/n team"; mkrepo "$N2" none; mkdir -p "$N2/.claude/team" "$N2/.claude/handoff"; on "$N2" main; D=$N2
LBL=".claude/team/ and .claude/handoff/ but no PROJECT.md, on main"
Jallow 'git add -A'; Jallow 'git commit -am x'; Jallow 'git commit -m x'
N3="$S/n sub"; mkrepo "$N3" none; mkdir -p "$N3/sub"; proj "$N3/sub" std; on "$N3" main; D="$N3/sub"
LBL="PROJECT.md only in a subfolder (cwd there), on main"
Jallow 'git add -A'; Jallow 'git commit -am x'; Jallow 'git commit -m x'
N4="$S/n plain"; mkdir -p "$N4"; D=$N4; LBL="not a git repo"
Jallow 'git add -A'; Jallow 'git commit -am x'; Jallow 'git commit -m x'

# Which repo: the git top level of the JSON's cwd (not the hook's own folder), honouring -C.
mkin "$P" 'git add -A'; hook "$N"
blocked "cwd in the JSON is onboarded, the hook runs from a repo that isn't" stage 'git add -A'
mkin "$N" 'git add -A'; hook "$P"
allowed "cwd in the JSON isn't onboarded, the hook runs from one that is"
mkin "$P/src" 'git add -A'; hook "$P/src"
blocked "cwd in a subfolder of an onboarded repo" stage 'git add -A'
D=$N; K=stage; LBL="from a repo that isn't onboarded"
Jblock 'git -C ../p add -A' 'add -A'
Jblock "git -C \"$P\" add -A" 'add -A'
D=$P; LBL="from an onboarded repo"
Jallow 'git -C ../n add -A'
Jallow "git -C \"$N\" commit -am x"
# A linked worktree on a step branch while the main checkout is on main.
on "$P" main
PW="$S/p wt"; git -C "$P" worktree add -q -b add/wt-step "$PW"
D=$PW; LBL="worktree on add/wt-step, main checkout on main"; Jallow 'git commit -m x'
K=main; Jblock "git -C \"$P\" commit -m x" 'commit -m x'
D=$P; K=main; LBL="main checkout on main, worktree on add/wt-step"; Jblock 'git commit -m x' 'git commit -m x'
Jallow "git -C \"$PW\" commit -m x"
on "$P" add/scratch-step

# DoD 5: fail open.
P5="$S/p nobf"; mkrepo "$P5" nobf; on "$P5" main; D=$P5
mkin "$P5" 'git commit -m x'; hook "$P5"; warned "no Branch from line, commit on main"
K=stage; LBL="no Branch from line"; Jblock 'git add -A' 'git add -A'
on "$P5" add/scratch-step
on "$P" "$(git -C "$P" rev-parse HEAD)"; D=$P
mkin "$P" 'git commit -m x'; hook "$P"; warned "detached HEAD, git commit -m x"
K=stage; LBL="detached HEAD"; Jblock 'git add -A' 'git add -A'
on "$P" add/scratch-step
printf '' > "$W/in"; hook "$P"; warned "empty stdin"
printf 'this is not json\n' > "$W/in"; hook "$P"; warned "stdin not JSON"
mkin "$P" 'git add -A'; python3 -c 'import sys; s=open(sys.argv[1]).read().strip(); open(sys.argv[1],"w").write(s[:-20])' "$W/in"
hook "$P"; warned "cut-off JSON (a git add -A in it)"
printf '[]\n' > "$W/in"; hook "$P"; warned "JSON that isn't an object"
python3 -c 'import json,sys; print(json.dumps({"hook_event_name":"PreToolUse","tool_name":"Bash","cwd":sys.argv[1]}))' "$P" > "$W/in"
hook "$P"; warned "Bash payload with no tool_input"
python3 -c 'import json,sys; print(json.dumps({"hook_event_name":"PreToolUse","tool_name":"Bash","cwd":sys.argv[1],"tool_input":{"command":42}}))' "$P" > "$W/in"
hook "$P"; warned "Bash payload whose command isn't a string"
python3 -c 'import json,sys; print(json.dumps({"hook_event_name":"PreToolUse","tool_name":"Write","cwd":sys.argv[1],"tool_input":{"file_path":sys.argv[1]+"/x.sh","content":"git add -A\ngit commit -am x\n"}}))' "$P" > "$W/in"
hook "$P"; lenient "a Write payload with git add -A in it"
printf 'this is not json\n' > "$W/in"; hook "$N"; allowed "stdin not JSON, from a repo that isn't onboarded"
mkin "$S/gone" 'git add -A'; hook "$P"; lenient "cwd in the JSON doesn't exist"
# No Python 3.8 (python*, py left off the PATH).
mkdir -p "$W/nopy"
oldifs=$IFS; IFS=:
for d in $W/bin:$PATH; do
  [ -d "$d" ] || continue
  for f in "$d"/*; do
    b=${f##*/}; case $b in python*|py|py.exe|pip*) continue;; esac
    [ -x "$f" ] && [ ! -e "$W/nopy/$b" ] && ln -s "$f" "$W/nopy/$b"
  done
done
IFS=$oldifs
mkin "$P" 'git add -A'; hook "$P" "$W/nopy"; warned "no Python, git add -A in an onboarded repo"
mkin "$N" 'git add -A'; hook "$N" "$W/nopy"; allowed "no Python, in a repo that isn't onboarded"
# git failing.
mkdir -p "$W/badgit"; printf '#!/bin/sh\necho "fatal: stand-in failure" >&2\nexit 128\n' > "$W/badgit/git"; chmod +x "$W/badgit/git"
mkin "$P" 'git add -A'; hook "$P" "$W/badgit:$W/bin:$PATH"; warned "git itself fails (Decisions, Fail open; Ada, 17 Dec 2026)"
T1=$(date +%s)
echo "INFO $((runs-R0)) hook runs through the JSON in $((T1-T0)) s"

# E. The guard changes nothing and uses no jq; its messages are generic.
on "$P" add/scratch-step; on "$N" add/scratch-step
state "$P" > "$W/p.state2"; state "$N" > "$W/n.state2"
t "onboarded repo: nothing staged, no file changed or added by the guard" cmp -s "$W/p.state" "$W/p.state2"
t "repo not onboarded: nothing staged, no file changed or added by the guard" cmp -s "$W/n.state" "$W/n.state2"
t "repo not onboarded: no .claude/ made" test ! -e "$N/.claude"
t "the guard never called jq" test ! -e "$W/jq.log"
t "the guard's messages name nothing PIE-internal" \
  not grep -Eiq 'ada-and-friends|asana|neil|pie code' "$W/all.out" "$W/all.err"

# F. The docs (DoD 9).
section() { awk -v h="$1" 'index($0,h)==1 {p=1; next} p && /^##? / {exit} p' "$2"; }
ST=$REPO/plugins/ada/skills/standards/SKILL.md
awk '/^\*\*P62\./{p=1;print;next} p&&(/^\*\*P[0-9]+\./||/^#/){exit} p' "$ST" > "$W/p62"
t "P62 is in skills/standards/SKILL.md" test -s "$W/p62"
t "P62 is defined once across the skills" eq "$(cat "$REPO"/plugins/ada/skills/*/SKILL.md | grep -c '^\*\*P62\.')" 1
t "P62's title: Stage files by name" sh -c 'head -1 "$1" | grep -qi "stage files by name"' _ "$W/p62"
t "P62's title: commit only on a step's branch" sh -c 'head -1 "$1" | grep -Eqi "commit only on a step.s branch"' _ "$W/p62"
t "P62 says the plugin's hook enforces it" grep -qi 'hook' "$W/p62"
para() { awk 'BEGIN {RS=""} /[Bb]y name/ && /git add -A/' "$1"; }   # the paragraph with the staging rule
para "$REPO/plugins/ada/skills/begin/SKILL.md" > "$W/begin-para"
t "begin/SKILL.md: the staging rule is still there (by name, git add -A)" test -s "$W/begin-para"
t "begin/SKILL.md: the staging rule cites P62" grep -q 'P62' "$W/begin-para"
para "$REPO/plugins/ada/skills/begin/pr-gate.md" > "$W/gate-para"
t "pr-gate.md: the staging rule is still there (it repeats it)" test -s "$W/gate-para"
t "pr-gate.md: the staging rule cites P62" grep -q 'P62' "$W/gate-para"
section "## Unreleased" "$REPO/CHANGELOG.md" > "$W/unrel"
t "CHANGELOG Unreleased: an entry for the guard (P62 or git add -A)" grep -Eq 'P62|git add -A' "$W/unrel"
t "CHANGELOG Unreleased: #93's and #94's entries kept" sh -c 'grep -q "checkpoint now survives compaction" "$1" && grep -q "descriptions are shorter" "$1"' _ "$W/unrel"
section "## What fires when" "$REPO/.claude/team/SYSTEM.md" > "$W/wfw"
t "SYSTEM.md What fires when: PreToolUse" grep -qF 'PreToolUse' "$W/wfw"
t "SYSTEM.md What fires when: names hooks/$GN" grep -qF "$GN" "$W/wfw"
t "SYSTEM.md What fires when: P62" grep -qF 'P62' "$W/wfw"
t "SYSTEM.md no longer says the plugin has two hooks, both for compaction" not grep -qi 'two hooks, both for compaction' "$REPO/.claude/team/SYSTEM.md"
section "## Hooks" "$REPO/.claude/team/API.md" > "$W/api"
t "API.md Hooks: PreToolUse" grep -qF 'PreToolUse' "$W/api"
t "API.md Hooks: names $GN" grep -qF "$GN" "$W/api"
t "API.md Hooks: the --decide entry" grep -qF -- '--decide' "$W/api"
t "API.md Hooks: no longer says every hook never blocks" not grep -qF 'They never block (always exit 0)' "$W/api"
t "README: describes the guard (P62 or git add -A, and hook)" sh -c 'grep -qi hook "$1" && grep -Eq "P62|git add -A" "$1"' _ "$REPO/README.md"
t "DEVELOPING.md: the hooks/ layout line names the guard (Builder plan, approved)" \
  sh -c 'grep -E "^ *hooks/" "$1" | grep -Eqi "guard|PreToolUse|P62"' _ "$REPO/DEVELOPING.md"

# G. Against the base: no version change; the guard committed executable.
if [ -n "$BASE" ]; then
  t "no version change: plugin.json and marketplace.json as at $BASE (P31)" \
    git -C "$REPO" diff --quiet "$BASE" -- plugins/ada/.claude-plugin/plugin.json .claude-plugin/marketplace.json
  mode=$(git -C "$REPO" ls-files -s -- "plugins/ada/hooks/$GN" | cut -c1-6)
  if [ -z "$mode" ]; then echo "SKIP plugins/ada/hooks/$GN not committed yet: check its mode at the PR gate"
  else t "plugins/ada/hooks/$GN committed as executable (100755)" eq "$mode" 100755; fi
else
  echo "SKIP section G: no merge base (needs this checkout's git and origin/next-release)"
fi

finish
```

### bash 3.2 and Python 3.8

With Docker. The `bash:3.2` image has no git or Python, so the container adds them (that needs the
network). From any folder, with `S` the scratch folder holding `check.sh`:

```sh
docker run --rm -v <this checkout>:/repo:ro -v "$S":/s bash:3.2 \
  sh -c 'apk add -q --no-cache git python3 >/dev/null && bash --version | head -1 && REPO=/repo bash /s/check.sh'
docker run --rm -v <this checkout>:/repo:ro -v "$S":/s python:3.8-alpine \
  sh -c 'apk add -q --no-cache bash git >/dev/null && python3 --version && REPO=/repo bash /s/check.sh'
```

The hook command starts with `bash`, so in the `bash:3.2` container the hook runs with bash 3.2.
In the containers, "#93's entries unchanged", `claude plugin validate` and section G print `SKIP`
(a worktree's git folder isn't mounted, and there is no `claude`). On a Mac,
`REPO=<this checkout> SH=/bin/bash /bin/bash check.sh` runs both the check and the hook with the
system bash 3.2.

## Expected

Every line `PASS` (or the `SKIP` lines named above: in the containers, and the guard's mode
before it is committed), last line `0 failed`, exit 0, in all three runs; the version line says
3.2 in the bash run and 3.8 in the Python run. The `INFO` lines show each warning the guard
printed (the JSON line), and how long the hook runs took. Both breaks in step 5 print `FAIL` and exit 1.

Sources, all from the brief of 17 Dec 2026 (Decisions and Definition of Done), and the Builder
plan Ada approved the same day:

- **Blocked, exit 2, stderr naming P62 and quoting the command or its offending segment, saying
  to stage the files by name and that the developer can run it in their own terminal**
  (DoD 1, Decisions): `git add -A`, `.`, `--all`, `:/`, `./`, `.` or `:/` after `--` or among
  other pathspecs; `git commit -a -m x`, `-am x`, `-a`, `--all`, a short cluster with `a` (`-qam`,
  `-va`), `-a` after `-m x`; with `-C`, `-c`, `--no-pager`, `--git-dir=`/`--work-tree=` before the
  subcommand; after `&&`, `||`, `;`, `|` and a newline. From the Builder plan (approved): `add -fA`,
  a `NAME=value` prefix, `git.exe`.
- **Allowed, exit 0, no output** (DoD 2, Decisions): `git add <file>`, `./src/a.php`, `.gitignore`,
  `src/`, a quoted name with a space, several names; `git add -u`; `git commit -m x`,
  `--amend --no-edit`; `git status`, `git log --all`, `git diff --cached`, `grep -A`;
  `git checkout`/`git switch` (out of scope); a command whose `git add -A` is inside quotes
  (`echo "git add -A"`, a commit message, the heredoc-in-`$(...)` message Claude Code writes,
  `&&` inside quotes). From the Builder plan: a heredoc body (`cat <<EOF` … `git add -A`),
  `-m -a` and `-mfix-a` (the `a` is the message).
  After the review (Neil's fixes): `cat <<\EOF` and `cat <<-\EOF` with `git add -A` in the body
  (a backslash-quoted delimiter is quoted); a heredoc ends at its delimiter line, so a
  `git add -A` after it is still blocked; the block message for `git add -A 2>&1` (also
  `2>/dev/null`, and `git commit -am x 2>&1`) quotes the git command, `git add -A`, and not
  `git add -A 2` (the redirect's fd cut off from its `>`).
- **Heredoc openers** (fix round 3, from Copilot's review of PR #95): `<<WORD` hides the lines up
  to the delimiter only when it is a real opener, outside single and double quotes and not
  backslash-escaped. Blocked, exit 2, naming P62 and quoting the command: `echo '<<EOF'` /
  `git add -A` / `EOF`; the double-quoted form `echo "<<EOF"`; `echo \<<EOF`; a `git commit -am x`
  under a quoted opener; a `git add -A` after a real heredoc's delimiter line. Allowed, exit 0, no
  output, a `git add -A` in the body of a real heredoc: `cat <<EOF`, `<<-EOF`, `<<'EOF'`,
  `<<"EOF"`, `<<\EOF`, `git commit -F - <<EOF`, an apostrophe inside double quotes before a real
  opener, a quoted opener followed by a real one. An unclosed quote before the `<<` (`echo '<<EOF`):
  fail open, exit 0, one `ada guard:` JSON warning.
- **Comments** (KG-5, fix round 3): a `#` that starts a word outside quotes ends its line, so the
  next line is a real command. Blocked, exit 2, naming P62 and quoting the git command, not the
  comment: `git status # check` / `git add -A`; `echo hi # note` / `git commit -am x`; an
  apostrophe in the comment (`git status # it's here` / `git add -A`); a `<<EOF` in a comment
  (`echo hi # <<EOF` / `git add -A` / `EOF`: not a heredoc); a comment line, then `git add -A`;
  `git add -A # all of it`. Allowed, exit 0, no output: `git add a#b.php` (a `#` inside a word is
  not a comment), `echo "# not a comment" && git status` (inside quotes), `git add src/a.php # stage
  it`, `git add src/a.php # git add -A` / `git status` (the comment's text is not a command),
  `# git add -A` alone.
- **Branch check** (DoD 3, Decisions): any `git commit` (also `--amend`, `-C .`, after
  `git add <file> &&`) is blocked on the `**Branch from:**` and `**PR into:**` branches read from
  `PROJECT.md` as `ada-plan` reads them (one line or two, LF or CRLF), naming the branch and
  saying to commit on the step's branch; `next-release` when there's no `PR into:` line; allowed
  on a step branch, on `add/main-menu`, and on `main`/`next-release` when `PROJECT.md` names other
  branches (`live`, `develop`). Staging by name is allowed on `main`. The repo is the git top
  level of the JSON's `cwd` (a subfolder finds the top level), joined with each `-C`; a linked
  worktree has its own branch.
- **Not onboarded** (DoD 4): no `.claude/team/PROJECT.md` at the repo root (none at all, only
  `.claude/team/` and `.claude/handoff/`, one in a subfolder only, not a git repo): every command
  exits 0 with no output; bad stdin there is silent too.
- **Fail open** (DoD 5, Decisions; fix round 2): exit 0, empty stderr, and on stdout exactly one
  line of JSON, an object whose `systemMessage` starts `ada guard:` (Claude Code shows a
  `systemMessage` to the person), for: no
  `Branch from:` line with a commit on `main` (while `git add -A` is still blocked), detached
  HEAD with a commit (`git add -A` still blocked), empty stdin, text that isn't JSON, cut-off
  JSON, JSON that isn't an object, a Bash payload with no `tool_input` or a non-string command,
  no Python, and `git` itself failing in an onboarded repo (the brief's "git error"; Ada, 17 Dec
  2026: the brief stands). A Write payload and a `cwd` that doesn't exist exit 0 with an empty
  stderr, no block, and on stdout nothing or one such JSON line. A folder outside any git repo is "not onboarded": silent (DoD 4).
- **hooks.json** (DoD 6): valid JSON with a top-level `hooks` object; exactly PreCompact,
  PreToolUse and SessionStart; PreCompact and SessionStart as at the merge base (#93's); one
  PreToolUse command hook, matcher exactly `Bash` (no other tool), run as
  `bash "${CLAUDE_PLUGIN_ROOT}/hooks/<script>"`; loads with `claude plugin validate`.
- **The script** (DoD 8): `bash -n`, LF only, no bash 4 features (a grep for `mapfile`,
  `declare -A`, `${x,,}`, `&>>`, `|&` and the like), and the whole check passing under bash 3.2
  and Python 3.8; committed executable. Generic (Decisions): no PIE-internal names in the script
  or its messages.
- **Nothing changed**: the scratch repos' status and files are as they were (the guard stages
  nothing, writes nothing, makes no `.claude/`), and it never calls `jq`.
- **Docs** (DoD 9): `**P62.` defined once, in `skills/standards/SKILL.md`, titled "Stage files by
  name, and commit only on a step's branch", saying the plugin's hook enforces it; the staging
  sentence in `begin/SKILL.md` and in `begin/pr-gate.md` cites P62; a CHANGELOG Unreleased entry
  for it, with #93's and #94's entries kept; SYSTEM.md What fires when names PreToolUse, the
  script and P62, and no longer says "two hooks, both for compaction"; API.md Hooks names
  PreToolUse, the script and `--decide`, and no longer says every hook never blocks; the README
  describes the guard; `DEVELOPING.md`'s `hooks/` layout line names it (Builder plan). No version change (P31).

## Observe at

The script's output and exit code. On a failure the scratch folder is kept and named: the repos
are under `<scratch>/a dir/` (`p` is the onboarded one; `n` isn't), `<scratch>/in`, `out` and
`err` hold the last run's stdin, stdout and stderr, `<scratch>/all.err` every message the guard
printed, and `<scratch>/hooks.tsv` what `hooks.json` registers (event, the tools it matches,
matcher, command, script).

## Regression

- The compaction hooks' entries in `hooks.json` are unchanged (section A), and
  `tests/functional/05-handoff-files/compaction-hooks.md` still passes.
- Ordinary commands go through silently (sections B and C): the guard runs on every Bash call.
- A repo with the plugin but no `PROJECT.md` gets nothing (section C, DoD 4).
- The staging rule's wording in `begin/SKILL.md` and `pr-gate.md` is still there (section F).
- No version change in the PR (P31, section G).
