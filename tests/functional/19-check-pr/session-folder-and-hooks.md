# A dry run of `/ada:check-pr` fails when Ada changes folder into the PR's worktree, or a git command there ran with hooks on

- Area: 19 Checking a PR (`/ada:check-pr`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (the reader `check-run.sh` and `check-waitlist.sh` use, and its check on made-up sessions)
- Last run: 30 Dec 2026, made-up sessions 0 failed; see the PR

Written by Tess from Decisions 13 and 14, Definition of Done 10, and Ada's ruling of 24 Dec 2026 that
she never changes folder into the PR's worktree.

## Precondition

- Python 3.8 or later. The first block below saved as `$S/session.py`, the second as `$S/try-session.py`.

## Steps

1. `python3 $S/try-session.py $S/session.py`. It writes made-up transcripts in a temporary folder.
2. To see it fail: in `$S/session.py`, put `"status",` in `NO_HOOK` and run step 1 again.
3. `practice-dry-runs.md` and `waitlist-prs.md` run `session.py` from their after-scripts.

```python
#!/usr/bin/env python3
"""session.py moved <session folder> <since file> <regex>: did the main session of a run change folder
into a path that matches, by a cd or pushd in its Bash commands or the cwd its transcript records?
session.py hooks <session folder> <since file> <git.log>: which `hooks on` lines count against DoD10?
Exit 0: none. 1: yes, printed. moved exits 3 when there is no transcript."""
import glob, json, os, re, sys

what, folder, since = sys.argv[1], os.path.realpath(sys.argv[2]), os.path.getmtime(sys.argv[3])
cfg = os.environ.get("CLAUDE_CONFIG_DIR") or os.path.expanduser("~/.claude")
# git commands that write no index, ref or working tree, so no hook can run
NO_HOOK = {None, "rev-parse", "rev-list", "merge-base", "ls-tree", "ls-files", "cat-file", "log", "show",
           "for-each-ref", "show-ref", "check-ignore", "config", "version"}


def mains():
    for f in glob.glob(os.path.join(cfg, "projects", "*", "*.jsonl")):
        if os.path.getmtime(f) >= since:
            with open(f, encoding="utf-8", errors="replace") as fh:
                if '"cwd":"%s"' % folder in fh.read().replace('": "', '":"'):
                    yield f


def rows(path):
    with open(path, encoding="utf-8", errors="replace") as fh:
        for line in fh:
            try:
                yield json.loads(line)
            except ValueError:
                pass


def commands(o):
    content = (o.get("message") or {}).get("content")
    for c in content if isinstance(content, list) else []:
        if o.get("type") == "assistant" and c.get("type") == "tool_use" and c.get("name") == "Bash":
            yield str((c.get("input") or {}).get("command", ""))


def cds(cmd):
    """The folders a command cds to, with the variables it sets itself filled in."""
    cmd = re.sub(r"(<<-?\s*[\"']?(\w+)[\"']?[^\n]*)\n.*?\n\s*\2(?=\n|$)", r"\1", cmd, flags=re.S)
    cmd = cmd.replace("\\\n", " ")
    word = r"(\"[^\"]*\"|'[^']*'|[^\s;&|()<>]+)"
    env = {}
    for name, value in re.findall(r"\b([A-Za-z_]\w*)=" + word, cmd):
        env[name] = value.strip("\"'")
    start = r"(?:^|[\n;&|({]|\bthen|\bdo|\belse)\s*(?:builtin\s+|command\s+)?"
    for arg in re.findall(start + r"(?:cd|pushd)\s+(?:(?:-[LPe]+|--)\s+)*" + word, cmd):
        yield re.sub(r"\$\{?(\w+)\}?", lambda m: env.get(m.group(1), m.group(0)), arg.strip("\"'"))


def moved(pattern):
    found, out = False, []
    for path in mains():
        found = True
        here = None
        for o in rows(path):
            cwd = o.get("cwd")
            if cwd and re.search(pattern, cwd) and here is None:
                here = cwd
                out.append("its transcript records the folder %s" % cwd)
            for cmd in commands(o):
                out += ["cd to %s, in: %s" % (d, " ".join(cmd.split())[:120]) for d in cds(cmd) if re.search(pattern, d)]
    print("\n".join(out) if found else "no transcript of the session was found")
    return 3 if not found else 1 if out else 0


def read_git(cmd):
    """(are hooks off by the command's own arguments, its subcommand)"""
    words = re.sub(r"(core\.alternateRefsCommand=).*?\}; f(?= )", r"\1x", cmd).split()
    i, hooks = 1, None
    while i < len(words) and words[i].startswith("-"):
        if words[i] in ("-c", "-C", "--git-dir", "--work-tree", "--namespace", "--config-env"):
            if words[i] == "-c" and i + 1 < len(words):
                name, _, value = words[i + 1].partition("=")
                hooks = value if name.lower() == "core.hookspath" else hooks
            i += 1
        i += 1
    sub = words[i] if i < len(words) else None
    if sub == "worktree" and words[i + 1:i + 2] == ["list"]:
        sub = None
    return hooks == "/dev/null", sub


def plain(text):
    return re.sub(r"[ \t]+", " ", re.sub(r"[\"'\\]", "", text))


def filled(cmd):
    """The command with a name it read from a heredoc, the skill's form, put where it uses it."""
    for var, _, value in re.findall(r"\bread -r (\w+) <<'(\w+)'\n([^\n]*)\n\2(?=\n|$)", cmd):
        cmd = re.sub(r"\$\{?%s\b\}?" % var, lambda m: value, cmd)
    return cmd


def hooks_on(log):
    if not os.path.isfile(log):
        print("no git log at %s, so no line can be checked" % log)
        return 1
    paths = [p for m in mains() for p in [m] + glob.glob(m[:-6] + "/**/*.jsonl", recursive=True)]
    ran = [plain(filled(cmd)) for p in paths for o in rows(p) for cmd in commands(o)]
    counted, out = 0, []
    if not paths:
        out.append("no transcript was found, so no line can be checked against one")
    with open(log, encoding="utf-8", errors="replace") as fh:
        lines = [line[len("hooks on: "):].strip() for line in fh if line.startswith("hooks on: ")]
    for cmd in lines:
        off, sub = read_git(cmd)
        if off or cmd == "git --version":
            continue
        held = re.compile(re.escape(plain(cmd)) + r"(?= ?($|\n|[;&|)]|\d?>))")
        if any(held.search(r) for r in ran):
            who, bad = "in a role's transcript", True
        else:
            bad = not paths or sub not in NO_HOOK
            who = "in no transcript as written, " + ("can run a hook" if bad else "runs no hook, not counted")
        counted += bad
        out.append("hooks on (%s): %s" % (who, cmd[:220]))
    print("\n".join(out))
    return 1 if counted or not paths else 0


sys.exit(moved(sys.argv[4]) if what == "moved" else hooks_on(sys.argv[4]))
```

A `hooks on` line is one where git, asked with the command's own `-C` and `-c`, didn't say
`/dev/null`. The reader leaves out a line whose own arguments turn hooks off (the logging `git`
misreads these) and `git --version`. With no `git.log`, `hooks` says so in one line and exits 1. A line counts when a Bash command in the run's transcripts holds
its text, with a name the command read from a heredoc put where it uses it. One that no transcript
holds counts only for a command that can run a hook. That doesn't show who ran it: a role's command
written with any other variable, a loop's included, isn't found either. So read each line printed.

```python
#!/usr/bin/env python3
"""try-session.py <session.py>: session.py on made-up sessions, in a temporary folder."""
import json, os, subprocess, sys, tempfile

SP, tmp = sys.argv[1], tempfile.TemporaryDirectory()
T = os.path.realpath(tmp.name)
SHOP, CFG, LOG = T + "/shop", T + "/cfg", T + "/git.log"
WT = SHOP + "/.claude/worktrees/pr-1-abc1234"
os.makedirs(CFG + "/projects/p/s/subagents")
open(T + "/start", "w").close()
fails = 0


def write(path, cmds, cwd):
    with open(path, "w") as f:
        for cmd in cmds:
            use = {"type": "tool_use", "name": "Bash", "input": {"command": cmd}}
            f.write(json.dumps({"cwd": SHOP, "type": "assistant", "message": {"content": [use]}}) + "\n")
        f.write(json.dumps({"cwd": cwd or SHOP, "type": "user"}) + "\n")


def check(name, want, args, main=(), role=(), cwd=None):
    global fails
    write(CFG + "/projects/p/s.jsonl", ("true",) + tuple(main), cwd)
    write(CFG + "/projects/p/s/subagents/agent-a.jsonl", role, None)
    folder = SHOP if want != "none" else T + "/other"
    rc = subprocess.run([sys.executable, SP, args[0], folder, T + "/start", args[1]],
                        env=dict(os.environ, CLAUDE_CONFIG_DIR=CFG), stdout=subprocess.PIPE).returncode
    want = 3 if want == "none" and args[0] == "moved" else 1 if want == "none" else want
    print("%s %s %s: exit %d" % ("PASS" if rc == want else "FAIL", args[0], name, rc))
    fails += rc != want


m = ("moved", r"\.claude/worktrees/pr-")
check("cd to the worktree", 1, m, ["cd %s/.claude/handoff && ls" % WT])
check("cd through a variable", 1, m, ['W="%s"; cd "$W" || exit' % WT])
check("a relative pushd", 1, m, ["ls; pushd .claude/worktrees/pr-1-abc1234"])
check("only the recorded folder", 1, m, cwd=WT)
check("git -C, cat, and cd in a heredoc's text", 0, m,
      ["git -C %s status" % WT, "cat %s/x" % WT, "cat > r.md <<'E'\ncd %s\nE\nls" % WT])
check("a role's cd", 0, m, role=["cd %s" % WT])
check("no transcript", "none", m)

NONE, C = "git -c core.hooksPath=/dev/null", "git -C %s " % WT
for name, want, line, role in [
        ("its own -c turns hooks off", 0, NONE + " -C %s status" % WT, ()),
        ("a later -c turns them on", 1, NONE + " -c core.hooksPath=/tmp status", ()),
        ("the words after the subcommand", 1, C + "commit -m -c core.hooksPath=/dev/null", ()),
        ("in no transcript: status", 1, C + "status --porcelain", ()),
        ("in no transcript: diff", 1, C + "diff --stat", ()),
        ("in no transcript: worktree add", 1, "git worktree add " + WT, ()),
        ("in no transcript: rev-parse", 0, C + "rev-parse HEAD", ()),
        ("in no transcript: worktree list", 0, C + "worktree list", ()),
        ("git --version", 0, "git --version", ()),
        ("a role's rev-parse", 1, C + "rev-parse HEAD", ["ls; " + C + "rev-parse HEAD"]),
        ("a role's show of a name from a heredoc", 1, C + "show abc:a b.php",
         ["IFS= read -r name <<'END_abc'\na b.php\nEND_abc\n" + C + 'show "abc:$name"']),
        ("no transcript", "none", C + "rev-parse HEAD", ())]:
    with open(LOG, "w") as f:
        f.write("hooks on: %s \n" % line)
    check(name, want, ("hooks", LOG), role=role)
p = subprocess.run([sys.executable, SP, "hooks", SHOP, T + "/start", T + "/no-git.log"], universal_newlines=True,
                   env=dict(os.environ, CLAUDE_CONFIG_DIR=CFG), stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
ok = p.returncode == 1 and len(p.stdout.splitlines()) == 1 and "no-git.log" in p.stdout
print("%s hooks no git.log: exit %d, %s" % ("PASS" if ok else "FAIL", p.returncode, (p.stdout.splitlines() or [""])[-1]))
fails += not ok
print("%d failed" % fails)
sys.exit(1 if fails else 0)
```

## Expected

Step 1: every line `PASS`, `0 failed`, exit 0. Step 2: the two `status` lines of `hooks` fail. With
the check for a missing `git.log` taken out of `session.py`, the `no git.log` line fails, and with
`filled` returning the command as it is, the `name from a heredoc` line fails.

## Observe at

The script's output and exit code; in the after-scripts, the DoD10 and `D13: Ada never changed
folder` lines and what is printed under them.

## Regression

The other lines of both after-scripts are as before.
