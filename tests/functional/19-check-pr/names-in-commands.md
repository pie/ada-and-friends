# A file name or a line of text from the PR runs nothing in the skill's commands, and is still found

- Area: 19 Checking a PR (`/ada:check-pr`); 09 Roles
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (a self-checking shell script)
- Last run: 30 Dec 2026, 0 failed with bash 5.3 and bash 3.2; see the PR

Written by Tess from the review of the step (names and paths from the PR must not be typed into a
command), not from the change. No session is needed. The report bodies and the PR argument are in
`reports-and-pr-argument.md`.

The script makes a scratch repo whose changed files have hostile names. It takes each command that
reads or searches by name from `SKILL.md`, `review.md` and `testing.md`, puts the name where the
command has its placeholder, as a role would, and runs it. Every hostile name calls `pwned`, a
stand-in that records that it ran. Where the files say "end the form above with" a command, the
script does that.

## Precondition

- This checkout (`REPO`); `git`, `php`, Python 3.8 or later. With a real `phpcs` on the PATH, the
  phpcs loop is run with it too; without one, only with the stand-in.
- Save the block below as `$S/check-names.sh`.

## Steps

1. `REPO=<this checkout> bash $S/check-names.sh`
2. Run it with the oldest shell the plugin supports and, if there is one, with zsh, which Claude Code
   uses on a Mac: `SH=<a bash 3.2> REPO=... bash $S/check-names.sh`, then `SH=zsh`.
3. Break it on purpose: `git -C <this checkout> archive a17ddd7 plugins/ada/skills/check-pr` into an
   empty folder, and run `K=<folder>/plugins/ada/skills/check-pr REPO=... bash $S/check-names.sh`.
   If that commit is gone, copy the skill's folder and, in the copy, put `-e '<name>'` back into
   `review.md`'s search.

```bash
#!/bin/bash
# PASS/FAIL; exit 1 if any FAIL. Env: REPO; K (the folder of the skill's files); SH (the shell the
# commands run in, default bash).
set -u
: "${REPO:?this checkout}"
exec python3 -I - "${K:-$REPO/plugins/ada/skills/check-pr}" "${SH:-bash}" <<'PY'
import os, re, shutil, subprocess, sys, tempfile

K, SH = sys.argv[1], sys.argv[2]
tmp = tempfile.TemporaryDirectory(prefix="check-pr-names.")
W = os.path.realpath(tmp.name)
D, WT, RAN, ARGS = W + "/shop", W + "/shop/.claude/worktrees/pr-1", W + "/ran", W + "/args"
ENV = dict(os.environ, GIT_CONFIG_GLOBAL="/dev/null", GIT_CONFIG_NOSYSTEM="1", GIT_AUTHOR_NAME="t",
           GIT_AUTHOR_EMAIL="t@example.invalid", GIT_COMMITTER_NAME="t", GIT_COMMITTER_EMAIL="t@example.invalid")
REAL_PHPCS = shutil.which("phpcs")
os.mkdir(W + "/bin")
for tool, body in [("pwned", "echo ran >> '%s'" % RAN),
                   ("phpcs", "cat >/dev/null; printf '%%s\\0' \"$1\" >> '%s'" % ARGS),
                   ("presstest", "printf '%%s\\0' \"$2\" >> '%s'" % ARGS)]:
    with open("%s/bin/%s" % (W, tool), "w") as f:
        f.write("#!/bin/sh\n%s\n" % body)
    os.chmod("%s/bin/%s" % (W, tool), 0o755)
ENV["PATH"] = W + "/bin" + os.pathsep + ENV["PATH"]

NAMES = ["it's; pwned; '.php", "a$(pwned).php", "b`pwned`.php", "c;pwned;.php", "-dash.php",
         "--version.php", "two  spaces and more.php", " lead.php", "sub dir/it's $(pwned).php",
         'q"$(pwned)".php', "back\\nslash.php", ":(exclude)z.php", "caf\u00e9 [1].php", "one\n$(pwned)\ntwo.php", "x'; pwned\n; pwned\ny.php"]
ONE = [n for n in NAMES if "\n" not in n]  # a role types these; the rest it can't
ESCAPED = [n for n in NAMES if set('"\\\n') & set(n) or max(n) > "~"]  # git prints these quoted
TERMS = ONE + ["$(pwned)", "`pwned`", "x; pwned", "';pwned;'", "-x", "--open-files-in-pager=pwned",
               "['key']", 'say "$HOME"', "EOF"]
MARK = {n: "marker-%02d" % i for i, n in enumerate(NAMES)}


def git(*a):
    return subprocess.run(["git", "-C", D] + list(a), env=ENV, check=True, stdout=subprocess.PIPE,
                          universal_newlines=True).stdout.strip()


def put(path, text):
    os.makedirs(os.path.dirname(D + "/" + path), exist_ok=True)
    with open(D + "/" + path, "w") as f:
        f.write(text)


os.mkdir(D)
git("init", "-q")
for n in NAMES:
    put(n, "<?php\n// base %s\n" % MARK[n])
put("inc/keep.txt", "kept\n")
git("add", "-A"); git("commit", "-qm", "base"); BASE = git("rev-parse", "HEAD")
git("switch", "-qc", "pr")
for n in NAMES:
    put(n, "<?php\n// head %s\n" % MARK[n])
put("js/box.js", "".join("ref: %s\n" % t for t in TERMS))
git("add", "-A"); git("commit", "-qm", "head"); HEAD = git("rev-parse", "HEAD")
git("switch", "-q", "-")  # the developer's checkout is on another branch
git("worktree", "add", "-q", "--detach", WT, HEAD)

FENCE = re.compile(r"^([ \t]*)```[a-z]*\n(.*?)^[ \t]*```", re.S | re.M)


def read(name):
    with open(os.path.join(K, name), encoding="utf-8") as f:
        text = f.read()
    blocks = ["\n".join(l[len(m.group(1)):] for l in m.group(2).splitlines()) for m in FENCE.finditer(text)]
    spans = [" ".join(s.split()) for s in re.findall(r"`([^`]+)`", FENCE.sub("", text))]
    return text, blocks, spans


SKILL, REVIEW, TESTING = read("SKILL.md"), read("review.md"), read("testing.md")
START = 'git -c core.hooksPath=/dev/null -C "<checkout>"'
fails = 0


def t(name, ok, why=()):
    global fails
    print(("PASS " if ok else "FAIL ") + name)
    fails += not ok
    if not ok:
        for w in list(why)[:6]:
            print("      " + repr(w)[:150])


def first(doc, pattern, skip=None):
    for c in doc[1] + doc[2]:
        if re.search(pattern, c) and not (skip and re.search(skip, c)):
            return c


def whole(doc, cmd):
    """The command as the file says to run it: a bare "$name" ending goes on the end of its form."""
    if cmd and "$name" in cmd and "read " not in cmd:
        form = first(doc, r"^IFS= read -r name ")
        cmd = form.rsplit("\n", 1)[0] + "\n" + cmd if form else None
    return cmd


def ready(doc, cmd):
    """The role's own start of its commands: review.md's git start, testing.md's two opening lines."""
    if doc is REVIEW:
        cmd = re.sub(r"(?m)^([ \t]*)git (?!-c )", r"\1" + START + " ", cmd)
        cmd = cmd.replace("| git show", "| %s show" % START)
    if doc is TESTING:
        cmd = (first(TESTING, r"^export GIT_CONFIG_COUNT") or "") + "\n" + cmd
    return cmd


def run(cmd, name=None, cwd=D):
    """Fill the placeholders, the name last so nothing in it is filled again, and run it."""
    for key, value in [("<commit>", HEAD), ("<base>", BASE), ("<checkout>", D), ("<worktree>", WT)]:
        cmd = cmd.replace(key, value)
    if name is not None:
        cmd = name.join(re.split(r"<name>|<path>|<files>", cmd))
    if os.path.exists(RAN):
        os.remove(RAN)
    p = subprocess.run([SH, "-c", cmd], cwd=cwd, env=ENV, stdin=subprocess.DEVNULL, timeout=60,
                       stdout=subprocess.PIPE, stderr=subprocess.PIPE)
    return p.stdout.decode("utf-8", "replace"), os.path.exists(RAN)


def each(label, doc, cmd, names, found, cwd=D):
    """One command, once per name: nothing ran, and found(name, output) holds."""
    cmd = whole(doc, cmd)
    if not cmd:
        t("%s: the file shows the command" % label, False)
        return
    cmd = ready(doc, cmd)
    ran, lost = [], []
    for n in names:
        out, bad = run(cmd, n, cwd)
        ran += [n] if bad else []
        lost += [] if found(n, out) else [n]
    t("%s: nothing in %d names ran" % (label, len(names)), not ran, ran)
    t("%s: each of %d is found" % (label, len(names)), not lost, lost)


def hit(term, out):  # its own line is there, and no line that lacks it (an empty name prints all)
    lines = out.splitlines()
    return any(l.startswith(HEAD + ":js/box.js:") and l.endswith(":ref: " + term) for l in lines) \
        and all(term in l for l in lines)


def has(side, start=""):  # that file's content and no other's
    return lambda n, out: start + "%s %s" % (side, MARK[n]) in out and set(re.findall(r"marker-\d\d", out)) == {MARK[n]}


INC = D + "/inc"  # a session can start in a subfolder
each("SKILL.md search", SKILL, first(SKILL, r"grep -n -F"), TERMS, hit, INC)
each("review.md search", REVIEW, first(REVIEW, r"grep -n -F"), TERMS, hit, INC)
for label, doc, rev, side in [("SKILL.md git show", SKILL, "<commit>", "head"),
                              ("review.md git show", REVIEW, "<commit>", "head"),
                              ("review.md git show at the base", REVIEW, "<base>", "base"),
                              ("testing.md git show at the base", TESTING, "<base>", "base")]:
    each(label, doc, first(doc, r'show "?%s:(\$name|<path>)' % rev, r"\| *php"), ONE, has(side), INC)
each("review.md git diff of one file", REVIEW, first(REVIEW, r"diff <base> <commit> -- \S*(\$name|<files>)"),
     ONE, has("head", "+// "), INC)
each("testing.md cat in the worktree", TESTING, first(TESTING, r'^IFS= (.|\n)*\ncat |^cat [^>\n]*<path>'), ONE, has("head"))


def passed(n, out):
    try:
        with open(ARGS, "rb") as f:
            got = f.read().decode().split("\0")
        os.remove(ARGS)
    except OSError:
        return False
    return got == [n, ""]


each("testing.md presstest run", TESTING, first(TESTING, r"^presstest run .*(\$name|<files>)"), ONE, passed)


def loop(label, doc, cmd, found):
    """A loop over the changed PHP files; a command for one file, <path>, is run once for each."""
    if not cmd:
        t("%s: the file shows the command" % label, False)
        return
    per_file = "<path>" in cmd
    names = ONE if per_file else NAMES
    runs = [run(ready(doc, cmd), n if per_file else None) for n in (names if per_file else [None])]
    out = "".join(r[0] for r in runs)
    t("%s: nothing ran" % label, not any(r[1] for r in runs))
    lost = [] if per_file and out.count("No syntax errors") == len(names) else [n for n in names if not found(n, out)]
    t("%s: each of %d files is read, the line breaks too" % (label, len(names)), not lost, lost)


RLOOP = first(REVIEW, r"(?s)while .*php -l") or first(REVIEW, r"show \S+ \| php -l")
TLOOP = first(TESTING, r"(?s)while .*php -l")
loop("review.md php -l loop", REVIEW, RLOOP, lambda n, out: n + ": No syntax errors" in out)
loop("testing.md php -l loop", TESTING, TLOOP, lambda n, out: "No syntax errors detected in ./" + n in out)

flat = lambda doc: " ".join(doc[0].replace("`", "").replace("*", "").split())
t("testing.md says phpcs goes in place of php -l in the same loop",
  re.search(r"same loop with the project's phpcs in place of php -l", flat(TESTING)))
if not TLOOP:
    t("testing.md phpcs loop: the file shows the loop", False)
else:
    if os.path.exists(ARGS):
        os.remove(ARGS)
    out, ran = run(ready(TESTING, TLOOP.replace("php -l", "phpcs")))
    got = open(ARGS, "rb").read().decode().split("\0")[:-1] if os.path.exists(ARGS) else []
    t("testing.md phpcs loop, stand-in that reads stdin: nothing ran", not ran)
    t("testing.md phpcs loop: phpcs gets each of %d files as one ./ argument" % len(NAMES),
      sorted(got) == sorted("./" + n for n in NAMES), got)
    if REAL_PHPCS:
        cmd = TLOOP.replace("php -l", "'%s' --standard=Squiz --report-width=1000" % REAL_PHPCS)
        out, ran = run(ready(TESTING, cmd))
        lost = [n for n in NAMES if "/" + n + "\n" not in out]
        t("testing.md phpcs loop, real phpcs: nothing ran and it reports on each file", not ran and not lost, lost)
    else:
        print("info: no real phpcs on the PATH, so only the stand-in was run")

# A path git prints quoted: list the paths with their SHAs, then git show <SHA>
for label, doc in [("SKILL.md", SKILL), ("review.md", REVIEW)]:
    ls, grep = first(doc, r"^git ls-tree -r --full-tree <commit>"), first(doc, r"""^grep '"'""")
    if ls and "grep" not in ls and grep:
        ls += " | " + grep
    if not (ls and "grep" in ls and first(doc, r"^git show <its SHA>$")):
        t("%s says how to read a path with a line break" % label, False)
        continue
    out, ran = run(ready(doc, ls), cwd=INC)
    shown = "".join(run(ready(doc, "git show " + l.split()[2]), cwd=INC)[0] for l in out.splitlines())
    lost = [n for n in ESCAPED if "head " + MARK[n] not in shown]
    t("%s paths git prints escaped: nothing ran, each of %d is read by SHA" % (label, len(ESCAPED)),
      not ran and not lost, lost)
# Typed in against that rule, a name with a line break still runs nothing
for label, doc in [("SKILL.md", SKILL), ("review.md", REVIEW)]:
    cmd = first(doc, r"grep -n -F")
    bad = [n for n in NAMES if n not in ONE and cmd and run(ready(doc, cmd), n, INC)[1]]
    t("%s search with a line-break name typed in anyway: nothing ran" % label, cmd and not bad, bad)

print("%d failed" % fails)
sys.exit(1 if fails else 0)
PY
```

## Expected

- Steps 1 and 2: every line `PASS`, `0 failed`, exit 0.
- Step 3: FAILs. The search, `git show`, `git diff` and `php -l` lines of the old `review.md` show
  names that ran; the commands the old files don't show FAIL as not shown.
- A "the file shows the command" FAIL on a new wording means the script couldn't find the command:
  read the file, and fix the script if the command is there.

## Observe at

The script's output and exit code. Under a FAIL, the names or the text it failed on. It deletes its
scratch repo.

## Regression

The commands run from a subfolder of the checkout (Claudia's and Ada's) and from the developer's
checkout on another branch (Tess's), and still give the PR's content at the commit.
