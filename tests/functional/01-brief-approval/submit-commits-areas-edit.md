# `ada-brief submit` commits the areas edit in `PROJECT.md` with the brief, on the current branch only

Step I, a fix into PR #53 (smoke test M5 step 1, F-M5b): when a brief needs approval, `ada-brief
submit` makes the step's first commit, so the areas edit `/ada:begin` makes to
`.claude/team/PROJECT.md` (`approval.md`, The areas note) has to go in it. On the current branch,
when `PROJECT.md` has uncommitted changes (staged or not), `submit` commits it in the same "Brief
for approval" commit and prints `with     .claude/team/PROJECT.md` before the `opened`/`updated`
line. With `PROJECT.md` unchanged, behaviour and output are exactly as before. A brief submitted for
another branch (`commit_to`, a plan's brief from the main checkout) never commits the current
checkout's `PROJECT.md`.

- Area: 01 Brief approval (`ada-brief submit`, same-branch and `commit_to` paths); 12 Platforms
  (bash 3.2, Python 3.8)
- Asana: none (branch `fix/area-note-submit-commit`)
- Automate as: none (the Steps block is a self-checking shell script with a stand-in `gh`)
- Last run: 2026-12-03, 91 passed, 0 failed on the host (bash 5.3), bash 3.2.57 and Python 3.8.20 (Docker); break against b2d9e36 fails as expected (21 failed); see the PR

The same file's wording for `/ada:begin` (Session start 11, The brief, `approval.md`'s areas note)
is checked in `tests/functional/08-session-flow/starter-note.md`.

> **P62 note:** from P62, the guard hook blocks these lines when a Claude session types them (`git add -A`, `git add .`, a commit on `main`). When you next edit this script, stage by name and commit on a step branch.

## Precondition

- This checkout (`REPO`), with the change in its working tree, and `BASE` (default `b2d9e36`, the
  tip of `add/brief-approval-by-area` before Step I) in its git. In a container a worktree's git is
  not readable: export the base on the host and pass `BASE_TREE` (Steps, 3).
- `git`, `python3` (3.8+), `mktemp`, `awk`, `diff`, `tar`, `sort`, `cmp`. No network, no GitHub
  login: each case makes a scratch repo with a local bare `origin`, and a stateful stand-in `gh`
  (Python, one PR `https://github.com/o/r/pull/1` in `o/r`, login `Tester`) goes first on the PATH.
  The script runs this checkout's `ada-brief` and the base's by path, never the one on the PATH.
- Each scratch repo: `main` with `PROJECT.md` (`- **Approvers:** @tester`, `- **Trusted:** none`,
  no areas table, so a brief needs approval and `submit` is what Ada runs), `README.md` and a
  `.gitignore` of `.claude/handoff/`, pushed; then the step's branch `add/x` with
  `.claude/handoff/BRIEF.md` for task `T`. The areas edit is the No answer's line,
  `- **Areas:** defaults kept (Tester, 2026-01-01)`, appended to the Brief approval section.
  `README.md` is also modified in every case, as an unrelated change `submit` must leave alone.
  Commit and label times are fixed, so the approval order is the sequence, not the clock.

## Steps

1. Save the block below as `check.sh` in a scratch folder (not in this repo).
2. Run `REPO=<this checkout> bash check.sh`. A few seconds.
3. Under bash 3.2 and Python 3.8 (Docker). Export the base first (`S` is the scratch folder
   holding `check.sh`; the `bash:3.2` image is Alpine, so it adds git, Python, GNU grep and
   diffutils, which needs the network):

   ```sh
   git -C <this checkout> archive -o "$S/base.tar" b2d9e36 plugins/ada CHANGELOG.md .claude/team
   mkdir -p "$S/base" && tar -x -m -C "$S/base" -f "$S/base.tar"
   docker run --rm -v <this checkout>:/repo:ro -v "$S":/s -e REPO=/repo -e BASE_TREE=/s/base bash:3.2 \
     sh -c 'apk add -q --no-cache git python3 grep diffutils >/dev/null && bash /s/check.sh'
   docker run --rm -v <this checkout>:/repo:ro -v "$S":/s -e REPO=/repo -e BASE_TREE=/s/base python:3.8-slim \
     sh -c 'apt-get -qq update >/dev/null && apt-get -qq install -y git >/dev/null && bash /s/check.sh'
   ```

   The `info:` lines at the top name the bash and Python versions. The PASS/FAIL lines are the
   same as on the host.
4. Break it on purpose: run with the base's plugin as the one under test,
   `REPO=<this checkout> PLUGIN=$S/base/plugins/ada bash check.sh`. Every check in sections a,
   a2, a3 and c that names the `with` line or `PROJECT.md` in the commit, or `git status` empty
   for `PROJECT.md`, prints `FAIL`; sections b, d and d2 print `PASS` (the base's behaviour is the
   expected one there), and the `same as the base` checks pass trivially (an `info:` line says
   the script under test is the base's). Section e reads this checkout's docs, so it is as in step 2.

```bash
#!/bin/bash
# Step I: ada-brief submit commits an uncommitted .claude/team/PROJECT.md with the brief, on the
# current branch only, printing "with     .claude/team/PROJECT.md" before opened/updated.
# PASS/FAIL per check; exit 1 if any FAIL, 2 on SETUP FAIL.
# Env: REPO (this checkout), PLUGIN (default $REPO/plugins/ada), BASE (default b2d9e36),
#      BASE_TREE (an export of BASE holding plugins/ada, CHANGELOG.md and .claude/team; default:
#      git archive of BASE from REPO), SH (the bash to run the scripts with; default bash),
#      KEEP=1 (keep the scratch folder).
# bash 3.2 compatible: no mapfile, no [[ =~ ]], no ${x,,}, no associative arrays.
set -u
export LC_ALL=C
REPO=${REPO:-$(git rev-parse --show-toplevel 2>/dev/null)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
BASE=${BASE:-b2d9e36}
SH=${SH:-bash}
for tool in git python3 mktemp awk diff tar sort cmp; do
  command -v $tool >/dev/null 2>&1 || { echo "SETUP FAIL: $tool not found"; exit 2; }
done
W=$(mktemp -d)
if [ "${KEEP:-}" = 1 ]; then echo "info: scratch kept: $W"; else trap 'rm -rf "$W"' EXIT; fi
echo "info: $("$SH" --version | head -1)"
echo "info: $(python3 --version 2>&1)"
setup_fail() { echo "SETUP FAIL: $*"; exit 2; }

if [ -n "${BASE_TREE:-}" ]; then
  BT=$BASE_TREE
else
  mkdir -p "$W/base"
  git -C "$REPO" archive "$BASE" plugins/ada CHANGELOG.md .claude/team | tar -x -C "$W/base" || setup_fail "cannot export $BASE from $REPO"
  BT=$W/base
fi
BP=$BT/plugins/ada
NP=$PLUGIN
for f in "$BP/bin/ada-brief" "$NP/bin/ada-brief" "$BT/CHANGELOG.md" "$BT/.claude/team/API.md" \
         "$BT/.claude/team/SYSTEM.md" "$REPO/CHANGELOG.md" "$REPO/.claude/team/API.md" "$REPO/.claude/team/SYSTEM.md"; do
  [ -f "$f" ] || setup_fail "no $f"
done
cmp -s "$BP/bin/ada-brief" "$NP/bin/ada-brief" && echo "info: the script under test is the base's (the Step I checks must FAIL)"

export HOME="$W/home" GIT_CONFIG_NOSYSTEM=1
mkdir -p "$HOME"
git config --global user.name T
git config --global user.email t@example.invalid
git config --global init.defaultBranch main

fails=0; passes=0
ok()  { if [ "$1" = 0 ]; then echo "PASS $2"; passes=$((passes+1)); else echo "FAIL $2"; fails=$((fails+1)); fi; }
t()   { name=$1; shift; if "$@" >/dev/null 2>&1; then ok 0 "$name"; else ok 1 "$name"; fi; }
not() { ! "$@"; }
at()  { export GIT_COMMITTER_DATE=$1 GIT_AUTHOR_DATE=$1 NOW=$1; }

URL=https://github.com/o/r/pull/1
WITH='with     .claude/team/PROJECT.md'
P=.claude/team/PROJECT.md
DK='- **Areas:** defaults kept (Tester, 2026-01-01)'

# The stand-in gh: one PR (#1) in o/r. State in $GH_STATE/state.json, calls in $GH_STATE/log.
mkdir -p "$W/stub"
cat > "$W/stub/gh" <<'STUB'
#!/usr/bin/env python3
import json, os, sys
D = os.environ['GH_STATE']
P = os.path.join(D, 'state.json')
st = json.load(open(P)) if os.path.exists(P) else {'pr': None, 'labels': [], 'events': [], 'comments': [], 'reviews': []}
a = sys.argv[1:]
open(os.path.join(D, 'log'), 'a').write('gh ' + ' '.join(a) + '\n')
def save():
    json.dump(st, open(P, 'w'))
def body_arg(v):
    return open(v.split('@', 1)[1]).read()
USER = os.environ.get('GH_USER', 'Tester')
URL = 'https://github.com/o/r/pull/1'
if a[:2] == ['auth', 'status']:
    sys.exit(0)
if a[:2] == ['api', 'user']:
    print(USER); sys.exit(0)
if a[:2] == ['repo', 'view']:
    print('o/r'); sys.exit(0)
if a[:2] == ['label', 'create']:
    sys.exit(0)
if a[:2] == ['pr', 'create']:
    st['pr'] = {'head': a[a.index('--head') + 1], 'body': open(a[a.index('--body-file') + 1]).read()}
    save(); print(URL); sys.exit(0)
if a[:2] == ['pr', 'view']:
    rest = a[2:]
    branch = rest[0] if rest and not rest[0].startswith('-') else None
    if st['pr'] is None or (branch is not None and branch != st['pr']['head']):
        sys.stderr.write('no pull requests found\n'); sys.exit(1)
    if '-q' in rest:
        q = rest[rest.index('-q') + 1]
        if q == '.number':
            print(1)
        elif q == '.body':
            print(st['pr']['body'])
        else:
            sys.exit('stub: pr view -q ' + q)
        sys.exit(0)
    print(json.dumps({'number': 1, 'url': URL, 'body': st['pr']['body'], 'labels': [{'name': l} for l in st['labels']], 'author': {'login': USER}}))
    sys.exit(0)
if a[:3] == ['api', '-X', 'PATCH']:
    st['pr']['body'] = body_arg(a[a.index('-F') + 1]); save(); print(URL); sys.exit(0)
if a[:3] == ['api', '-X', 'POST']:
    st['comments'].append({'user': {'login': USER}, 'created_at': os.environ.get('NOW', '2026-01-01T00:00:00Z'), 'body': body_arg(a[a.index('-F') + 1])})
    save(); sys.exit(0)
if a[:3] == ['api', '-X', 'DELETE']:
    name = a[3].rsplit('/', 1)[1]
    if name not in st['labels']:
        sys.exit(1)
    st['labels'].remove(name); save(); sys.exit(0)
if a[0] == 'api' and len(a) == 2:
    path = a[1].split('?')[0]
    out = {
        'repos/o/r/pulls/1': {'number': 1, 'html_url': URL, 'body': st['pr']['body'] if st['pr'] else None, 'labels': [{'name': l} for l in st['labels']], 'user': {'login': USER}},
        'repos/o/r/issues/1/events': st['events'],
        'repos/o/r/pulls/1/reviews': st['reviews'],
        'repos/o/r/pulls/1/comments': [],
        'repos/o/r/issues/1/comments': st['comments'],
    }
    if path not in out:
        sys.exit('stub: api ' + path)
    print(json.dumps(out[path])); sys.exit(0)
sys.exit('stub: unknown gh ' + ' '.join(a))
STUB
chmod +x "$W/stub/gh"

# admin label <name> <login> <time>: the approver adds a label, as GitHub would record it.
admin() { python3 - "$D/state/state.json" "$@" <<'PY'
import json, sys
p, op = sys.argv[1], sys.argv[2]; st = json.load(open(p))
if op == 'label':
    name, who, when = sys.argv[3:6]
    if name not in st['labels']: st['labels'].append(name)
    st['events'].append({'event': 'labeled', 'label': {'name': name}, 'actor': {'login': who}, 'created_at': when})
json.dump(st, open(p, 'w'))
PY
}
labels() { python3 -c "import json,sys; print(','.join(json.load(open(sys.argv[1]))['labels']))" "$D/state/state.json"; }

# brief <file> <branch> <title> <outcome>
brief() {
cat > "$1" <<EOF
# Brief — $3

Branch: $2

## Outcome

$4

## Decisions

- Decision one.

## Constraints

- Platforms: any.
- Out of scope: other things.

## Definition of done

- [ ] It works.

## Amendments

| Date | What changed (old → new) | Why (evidence) | Re-approval | Agreed by |
|---|---|---|---|---|
| | | | | |
EOF
}

# mkrepo <dir>: sets D, R (the scratch repo, on add/x from main) and O (its bare origin).
mkrepo() {
  D=$1; R=$D/r; O=$D/origin.git
  mkdir -p "$D/state"
  git init -q --bare "$O" || setup_fail "$D: bare origin"
  git init -q "$R" && git -C "$R" symbolic-ref HEAD refs/heads/main || setup_fail "$D: scratch repo"
  mkdir -p "$R/.claude/team" "$R/.claude/handoff"
  printf '# Scratch\n\n## Brief approval\n\n- **Approvers:** @tester\n- **Trusted:** none\n' > "$R/$P"
  printf 'Thanks for your order.\n' > "$R/README.md"
  printf '.claude/handoff/\n' > "$R/.gitignore"
  at 2026-01-01T09:00:00Z
  { git -C "$R" add -A && git -C "$R" commit -qm init && git -C "$R" remote add origin "$O" \
    && git -C "$R" push -q origin main && git -C "$R" checkout -qb add/x; } >/dev/null 2>&1 || setup_fail "$D: first commit and push"
  brief "$R/.claude/handoff/BRIEF.md" add/x 'T: Test thing' 'It works. BRIEF-MARKER'
}
areas_edit() { printf '%s\n' "$DK" >> "$R/$P"; }
readme_edit() { printf 'Thanks, your order is in.\n' > "$R/README.md"; }

# sub <plugin dir> <args...>: that plugin's ada-brief in $R with the stand-in gh; stdout to
# $D/out, stderr to $D/err, the exit code to $D/rc.
sub() {
  pl=$1; shift
  (cd "$R" && PATH="$W/stub:$PATH" GH_STATE="$D/state" "$SH" "$pl/bin/ada-brief" "$@") > "$D/out" 2> "$D/err"
  echo $? > "$D/rc"
}
rc()    { cat "$D/rc"; }
show()  { echo "info: $1: exit $(rc); stdout: $(tr '\n' '|' < "$D/out")"; }
line()  { sed -n "$1p" "$D/out"; }
nowith() { cat "$D/out" "$D/err" | grep -q '^with '; }
files_of()    { git -C "$R" show --name-only --format= "$1" | sed '/^$/d' | sort; }
files_range() { git -C "$R" log --name-only --format= "$1" | sed '/^$/d' | sort -u; }
committed_has() { git -C "$R" show "$1:$P" | grep -qF -- "$2"; }
brief_has()     { git -C "$R" show "$1" | grep -qF -- "$2"; }
has_file()      { files_range "$1" | grep -qxF -- "$2"; }
outside_briefs() { files_range "$1" | grep -qv '^\.claude/briefs/'; }

# with_checks <case> <HEAD before> <the line expected right after the with line> <brief marker>
with_checks() {
  L=$1; before=$2; next=$3; mark=$4
  t "$L: exits 0" test "$(rc)" = 0
  t "$L: prints '$WITH' exactly once, on stdout" test "$(grep -cFx -- "$WITH" "$D/out")" = 1
  n=$(grep -nFx -- "$WITH" "$D/out" | head -1 | cut -d: -f1); n=${n:-0}
  t "$L: the line right after it is '$next'" test "$n" -gt 0 -a "$(line $((n+1)))" = "$next"
  t "$L: one new commit on add/x" test "$(git -C "$R" rev-list --count "$before..HEAD")" = 1
  t "$L: that commit lists exactly .claude/briefs/T.md and $P" test "$(files_of HEAD | tr '\n' ' ')" = ".claude/briefs/T.md $P "
  t "$L: the committed brief is this BRIEF.md" brief_has HEAD:.claude/briefs/T.md "$mark"
  t "$L: the committed PROJECT.md has the areas edit" committed_has HEAD "$DK"
  t "$L: pushed: origin's add/x is HEAD" test "$(git -C "$O" rev-parse add/x 2>/dev/null)" = "$(git -C "$R" rev-parse HEAD)"
  t "$L: git status --short is then empty for PROJECT.md" test -z "$(git -C "$R" status --short -- "$P")"
  t "$L: README.md is left modified and not committed" test "$(git -C "$R" status --short -- README.md)" = " M README.md"
}

echo "== a. Same branch, new PR, PROJECT.md changed, not staged (DoD 1)"
mkrepo "$W/a"; areas_edit; readme_edit
before=$(git -C "$R" rev-parse HEAD)
at 2026-01-01T10:00:00Z; sub "$NP" submit T main; show a
with_checks a "$before" "opened   $URL" BRIEF-MARKER

echo "== a2. The same, with the PROJECT.md change staged (DoD 1; Decisions: staged or not)"
mkrepo "$W/a2"; areas_edit; readme_edit; git -C "$R" add -- "$P"
before=$(git -C "$R" rev-parse HEAD)
at 2026-01-01T10:00:00Z; sub "$NP" submit T main; show a2
with_checks a2 "$before" "opened   $URL" BRIEF-MARKER

echo "== a3. The same, staged and then edited again: the working tree's PROJECT.md is committed (DoD 1: status then empty)"
mkrepo "$W/a3"; areas_edit; git -C "$R" add -- "$P"; printf '<!-- edited after staging -->\n' >> "$R/$P"; readme_edit
before=$(git -C "$R" rev-parse HEAD)
at 2026-01-01T10:00:00Z; sub "$NP" submit T main; show a3
with_checks a3 "$before" "opened   $URL" BRIEF-MARKER
t "a3: the committed PROJECT.md has the edit made after staging too" committed_has HEAD '<!-- edited after staging -->'

echo "== b. Same branch, new PR, PROJECT.md unchanged: as before (DoD 2)"
mkrepo "$W/b"; readme_edit
before=$(git -C "$R" rev-parse HEAD)
at 2026-01-01T10:00:00Z; sub "$NP" submit T main; show b
t "b: exits 0" test "$(rc)" = 0
t "b: no line starts 'with ' (stdout or stderr)" not nowith
t "b: the first line is 'opened   $URL'" test "$(line 1)" = "opened   $URL"
t "b: one new commit on add/x" test "$(git -C "$R" rev-list --count "$before..HEAD")" = 1
t "b: that commit lists only .claude/briefs/T.md" test "$(files_of HEAD | tr '\n' ' ')" = ".claude/briefs/T.md "
t "b: git status --short is empty for PROJECT.md" test -z "$(git -C "$R" status --short -- "$P")"
t "b: README.md is left modified and not committed" test "$(git -C "$R" status --short -- README.md)" = " M README.md"
files_of HEAD > "$D/files"
mkrepo "$W/b0"; readme_edit
at 2026-01-01T10:00:00Z; sub "$BP" submit T main; show "b, base"
files_of HEAD > "$D/files"
t "b: stdout the same as the base's" cmp -s "$W/b/out" "$W/b0/out"
t "b: exit code the same as the base's" cmp -s "$W/b/rc" "$W/b0/rc"
t "b: the commit's files the same as the base's" cmp -s "$W/b/files" "$W/b0/files"

echo "== c. Same branch, an existing approved PR, PROJECT.md changed before the resubmit (DoD 1; Decisions: before the opened/updated line)"
mkrepo "$W/c"
at 2026-01-01T10:00:00Z; sub "$NP" submit T main; show "c, first submit"
t "c: the first submit (PROJECT.md clean) opens the PR" test "$(line 1)" = "opened   $URL"
admin label brief-approved Tester 2026-01-01T11:00:00Z
at 2026-01-01T11:10:00Z
brief "$R/.claude/handoff/BRIEF.md" add/x 'T: Test thing' 'It works, and better. BRIEF-MARKER-2'
areas_edit; readme_edit
before=$(git -C "$R" rev-parse HEAD)
sub "$NP" submit T main; show "c, resubmit"
with_checks c "$before" "updated  $URL (approval kept)" BRIEF-MARKER-2
t "c: the brief-approved label is still on the PR" test "$(labels)" = brief-approved

# setup_d <dir> <staged: 0|1>: on add/x, a plan-folder brief for T2 and the branch add/y from main
# (not checked out), PROJECT.md and README.md changed. Sets XB and YB (the two branches before).
setup_d() {
  mkrepo "$1"
  git -C "$R" branch add/y main
  mkdir -p "$R/.claude/handoff/plan"
  brief "$R/.claude/handoff/plan/T2.md" add/y 'T2: Part two' 'Part two works. PLAN-MARKER'
  areas_edit; readme_edit
  [ "$2" = 1 ] && git -C "$R" add -- "$P"
  XB=$(git -C "$R" rev-parse add/x); YB=$(git -C "$R" rev-parse add/y)
}
# other_checks <case> <PROJECT.md's git status --short code>
other_checks() {
  L=$1; st=$2
  t "$L: exits 0" test "$(rc)" = 0
  t "$L: no line starts 'with ' (stdout or stderr)" not nowith
  t "$L: the first line is 'opened   $URL'" test "$(line 1)" = "opened   $URL"
  t "$L: still on add/x, its HEAD unchanged" test "$(git -C "$R" symbolic-ref --short HEAD)" = add/x -a "$(git -C "$R" rev-parse add/x)" = "$XB"
  t "$L: add/y has a new commit" test "$(git -C "$R" rev-list --count "$YB..add/y")" -ge 1
  t "$L: add/y's new commits hold .claude/briefs/T2.md" has_file "$YB..add/y" .claude/briefs/T2.md
  t "$L: add/y's new commits list nothing outside .claude/briefs/ (no PROJECT.md)" not outside_briefs "$YB..add/y"
  t "$L: add/y's PROJECT.md has no areas edit" not committed_has add/y "$DK"
  t "$L: pushed: origin's add/y is add/y" test "$(git -C "$O" rev-parse add/y 2>/dev/null)" = "$(git -C "$R" rev-parse add/y)"
  t "$L: the checkout's PROJECT.md still has the areas edit" grep -qF -- "$DK" "$R/$P"
  t "$L: git status --short for PROJECT.md is still '$st $P'" test "$(git -C "$R" status --short -- "$P")" = "$st $P"
}

echo "== d. Another branch (commit_to), the checkout's PROJECT.md changed, not staged (DoD 3)"
setup_d "$W/d" 0
at 2026-01-01T10:00:00Z; sub "$NP" submit T2 main add/y; show d
other_checks d ' M'
files_range "$YB..add/y" > "$D/files"

echo "== d2. The same, with the PROJECT.md change staged: it stays staged (DoD 3)"
setup_d "$W/d2" 1
at 2026-01-01T10:00:00Z; sub "$NP" submit T2 main add/y; show d2
other_checks d2 'M '

echo "== d3. The other-branch path is as before (Decisions: commit_to unchanged)"
setup_d "$W/d0" 0
at 2026-01-01T10:00:00Z; sub "$BP" submit T2 main add/y; show "d, base"
files_range "$YB..add/y" > "$D/files"
t "d3: stdout the same as the base's" cmp -s "$W/d/out" "$W/d0/out"
t "d3: exit code the same as the base's" cmp -s "$W/d/rc" "$W/d0/rc"
t "d3: add/y's new commits list the same files as the base's" cmp -s "$W/d/files" "$W/d0/files"

echo "== s. Static: bash -n, and nothing beyond bash 3.2 in what the step adds (DoD 6; S100)"
t "s: bash -n on bin/ada-brief (under $("$SH" --version | head -1 | cut -c1-40))" "$SH" -n "$NP/bin/ada-brief"
added() { diff "$1" "$2" | sed -n 's/^> //p'; }
added "$BP/bin/ada-brief" "$NP/bin/ada-brief" > "$W/added.sh"
echo "info: lines added to bin/ada-brief: $(grep -c . "$W/added.sh")"
t "s: S100: no bash 4+ construct in the added lines (mapfile, readarray, declare/local -A or -n, \${x,,}, \${x^^}, \${x@Q}, ;;&, |&, &>>, coproc, wait -n)" \
  not grep -qE 'mapfile|readarray|(declare|local) -[a-zA-Z]*[An]|\$\{[A-Za-z_][A-Za-z0-9_]*(,,?|\^\^?)\}|\$\{[A-Za-z_][A-Za-z0-9_]*@[QEPAaKku]\}|;;&|\|&|&>>|coproc|wait -n' "$W/added.sh"

echo "== e. API.md, the .claude/briefs/ row, CHANGELOG (DoD 7; Constraints; S105; P31)"
grep -E '^\| `submit ' "$REPO/.claude/team/API.md" > "$W/api.row"
t "e: API.md has one submit row" test "$(grep -c . "$W/api.row")" = 1
t "e: the submit row names the with line (with     .claude/team/PROJECT.md)" grep -qE 'with +\.claude/team/PROJECT\.md' "$W/api.row"
t "e: the submit row says when: PROJECT.md with uncommitted changes" \
  grep -qE 'PROJECT\.md[^|]{0,200}(uncommitted|modified|unstaged|staged)|(uncommitted|modified|unstaged|staged)[^|]{0,200}PROJECT\.md' "$W/api.row"
{ added "$BT/.claude/team/API.md" "$REPO/.claude/team/API.md"; added "$BT/.claude/team/SYSTEM.md" "$REPO/.claude/team/SYSTEM.md"; } | grep -F '.claude/briefs/' > "$W/briefs.rows"
t "e: a changed .claude/briefs/ file row (API.md or SYSTEM.md) says submit also commits PROJECT.md" grep -q 'PROJECT\.md' "$W/briefs.rows"
unrel() { awk '/^## /{u=($0 ~ /^## Unreleased/); next} u' "$1"; }
rest()  { awk '/^## [0-9]/{p=1} p' "$1"; }
unrel "$BT/CHANGELOG.md" > "$W/u.old"; unrel "$REPO/CHANGELOG.md" > "$W/u.new"
rest "$BT/CHANGELOG.md" > "$W/r.old"; rest "$REPO/CHANGELOG.md" > "$W/r.new"
added "$W/u.old" "$W/u.new" | tr '\n' ' ' > "$W/cl.add"
t "e: CHANGELOG's Unreleased section changed" not cmp -s "$W/u.old" "$W/u.new"
t "e: everything from the first release heading on is as before" cmp -s "$W/r.old" "$W/r.new"
t "e: the added text names submit and PROJECT.md" sh -c "grep -q 'submit' '$W/cl.add' && grep -q 'PROJECT\\.md' '$W/cl.add'"
t "e: folded into an existing entry (the same number of top-level bullets under Unreleased)" test "$(grep -c '^- ' "$W/u.new")" = "$(grep -c '^- ' "$W/u.old")"
t "e: still one Brief approval by area bullet under Unreleased" test "$(grep -c '^- \*\*Brief approval by area\.\*\*' "$W/u.new")" = 1
t "e: P31: CHANGELOG's ## headings as before" test "$(grep '^## ' "$REPO/CHANGELOG.md")" = "$(grep '^## ' "$BT/CHANGELOG.md")"
t "e: P31: plugin.json as before" cmp -s "$NP/.claude-plugin/plugin.json" "$BP/.claude-plugin/plugin.json"

echo "$passes passed, $fails failed"
[ "$fails" = 0 ]
```

## Expected

Every line `PASS`, last line `<n> passed, 0 failed`, exit 0, on the host and in both containers.
The break (step 4) fails as it says. Put the `info:` lines in the Run record.

Sources: Step I's brief: Decisions (F-M5b: same-branch path only; `PROJECT.md` with uncommitted
changes, staged or not, goes in the same "Brief for approval" commit; one line,
`with     .claude/team/PROJECT.md`, before the `opened`/`updated` line; no `PROJECT.md` change:
behaviour and output exactly as now; the `commit_to` path unchanged), Constraints (S100; `API.md`'s
`submit` row and the `.claude/briefs/` file row; the CHANGELOG folded into the Brief approval by
area entry, S105), Definition of Done 1, 2, 3, 6 and 7. `API.md`, `ada-brief submit` (`opened
<url>`, `updated  <url> (approval kept)`); `SYSTEM.md`, `submit` (same branch: copy, commit only
those paths, push; another branch: `commit_to` through a throwaway index).

## Observe at

The script's output and exit code. With `KEEP=1` the scratch folder stays: each case's folder
holds `out`, `err`, `rc`, `state/log` (every `gh` call) and the scratch repo `r` (`git log
--stat`, `git status --short`).

## Regression

Sections b and d3 compare the unchanged paths with the base's script line for line. The rest of
`submit` (approval kept or reset, the PR comment, labels) is covered by
`tests/functional/01-brief-approval-areas/submit-and-status-offline-stub-gh.md` and
`01-brief-approval/area-labels.md`, both run with a clean `PROJECT.md`; `submit` from a subfolder
and the plan folder by `01-brief-approval/submit-from-subfolder.md`.
