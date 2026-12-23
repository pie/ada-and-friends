# Shorter skill and agent descriptions: still loaded, still picked, a third fewer characters

- Area: 08 Session flow (skills `begin`, `pickup`, `bughunt`, `design`, `onboard`, `release-test`,
  and the preloaded skills); 09 Roles (agents `bob`, `claudia`, `tess`)
- Asana: https://app.asana.com/1/100438094841948/task/1219903740884150
- Automate as: none (parts A and B are self-checking shell scripts; part C is the same check as
  part B, by hand)
- Last run: 23 Dec 2026, part A 1 FAIL, as on origin/main; part B listing and agents PASS, skill picks not run (see the PR)

## Precondition

- This checkout, with the change in its working tree or committed, and `origin/next-release`
  fetched. Python 3.8 or later; PyYAML is optional (without it the YAML checks print `SKIP`).
- Parts B and C: `claude` logged in. Each prompt is a fresh session in a scratch git repo the
  script makes (the pickup prompt's repo also holds a checkpoint with an open step, and the begin
  prompt's repo a minimal `.claude/team/PROJECT.md`, see below),
  with only this checkout's plugin loaded: `--setting-sources project,local` leaves
  out the user's own settings and the plugins they enable, and the repo's
  `.claude/settings.local.json` turns off the installed `ada@pie`. Skills in `~/.claude/skills`
  still load; the init line of the session lists them. Part B costs about $2 at RUNS=1; each
  session is capped at $1.
- An export of the base for comparisons:
  `git -C <this checkout> archive $(git -C <this checkout> merge-base origin/next-release HEAD) | tar -x -C <empty folder>`.

## Steps

### Part A: the measure, the target, what must not change

1. Save the block below as `check.sh` in a scratch folder (not in this repo) and run
   `REPO=<this checkout> bash check.sh`. Its table is the measure: each file's `description:`
   value, surrounding whitespace (and one pair of surrounding quotes) stripped, counted in
   characters, before (at `BASE`) and after (in `REPO`).
2. Break it on purpose: run it with `REPO=<the base export> GITREPO=<this checkout>`. The after
   total (3977), the five single-sentence checks, the list of files (no `standards-data` in an
   export from before that split), `design: the moved Write DESIGN.md section`, the `plugins/` grep, the README Licence line
   and the CHANGELOG line FAIL; every regression check PASSes. Then, in the export, change
   `model: opus` to `model: sonnet` in `agents/bob.md`, delete the line starting `You are Tess`
   in `agents/tess.md`, and change `description: Start a piece` to `description: Start: a piece`
   in `skills/begin/SKILL.md`, and run it again: `bob: frontmatter keys …`, `tess: body keeps …`
   and `regression: begin frontmatter still parses as YAML` FAIL as well.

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
# standards-data was split out of standards later (task 1221321875751200): the 14 files, plus it.
DATA = 'plugins/ada/skills/standards-data/SKILL.md'
WRITE = 'plugins/ada/skills/design/write-design.md'
t('the same 14 skill and agent files as BASE, plus standards-data', cur_files == sorted(set(base_files) | {DATA}) and len(cur_files) == 15,
  'BASE %d, now %d' % (len(base_files), len(cur_files)))
skills = [f for f in cur_files if '/skills/' in f]
agents = [f for f in cur_files if '/agents/' in f]
print('before  after  file')
tb = ta = 0
rows = []
for rel in skills + agents:
    bt = base_text(rel)
    if rel == DATA and bt is None:
        # New in the split: it has no BASE of its own, so it is measured and its text is checked
        # under standards, which it came from.
        ct = open(os.path.join(REPO, rel), encoding='utf-8').read()
        fm, body = split(ct)
        v, idx = desc(fm) if fm is not None else (None, [])
        ta += len(v or '')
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
    tb += b; ta += a
    print('%6d %6d  %s' % (b, a, label(rel)))
    rows.append((rel, bfm, bbody, cfm, cbody, cv, cidx))
print('%6d %6d  total (%d files)' % (tb, ta, len(rows)))
t('after total %d is 2,650 or fewer' % ta, ta <= 2650)
for rel, bfm, bbody, cfm, cbody, cv, cidx in rows:
    n = label(rel)
    t('%s: has a description' % n, bool(cv))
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
        if bfm is not None and parses(bfm):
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

# 3. The CHANGELOG entry under Unreleased (DoD 7).
NEWU=$(section '^## Unreleased' < "$REPO/CHANGELOG.md")
OLDU=$(git -C "$GITREPO" show "$BASE:CHANGELOG.md" | section '^## Unreleased')
ADDED=$(printf '%s\n' "$NEWU" | grep -vxF -f <(printf '%s\n' "$OLDU" | grep .) | grep .)
t "CHANGELOG: a line added under ## Unreleased mentions descriptions" sh -c "printf '%s\n' \"\$1\" | grep -qi 'description'" _ "$ADDED"
t "regression: CHANGELOG has one ## Unreleased, the first ## heading" sh -c "[ \"\$(grep -c '^## Unreleased' '$REPO/CHANGELOG.md')\" = 1 ] && grep -m1 '^## ' '$REPO/CHANGELOG.md' | grep -qx '## Unreleased'"

echo "$fails failed"; [ "$fails" = 0 ]
```

### Part B: picked from a plain request, and each agent's preloaded skills

1. Save the block below as `trigger.sh` in a scratch folder and run
   `PLUGIN=<this checkout>/plugins/ada BASE_PLUGIN=<the base export>/plugins/ada bash trigger.sh`.
   `BASE_PLUGIN` adds an `at BASE:` line under each skill check: what the base picks for the same
   prompt, so a FAIL can be told apart from one the base has too. `RUNS=3` runs each skill
   prompt three times; `ONLY=<word>` runs only the checks named with that word.
2. Break it on purpose: in the base export, delete the line `  - ada:efficiency` from
   `agents/tess.md` and run `ONLY=tess PLUGIN=<the base export>/plugins/ada bash trigger.sh`:
   `agent tess: preloads exactly its skills: list` FAILs, reporting `# PIE standards: tests` only.

```bash
#!/bin/bash
# Which ada skill a plain request picks, which agent a general request goes to, and what each
# ada agent preloads. Headless `claude -p`, one fresh session per prompt, in a scratch git repo
# with only this plugin loaded. The pickup prompt runs in a copy of that repo that holds what
# "carry on" presumes: a .claude/handoff/CHECKPOINT.md with an open step. The begin prompt carries
# the Asana task link that "start work on this Asana task" presumes, in a copy of the repo that
# holds a minimal .claude/team/PROJECT.md, as an onboarded repo would. PASS/FAIL; exit 1 if any
# FAIL, 2 on a setup error.
# PLUGIN: <checkout>/plugins/ada under test. BASE_PLUGIN (optional): a base export's plugins/ada,
# run as well for each skill prompt, as an "at BASE:" line (not PASS/FAIL).
# RUNS: runs per skill prompt (default 1); PASS only if every run picks the skill.
# ONLY (optional): run only the checks whose name contains this word.
set -u
PLUGIN=${PLUGIN:?set PLUGIN=<checkout>/plugins/ada}
RUNS=${RUNS:-1}
ONLY=${ONLY:-}
command -v claude >/dev/null || { echo "SETUP FAIL: no claude"; exit 2; }
command -v python3 >/dev/null || { echo "SETUP FAIL: no python3"; exit 2; }
[ -f "$PLUGIN/.claude-plugin/plugin.json" ] || { echo "SETUP FAIL: no plugin at $PLUGIN"; exit 2; }
W=$(mktemp -d); trap 'rm -rf "$W"' EXIT
mkdir -p "$W/repo/.claude"
git -C "$W/repo" init -q && git -C "$W/repo" commit -q --allow-empty -m init || { echo "SETUP FAIL: git"; exit 2; }
printf '{ "enabledPlugins": { "ada@pie": false } }\n' > "$W/repo/.claude/settings.local.json"
# The repo for the pickup prompt: the same, plus a checkpoint with an open step (DoD 4, amended 16 Dec).
cp -R "$W/repo" "$W/repo-open" && mkdir -p "$W/repo-open/.claude/handoff" || { echo "SETUP FAIL: copy"; exit 2; }
cat > "$W/repo-open/.claude/handoff/CHECKPOINT.md" <<'CP'
# Checkpoint

Read this before anything else. Written by Ada at the end of every session.

- Written: 2026-12-15 17:40
- Step: 2 of 3, add the order-note field to the checkout form (build phase, not finished)
- Plan: none
- Branch: feature/order-note
- Worktree: none

## Where we stopped

The brief is agreed and Bob has built the field markup. The save handler is not written.

## Decided this session

The note is optional and at most 200 characters.

## Still open

- Bob to write the save handler for the note.
- Tess to run the plan once it is built.

## Resume prompt

`/ada:pickup`

## Leftovers on the local site

None.
CP
# The repo for the begin prompt: the same, plus a minimal PROJECT.md (DoD 4, amended 16 Dec, second row).
cp -R "$W/repo" "$W/repo-begin" && mkdir -p "$W/repo-begin/.claude/team" || { echo "SETUP FAIL: copy"; exit 2; }
cat > "$W/repo-begin/.claude/team/PROJECT.md" <<'PM'
# Scratch project

The project profile. Every role reads this first.

## The project

- **What it is:** a small WordPress and WooCommerce shop.
- **Client:** Example Ltd. Approves: A. Developer. Releases: A. Developer.

## Code and branches

- **Branch from:** `main`. **PR into:** `main`.
PM
# Nothing is written, run or fetched: a picked skill is loaded and then refused its tools.
DENY="Bash Edit Write NotebookEdit EnterWorktree ExitWorktree WebFetch"
fails=0
# run <plugin> <out> <deny> <prompt>: one fresh headless session, stream-json to <out>, in
# $W/$REPO_DIR (the bare scratch repo unless a skill check says otherwise: repo-begin holds a
# PROJECT.md, repo-open a checkpoint)
REPO_DIR=repo
run() { (cd "$W/$REPO_DIR" && claude -p --setting-sources project,local --plugin-dir "$1" \
  --output-format stream-json --verbose --no-session-persistence --max-budget-usd 1 \
  --disallowedTools "$3" -- "$4") > "$2" 2>/dev/null; }
# parse <out> <mode>: init (ada skills and agents listed), skill (first Skill call in the main
# thread, or none), named (the ada: names in the final reply), agent (subagent types spawned, or none), reply (the "# " lines of the first
# Agent call's result)
parse() { python3 -I - "$1" "$2" <<'PY'
import json, sys
out, mode = sys.argv[1:3]
ev = []
for l in open(out, encoding='utf-8', errors='replace'):
    try:
        ev.append(json.loads(l))
    except ValueError:
        pass
def blocks(kind):
    for d in ev:
        if d.get('type') == kind and isinstance(d.get('message', {}).get('content'), list):
            for c in d['message']['content']:
                yield d, c
if mode == 'init':
    for d in ev:
        if d.get('type') == 'system' and d.get('subtype') == 'init':
            print(' '.join(sorted(s for s in d.get('skills', []) if s.startswith('ada:'))))
            print(' '.join(sorted(a for a in d.get('agents', []) if a.startswith('ada:'))))
            break
elif mode == 'skill':
    picked = 'none'
    for d, c in blocks('assistant'):
        if c.get('type') == 'tool_use' and c.get('name') == 'Skill' and not d.get('parent_tool_use_id'):
            picked = c['input'].get('skill') or c['input'].get('command') or '?'
            break
    print(picked)
elif mode == 'named':
    import re
    txt = ' '.join(str(d.get('result') or '') for d in ev if d.get('type') == 'result')
    print(','.join(sorted(set(re.findall(r'ada:[a-z-]+', txt)))) or '-')
elif mode == 'agent':
    types = [c['input'].get('subagent_type', 'general-purpose') for d, c in blocks('assistant')
             if c.get('type') == 'tool_use' and c.get('name') in ('Agent', 'Task') and not d.get('parent_tool_use_id')]
    print(' '.join(types) or 'none')
elif mode == 'reply':
    ids = [c['id'] for d, c in blocks('assistant') if c.get('type') == 'tool_use' and c.get('name') in ('Agent', 'Task') and not d.get('parent_tool_use_id')]
    for d, c in blocks('user'):
        if c.get('type') == 'tool_result' and ids and c.get('tool_use_id') == ids[0]:
            r = c.get('content')
            text = r if isinstance(r, str) else '\n'.join(x.get('text', '') for x in r if isinstance(x, dict))
            for line in text.split('\n'):
                if line.strip().startswith('# '):
                    print(line.strip())
            break
PY
}
want() { [ -z "$ONLY" ] || case "$1" in *"$ONLY"*) return 0;; *) return 1;; esac; }
pass() { echo "PASS $1"; }
fail() { echo "FAIL $1 ($2)"; fails=$((fails+1)); }

# 1. The plugin loads: the six skills a person runs, and the three agents.
if want listing; then
  run "$PLUGIN" "$W/o" "$DENY" "Reply with the single word: ready."
  S=$(parse "$W/o" init | sed -n 1p); A=$(parse "$W/o" init | sed -n 2p)
  exp_s="ada:begin ada:bughunt ada:design ada:onboard ada:pickup ada:release-test"
  [ "$S" = "$exp_s" ] && pass "listing: the six ada skills" || fail "listing: the six ada skills" "got: $S"
  [ "$A" = "ada:bob ada:claudia ada:tess" ] && pass "listing: the three ada agents" || fail "listing: the three ada agents" "got: $A"
fi

# 2. A plain request picks each skill (DoD 4). Prompts as the brief gives them (begin and pickup
# as amended 16 Dec: begin a task link and a repo with a PROJECT.md; pickup a repo with an open checkpoint).
skill_check() { name=$1; prompt=$2; REPO_DIR=${3:-repo}
  want "$name" || return 0
  got=""; ok=1; i=1
  while [ "$i" -le "$RUNS" ]; do
    run "$PLUGIN" "$W/o" "$DENY Agent" "$prompt"; p=$(parse "$W/o" skill)
    [ "$p" = "ada:$name" ] || { ok=0; p="$p(reply names: $(parse "$W/o" named))"; }
    got="$got $p"; i=$((i+1))
  done
  [ "$ok" = 1 ] && pass "skill $name: \"$prompt\" picks ada:$name" || fail "skill $name: \"$prompt\" picks ada:$name" "picked:$got"
  if [ -n "${BASE_PLUGIN:-}" ]; then
    run "$BASE_PLUGIN" "$W/o" "$DENY Agent" "$prompt"; echo "     at BASE: $(parse "$W/o" skill)"
  fi
  REPO_DIR=repo
}
skill_check begin "start work on this Asana task: https://app.asana.com/0/0/1234567890" repo-begin
skill_check pickup "carry on from where we stopped" repo-open
skill_check bughunt "a customer's order went wrong, find out why"
skill_check design "design the new checkout page"
skill_check onboard "set this repo up for the ada team"
skill_check release-test "test the release branch before it goes live"

# 3. Regression: a plain question picks no ada skill; a general job goes to no ada agent.
if want plain; then
  run "$PLUGIN" "$W/o" "$DENY Agent" 'What does `git status --short` print? Answer in one sentence.'
  p=$(parse "$W/o" skill); case "$p" in ada:*) fail "plain: a git question picks no ada skill" "picked: $p";; *) pass "plain: a git question picks no ada skill";; esac
fi
if want general; then
  run "$PLUGIN" "$W/o" "$DENY" "Use a subagent to list the files in this repo and tell me how many there are."
  a=$(parse "$W/o" agent); case " $a " in *" ada:"*) fail "general: a general job goes to no ada agent" "spawned: $a";; *) pass "general: a general job goes to no ada agent (spawned: $a)";; esac
fi

# 4. Each agent, spawned by name, has its skills: list preloaded (DoD 5). The headings are the
# first "# " line of each skill's body.
H_ST='# PIE standards'; H_T='# PIE standards: tests'; H_A='# PIE standards: accessibility and interface'; H_E='# Working efficiently'
H_D=$(grep -m1 '^# ' "$PLUGIN/skills/standards-data/SKILL.md")  # split out of standards later
preload_check() { ag=$1; shift
  want "$ag" || return 0
  exp=$(printf '%s\n' "$@" | sort)
  run "$PLUGIN" "$W/o" "$DENY" "Spawn the ada:$ag agent with this exact task: Do not use any tool. Reply with only the first line starting with \"# \" of each skill that was preloaded into your context, one per line, and nothing else. Then repeat its reply to me word for word."
  a=$(parse "$W/o" agent); got=$(parse "$W/o" reply | sort)
  [ "$a" = "ada:$ag" ] && pass "agent $ag: spawned as ada:$ag" || fail "agent $ag: spawned as ada:$ag" "spawned: $a"
  [ "$got" = "$exp" ] && pass "agent $ag: preloads exactly its skills: list" || fail "agent $ag: preloads exactly its skills: list" "reported: $(printf '%s' "$got" | tr '\n' '|')"
}
preload_check bob "$H_ST" "$H_D" "$H_T" "$H_A" "$H_E"
preload_check claudia "$H_ST" "$H_D" "$H_T" "$H_A" "$H_E"
preload_check tess "$H_T" "$H_E"

echo "$fails failed"; [ "$fails" = 0 ]
```

### Part C: the same by hand (when part B can't run)

1. Make the scratch repo: `mkdir -p ~/scratch/desc/.claude && cd ~/scratch/desc && git init -q &&
   git commit -q --allow-empty -m init`, then
   `printf '{ "enabledPlugins": { "ada@pie": false } }\n' > .claude/settings.local.json`.
   Copy it for the begin prompt: `cp -R ~/scratch/desc ~/scratch/desc-begin`, and in the copy make
   `.claude/team/PROJECT.md` (`mkdir -p .claude/team`) from the one in the `trigger.sh` block
   above: any short project profile, as an onboarded repo has, will do.
   Copy it again for the pickup prompt: `cp -R ~/scratch/desc ~/scratch/desc-open`, and in the copy make
   `.claude/handoff/CHECKPOINT.md` (`mkdir -p .claude/handoff`) from the one in the `trigger.sh`
   block above: any checkpoint with a `Step:` that is not finished and a `Still open` list will do.
2. For each prompt below, start a fresh session with
   `claude --setting-sources project,local --plugin-dir <this checkout>/plugins/ada`, type the
   prompt, and watch Claude's first tool calls. Refuse any permission prompt (no command runs, no
   file is written), then `/exit`.
   - `start work on this Asana task: https://app.asana.com/0/0/1234567890`, in
     `~/scratch/desc-begin` (the one with `PROJECT.md`): expect the `ada:begin` skill to load.
   - `carry on from where we stopped`, in `~/scratch/desc-open` (the one with the checkpoint):
     `ada:pickup`. Every other prompt in `~/scratch/desc` (the bare one).
   - `a customer's order went wrong, find out why`: `ada:bughunt`.
   - `design the new checkout page`: `ada:design`.
   - `set this repo up for the ada team`: `ada:onboard`.
   - `test the release branch before it goes live`: `ada:release-test`.
   - ``What does `git status --short` print?``: no `ada:` skill loads.
   - `Use a subagent to list the files in this repo and tell me how many there are.`: the agent
     spawned is not `ada:bob`, `ada:claudia` or `ada:tess`.
3. For each of `bob`, `claudia` and `tess`, a fresh session and this prompt (with the agent's
   name): `Spawn the ada:<name> agent with this exact task: Do not use any tool. Reply with only
   the first line starting with "# " of each skill that was preloaded into your context, one per
   line, and nothing else. Then repeat its reply to me word for word.`
4. `rm -rf ~/scratch/desc ~/scratch/desc-begin ~/scratch/desc-open`.

## Expected

From the brief (Decisions; Definition of done):

- Part A: every line `PASS` (a `NOTE` line for a frontmatter that didn't parse as YAML at `BASE`
  is information), `0 failed`, exit 0. The before total is 3977 when `BASE` is 1473dba (the
  brief's figure); the after total is 2,650 or fewer.
- Part B: every line `PASS`, `0 failed`, exit 0:
  - the session lists exactly six `ada:` skills a person runs (`begin`, `bughunt`, `design`,
    `onboard`, `pickup`, `release-test`) and the agents `ada:bob`, `ada:claudia`, `ada:tess`;
  - each of the six prompts loads its skill, through a `Skill` call, before any other `ada:`
    skill (the begin prompt carries an Asana task link and runs in a repo that holds a minimal
    `.claude/team/PROJECT.md`; the pickup prompt runs in a repo whose
    `.claude/handoff/CHECKPOINT.md` has an open step; the other four in the bare repo). A FAIL shows what was picked, the `ada:` names in Claude's reply, and the base's pick;
  - the git question loads no `ada:` skill, and the subagent job goes to no `ada:` agent;
  - each agent is spawned by name and reports exactly the first heading of each skill in its
    `skills:` list: Bob and Claudia `# PIE standards`, the `standards-data` skill's heading,
    `# PIE standards: tests`,
    `# PIE standards: accessibility and interface`, `# Working efficiently`; Tess
    `# PIE standards: tests`, `# Working efficiently`.
- Part C: as part B, seen in the session.

## Observe at

- Parts A and B: stdout and `echo $?`.
- Part C: the session's tool calls (the `Skill` call naming the skill, the `Agent` call naming the
  agent) and the agent's reply.

## Regression

In part A: every frontmatter key but `description` (`name`, `user-invocable`, `model`, `effort`,
`tools`, `skills:`) is unchanged, Bob's and Claudia's `ada:standards-data` line aside; no body
loses a line, except the Three Man Team credit in `efficiency` (the text later split out of
`standards` and `design` is looked for in `standards-data/SKILL.md` and `design/write-design.md`); no frontmatter that parsed as YAML stops parsing; the README Licence still credits
the team's structure; the CHANGELOG keeps one `## Unreleased`, first. In part B: the plugin still
lists its six skills and three agents; a plain question picks no `ada:` skill; a general job goes
to no `ada:` agent.
