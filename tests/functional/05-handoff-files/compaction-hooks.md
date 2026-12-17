# The compaction hooks: a snapshot in CHECKPOINT.md, summary instructions, and a reminder after `/compact`

Unit E, "Checkpoint across compaction". The plugin's first hooks, registered in
`plugins/ada/hooks/hooks.json`: PreCompact (`manual`, `auto`) writes a `## Snapshot before
compaction` section into `.claude/handoff/CHECKPOINT.md` and prints instructions for the
compaction summary; SessionStart (`compact`) prints a reminder to re-read the checkpoint and the
brief. This script runs the hooks the way Claude Code does, from `hooks.json`, with hook JSON on
stdin, in scratch repos. The live `/compact` session is the dry run in
`compact-session-dry-run.md`.

- Area: 05 Handoff files; 08 Session flow (the checkpoint `ada-worktree check` reads); 11 Templates
  (the CHECKPOINT template); 12 Platforms (bash 3.2, Python 3.8, a path with a space, CRLF)
- Asana: https://app.asana.com/1/100438094841948/project/100438094841951/task/1219916804940817
- Automate as: none (the Steps block is a self-checking shell script; the repo has no test harness)
- Last run: 17 Dec 2026, 192 PASS, 0 failed locally (see the PR)

## Precondition

- This checkout (`REPO`) with the change in it, and `origin/next-release` fetched (section F
  compares with the merge base of `origin/next-release` and HEAD).
- `git`, `python3` (3.8+), `awk`, `cmp`, `cksum`, `mktemp`, `touch -t`. `claude` on the PATH for
  the `claude plugin validate` check (it prints `SKIP` without it).
- Run as a normal user, not root: the unwritable-checkpoint check needs file permissions to hold
  (it prints `SKIP` as root, as in the Docker runs).
- The script makes its own scratch repos under a temporary folder and never touches this checkout.
  It unsets `CLAUDE_PROJECT_DIR` first, so a hook run from inside a Claude session can't find the
  real project. It runs the hooks from a copy of the plugin in a folder whose name has a space.
- `jq` is replaced by a stand-in on the hooks' PATH that records any call: the brief says the
  hooks use no `jq`.

## Steps

1. Save the block below as `check.sh` in a scratch folder (not in this repo).
2. Run it and keep the output: `REPO=<this checkout> bash check.sh`.
3. Run it under bash 3.2 and under Python 3.8, as in "bash 3.2 and Python 3.8" below.
4. Break it on purpose, once: copy `plugins/ada` to a scratch folder, make every SessionStart
   matcher in the copy's `hooks/hooks.json` match everything:

   ```sh
   python3 -c 'import json,sys; p=sys.argv[1]; d=json.load(open(p))
   for e in d["hooks"]["SessionStart"]: e["matcher"]="*"
   json.dump(d,open(p,"w"),indent=2)' <copy>/hooks/hooks.json
   ```

   and run `REPO=<this checkout> PLUGIN=<the copy> bash check.sh`. It must print `FAIL` for
   "no SessionStart hook runs on startup, resume or clear" and exit 1.
5. Break it a second way: in another scratch copy of `plugins/ada`, replace the script that
   `hooks.json` names for PreCompact with one that blocks
   (`printf '#!/bin/sh\nexit 2\n' > <copy>/hooks/<that script>`), and run with `PLUGIN=<the copy>`.
   It must print `FAIL` for the exit code, the snapshot and the instructions, and exit 1.

```bash
#!/bin/bash
# The compaction hooks (Unit E). Prints PASS/FAIL/SKIP per check; exits 1 if any FAIL.
# Env: REPO (this checkout), PLUGIN (plugin under test, default $REPO/plugins/ada),
# BASE (default: merge base of origin/next-release and HEAD),
# SH (the bash to run each hook command's leading `bash` with, e.g. /bin/bash; default empty:
# the command runs as Claude Code runs it, with the bash on the PATH).
set -u
unset CLAUDE_PROJECT_DIR CLAUDE_PLUGIN_ROOT   # a hook must never find the real project
REPO=${REPO:-$(git rev-parse --show-toplevel)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
SH=${SH:-}
TAB=$(printf '\t')
W=$(mktemp -d)
export GIT_CEILING_DIRECTORIES=$W             # scratch folders are never inside another repo
S="$W/a dir"; mkdir -p "$S"
mkdir -p "$W/plug in"; cp -R "$PLUGIN" "$W/plug in/ada"; PR="$W/plug in/ada"
mkdir -p "$W/bin"; printf '#!/bin/sh\necho called >> "%s"\nexit 127\n' "$W/jq.log" > "$W/bin/jq"; chmod +x "$W/bin/jq"
H=.claude/handoff
fails=0; badrc=0; runs=0
: > "$W/all.out"
ok()   { if [ "$1" = 0 ]; then echo "PASS $2"; else echo "FAIL $2"; fails=$((fails+1)); fi; }
t()    { name=$1; shift; if "$@" >/dev/null 2>&1; then ok 0 "$name"; else ok 1 "$name"; fi; }
not()  { ! "$@"; }
eq()   { test "$1" = "$2"; }
same() { cmp -s "$1" "$2"; }
empty() { test ! -s "$1"; }
has_flag() { case ",$1," in *",$2,"*) return 0;; esac; return 1; }
mkrepo() { # mkrepo DIR [BRANCH]: a repo with .claude/handoff/ ignored, on BRANCH
  mkdir -p "$1" && git -C "$1" init -q && printf '.claude/handoff/\n' > "$1/.gitignore" &&
  git -C "$1" add .gitignore && git -C "$1" -c user.name=t -c user.email=t@example.invalid commit -q -m init &&
  git -C "$1" checkout -q -b "${2:-add/scratch-step}"; }
ckpt() { # ckpt DIR BRANCH: a filled-in checkpoint, as Ada writes it
  mkdir -p "$1/$H"
  cat > "$1/$H/CHECKPOINT.md" <<EOF
# Checkpoint

Read this before anything else. Written by Ada at the end of every session.

- Written: 1 Jan 2020
- Step: Step 3 — Scratch step (Asana 123)
- Plan: none
- Branch: $2
- Worktree: none

## Where we stopped

Brief agreed. Build started — Bob on part 2 of 4.

## Decided this session

- Keep the cut-off at 14:00.

## Still open

None.

## Resume prompt

\`/ada:pickup\`

## Leftovers on the local site

None.
EOF
}
oldsnap() { # put an earlier snapshot section before "## Leftovers on the local site"
  awk '/^## Leftovers on the local site/ {print "## Snapshot before compaction"; print ""; print "- OLD-SNAPSHOT-MARKER"; print ""} {print}' \
    "$1/$H/CHECKPOINT.md" > "$W/tmp" && cat "$W/tmp" > "$1/$H/CHECKPOINT.md"; }
crlf() { awk '{printf "%s\r\n", $0}' "$1" > "$W/tmp" && cat "$W/tmp" > "$1"; }
pcin() { python3 -c 'import json,sys; print(json.dumps({"session_id":"t","transcript_path":"/nonexistent/t.jsonl","cwd":sys.argv[2],"hook_event_name":"PreCompact","trigger":sys.argv[1],"custom_instructions":""}))' "$1" "$2" > "$3"; }
ssin() { python3 -c 'import json,sys; print(json.dumps({"session_id":"t","transcript_path":"/nonexistent/t.jsonl","cwd":sys.argv[1],"hook_event_name":"SessionStart","source":"compact"}))' "$1" > "$2"; }
# The snapshot section (from its heading to the next # or ## heading outside a code fence), and
# the rest of the file without it, CR stripped and blank lines collapsed.
SNAP_AWK='{l=$0; sub(/\r$/,"",l)} p && !fz && l ~ /^##? / {p=0} !p && l ~ /^## Snapshot before compaction[ \t]*$/ {p=1; fz=0; if (want) print l; next} p && l ~ /^[ \t]*(```|~~~)/ {fz=!fz}'
snap() { awk -v want=1 "$SNAP_AWK"' p {print l}' "$1"; }
norm() { awk '/^[ \t]*$/ {if (n) b=1; next} {if (b) print ""; b=0; n=1; print}'; }
rest() { awk -v want=0 "$SNAP_AWK"' !p {print l}' "$1" | norm; }
heads() { grep -c '^## Snapshot before compaction[[:space:]]*$' "$1"; }
noleft() { test "$(find "$1/$H" -maxdepth 1 -name '.CHECKPOINT.*' | wc -l | tr -d ' ')" = 0; }   # no temp file left in the handoff folder
modeof() { ls -l "$1" | cut -c1-10; }
files_sum() { (cd "$1" && find . -path ./.git -prune -o -type f ! -path "./$H/CHECKPOINT.md" -exec cksum {} + | sort); }
# hook EVENT VALUE STDIN RUN_DIR PROJECT_DIR|"": runs every command hooks.json registers for
# EVENT whose matcher matches VALUE, as Claude Code does. Output in $W/out, $W/err, $W/rc, $W/n.
hook() {
  : > "$W/out"; : > "$W/err"; r=0; n=0
  while IFS=$TAB read -r e f c s <&3; do
    [ "$e" = "$1" ] || continue
    has_flag "$f" "$2" || continue
    n=$((n+1))
    ( cd "$4" || exit 99
      unset CLAUDE_PROJECT_DIR
      if [ -n "$5" ]; then CLAUDE_PROJECT_DIR=$5; export CLAUDE_PROJECT_DIR; fi
      cmd=$c; if [ -n "$SH" ]; then case $c in "bash "*) cmd="$SH ${c#bash }";; esac; fi
      CLAUDE_PLUGIN_ROOT=$PR PATH="$W/bin:$PATH" bash -c "$cmd" < "$3" ) >> "$W/out" 2>> "$W/err" || r=$?
  done 3< "$W/hooks.tsv"
  echo "$r" > "$W/rc"; echo "$n" > "$W/n"
  runs=$((runs+1)); [ "$r" = 0 ] || badrc=$((badrc+1))
  cat "$W/out" >> "$W/all.out"
}
rc() { cat "$W/rc"; }
nrun() { cat "$W/n"; }
ran0() { test "$(nrun)" -ge 1 && test "$(rc)" = 0; }   # a hook ran, and every one exited 0
nfiles() { snap "$1" | grep -Eo 'f[0-9]{2}\.txt' | sort -u | awk 'END {print NR}'; }
count_line() { snap "$1" | grep -Ev 'f[0-9]{2}\.txt' | grep -Eq "(^|[^0-9:])$2([^0-9:]|$)"; }

# A. hooks.json registers PreCompact (manual, auto) and SessionStart (compact), and loads.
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
vals = ["manual", "auto", "compact", "startup", "resume", "clear"]
def m(p, x):
    if p is None or p in ("", "*") or p == x:
        return True
    try:
        return re.search(p, x) is not None
    except re.error:
        return False
for ev, entries in data["hooks"].items():
    if not isinstance(entries, list):
        print("%s\t-\tBADENTRIES\t-" % ev); continue
    for ent in entries:
        if not isinstance(ent, dict):
            print("%s\t-\tBADENTRIES\t-" % ev); continue
        flags = ",".join(v for v in vals if m(ent.get("matcher"), v)) or "-"
        for h in ent.get("hooks") or []:
            if not isinstance(h, dict) or h.get("type") != "command":
                print("%s\t%s\tNOTCOMMAND\t-" % (ev, flags)); continue
            c = h.get("command", "")
            exp = re.sub(r'\$\{CLAUDE_PLUGIN_ROOT\}|\$CLAUDE_PLUGIN_ROOT\b', lambda _: root, c)
            try:
                words = shlex.split(exp)
                script = words[1] if len(words) == 2 and words[0] == "bash" else "-"
            except Exception:
                script = "-"
            print("%s\t%s\t%s\t%s" % (ev, flags, c, script))
PY
t "hooks.json exists, is JSON, and has a top-level \"hooks\" object" test $? = 0
# PreToolUse is the guard's (P62, tests/functional/18-guard-hook/), checked there.
t "hooks.json registers PreCompact and SessionStart, and no PostCompact" \
  sh -c 'cut -f1 "$1" | grep -qx PreCompact && cut -f1 "$1" | grep -qx SessionStart && ! cut -f1 "$1" | grep -qx PostCompact' _ "$W/hooks.tsv"
t "every hook is a command hook" not grep -Eq "${TAB}(NOTCOMMAND|BADENTRIES)${TAB}" "$W/hooks.tsv"
t "a PreCompact hook runs for trigger manual" sh -c 'awk -F"\t" "\$1==\"PreCompact\"" "$1" | cut -f2 | grep -Eq "(^|,)manual(,|$)"' _ "$W/hooks.tsv"
t "a PreCompact hook runs for trigger auto" sh -c 'awk -F"\t" "\$1==\"PreCompact\"" "$1" | cut -f2 | grep -Eq "(^|,)auto(,|$)"' _ "$W/hooks.tsv"
t "a SessionStart hook runs for source compact" sh -c 'awk -F"\t" "\$1==\"SessionStart\"" "$1" | cut -f2 | grep -Eq "(^|,)compact(,|$)"' _ "$W/hooks.tsv"
t "no SessionStart hook runs on startup, resume or clear" \
  not sh -c 'awk -F"\t" "\$1==\"SessionStart\"" "$1" | cut -f2 | grep -Eq "(^|,)(startup|resume|clear)(,|$)"' _ "$W/hooks.tsv"
while IFS=$TAB read -r e f c s <&3; do
  rel=${s#"$PR"/}
  t "$e: command is bash \"\${CLAUDE_PLUGIN_ROOT}/hooks/<script>\" ($c)" python3 -c 'import re,sys
sys.exit(0 if re.fullmatch(r"bash \"\$\{CLAUDE_PLUGIN_ROOT\}/hooks/[^\"/]+\"", sys.argv[1]) else 1)' "$c"
  t "$e: the script it runs is under hooks/ ($rel)" sh -c 'case "$1" in "$2"/hooks/?*) exit 0;; esac; exit 1' _ "$s" "$PR"
  t "$e: $rel exists and is executable" test -f "$s" -a -x "$s"
  t "$e: bash -n $rel" sh -c 'test -f "$1" && bash -n "$1" < /dev/null' _ "$s"
done 3< "$W/hooks.tsv"
if command -v claude >/dev/null 2>&1; then
  claude plugin validate "$PLUGIN" > "$W/validate.txt" 2>&1; v=$?
  t "claude plugin validate exits 0" test "$v" = 0
  t "claude plugin validate says Validation passed" grep -q 'Validation passed' "$W/validate.txt"
else
  echo "SKIP claude plugin validate (no claude on the PATH)"
fi

# B. PreCompact on a filled-in checkpoint, then SessionStart, then PreCompact again (auto) with no
#    write by Ada in between, then Ada's update and PreCompact a third time (manual).
#    67 untracked files: 20 listed, 47 counted. "Changed since the checkpoint was last written"
#    means since Ada last wrote it: the hook's own write doesn't count (Ada, 16 Dec).
P1="$S/p1"; mkrepo "$P1"; ckpt "$P1" add/scratch-step
for f in BRIEF REVIEW-REQUEST FINDINGS TEST-PLAN BUILD-LOG; do printf '# %s\n' "$f" > "$P1/$H/$f.md"; done
i=1; while [ $i -le 67 ]; do printf 'x\n' > "$P1/$(printf 'f%02d.txt' $i)"; i=$((i+1)); done
touch -t 202001010000 "$P1/$H/CHECKPOINT.md"
touch -t 201901010000 "$P1/$H/BRIEF.md" "$P1/$H/REVIEW-REQUEST.md" "$P1/$H/FINDINGS.md"
cp "$P1/$H/CHECKPOINT.md" "$W/p1.orig"
files_sum "$P1" > "$W/p1.sum"
pcin manual "$P1" "$W/in"
hook PreCompact manual "$W/in" "$P1" "$P1"
cp "$W/out" "$W/p1.out"
C=$P1/$H/CHECKPOINT.md
t "PreCompact manual: at least one hook ran" test "$(nrun)" -ge 1
t "PreCompact manual: a hook ran and exited 0" ran0
t "PreCompact manual: one snapshot section" eq "$(heads "$C")" 1
snap "$C" > "$W/snap1"
t "snapshot: names the trigger (manual)" grep -qw manual "$W/snap1"
t "snapshot: has a time (HH:MM)" grep -Eq '[0-9]{1,2}:[0-9]{2}' "$W/snap1"
t "snapshot: has the year" grep -q "$(date +%Y)" "$W/snap1"
t "snapshot: names the branch (add/scratch-step)" grep -qF 'add/scratch-step' "$W/snap1"
t "snapshot: git status capped at 20 files (of 67)" eq "$(nfiles "$C")" 20
t "snapshot: counts the 47 files not listed" count_line "$C" 47
t "snapshot: lists TEST-PLAN.md (changed since the checkpoint)" grep -qF 'TEST-PLAN.md' "$W/snap1"
t "snapshot: lists BUILD-LOG.md (changed since the checkpoint)" grep -qF 'BUILD-LOG.md' "$W/snap1"
t "snapshot: does not list BRIEF.md (older than the checkpoint)" not grep -qF 'BRIEF.md' "$W/snap1"
t "snapshot: does not list REVIEW-REQUEST.md or FINDINGS.md (older)" not grep -Eq 'REVIEW-REQUEST\.md|FINDINGS\.md' "$W/snap1"
rest "$W/p1.orig" > "$W/p1.rest0"; rest "$C" > "$W/p1.rest1"
t "the rest of the checkpoint is unchanged" same "$W/p1.rest0" "$W/p1.rest1"
files_sum "$P1" > "$W/p1.sum1"
t "no file but CHECKPOINT.md changed (outside .git)" same "$W/p1.sum" "$W/p1.sum1"
# The summary instructions (stdout).
O=$W/p1.out
t "instructions: printed" test -s "$O"
t "instructions: under 10,000 characters" test "$(wc -c < "$O")" -lt 10000
t "instructions: name .claude/handoff/CHECKPOINT.md" grep -qF '.claude/handoff/CHECKPOINT.md' "$O"
t "instructions: name BRIEF.md" grep -qF 'BRIEF.md' "$O"
t "instructions: say to re-read them after compaction" grep -Eqi 're-?read|read (them|both|it) again' "$O"
t "instructions: keep the step" grep -qi 'step' "$O"
t "instructions: keep the branch" grep -qi 'branch' "$O"
t "instructions: keep decisions" grep -qi 'decision' "$O"
t "instructions: keep open questions" grep -Eqi 'question|open' "$O"
t "instructions: keep the next action" grep -qi 'next' "$O"
t "instructions: plain text, not JSON" not sh -c 'tr -d " \t\r\n" < "$1" | grep -q "^{"' _ "$O"
t "instructions: general wording (no project names)" not grep -Eqi 'ada-and-friends|Unit E|precompact-hook' "$O"
echo "INFO instructions: $(wc -l < "$O" | tr -d ' ') lines, $(wc -c < "$O" | tr -d ' ') bytes; stderr $(wc -c < "$W/err" | tr -d ' ') bytes"
# SessionStart (compact) in the same project.
cp "$C" "$W/p1.after1"
ssin "$P1" "$W/in"
hook SessionStart compact "$W/in" "$P1" "$P1"
O=$W/out
t "SessionStart compact: at least one hook ran" test "$(nrun)" -ge 1
t "SessionStart compact: a hook ran and exited 0" ran0
t "reminder: printed" test -s "$O"
t "reminder: under 10,000 characters" test "$(wc -c < "$O")" -lt 10000
t "reminder: says the context was compacted" grep -qi 'compact' "$O"
t "reminder: names .claude/handoff/CHECKPOINT.md" grep -qF '.claude/handoff/CHECKPOINT.md' "$O"
t "reminder: names the brief" grep -qi 'brief' "$O"
t "reminder: says to re-read them" grep -Eqi 're-?read|read (them|both|it) again' "$O"
t "reminder: says to bring the checkpoint up to date" grep -Eqi 'up to date|update' "$O"
t "reminder: points at the snapshot section" grep -qi 'snapshot' "$O"
t "reminder: plain text, not JSON" not sh -c 'tr -d " \t\r\n" < "$1" | grep -q "^{"' _ "$O"
t "reminder: general wording (no project names)" not grep -Eqi 'ada-and-friends|Unit E|precompact-hook' "$O"
t "SessionStart writes nothing (CHECKPOINT.md unchanged)" same "$W/p1.after1" "$C"
# Second compaction, Ada has written nothing since: one more handoff file and one more file.
printf 'changed\n' >> "$P1/$H/REVIEW-REQUEST.md"
printf 'x\n' > "$P1/f68.txt"
pcin auto "$P1" "$W/in"
hook PreCompact auto "$W/in" "$P1" "$P1"
snap "$C" > "$W/snap2"
t "PreCompact auto: at least one hook ran" test "$(nrun)" -ge 1
t "PreCompact auto: a hook ran and exited 0" ran0
t "PreCompact auto: still one snapshot section (replaced, not added)" eq "$(heads "$C")" 1
t "second snapshot: trigger auto" grep -qw auto "$W/snap2"
t "second snapshot: no longer says manual" not grep -qw manual "$W/snap2"
t "second snapshot: counts 48 not listed" count_line "$C" 48
t "second snapshot: the old count (47) is gone" not count_line "$C" 47
t "second snapshot: still lists TEST-PLAN.md (changed before the first compaction)" grep -qF 'TEST-PLAN.md' "$W/snap2"
t "second snapshot: still lists BUILD-LOG.md (changed before the first compaction)" grep -qF 'BUILD-LOG.md' "$W/snap2"
t "second snapshot: lists REVIEW-REQUEST.md (changed between the compactions)" grep -qF 'REVIEW-REQUEST.md' "$W/snap2"
t "second snapshot: does not list BRIEF.md or FINDINGS.md (older than Ada's write)" not grep -Eq 'BRIEF\.md|FINDINGS\.md' "$W/snap2"
rest "$C" > "$W/p1.rest2b"
t "second run: the rest of the checkpoint unchanged" same "$W/p1.rest0" "$W/p1.rest2b"
t "PreCompact auto: instructions printed" test -s "$W/out"
# Ada brings the checkpoint up to date (her write); the files changed so far are older than it;
# FINDINGS.md changes after it; then a third compaction (manual).
touch -t 202101010000 "$P1/$H/TEST-PLAN.md" "$P1/$H/BUILD-LOG.md" "$P1/$H/REVIEW-REQUEST.md"
awk '{print} /^## Where we stopped/ {print ""; print "ADA-UPDATE-MARKER: decided to keep the snapshot."}' "$C" > "$W/tmp" && cat "$W/tmp" > "$C"
rest "$C" > "$W/p1.rest2"
printf 'changed\n' >> "$P1/$H/FINDINGS.md"; touch -t 203001010000 "$P1/$H/FINDINGS.md"
pcin manual "$P1" "$W/in"
hook PreCompact manual "$W/in" "$P1" "$P1"
snap "$C" > "$W/snap3"
t "third run: a hook ran and exited 0" ran0
t "third run: still one snapshot section" eq "$(heads "$C")" 1
t "third snapshot: trigger manual" grep -qw manual "$W/snap3"
t "third snapshot: lists FINDINGS.md (changed after Ada's write)" grep -qF 'FINDINGS.md' "$W/snap3"
t "third snapshot: does not list TEST-PLAN.md, BUILD-LOG.md, REVIEW-REQUEST.md or BRIEF.md (older than Ada's write)" \
  not grep -Eq 'TEST-PLAN\.md|BUILD-LOG\.md|REVIEW-REQUEST\.md|BRIEF\.md' "$W/snap3"
rest "$C" > "$W/p1.rest3"
t "Ada's update is kept, the rest unchanged" same "$W/p1.rest2" "$W/p1.rest3"
t "Ada's update appears once" eq "$(grep -c ADA-UPDATE-MARKER "$C")" 1

# C. A small status: every change listed, with git status --short's codes.
P2="$S/p2"; mkrepo "$P2"
printf 'a\n' > "$P2/a.txt"; git -C "$P2" add a.txt; git -C "$P2" -c user.name=t -c user.email=t@example.invalid commit -q -m a
printf 'changed\n' >> "$P2/a.txt"; printf 'b\n' > "$P2/b.txt"; git -C "$P2" add b.txt; printf 'c\n' > "$P2/c.txt"
ckpt "$P2" add/scratch-step
pcin manual "$P2" "$W/in"; hook PreCompact manual "$W/in" "$P2" "$P2"; snap "$P2/$H/CHECKPOINT.md" > "$W/snap"
t "small status: a hook ran and exited 0" ran0
t "small status: modified a.txt listed (M)" grep -Eq 'M +a\.txt' "$W/snap"
t "small status: staged b.txt listed (A)" grep -Eq 'A +b\.txt' "$W/snap"
t "small status: untracked c.txt listed (??)" grep -Eq '\?\? +c\.txt' "$W/snap"

# D. The bare template, and ada-worktree check before and after the hooks (S104 sequence).
P3="$S/p3"; mkrepo "$P3"; mkdir -p "$P3/$H"
cp "$PR/templates/handoff/CHECKPOINT.md" "$P3/$H/CHECKPOINT.md"
wt0=$(cd "$P3" && bash "$PR/bin/ada-worktree" check 2>&1)
pcin manual "$P3" "$W/in"; hook PreCompact manual "$W/in" "$P3" "$P3"
cp "$W/out" "$W/p3.out"
wt1=$(cd "$P3" && bash "$PR/bin/ada-worktree" check 2>&1)
t "bare template, clean tree: a hook ran and exited 0" ran0
t "bare template: one snapshot section" eq "$(heads "$P3/$H/CHECKPOINT.md")" 1
snap "$P3/$H/CHECKPOINT.md" > "$W/snap"
t "bare template: snapshot names the branch" grep -qF 'add/scratch-step' "$W/snap"
rest "$PR/templates/handoff/CHECKPOINT.md" > "$W/r0"; rest "$P3/$H/CHECKPOINT.md" > "$W/r1"
t "bare template: the rest of the template is unchanged" same "$W/r0" "$W/r1"
t "bare template: instructions printed" test -s "$W/p3.out"
t "bare template: ada-worktree check says none before" eq "$wt0" none
t "bare template: ada-worktree check says the same after" eq "$wt1" "$wt0"
P4="$S/p4"; mkrepo "$P4"; git -C "$P4" branch add/other-step; ckpt "$P4" add/other-step
wt0=$(cd "$P4" && bash "$PR/bin/ada-worktree" check 2>&1)
pcin manual "$P4" "$W/in"; hook PreCompact manual "$W/in" "$P4" "$P4"
wt1=$(cd "$P4" && bash "$PR/bin/ada-worktree" check 2>&1)
ssin "$P4" "$W/in"; hook SessionStart compact "$W/in" "$P4" "$P4"
wt2=$(cd "$P4" && bash "$PR/bin/ada-worktree" check 2>&1)
t "checkpoint for another branch: ada-worktree check says other add/other-step before" sh -c 'case "$1" in "other add/other-step "*) exit 0;; esac; exit 1' _ "$wt0"
t "checkpoint for another branch: the same after PreCompact (snapshot's branch not read as Branch:)" eq "$wt1" "$wt0"
t "checkpoint for another branch: the same after SessionStart" eq "$wt2" "$wt0"

# E. An earlier snapshot section is replaced wherever it is; LF and CRLF checkpoints.
for kind in lf crlf; do
  P="$S/p5-$kind"; mkrepo "$P"; ckpt "$P" add/scratch-step; oldsnap "$P"
  [ "$kind" = crlf ] && crlf "$P/$H/CHECKPOINT.md"
  rest "$P/$H/CHECKPOINT.md" > "$W/r0"
  pcin manual "$P" "$W/in"; hook PreCompact manual "$W/in" "$P" "$P"
  t "$kind, earlier snapshot: a hook ran and exited 0" ran0
  t "$kind, earlier snapshot: one snapshot section" eq "$(heads "$P/$H/CHECKPOINT.md")" 1
  t "$kind, earlier snapshot: the old one is gone" not grep -q OLD-SNAPSHOT-MARKER "$P/$H/CHECKPOINT.md"
  rest "$P/$H/CHECKPOINT.md" > "$W/r1"
  t "$kind, earlier snapshot: the rest (Leftovers after it included) is unchanged" same "$W/r0" "$W/r1"
  pcin auto "$P" "$W/in"; hook PreCompact auto "$W/in" "$P" "$P"
  t "$kind, second run: still one snapshot section" eq "$(heads "$P/$H/CHECKPOINT.md")" 1
  rest "$P/$H/CHECKPOINT.md" > "$W/r2"
  t "$kind, second run: the rest unchanged" same "$W/r0" "$W/r2"
  t "$kind, two runs: no .CHECKPOINT.* temp file left in .claude/handoff/" noleft "$P"
done
# The write goes through a temp file moved over the checkpoint: the checkpoint keeps its mode (a
# mktemp file is 600), and nothing is left beside it.
P6="$S/p6"; mkrepo "$P6"; ckpt "$P6" add/scratch-step; chmod 640 "$P6/$H/CHECKPOINT.md"
m0=$(modeof "$P6/$H/CHECKPOINT.md")
pcin manual "$P6" "$W/in"; hook PreCompact manual "$W/in" "$P6" "$P6"
t "mode 640: a hook ran and exited 0" ran0
t "mode 640: one snapshot section was written" eq "$(heads "$P6/$H/CHECKPOINT.md")" 1
t "mode 640: the checkpoint keeps its mode after the write ($m0)" eq "$(modeof "$P6/$H/CHECKPOINT.md")" "$m0"
t "mode 640: the mode is -rw-r----- (not the 600 of a new temp file)" eq "$(modeof "$P6/$H/CHECKPOINT.md")" "-rw-r-----"
t "mode 640: no .CHECKPOINT.* temp file left in .claude/handoff/" noleft "$P6"
pcin auto "$P6" "$W/in"; hook PreCompact auto "$W/in" "$P6" "$P6"
t "mode 640, second run: mode kept and no temp file left" sh -c 'test "$1" = "$2"' _ "$(modeof "$P6/$H/CHECKPOINT.md")" "-rw-r-----"
t "mode 640, second run: no .CHECKPOINT.* temp file left" noleft "$P6"
t "main run (section B): no .CHECKPOINT.* temp file left in .claude/handoff/" noleft "$P1"

# F. Which project (Amendment, 16 Dec): the git top level of cwd from stdin (SessionStart: of pwd
#    when stdin has no cwd), and only then CLAUDE_PROJECT_DIR; a worktree's own checkpoint.
P7="$S/p7"; mkrepo "$P7"; ckpt "$P7" add/scratch-step
pcin manual "$P7" "$W/in"; hook PreCompact manual "$W/in" "$W" ""
t "no CLAUDE_PROJECT_DIR: cwd from stdin (a path with a space) is used" eq "$(heads "$P7/$H/CHECKPOINT.md")" 1
P8="$S/p8"; mkrepo "$P8"; ckpt "$P8" add/scratch-step; cp "$P8/$H/CHECKPOINT.md" "$W/p8.orig"
P9="$S/p9"; mkrepo "$P9"; ckpt "$P9" add/scratch-step; cp "$P9/$H/CHECKPOINT.md" "$W/p9.orig"
pcin manual "$P9" "$W/in"; hook PreCompact manual "$W/in" "$W" "$P8"
t "cwd wins over CLAUDE_PROJECT_DIR: the cwd project's checkpoint gets the snapshot" eq "$(heads "$P9/$H/CHECKPOINT.md")" 1
t "cwd wins over CLAUDE_PROJECT_DIR: CLAUDE_PROJECT_DIR's checkpoint is untouched" same "$W/p8.orig" "$P8/$H/CHECKPOINT.md"
P11="$S/p11"; mkrepo "$P11"; ckpt "$P11" add/scratch-step; mkdir -p "$P11/sub dir/deep"
pcin manual "$P11/sub dir/deep" "$W/in"; hook PreCompact manual "$W/in" "$W" "$P8"
t "cwd in a subfolder: the project's top-level checkpoint gets the snapshot" eq "$(heads "$P11/$H/CHECKPOINT.md")" 1
t "cwd in a subfolder: no .claude/ made in the subfolder" test ! -e "$P11/sub dir/deep/.claude"
t "cwd in a subfolder: CLAUDE_PROJECT_DIR's checkpoint is untouched" same "$W/p8.orig" "$P8/$H/CHECKPOINT.md"
printf '{"hook_event_name":"PreCompact","trigger":"manual"}\n' > "$W/in"
hook PreCompact manual "$W/in" "$W" "$P8"
t "no cwd in stdin: CLAUDE_PROJECT_DIR is used" eq "$(heads "$P8/$H/CHECKPOINT.md")" 1
P12="$S/p12"; mkrepo "$P12"; ckpt "$P12" add/scratch-step; mkdir -p "$S/not a repo"
pcin manual "$S/not a repo" "$W/in"; hook PreCompact manual "$W/in" "$W" "$P12"
t "cwd not in a git repo: CLAUDE_PROJECT_DIR is used" eq "$(heads "$P12/$H/CHECKPOINT.md")" 1
# The worktree case: CLAUDE_PROJECT_DIR (and the process's own folder) is the main checkout, but
# the session's cwd is a linked worktree, as after EnterWorktree or the cd fallback.
P10="$S/p10"; mkrepo "$P10"; ckpt "$P10" add/scratch-step; cp "$P10/$H/CHECKPOINT.md" "$W/p10.orig"
WT="$S/p10 wt"; git -C "$P10" worktree add -q -b add/wt-step "$WT"; ckpt "$WT" add/wt-step
pcin manual "$WT" "$W/in"; hook PreCompact manual "$W/in" "$P10" "$P10"
snap "$WT/$H/CHECKPOINT.md" > "$W/snap"
t "worktree, CLAUDE_PROJECT_DIR is the main checkout: a hook ran and exited 0" ran0
t "worktree, CLAUDE_PROJECT_DIR is the main checkout: the worktree's checkpoint gets one snapshot section" eq "$(heads "$WT/$H/CHECKPOINT.md")" 1
t "worktree, CLAUDE_PROJECT_DIR is the main checkout: the snapshot names the worktree's branch" grep -qF 'add/wt-step' "$W/snap"
t "worktree, CLAUDE_PROJECT_DIR is the main checkout: the main checkout's checkpoint is untouched" same "$W/p10.orig" "$P10/$H/CHECKPOINT.md"
# SessionStart keys on the worktree too. The reminder is printed only where .claude/handoff/ exists,
# so each case gives the worktree and the main checkout different answers.
M1="$S/m1"; mkrepo "$M1"; M1W="$S/m1 wt"; git -C "$M1" worktree add -q -b add/m1-step "$M1W"; ckpt "$M1W" add/m1-step
ssin "$M1W" "$W/in"; hook SessionStart compact "$W/in" "$M1" "$M1"
t "SessionStart, worktree has .claude/handoff/, main checkout hasn't: a hook ran and exited 0" ran0
t "SessionStart, worktree has .claude/handoff/, main checkout hasn't: the reminder is printed" grep -qF '.claude/handoff/CHECKPOINT.md' "$W/out"
M2="$S/m2"; mkrepo "$M2"; ckpt "$M2" add/scratch-step; M2W="$S/m2 wt"; git -C "$M2" worktree add -q -b add/m2-step "$M2W"
ssin "$M2W" "$W/in"; hook SessionStart compact "$W/in" "$M2" "$M2"
t "SessionStart, main checkout has .claude/handoff/, worktree hasn't: a hook ran and exited 0" ran0
t "SessionStart, main checkout has .claude/handoff/, worktree hasn't: prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
printf '{"hook_event_name":"SessionStart","source":"compact"}\n' > "$W/in"
hook SessionStart compact "$W/in" "$M1W" "$M1"
t "SessionStart, no cwd in stdin: pwd (the worktree, which has .claude/handoff/) wins over CLAUDE_PROJECT_DIR: reminder printed" grep -qF '.claude/handoff/CHECKPOINT.md' "$W/out"
hook SessionStart compact "$W/in" "$M2W" "$M2"
t "SessionStart, no cwd in stdin: pwd (the worktree, which has none) wins over CLAUDE_PROJECT_DIR: prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"

# G. Nothing written or printed, exit 0: not onboarded, no checkpoint, bad stdin, no git, unwritable.
F1="$S/f1"; mkrepo "$F1"
pcin manual "$F1" "$W/in"; hook PreCompact manual "$W/in" "$F1" "$F1"
t "not onboarded, PreCompact: a hook ran and exited 0" ran0
t "not onboarded, PreCompact: prints nothing (stdout, stderr)" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
ssin "$F1" "$W/in"; hook SessionStart compact "$W/in" "$F1" "$F1"
t "not onboarded, SessionStart: a hook ran and exited 0" ran0
t "not onboarded, SessionStart: prints nothing (stdout, stderr)" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
t "not onboarded: no .claude/ made" test ! -e "$F1/.claude"
t "not onboarded: git status still clean" eq "$(git -C "$F1" status --porcelain)" ""
F2="$S/f2"; mkrepo "$F2"; mkdir -p "$F2/$H"; printf '# Brief\n' > "$F2/$H/BRIEF.md"
pcin manual "$F2" "$W/in"; hook PreCompact manual "$W/in" "$F2" "$F2"
t "handoff folder but no CHECKPOINT.md: a hook ran and exited 0" ran0
t "handoff folder but no CHECKPOINT.md: prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
t "handoff folder but no CHECKPOINT.md: none made" test ! -e "$F2/$H/CHECKPOINT.md"
ssin "$F2" "$W/in"; hook SessionStart compact "$W/in" "$F2" "$F2"
t "handoff folder but no CHECKPOINT.md, SessionStart: a hook ran and exited 0" ran0
t "handoff folder but no CHECKPOINT.md, SessionStart: prints the reminder" grep -qF '.claude/handoff/CHECKPOINT.md' "$W/out"
t "handoff folder but no CHECKPOINT.md, SessionStart: none made" test ! -e "$F2/$H/CHECKPOINT.md"
F3="$S/f3"; mkrepo "$F3"; ckpt "$F3" add/scratch-step; cp "$F3/$H/CHECKPOINT.md" "$W/f3.orig"
: > "$W/bad.empty"
printf 'this is not json\n' > "$W/bad.text"
python3 -c 'import json,sys; s=json.dumps({"session_id":"t","cwd":sys.argv[1],"hook_event_name":"PreCompact","trigger":"manual"}); print(s[:-12])' "$F3" > "$W/bad.cut"
for b in empty text cut; do
  hook PreCompact manual "$W/bad.$b" "$F3" "$F3"
  t "bad stdin ($b): a hook ran and exited 0" ran0
  t "bad stdin ($b): prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
  t "bad stdin ($b): CHECKPOINT.md unchanged" same "$W/f3.orig" "$F3/$H/CHECKPOINT.md"
  t "bad stdin ($b): no .CHECKPOINT.* temp file left in .claude/handoff/" noleft "$F3"
done
F4="$S/f4"; mkdir -p "$F4"; ckpt "$F4" add/scratch-step; cp "$F4/$H/CHECKPOINT.md" "$W/f4.orig"
pcin manual "$F4" "$W/in"; hook PreCompact manual "$W/in" "$F4" "$F4"
t "not a git repo: a hook ran and exited 0" ran0
t "not a git repo: prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
t "not a git repo: CHECKPOINT.md unchanged" same "$W/f4.orig" "$F4/$H/CHECKPOINT.md"
if [ "$(id -u)" = 0 ]; then
  echo "SKIP unwritable checkpoint (running as root: permissions don't hold)"
else
  F5="$S/f5"; mkrepo "$F5"; ckpt "$F5" add/scratch-step; cp "$F5/$H/CHECKPOINT.md" "$W/f5.orig"
  chmod 444 "$F5/$H/CHECKPOINT.md"; chmod 555 "$F5/$H"
  pcin manual "$F5" "$W/in"; hook PreCompact manual "$W/in" "$F5" "$F5"
  chmod 755 "$F5/$H"; chmod 644 "$F5/$H/CHECKPOINT.md"
  t "unwritable checkpoint: a hook ran and exited 0" ran0
  t "unwritable checkpoint: prints nothing" sh -c 'test ! -s "$1" && test ! -s "$2"' _ "$W/out" "$W/err"
  t "unwritable checkpoint: unchanged" same "$W/f5.orig" "$F5/$H/CHECKPOINT.md"
  t "unwritable checkpoint: no .CHECKPOINT.* temp file left in .claude/handoff/" noleft "$F5"
fi
t "never blocks: every hook run ($runs) exited 0" test "$badrc" = 0
t "never blocks: no output asks to block (\"decision\")" not grep -q '"decision"' "$W/all.out"
t "no hook called jq" test ! -e "$W/jq.log"

# H. The docs and the template (words).
section() { awk -v h="$1" 'index($0,h)==1 {p=1; next} p && /^##? / {exit} p' "$2"; }
section "## Session end" "$REPO/plugins/ada/skills/begin/SKILL.md" > "$W/se"
t "begin Session end: names CHECKPOINT.md" grep -q 'CHECKPOINT' "$W/se"
t "begin Session end: update it when a decision is made" grep -qi 'decision' "$W/se"
t "begin Session end: because compaction can come at any time" grep -qi 'compact' "$W/se"
section "## What fires when" "$REPO/.claude/team/SYSTEM.md" > "$W/wfw"
t "SYSTEM.md What fires when: PreCompact" grep -qF 'PreCompact' "$W/wfw"
t "SYSTEM.md What fires when: SessionStart" grep -qF 'SessionStart' "$W/wfw"
t "SYSTEM.md What fires when: hooks.json" grep -qF 'hooks.json' "$W/wfw"
t "SYSTEM.md no longer says there are no hooks" not grep -qi 'There are no hooks' "$REPO/.claude/team/SYSTEM.md"
t "API.md: PreCompact" grep -qF 'PreCompact' "$REPO/.claude/team/API.md"
t "API.md: SessionStart" grep -qF 'SessionStart' "$REPO/.claude/team/API.md"
t "API.md: hooks.json" grep -qF 'hooks.json' "$REPO/.claude/team/API.md"
section "## Unreleased" "$REPO/CHANGELOG.md" > "$W/unrel"
t "CHANGELOG Unreleased: a bullet about compaction (S105)" grep -Eqi '^- \*\*.*compact|^- .*compact' "$W/unrel"
t "CHANGELOG Unreleased: 'Nothing yet.' replaced" not grep -qF 'Nothing yet.' "$W/unrel"
t "CHECKPOINT template: a comment says the hook writes the snapshot section" python3 -c 'import re,sys
t=open(sys.argv[1],encoding="utf-8").read()
sys.exit(0 if any(re.search("snapshot",c,re.I) and re.search("hook",c,re.I) for c in re.findall(r"<!--(.*?)-->",t,re.S)) else 1)' "$PLUGIN/templates/handoff/CHECKPOINT.md"

# I. Against the base: no version change; the template's fields kept; scripts committed executable.
BASE=${BASE:-$(git -C "$REPO" merge-base origin/next-release HEAD 2>/dev/null)}
if [ -z "$BASE" ]; then
  echo "SKIP section I: no merge base (needs this checkout's git and origin/next-release)"
else
  t "no version change: plugin.json and marketplace.json as at $BASE (P31)" \
    git -C "$REPO" diff --quiet "$BASE" -- plugins/ada/.claude-plugin/plugin.json .claude-plugin/marketplace.json
  git -C "$REPO" show "$BASE:plugins/ada/templates/handoff/CHECKPOINT.md" > "$W/tpl.base"
  nocomment() { python3 -c 'import re,sys; sys.stdout.write(re.sub(r"<!--.*?-->","",open(sys.argv[1],encoding="utf-8").read(),flags=re.S))' "$1" > "$W/nc"; rest "$W/nc"; }
  nocomment "$W/tpl.base" > "$W/tb"; nocomment "$PLUGIN/templates/handoff/CHECKPOINT.md" > "$W/tn"
  t "CHECKPOINT template: fields and headings as at $BASE, apart from comments and the snapshot section (S104)" same "$W/tb" "$W/tn"
  while IFS=$TAB read -r e f c s <&3; do
    rel=plugins/ada/${s#"$PR"/}
    mode=$(git -C "$REPO" ls-files -s -- "$rel" | cut -c1-6)
    if [ -z "$mode" ]; then echo "SKIP $rel not committed yet: check its mode at the PR gate"
    else t "$rel committed as executable (100755)" eq "$mode" 100755; fi
  done 3< "$W/hooks.tsv"
fi

echo "$fails failed"
if [ "$fails" = 0 ]; then rm -rf "$W"; exit 0; else echo "scratch kept at $W"; exit 1; fi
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

Each hook command starts with `bash`, so in the `bash:3.2` container the hooks run with bash 3.2.
In the containers, section I prints `SKIP` (a worktree's git folder isn't mounted), the
unwritable-checkpoint check prints `SKIP` (root), and `claude plugin validate` prints `SKIP`. On a
Mac, `REPO=<this checkout> /bin/bash check.sh` runs the check with the system bash 3.2; add
`SH=/bin/bash` to run the hooks with it too (otherwise their leading `bash` is the first on the
PATH, which may be a newer one from Homebrew).

## Expected

Every line `PASS` (or the `SKIP` lines named above, in the containers only), last line `0 failed`,
exit 0, in all three runs; the version line says 3.2 in the bash run and 3.8 in the Python run.
The break in step 4 prints `FAIL` for "no SessionStart hook runs on startup, resume or clear";
the break in step 5 prints `FAIL` for the PreCompact exit code, the snapshot and the
instructions.

Sources, all from the brief of 16 Dec 2026 (Decisions, Constraints, Definition of Done):

- `hooks.json`: PreCompact with matchers `manual` and `auto`, SessionStart with matcher
  `compact`, a top-level `"hooks"` key, commands as
  `bash "${CLAUDE_PLUGIN_ROOT}/hooks/<script>"` (Amendment of 16 Dec 2026; the scripts still
  committed executable); not PostCompact; loads with `claude plugin validate`.
- The snapshot: one `## Snapshot before compaction` section with the time, the trigger, the
  branch, `git status --short` capped at 20 lines with a count of the rest, and the handoff files
  changed since Ada last wrote the checkpoint (the hook's own write doesn't count: Ada's answer of
  16 Dec 2026, so a second compaction still lists files changed before the first); a second run
  replaces it, so the file doesn't grow. The rest of the checkpoint is Ada's and stays as it was.
  The write goes through a temp file moved over the checkpoint (P46), so the checkpoint keeps its
  mode (a 640 file stays 640) and no `.CHECKPOINT.*` file is left in `.claude/handoff/`, after a
  write, a refused write or bad stdin (sections E and G).
- The instructions on stdout: keep the step and branch, decisions made and questions open, the
  next action, and that `.claude/handoff/CHECKPOINT.md` and `BRIEF.md` are the record and must be
  re-read; under 10,000 characters. General wording only.
- The project is the git top level of `cwd` from stdin (SessionStart: of `pwd` when stdin has no
  `cwd`), and only then `CLAUDE_PROJECT_DIR` (Amendment of 16 Dec 2026, raised in review: in a
  worktree step `CLAUDE_PROJECT_DIR` can still name the main checkout). So `cwd` wins when both are
  given, a `cwd` in a subfolder finds the top level, and a linked worktree uses its own
  `.claude/handoff/`, never the main checkout's.
- Never blocks: exit 0 always, never `"decision": "block"`; with no `.claude/handoff/`, no
  checkpoint, bad stdin, no git, or a failed write, it writes and prints nothing. No `jq`.
- SessionStart (`compact`): the context was just compacted; re-read `.claude/handoff/CHECKPOINT.md`
  and the brief; bring the checkpoint up to date; the snapshot section shows the state before
  compaction. Nothing when there is no `.claude/handoff/`; the reminder still when
  `.claude/handoff/` has no CHECKPOINT.md (Ada's answer of 16 Dec 2026).
- `begin` Session end gains the line on updating the checkpoint as decisions are made, because
  compaction can come at any time; SYSTEM.md and API.md describe the hooks; a CHANGELOG entry
  under Unreleased (S105); the CHECKPOINT template gains a comment and its fields don't change
  (S104), so `ada-worktree check` reads the same `Branch:` before and after the hook (API.md,
  `ada-worktree check`).

## Observe at

The script's output and exit code. On a failure the scratch folder is kept and named: look at
`<scratch>/a dir/p1/.claude/handoff/CHECKPOINT.md` (and the other `p*` and `f*` projects),
`<scratch>/p1.out` (the instructions), `<scratch>/hooks.tsv` (what `hooks.json` registers, one
line per command: event, the matcher values it matches, command, script) and `<scratch>/err`.

## Regression

- `ada-worktree check` gives the same line before and after the hooks run, on a filled-in
  checkpoint for another branch and on the bare template (section D): the snapshot's branch must
  never be read as the checkpoint's `Branch:`.
- The CHECKPOINT template's fields and headings are as they were, apart from the new comment
  (section I).
- A repo with the plugin installed but not onboarded gets nothing: no output, no `.claude/`
  (section G).
- No version change in the PR (P31, section I).
