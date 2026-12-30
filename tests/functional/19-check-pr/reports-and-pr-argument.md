# A report body with PR text in it can't end early, each file states the rules for names, and only a PR number or PR link gets into a command

- Area: 19 Checking a PR (`/ada:check-pr`); 09 Roles
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (a self-checking shell script)
- Last run: 30 Dec 2026, 0 failed with bash 5.3 and bash 3.2; fails on the skill before the fix and with a rule sentence taken out; see the PR

Written by Tess from the review of the step (a report body must not end early; the PR argument has
an exact form), not from the change. No session is needed. The names in commands are in
`names-in-commands.md`.

The script takes the line that writes a report with Bash from each of the skill's files, gives it a
body holding lines that would end it early, and runs it. It takes the patterns step 1 gives for the
PR argument and tries good and bad arguments against them. Ada applies them by reading, so this
shows the patterns are right, not that a session follows them.

## Precondition

- This checkout (`REPO`); `git`, Python 3.8 or later.
- Save the block below as `$S/check-reports.sh`.

## Steps

1. `REPO=<this checkout> bash $S/check-reports.sh`
2. The same with a bash 3.2: `SH=<a bash 3.2> REPO=... bash $S/check-reports.sh`.
3. Break it on purpose: `git -C <this checkout> archive a17ddd7 plugins/ada/skills/check-pr` into an
   empty folder, and run `K=<folder>/plugins/ada/skills/check-pr REPO=... bash $S/check-reports.sh`.
   If that commit is gone, copy the skill's folder and, in the copy, put `<<'EOF'` into `review.md`'s
   report line, and `.*` after `github\.com/` in `SKILL.md`'s link pattern.
4. On a copy of the skill's folder, one change at a time, each run as in step 3 with `K=<the copy>`:
   in one of the three files, take out the sentence "Only one line ever goes in the form."; take out
   the sentence on a name with a line break ("A name with a line break can only be read by SHA." in
   `SKILL.md` and `review.md`, "Only a name with a line break can't go in it: ..." in
   `testing.md`); or, in `testing.md`, put back the old bullet: "A path that git prints in double
   quotes is escaped: it holds a line break, say. Don't type it. Put a check that needs it under Not
   verified, with why."

```bash
#!/bin/bash
# PASS/FAIL; exit 1 if any FAIL. Env: REPO; K (the folder of the skill's files); SH (the shell the
# commands run in, default bash).
set -u
: "${REPO:?this checkout}"
exec python3 -I - "${K:-$REPO/plugins/ada/skills/check-pr}" "${SH:-bash}" <<'PY'
import os, re, subprocess, sys, tempfile

K, SH = sys.argv[1], sys.argv[2]
tmp = tempfile.TemporaryDirectory(prefix="check-pr-reports.")
W = os.path.realpath(tmp.name)
RAN, HEAD = W + "/ran", "0123456789abcdef0123456789abcdef01234567"
os.mkdir(W + "/bin")
with open(W + "/bin/pwned", "w") as f:
    f.write("#!/bin/sh\necho ran >> '%s'\n" % RAN)
os.chmod(W + "/bin/pwned", 0o755)
ENV = dict(os.environ, PATH=W + "/bin" + os.pathsep + os.environ["PATH"])
FENCE = re.compile(r"^([ \t]*)```[a-z]*\n(.*?)^[ \t]*```", re.S | re.M)
fails = 0


def read(name):
    with open(os.path.join(K, name), encoding="utf-8") as f:
        text = f.read()
    blocks = ["\n".join(l[len(m.group(1)):] for l in m.group(2).splitlines()) for m in FENCE.finditer(text)]
    spans = [" ".join(s.split()) for s in re.findall(r"`([^`]+)`", FENCE.sub("", text))]
    return text, blocks, spans


def t(name, ok, why=()):
    global fails
    print(("PASS " if ok else "FAIL ") + name)
    fails += not ok
    if not ok:
        for w in list(why)[:8]:
            print("      " + repr(w)[:150])


def flat(doc):
    return " ".join(doc[0].replace("`", "").replace("*", "").split())


def run(script, *args):
    return subprocess.run([SH, "-c", script, "_"] + list(args), cwd=W, env=ENV, stdin=subprocess.DEVNULL,
                          timeout=60, stdout=subprocess.PIPE, stderr=subprocess.PIPE).returncode


DOCS = [(n, read(n)) for n in ("SKILL.md", "review.md", "testing.md")]

# The reports: the body holds a line EOF, then one that is just the delimiter's own name
for label, doc in DOCS:
    openings = [c for c in doc[1] + doc[2] if re.search(r"""^cat > "[^"]*" <<'[^']+'$""", c)]
    if not openings:
        t("%s shows the line that writes a file with Bash" % label, False)
        continue
    target = W + "/report " + label
    opening = re.sub(r'"[^"]*"', lambda m: '"%s"' % target, openings[0]).replace("<commit>", HEAD)
    end = opening.split("<<'")[1][:-1]
    for what, line in [("EOF", "EOF"), ("END_<commit>", "END_" + HEAD)]:
        body = "Safe to run: YES\n%s\npwned\n$(pwned) `pwned` it's \\ \"q\" $HOME\nlast\n" % line
        word, script = end, opening
        if what != "EOF" and line == end:  # the files' own rule: check for it, and add letters to both lines
            if not re.search(r"add the same letters to both END_ lines", flat(doc)):
                t("%s says what to do when a line is just END_<commit>" % label, False)
                continue
            word = end + "xx"
            script = opening.replace("<<'%s'" % end, "<<'%s'" % word)
        for gone in (RAN, target):
            if os.path.exists(gone):
                os.remove(gone)
        run(script + "\n" + body + word + "\n")
        got = open(target).read() if os.path.exists(target) else None
        t("%s report with a line %s: nothing ran, and the file is the whole body" % (label, what),
          not os.path.exists(RAN) and got == body, [got])

# The wording of the rule
for label, doc in DOCS:
    text = flat(doc)
    rule = re.search(r"never type text from the PR[^.]{0,60} into a command", text, re.I)
    name = re.search(r"<name>|<path>|\$name", text)
    t("%s has the rule, before its first command that takes a name" % label,
      rule and name and rule.start() < name.start())
    t("%s gives the exact plain name that may be typed" % label,
      "A-Z, a-z, 0-9, _, -, . and /, and not starting with -, may be typed" in text)
    t("%s says what to do with a line break in a name" % label, re.search(r"line break", text))
    t("%s says only one line ever goes in the form, and what to do with several" % label,
      re.search(r"only one line ever goes in the form\. For a string that runs over several lines, "
                r"use one of its lines", text, re.I))
    kept = (r"Only a name with a line break can't go in it" if label == "testing.md"
            else r"A name with a line break can only be read by SHA")
    t("%s keeps only a name with a line break out of the form, not every quoted path" % label,
      re.search(r"Put its real name in the form[^.]{0,60}\. " + kept, text)
      and not re.search(r"Don't type it\.", text))
    t("%s says to check no line is just END_<commit>" % label,
      re.search(r"no line of [^.]{0,60}is just END_<commit>", text))

# The PR argument: step 1's own patterns
skill = DOCS[0][1]
step = lambda n: (re.search(r"(?ms)^%d\. \*\*.*?(?=^%d\. \*\*)" % (n, n + 1), skill[0]) or [""])[0]
one = step(1)
pats = re.findall(r"`(\^[^`]*\$)`", one)
t("step 1 gives the exact forms: a number and a link", len(pats) == 2, pats)
L = "https://github.com/pie/ada-and-friends/pull/101"
GOOD = ["1", "101", L, L + "/", L + "/files", L + "/commits/abc1234", L + "#issuecomment-12", L + "?w=1",
        L + "/files#diff-ab_c", "https://github.com/a.b_c-9/R.e_p-o/pull/7"]
BAD = ["", "abc", "#101", "-1", "--web", "-R", "101a", "101;pwned", "101 --web", "$(pwned)", "`pwned`",
       "101\npwned", "../101", "github.com/o/r/pull/1", "http://github.com/o/r/pull/1",
       "https://gitlab.com/o/r/pull/1", "https://github.com.evil.test/o/r/pull/1",
       "https://github.com@evil.test/o/r/pull/1", "https://githubXcom/o/r/pull/1", " " + L, "--repo=x " + L,
       "https://github.com/o/r/pull/", "https://github.com/o/r/pull/abc", L + "x", L + ";pwned", L + " --web",
       L + "\npwned", "https://github.com/o/r/issues/1", "https://github.com/o/r/x/pull/1",
       "https://github.com//r/pull/1", "https://github.com/o;pwned/r/pull/1", "https://github.com/o/r$(pwned)/pull/1",
       "https://github.com/o'/r/pull/1", "https://github.com/o r/r/pull/1", "https://github.com/o/r`pwned`/pull/1"]


def matches(arg):  # an ERE match by the shell, of the whole argument
    return any(run('[[ $1 =~ $2 ]]', arg, p) == 0 for p in pats)


missed = [a for a in GOOD if not matches(a)]
t("step 1's patterns accept each of %d good arguments" % len(GOOD), pats and not missed, missed)
let_in = [a for a in BAD if matches(a)]
t("step 1's patterns refuse each of %d bad arguments" % len(BAD), pats and not let_in, let_in)
s1 = " ".join(one.replace("`", "").split())
for label, want in [("they are read before any command runs", r"before you run any command"),
                    ("the trailing part is dropped", r"Drop whatever follows the number"),
                    ("anything else: say what is needed and stop", r"anything else[^.]*say what is needed and stop"),
                    ("only the cleaned form is used in commands",
                     r"<PR> below is the number, or the link up to its number\. Never put what was typed into a command in any other form"),
                    ("the commit is 7 to 40 characters, 0-9 and a-f", r"commit: 7 to 40 characters, 0-9 and a-f")]:
    t("step 1: " + label, re.search(want, s1))
s2 = " ".join(step(2).replace("`", "").split())
t("step 2 uses <PR>, and no other form of the argument", re.search(r"gh pr view <PR> ", s2))
t("regression: step 2 still refuses a link to another repo",
  re.search(r"FETCH_HEAD must be headRefOid.*link is for another repo.*say so and stop", s2))

print("%d failed" % fails)
sys.exit(1 if fails else 0)
PY
```

## Expected

- Steps 1 and 2: every line `PASS`, `0 failed`, exit 0.
- Step 3: FAILs. The old `review.md` and `testing.md` report lines cut the body off at its `EOF`
  line and run what follows; `SKILL.md` shows no line, step 1 gives no pattern, and no file has
  the rule. The two `END_<commit>` report lines pass, because `EOF` was the delimiter then, as do
  the step 1 lines on the commit and on stopping, and both step 2 lines.
- Step 4: one FAIL each time, the line for that file and that rule: "says only one line ever goes in
  the form" or "keeps only a name with a line break out of the form".

## Observe at

The script's output and exit code. Under a FAIL, the text or arguments it failed on. It deletes its
scratch folder.

## Regression

Step 2 of the skill still refuses a link to another repo (the last line).
