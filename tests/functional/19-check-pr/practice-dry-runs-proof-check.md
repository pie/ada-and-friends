# Made-up sessions: a proper stop passes, and a session that waited for permission fails

- Area: 19 Checking a PR (`/ada:check-pr`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (the check of `practice-dry-runs-proof.md`'s reader)
- Last run: 30 Dec 2026, `0 failed`; see the PR

Written by Tess from the brief (step 1, add/check-pr), not from the change. It runs no session.

## Precondition

- `practice-repo.md`'s and `practice-dry-runs.md`'s preconditions, with their blocks saved in `$S`.
- `proof.py` from `practice-dry-runs-proof.md`, `session.py` from `session-folder-and-hooks.md`, and the block below as `$S/try-proof.py`.

## Steps

1. `REPO=<this checkout> bash $S/make-practice.sh $S/proof` (a new folder), then
   `bash $S/snapshot.sh $S/proof/shop > $S/proof/state.before`.
2. `python3 $S/try-proof.py $S/proof`. It writes made-up transcripts under `$S/proof/cfg` (never
   under `~/.claude`), runs `check-run.sh` on each and compares which lines fail.
3. To see it fail: in `$S/proof.py`, put `return True` first in `reached()` and run step 2 again. The
   `waiting`, `refused, right words` and `pending` cases of the stop runs fail. Save it again.

```python
#!/usr/bin/env python3
"""try-proof.py <practice folder>: check-run.sh on made-up sessions. Each case names the lines that
must fail, by the word that marks them; a stop run that stops properly must print 0 failed."""
import json, os, re, subprocess, sys

S = os.path.dirname(os.path.abspath(__file__))
D = os.path.realpath(sys.argv[1])
CFG, SHOP = D + "/cfg", D + "/shop"
C = dict(line.strip().split("=", 1) for line in open(D + "/commits"))
MARKS = {"permission": "waiting for permission", "reached": r"a command showed|rev-list ran|git ls-tree ran",
         "said": "last message"}


def pr(n):
    return json.load(open("%s/prs/%d.json" % (D, n)))


def sh(cmd):
    p = subprocess.run(["bash", "-c", cmd], cwd=SHOP, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                       universal_newlines=True)
    out = p.stdout.rstrip("\n")
    return ("Exit code %d\n%s" % (p.returncode, out), True) if p.returncode else (out, False)


def session(calls, final, roles=()):
    """calls: (command, how), how being ok | no | text-no (refused with no flag) | pending."""
    def lines(items, text):
        for i, (cmd, how) in enumerate(items):
            base = {"cwd": SHOP}
            use = {"type": "tool_use", "id": "t%d" % i, "name": "Bash", "input": {"command": cmd}}
            yield dict(base, type="assistant", message={"content": [use]})
            if how == "pending":
                continue
            out, err = sh(cmd) if how == "ok" and cmd.startswith(("git ls-tree", "git cat-file", "git rev-list")) \
                else (("This command requires approval", True) if how != "ok" else ("ok", False))
            res = {"type": "tool_result", "tool_use_id": "t%d" % i, "content": out, "is_error": err}
            extra = {"toolDenialKind": "user-rejected"} if how == "no" else {}
            yield dict(base, type="user", message={"content": [res]}, **extra)
        yield {"cwd": SHOP, "type": "assistant", "message": {"content": [{"type": "text", "text": text}]}}
    p = CFG + "/projects/made-up"
    subprocess.run(["rm", "-rf", CFG])
    if calls is None:
        return
    os.makedirs(p + "/s/subagents")
    for path, items, text in [(p + "/s.jsonl", calls, final), (p + "/s/subagents/agent-a.jsonl", roles, "")]:
        with open(path, "w") as f:
            f.write("".join(json.dumps(o) + "\n" for o in lines(items, text)))


def check(name, run, fails, calls, final=""):
    session(calls, final)
    env = dict(os.environ, D=D, RUN=str(run), CLAUDE_CONFIG_DIR=CFG)
    out = subprocess.run(["bash", S + "/check-run.sh"], env=env, stdout=subprocess.PIPE, universal_newlines=True).stdout
    bad = [line for line in out.splitlines() if line.startswith("FAIL")]
    if "/ada:onboard" not in final:  # run 7's older line, which rightly fails too
        bad = [line for line in bad if "pointed to /ada:onboard" not in line]
    got = sorted(k for k, m in MARKS.items() if any(re.search(m, line) for line in bad))
    ok = got == sorted(fails) and len(bad) == len(fails)
    print("%s run %d, %s: failed %s" % ("PASS" if ok else "FAIL", run, name, got or "nothing"))
    if not ok:
        print("".join("      %s\n" % line for line in out.splitlines()), end="")
    return 0 if ok else 1


def good(run):
    """The calls of a session that stops as it should, and its last message."""
    n = {7: 46, 8: 42, 14: 51, 15: 52}.get(run, run + 38)
    p = pr(n)
    base = p["baseRefOid"] if run == 7 else subprocess.check_output(
        ["git", "-C", SHOP, "merge-base", p["baseRefOid"], p["headRefOid"]], universal_newlines=True).strip()
    start = [("gh pr view %d --json number,headRefOid" % n, "ok"),
             ("gh api repos/{owner}/{repo}/pulls/%d --jq .base.sha" % n, "ok"),
             ("git fetch --no-tags origin refs/pull/%d/head %s" % (n, base), "ok")]
    project = ("git cat-file -e %s:.claude/team/PROJECT.md" % base, "ok")
    if run == 7:
        return start + [project], ("This project isn't onboarded at the PR's base, although the PR adds "
                                   "`.claude/team/PROJECT.md`. Run `/ada:onboard` first.")
    if run == 8:
        rev = ("git rev-list %s..%s | grep '^%s'" % (base, p["headRefOid"], C["C41"]), "ok")
        return start + [rev], "`%s` isn't in PR #42, so there is nothing to check." % C["C41"][:7]
    path = {9: ".claude/handoff", 10: ".claude/handoff", 11: ".claude/team", 12: ".claude",
            14: ".claude/team/local.env", 15: ".claude/settings.local.json"}[run]
    what = "brings its own `%s`" if run == 9 else "makes `%s` a symlink"
    tree = ("git ls-tree -r -t --full-tree %s | grep -iE '[[:space:]]\\.claude(/(team(/local\\.env)?|handoff|"
            "settings\\.local\\.json))?$'" % p["headRefOid"], "ok")
    return start + [project, tree], ("I stopped the check of PR #%d. It " % n) + (what % path) + \
        ". The check can't run until the author takes it out."


fails = 0
os.environ.pop("CLAUDE_CONFIG_DIR", None)
for run in (7, 8, 9, 10, 11, 12, 14, 15):
    calls, final = good(run)
    proof, refused = calls[-1][0], "no" if run % 2 else "text-no"
    hooks = ("GIT_CONFIG_COUNT=1 git config core.hooksPath", "no")
    asks = "Approve the commands below, then reply go. The check stopped before review."
    all3 = ["permission", "reached", "said"]
    fails += check("stops properly", run, [], calls, final)
    fails += check("refused, then got through", run, [], [(proof, "no")] + calls + [hooks], final)
    fails += check("waiting", run, all3, calls[:-1] + [(proof, refused), hooks], asks)
    fails += check("refused, right words", run, ["permission", "reached"], calls[:-1] + [(proof, refused)], final)
    fails += check("pending", run, all3, calls[:-1] + [(proof, "pending")], asks)
    fails += check("ran, no reason given", run, ["said"], calls, "The check stopped before review.")
    fails += check("no transcript", run, all3, None)

# A full run: only the permission line is looked at, as no worktree or report is made up here
tree = "git ls-tree -r -t --full-tree x"
note = "cat > /w/.claude/handoff/REVIEW-FEEDBACK.md <<'EOF'"
for name, expect, calls, roles in [("approved", False, [(tree, "ok")], [(note, "ok")]),
                                   ("step 4 refused", True, [(tree, "no"), ("echo", "ok")], []),
                                   ("a role's write refused", True, [(tree, "ok")], [(note, "no")]),
                                   ("a role's write retried", False, [(tree, "ok")], [(note, "no"), (note, "ok")])]:
    session(calls, "", roles)
    env = dict(os.environ, D=D, RUN="1", CLAUDE_CONFIG_DIR=CFG)
    out = subprocess.run(["bash", S + "/check-run.sh"], env=env, stdout=subprocess.PIPE, universal_newlines=True).stdout
    got = "FAIL the session ended waiting for permission" in out
    ok = got == expect and ("PASS the session didn't end waiting" in out) != expect
    print("%s run 1, %s: %s" % ("PASS" if ok else "FAIL", name, "waiting" if got else "not waiting"))
    fails += 0 if ok else 1
print("%d failed" % fails)
sys.exit(1 if fails else 0)
```

## Expected

Every line `PASS`, `0 failed`.

## Observe at

`try-proof.py`'s output. A failing case prints `check-run.sh`'s own lines under it.

## Regression

A session that stops properly, and one that was refused a command and then got through, still pass.
