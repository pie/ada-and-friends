# Skill and agent descriptions stay short, and a change to one leaves the rest of its file alone

- Area: 08 Session flow (skills `begin`, `pickup`, `bughunt`, `design`, `onboard`, `release-test`,
  and the preloaded skills); 09 Roles (agents `bob`, `claudia`, `tess`)
- Asana: https://app.asana.com/1/100438094841948/task/1219903740884150
- Automate as: none (a self-checking shell script)
- Last run: 30 Dec 2026, all PASS; see the PR

That each skill is still picked and each agent still preloads its skills is in `skill-picking.md`.

## Precondition

- This checkout, with the change in its working tree or committed, and `origin/next-release`
  fetched. Python 3.8 or later; PyYAML is optional (without it the YAML checks print `SKIP`).
- For step 2, an export of 1473dba, the commit before the descriptions were shortened:
  `git -C <this checkout> archive 1473dba | tar -x -C <empty folder>`.

## Steps

1. Save the block below as `check.sh` in a scratch folder (not in this repo) and run
   `REPO=<this checkout> bash check.sh`. Its table is the measure: each file's `description:`
   value, surrounding whitespace (and one pair of surrounding quotes) stripped, counted in
   characters, before (at `BASE`) and after (in `REPO`).
2. Break it on purpose: run it with `REPO=<the export> GITREPO=<this checkout> BASE=1473dba`. The
   two totals (3977), the five single-sentence checks, the list of files (no `standards-data` in an
   export from before that split), `design: the moved Write DESIGN.md section`, the `plugins/` grep,
   the README Licence line and the CHANGELOG line FAIL; every regression check PASSes. Then, in the
   export, change `model: opus` to `model: sonnet` in `agents/bob.md`, delete the line starting
   `You are Tess` in `agents/tess.md`, change `description: Start a piece` to
   `description: Start: a piece` in `skills/begin/SKILL.md`, delete `skills/pickup/`, and add
   `skills/extra/SKILL.md` with no `description:`. Run it again: the list of files now names
   `pickup` too, and `bob: frontmatter keys …`, `tess: body keeps …`, `begin frontmatter still
   parses as YAML` and `extra: has a description` FAIL as well.

```bash
#!/bin/bash
# Skill and agent descriptions: the measure, the target, frontmatter and bodies kept, the credit
# moved, the CHANGELOG entry. PASS/FAIL; exit 1 if any FAIL, 2 on a setup error.
# REPO: the checkout under test. GITREPO: a git checkout holding BASE (default REPO).
# BASE: the commit to compare with (default: the merge-base with origin/next-release).
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
GITREPO=${GITREPO:-$REPO}
BASE=${BASE:-$(git -C "$GITREPO" merge-base origin/next-release HEAD)}
command -v python3 >/dev/null || { echo "SETUP FAIL: no python3"; exit 2; }
git -C "$GITREPO" cat-file -e "$BASE^{commit}" 2>/dev/null || { echo "SETUP FAIL: no commit $BASE in $GITREPO"; exit 2; }
echo "REPO=$REPO BASE=$(git -C "$GITREPO" rev-parse --short "$BASE")"
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
# has <text> <regex>...: some paragraph (blank-line separated) of the text matches every regex, any case
has() { out=$(printf '%s\n' "$1" | awk -v RS= '{gsub(/\n/," "); print}'); shift; for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
# section <heading regex>: the lines under a "## " heading, up to the next one
section() { awk -v h="$1" '$0 ~ h {p=1; next} p && /^## /{exit} p'; }

# 1. The measure and the frontmatter and body checks (Python 3.8).
python3 - "$REPO" "$GITREPO" "$BASE" <<'PY'
import glob, os, re, subprocess, sys
REPO, GITREPO, BASE = sys.argv[1:4]
fails = 0
def t(name, ok, why=''):
    global fails
    print(('PASS ' if ok else 'FAIL ') + name + ('' if ok or not why else ' (' + why + ')'))
    if not ok:
        fails += 1
def base_text(rel):
    r = subprocess.run(['git', '-C', GITREPO, 'show', BASE + ':' + rel], stdout=subprocess.PIPE, stderr=subprocess.DEVNULL)
    return r.stdout.decode('utf-8') if r.returncode == 0 else None
def split(text):
    lines = text.replace('\r\n', '\n').split('\n')
    if not lines or lines[0].strip() != '---' or '---' not in lines[1:]:
        return None, lines
    end = lines.index('---', 1)
    return lines[1:end], lines[end + 1:]
def desc(fm):
    # The description value, surrounding whitespace (and one pair of surrounding quotes) stripped,
    # and the indexes of the frontmatter lines it takes.
    for i, l in enumerate(fm):
        if l.startswith('description:'):
            v = l[len('description:'):].strip()
            idx = [i]
            if v in ('>', '|', '>-', '|-'):
                parts = []
                for j in range(i + 1, len(fm)):
                    if fm[j].startswith((' ', '\t')) or not fm[j].strip():
                        parts.append(fm[j].strip()); idx.append(j)
                    else:
                        break
                v = ' '.join(p for p in parts if p)
            elif len(v) >= 2 and v[0] == v[-1] and v[0] in '"\'':
                v = v[1:-1]
            return v, idx
    return None, []
def label(rel):
    return rel.split('/')[-2] if rel.endswith('/SKILL.md') else os.path.basename(rel)[:-3]
pat = re.compile(r'^plugins/ada/(skills/[^/]+/SKILL\.md|agents/[^/]+\.md)$')
r = subprocess.run(['git', '-C', GITREPO, 'ls-tree', '-r', '--name-only', BASE, 'plugins/ada'], stdout=subprocess.PIPE)
base_files = sorted(n for n in r.stdout.decode().split('\n') if pat.match(n))
cur_files = sorted(os.path.relpath(p, REPO) for p in glob.glob(os.path.join(REPO, 'plugins/ada/skills/*/SKILL.md')) + glob.glob(os.path.join(REPO, 'plugins/ada/agents/*.md')))
# The 14 the limit was agreed for, and standards-data, split out of standards later (task
# 1221321875751200): the 15 share the 2,650. A file added since is held to the same average.
DATA = 'plugins/ada/skills/standards-data/SKILL.md'
WRITE = 'plugins/ada/skills/design/write-design.md'
FIRST = ['plugins/ada/skills/%s/SKILL.md' % n for n in ('begin bughunt design efficiency onboard pickup planning release-test '
         'standards standards-accessibility standards-tests').split()] + ['plugins/ada/agents/%s.md' % n for n in ('bob', 'claudia', 'tess')] + [DATA]
gone = [f for f in sorted(set(base_files + FIRST)) if f not in cur_files]
t('no skill or agent file that was there is gone', not gone, 'gone: ' + ' '.join(gone))
added = [f for f in cur_files if f not in base_files]
print('info: added since BASE: ' + (' '.join(label(f) for f in added) or 'none'))
skills = [f for f in cur_files if '/skills/' in f]
agents = [f for f in cur_files if '/agents/' in f]
print('before  after  file')
tb = ta = tf = 0
rows = []
for rel in skills + agents:
    bt = base_text(rel)
    if rel == DATA and bt is None:
        # New in the split: it has no BASE of its own, so it is measured and its text is checked
        # under standards, which it came from.
        ct = open(os.path.join(REPO, rel), encoding='utf-8').read()
        fm, body = split(ct)
        v, idx = desc(fm) if fm is not None else (None, [])
        ta += len(v or ''); tf += len(v or '')
        print('%6d %6d  %s' % (0, len(v or ''), label(rel)))
        rows.append((rel, fm, [], fm, body, v, idx))
        continue
    ct = open(os.path.join(REPO, rel), encoding='utf-8').read()
    bfm, bbody = split(bt) if bt is not None else (None, [])
    cfm, cbody = split(ct)
    bv = desc(bfm)[0] if bfm is not None else None
    cv, cidx = desc(cfm) if cfm is not None else (None, [])
    b = len(bv) if bv is not None else 0
    a = len(cv) if cv is not None else 0
    tb += b; ta += a; tf += a if rel in FIRST else 0
    print('%6d %6d  %s' % (b, a, label(rel)))
    rows.append((rel, bfm, bbody, cfm, cbody, cv, cidx))
print('%6d %6d  total (%d files)' % (tb, ta, len(rows)))
t('the first 14 files and standards-data: after total %d is 2,650 or fewer' % tf, tf <= 2650)
limit = 2650 + 2650 * max(0, len(rows) - len(FIRST)) // 14
t('all %d files: after total %d is %d or fewer (2,650, and 189 for each file since)' % (len(rows), ta, limit), ta <= limit)
for rel, bfm, bbody, cfm, cbody, cv, cidx in rows:
    n = label(rel)
    t('%s: has a description' % n, bool(cv))
    if rel in added:
        t('%s: frontmatter found, with its name' % n, cfm is not None and 'name: ' + n in cfm); continue
    if bfm is None or cfm is None:
        t('%s: frontmatter found' % n, False); continue
    bidx = desc(bfm)[1]
    bkeep = [l for i, l in enumerate(bfm) if i not in bidx]
    ckeep = [l for i, l in enumerate(cfm) if i not in cidx]
    # The split added ada:standards-data to these two.
    if n in ('bob', 'claudia'):
        bkeep = [l for l in bkeep if l != '  - ada:standards-data']
        ckeep = [l for l in ckeep if l != '  - ada:standards-data']
    t('%s: frontmatter keys other than description unchanged' % n, bkeep == ckeep)
    # The split moved the end of standards to standards-data, and design's Write DESIGN.md section to
    # write-design.md: a line that moved is looked for there too. Against a BASE from before the
    # split, only its pointers may differ: standards' pointer paragraph, and in the moved design text
    # a line naming Look first or Sign-off (sections left behind). The section's own heading stays
    # in SKILL.md and is looked for there. Moved design lines are looked for in the flattened text,
    # since a longer pointer can rewrap them.
    pre_split = base_text(DATA) is None
    if n == 'standards':
        if os.path.exists(os.path.join(REPO, DATA)):
            cbody = cbody + open(os.path.join(REPO, DATA), encoding='utf-8').read().split('\n')
        if pre_split:
            para = next((p for p in '\n'.join(bbody).split('\n\n') if 'standards-accessibility' in p), '')
            bbody = [l for l in bbody if l not in para.split('\n')]
    if n == 'design' and pre_split:
        moved = open(os.path.join(REPO, WRITE), encoding='utf-8').read() if os.path.exists(os.path.join(REPO, WRITE)) else ''
        flat = ' '.join(moved.split())
        # One pointer adds a section's name (Fallbacks): exactly those words are set back.
        flat = flat.replace('(the first fallback: `SKILL.md`, Fallbacks)', '(the first fallback)')
        a = next(i for i, l in enumerate(bbody) if l.startswith('## Write DESIGN.md'))
        z = next(i for i, l in enumerate(bbody) if i > a and l.startswith('## '))
        lost = [l for l in bbody[a + 1:z] if l.strip() and ' '.join(l.lstrip('#').split()) not in flat
                and not re.search(r'Look first|Sign-off', l)]
        t('design: the moved Write DESIGN.md section keeps every line, in write-design.md', not lost,
          'missing: ' + (lost[0][:60] if lost else ''))
        bbody = bbody[:a + 1] + bbody[z:]
    gone = [l for l in bbody if l.strip() and l not in cbody
            and not (n == 'efficiency' and re.search(r'three man team', l, re.I))]
    t('%s: body keeps every line it had (only additions)' % n, not gone, 'missing: ' + (gone[0][:60] if gone else ''))
for rel, bfm, bbody, cfm, cbody, cv, cidx in rows:
    n = label(rel)
    if n in ('standards', 'standards-data', 'standards-tests', 'standards-accessibility', 'efficiency', 'planning'):
        ends = len(re.findall(r'[.!?](\s|$)', re.sub(r'\b(e\.g|i\.e|etc|vs)\.(?=\s+\S)', r'\1', cv or '')))
        t('%s: description is a single sentence' % n, ends == 1, '%d sentence ends' % ends)
try:
    import yaml
except ImportError:
    yaml = None
    print('SKIP YAML parse checks: no PyYAML')
if yaml:
    for rel, bfm, bbody, cfm, cbody, cv, cidx in rows:
        def parses(fm):
            try:
                d = yaml.safe_load('\n'.join(fm))
                return isinstance(d, dict) and isinstance(d.get('description'), str)
            except Exception:
                return False
        if rel in added:
            t('%s: frontmatter parses as YAML' % label(rel), cfm is not None and parses(cfm))
        elif bfm is not None and parses(bfm):
            t('regression: %s frontmatter still parses as YAML' % label(rel), cfm is not None and parses(cfm))
        else:
            print('NOTE %s frontmatter did not parse as YAML at BASE' % label(rel))
sys.exit(1 if fails else 0)
PY
[ $? = 0 ] || fails=$((fails+1))

# 2. The credit moved to the README (DoD 6).
t "plugins/: grep finds no 'three man team' or 'adapted from'" sh -c "! grep -rni 'three man team\|adapted from' '$REPO/plugins/'"
LIC=$(section '^## Licence' < "$REPO/README.md")
t "README Licence credits the token-optimisation rules to Three Man Team (MIT, Russell Aaron)" has "$LIC" 'token' 'Three Man Team' 'MIT' 'Russell Aaron'
t "regression: README Licence still credits the team's structure to Three Man Team" has "$LIC" 'structure' 'Three Man Team'

# 3. The CHANGELOG entry (DoD 7): under Unreleased then, under 0.19.0 since.
t "CHANGELOG says the skill and agent descriptions are shorter" has "$(cat "$REPO/CHANGELOG.md")" 'skill and agent descriptions are shorter'
t "regression: CHANGELOG has one ## Unreleased, the first ## heading" sh -c "[ \"\$(grep -c '^## Unreleased' '$REPO/CHANGELOG.md')\" = 1 ] && grep -m1 '^## ' '$REPO/CHANGELOG.md' | grep -qx '## Unreleased'"

echo "$fails failed"; [ "$fails" = 0 ]
```

## Expected

From the brief (Decisions; Definition of done). The file count was 14 when it was written; adding a
skill or agent isn't a failure, and the limit grows by the same average for each one.
`standards-data` came out of `standards`, so it shares the first 14 files' 2,650.

- Every line `PASS` (a `NOTE` line for a frontmatter that didn't parse as YAML at `BASE`, and the
  `info` line naming what was added, are information), `0 failed`, exit 0. The before total is 3977
  when `BASE` is 1473dba (the brief's figure); the after total of the first 14 files and
  `standards-data` is 2,650 or fewer.

## Observe at

Stdout and `echo $?`.

## Regression

Every frontmatter key but `description` (`name`, `user-invocable`, `model`, `effort`, `tools`,
`skills:`) is unchanged, Bob's and Claudia's `ada:standards-data` line aside; no file is gone; no
body loses a line, except the Three Man Team credit in `efficiency` (the text later split out of
`standards` and `design` is looked for in `standards-data/SKILL.md` and `design/write-design.md`);
no frontmatter that parsed as YAML stops parsing; the README Licence still credits the team's
structure; the CHANGELOG keeps one `## Unreleased`, first.
