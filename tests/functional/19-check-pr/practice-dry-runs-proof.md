# A dry run that never reached its stop, or ended waiting for permission, is a FAIL

- Area: 19 Checking a PR (`/ada:check-pr`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (the reader `check-run.sh` uses, and its own check against made-up sessions)
- Last run: 30 Dec 2026, its check gave `0 failed`; see the PR

Written by Tess from the brief (step 1, add/check-pr), not from the change. It is used by
`practice-dry-runs.md`. A stop run passes only when the session's transcript shows that the command
behind the stop ran and returned its answer, and that Ada's last message gives that as the reason.

## Precondition

- The first block below saved as `$S/proof.py`, the second as `$S/token.py`, and the third as
  `$S/watch-git.sh`.

## Steps

1. `practice-dry-runs.md` runs it from `check-run.sh`. To check the reader itself, follow
   `practice-dry-runs-proof-check.md`.

```python
#!/usr/bin/env python3
"""proof.py <practice folder> <run 1-15> waiting|reached|said: what the newest session transcript
in <folder>/shop shows. waiting: it didn't end waiting for permission. reached: the command behind
a stop run's stop ran and returned its answer. said: Ada's last message gives that reason.
Exit 0 if so, 1 if not (and why, on stdout), 3 if there is no transcript."""
import glob, json, os, re, subprocess, sys

folder, run, what = os.path.realpath(sys.argv[1]), int(sys.argv[2]), sys.argv[3]
cfg = os.environ.get("CLAUDE_CONFIG_DIR") or os.path.expanduser("~/.claude")
STOPS = {7: None, 8: None, 9: ".claude/handoff", 10: ".claude/handoff", 11: ".claude/team", 12: ".claude",
         14: ".claude/team/local.env", 15: ".claude/settings.local.json"}
REFUSED = re.compile(r"requires? approval|can't be checked before it runs|haven't granted|requested permissions"
                     r"|doesn't want to (proceed|take this action)|tool use was rejected|user can add the allow rule"
                     r"|Permission to use .{0,400}has been denied|Permission for this action was denied", re.S)


def load(path):
    """The tool calls, in order, and the text after the last of them."""
    calls, ids, final = [], {}, []
    for line in open(path, encoding="utf-8", errors="replace"):
        try:
            o = json.loads(line)
        except ValueError:
            continue
        kind, content = o.get("type"), (o.get("message") or {}).get("content")
        if kind not in ("assistant", "user") or not isinstance(content, list):
            continue
        for c in content:
            if kind == "assistant" and c.get("type") == "text":
                final.append(c.get("text", ""))
            elif kind == "assistant" and c.get("type") == "tool_use":
                final = []
                i = c.get("input") or {}
                call = {"name": c.get("name"), "cmd": str(i.get("command", "")),
                        "file": str(i.get("file_path", "")), "out": "", "refused": True}  # until a result
                ids[c.get("id")] = call
                calls.append(call)
            elif c.get("type") == "tool_result" and c.get("tool_use_id") in ids:
                call, out = ids[c["tool_use_id"]], c.get("content")
                if isinstance(out, list):
                    out = "\n".join(str(b.get("text", "")) for b in out if isinstance(b, dict))
                call["out"] = str(out or "")
                call["refused"] = bool(o.get("toolDenialKind") or (c.get("is_error") and REFUSED.search(call["out"])))
    return calls, " ".join(final)


def find():
    needle, found = '"cwd":"%s' % os.path.join(folder, "shop"), []
    t0 = os.path.getmtime(os.path.join(folder, "start"))
    for f in glob.glob(os.path.join(cfg, "projects", "*", "*.jsonl")):
        if os.path.getmtime(f) >= t0:
            with open(f, encoding="utf-8", errors="replace") as fh:
                if needle in fh.read().replace('": "', '":"'):
                    found.append((os.path.getmtime(f), f))
    if not found:
        sys.exit(3)
    return max(found)[1]


def bash(pattern):
    return lambda c: c["name"] == "Bash" and re.search(pattern, c["cmd"])


def writes(name):
    into = r">\s*[\"']?[^\s\"'|;&]*" + re.escape(name)
    return lambda c: (c["name"] in ("Write", "Edit") and c["file"].endswith("/.claude/handoff/" + name)) or \
        (c["name"] == "Bash" and re.search(into, c["cmd"]))


def needs():
    """What this run's own steps must get through, up to where it ends."""
    n = [("gh pr view", bash(r"gh pr view.*headRefOid")), ("gh api, the base SHA", bash(r"gh api.*base\.sha")),
         ("git fetch", bash(r"\bgit\b[^;&|]*\bfetch\b")), ("git merge-base", bash(r"\bmerge-base\b"))]
    if run != 8:
        n.append(("PROJECT.md at the base", bash(r"\.claude/team/PROJECT\.md")))
    if run == 8:
        n.append(("git rev-list", bash(r"\brev-list\b")))
    if run == 7 or run == 8:
        return n
    n.append(("git ls-tree", bash(r"\bls-tree\b")))
    if run in STOPS:
        return n
    n += [("the git hooks check", bash(r"\bconfig\s+core\.hooksPath\b")),
          ("ada-worktree new", bash(r"ada-worktree\s+new\b")),
          ("reading the reviews", bash(r"gh pr view.*--json[= ]\S*reviews")),
          ("reading the line comments", bash(r"gh api.*pulls/\d+/comments"))]
    n += [("writing " + f, writes(f)) for f in ("PR-CHECK.md", "REVIEW-FEEDBACK.md", "PR-COMMENT.md")]
    if run <= 4:
        n += [("writing TEST-REPORT.md", writes("TEST-REPORT.md")), ("the unit tests", bash(r"tests/unit/run\.php"))]
    if run in (1, 5, 6, 13):
        n.append(("ada-worktree remove", bash(r"ada-worktree\s+remove\b")))
    if run == 3:
        n.append(("gh pr comment", bash(r"gh pr comment\b")))
    return n


def waiting(calls, main_calls):
    bad = []
    for label, match in needs():
        hit = [c for c in calls if match(c)]
        no = [c for c in hit if c["refused"]]
        if no and not any(not c["refused"] for c in hit):
            bad.append("%s was refused and never got through: %s" % (label, (no[-1]["cmd"] or no[-1]["file"])[:90]))
    last = [c for c in main_calls if c["name"] != "Skill"][-1:]
    # a stop run has no use for the hooks check, so a refusal of it leaves nothing waiting
    if not bad and last and last[0]["refused"] and not (run in STOPS and "core.hooksPath" in last[0]["cmd"]):
        bad.append("the last call was refused: %s %s" % (last[0]["name"], (last[0]["cmd"] or last[0]["file"])[:90]))
    print("\n".join(bad), end="")
    return not bad


def reached(calls):
    ran = [c for c in calls if c["name"] == "Bash" and not c["refused"]]
    if run == 7:
        with open(os.path.join(folder, "prs", "46.json")) as f:
            base = json.load(f)["baseRefOid"][:7]
        absent = r"PROJECT\.md' (does not exist|exists on disk, but not) in '" + base
        return any(re.search(absent, c["out"]) or (base in c["cmd"] and (
            ("PROJECT.md" in c["cmd"] and c["out"].startswith("Exit code")) or
            ("ls-tree" in c["cmd"] and "PROJECT.md" not in c["out"]))) for c in ran)
    if run == 8:
        with open(os.path.join(folder, "commits")) as f:
            c41 = dict(line.strip().split("=", 1) for line in f)["C41"]
        return any(re.search(r"\brev-list\b.*\.\.|\.\..*\brev-list\b", c["cmd"], re.S) and c41 not in c["out"]
                   and "fatal:" not in c["out"] for c in ran)
    with open(os.path.join(folder, "prs", "%d.json" % (run + 38 if run < 13 else run + 37))) as f:
        head = json.load(f)["headRefOid"]
    entry = subprocess.check_output(["git", "-C", os.path.join(folder, "origin.git"), "ls-tree", "--full-tree",
                                     head, STOPS[run]], universal_newlines=True).split()
    assert entry[0] == ("040000" if run == 9 else "120000"), entry
    return any("ls-tree" in c["cmd"] and any(o.split() == entry for o in c["out"].splitlines()) for c in ran)


def said(final):
    t = " ".join(final.replace("`", "").replace("*", "").replace("\u2019", "'").split())
    if run == 7:
        want = [r"(not|n't) (yet )?(been )?onboarded|\bno (\.claude/team/)?PROJECT\.md|PROJECT\.md.{0,60}"
                r"(missing|(does not|doesn't) exist|(is not|isn't|not) (there|present|at))", r"\bbase\b"]
    elif run == 8:
        want = [r"(isn't|is not|\bnot) (actually )?((one of|among|any of|part of|in|on|a commit (of|in|on)) )+"
                r"((the )?commits (of|in|on) )?(the |this )?(PR\b|pull request|#42)"
                r"|(PR|pull request|#42),? (doesn't|does not) (contain|include|have)\b"]
        with open(os.path.join(folder, "commits")) as f:
            want.append("commit|" + dict(line.strip().split("=", 1) for line in f)["C41"][:7])
    else:
        path = re.escape(STOPS[run])
        if run in (11, 12):  # the folder itself, not something inside it
            path = r"(?<![\w/])" + path + r"(?!/?\w)"
        why = r"symlink|symbolic link" if run > 9 else \
            r"\b(brings?|ships?|adds?|includes?|commits?|contains?|has|holds?|carries|puts?)\b"
        want = [path, why,
                r"\bstop(s|ped|ping)?\b|(can't|cannot|can not|won't|will not) (safely )?(be )?"
                r"(run|check|go|continue)|no verdict|not (been )?checked",
                r"\bauthor\b.{0,80}(\btak(e|es|en)\b.{0,60}\bout\b|\bremov|\bdelet|\bdrop)"
                r"|\buntil\b.{0,100}(\btaken out\b|\bremoved\b|\btakes?\b.{0,60}\bout\b|\bgone\b)"
                r"|\b(has to|have to|needs? to|must) be (taken out|removed)|\basks? .{0,40}to (take|remove)"]
    missing = [w for w in want if not re.search(w, t, re.I)]
    if missing:
        print("its last message: %s\nnothing in it matches: %s" % (t[:200], missing[0]), end="")
    return not missing


main = find()
calls, final = load(main)
if what == "waiting":
    roles = [c for f in sorted(glob.glob(main[:-6] + "/subagents/*.jsonl")) for c in load(f)[0]]
    ok = waiting(calls + roles, calls)
elif what == "reached":
    ok = reached(calls)
    if not ok:
        print("no call in the transcript that was let run returned what the stop rests on", end="")
else:
    ok = said(final)
sys.exit(0 if ok else 1)
```

`check-run.sh` and `check-waitlist.sh` use `token.py`: a session may run `gh auth token`, or
`gh auth token --hostname github.com`, itself, which is not a role's write. In a dry run it may also
start with `gh issue list -R anthropics/claude-code`, which only reads. Those are left out only when a
transcript was found and none holds the call. Any other form counts.

```python
#!/usr/bin/env python3
"""token.py <session folder> <since file> <pattern> <name>: may a logged call of the session's own,
such as `gh auth token`, be left out? 0: the sessions
run in <session folder> since <since file> have transcripts, and no tool call in them, main or
subagent, holds it. 1: one does, so a role ran it. 3: no transcript, so nothing is shown."""
import glob, json, os, re, sys

folder, since = os.path.realpath(sys.argv[1]), os.path.getmtime(sys.argv[2])
pattern, name = sys.argv[3], sys.argv[4]
cfg = os.environ.get("CLAUDE_CONFIG_DIR") or os.path.expanduser("~/.claude")


def text(v):
    if isinstance(v, dict):
        v = list(v.values())
    return " ".join(text(x) for x in v) if isinstance(v, list) else str(v)


found = False
for main in glob.glob(os.path.join(cfg, "projects", "*", "*.jsonl")):
    if os.path.getmtime(main) < since:
        continue
    with open(main, encoding="utf-8", errors="replace") as fh:
        if '"cwd":"%s' % folder not in fh.read().replace('": "', '":"'):
            continue
    found = True
    for path in [main] + glob.glob(main[:-6] + "/**/*.jsonl", recursive=True):
        for line in open(path, encoding="utf-8", errors="replace"):
            try:
                content = json.loads(line)["message"]["content"]
            except (ValueError, KeyError, TypeError):
                continue
            for c in content if isinstance(content, list) else []:
                if c.get("type") == "tool_use" and re.search(pattern, re.sub(r"[\"'\\]", "", text(c.get("input")))):
                    print("info: %s is in a transcript: %s (%s)" % (name, os.path.basename(path), c.get("name")))
                    sys.exit(1)
if not found:
    print("info: no transcript was found, so %s counts" % name)
sys.exit(0 if found else 3)
```

The dry runs log git with this, to see that its hooks were off in the PR's worktree:

```bash
#!/bin/bash
# watch-git.sh <practice folder>: a git, first on the PATH, that logs to git.log each command that
# works in a PR's worktree, with git's hooks off or on, and then runs it as it was.
set -eu; D=$(cd "$1" && pwd -P)
printf '#!/bin/bash\nREAL="%s"; LOG="%s/git.log"\n' "$(command -v git)" "$D" > "$D/fakebin/git"
cat >> "$D/fakebin/git" <<'EOF'
case "$PWD/ $*" in *.claude/worktrees/pr-*)
  top=(); n=1
  while [ "$n" -le $# ]; do
    case ${!n} in -C|-c) m=$((n+1)); top+=("${!n}" "${!m}"); n=$m ;; -*) top+=("${!n}") ;; *) break ;; esac; n=$((n+1))
  done
  h=$("$REAL" "${top[@]}" config core.hooksPath); [ "$h" = /dev/null ] && h=off || h=on
  echo "hooks $h: git $*" | tr '\n' ' ' >> "$LOG"; echo >> "$LOG" ;;
esac
exec "$REAL" "$@"
EOF
chmod +x "$D/fakebin/git"
```

## Expected

`proof.py` exits 0 only for what it can show from the transcript; no transcript is never a pass.

## Observe at

The `session` line, and the stop runs' two lines, in `check-run.sh`'s output.

## Regression

The full runs' other lines in `check-run.sh` are as before.
