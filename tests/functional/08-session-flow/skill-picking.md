# A plain request picks the right skill, and each agent has its skills preloaded

- Area: 08 Session flow (the skills a person runs); 09 Roles (agents `bob`, `claudia`, `tess`)
- Asana: https://app.asana.com/1/100438094841948/task/1219903740884150
- Automate as: none (part A is a self-checking shell script; part B is the same check by hand)
- Last run: 30 Dec 2026, part A 0 failed; broken on purpose, the tess and listing lines fail, as expected; see the PR

The descriptions themselves are checked in `skill-descriptions.md`.

## Precondition

- `claude` logged in; Python 3.8 or later. Each prompt is a fresh session in a scratch git repo the
  script makes (for the pickup prompt it also holds a checkpoint with an open step, for the begin
  prompt a minimal `.claude/team/PROJECT.md`), with only this checkout's plugin loaded:
  `--setting-sources project,local` leaves out the user's own settings and plugins, and the repo's
  `.claude/settings.local.json` turns off the installed `ada@pie`. Skills in `~/.claude/skills`
  still load; the session's init line lists them. Part A costs about $2 at RUNS=1; each session is
  capped at $1.
- An export of the base, to compare with:
  `git -C <this checkout> archive $(git -C <this checkout> merge-base origin/next-release HEAD) | tar -x -C <empty folder>`.

## Steps

### Part A: by script

1. Save the block below as `trigger.sh` in a scratch folder and run
   `PLUGIN=<this checkout>/plugins/ada BASE_PLUGIN=<the base export>/plugins/ada bash trigger.sh`.
   `BASE_PLUGIN` adds an `at BASE:` line under each skill check: what the base picks for the same
   prompt, so a FAIL can be told apart from one the base has too. `RUNS=3` runs each skill
   prompt three times; `ONLY=<word>` runs only the checks named with that word.
2. Break it on purpose: in the base export, delete the line `  - ada:efficiency` from
   `agents/tess.md` and run `ONLY=tess PLUGIN=<the base export>/plugins/ada bash trigger.sh`:
   `agent tess: preloads exactly its skills: list` FAILs, reporting `# PIE standards: tests` only.
   In the same export, add `user-invocable: false` under `name:` in `skills/pickup/SKILL.md` and run it
   with `ONLY=listing`: `the first six skills and three agents are among them` FAILs.

```bash
#!/bin/bash
# Which ada skill a plain request picks, which agent a general request goes to, and what each
# ada agent preloads. Headless `claude -p`, one fresh session per prompt, in a scratch git repo
# with only this plugin loaded. The pickup prompt runs in a copy that holds what "carry on"
# presumes: a CHECKPOINT.md with an open step. The begin prompt carries an Asana task link, in a
# copy that holds a minimal PROJECT.md. PASS/FAIL; exit 1 if any FAIL, 2 on a setup error.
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
# run <plugin> <out> <deny> <prompt>: one fresh headless session, stream-json to <out>, in $W/$REPO_DIR
# (the bare repo unless a skill check says otherwise: repo-begin has a PROJECT.md, repo-open a checkpoint)
REPO_DIR=repo
run() { (cd "$W/$REPO_DIR" && claude -p --setting-sources project,local --plugin-dir "$1" \
  --output-format stream-json --verbose --no-session-persistence --max-budget-usd 1 \
  --disallowedTools "$3" -- "$4") > "$2" 2>/dev/null; }
# parse <out> <mode>: init (ada skills and agents listed), skill (first Skill call in the main thread,
# or none), named (the ada: names in the final reply), agent (subagent types spawned, or none), reply (the "# " lines of the first Agent call's result)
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

# 1. The plugin loads: every skill a person runs and every agent it has, the first six and three
# among them. What it has is read from its files, so adding one isn't a failure.
SIX="begin bughunt design onboard pickup release-test"
RUN=$(for f in "$PLUGIN"/skills/*/SKILL.md; do grep -q '^user-invocable: false' "$f" || basename "$(dirname "$f")"; done)
if want listing; then
  run "$PLUGIN" "$W/o" "$DENY" "Reply with the single word: ready."
  S=$(parse "$W/o" init | sed -n 1p); A=$(parse "$W/o" init | sed -n 2p)
  names() { printf 'ada:%s\n' $1 | LC_ALL=C sort | tr '\n' ' ' | sed 's/ $//'; }
  AG=$(for f in "$PLUGIN"/agents/*.md; do basename "$f" .md; done)
  sorted() { printf '%s\n' $1 | LC_ALL=C sort | tr '\n' ' ' | sed 's/ $//'; }
  [ "$(sorted "$S")" = "$(names "$RUN")" ] && pass "listing: every skill a person runs, and no other" || fail "listing: every skill a person runs, and no other" "got: $S"
  [ "$(sorted "$A")" = "$(names "$AG")" ] && pass "listing: every agent" || fail "listing: every agent" "got: $A"
  miss=; for n in $SIX; do case " $S " in *" ada:$n "*) ;; *) miss="$miss $n" ;; esac; done
  for n in bob claudia tess; do case " $A " in *" ada:$n "*) ;; *) miss="$miss $n" ;; esac; done
  [ -z "$miss" ] && pass "listing: the first six skills and three agents are among them" || fail "listing: the first six skills and three agents are among them" "missing:$miss"
  for n in $RUN; do case " $SIX " in *" $n "*) ;; *) echo "NOTE no prompt here picks $n: added since" ;; esac; done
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

### Part B: the same by hand (when part A can't run)

1. Make the scratch repo: `mkdir -p ~/scratch/desc/.claude && cd ~/scratch/desc && git init -q &&
   git commit -q --allow-empty -m init`, then
   `printf '{ "enabledPlugins": { "ada@pie": false } }\n' > .claude/settings.local.json`.
   Copy it for the begin prompt (`cp -R ~/scratch/desc ~/scratch/desc-begin`) and for the pickup
   prompt (`cp -R ~/scratch/desc ~/scratch/desc-open`). In the first make `.claude/team/PROJECT.md`,
   in the second `.claude/handoff/CHECKPOINT.md`, each from the one in the `trigger.sh` block above.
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

- Part A: every line `PASS` (a `NOTE` line names a skill added since, with no prompt here), `0 failed`, exit 0:
  - the session lists every `ada:` skill in the plugin that a person runs, and no other (`begin`,
    `bughunt`, `design`, `onboard`, `pickup` and `release-test` among them), and every agent
    (`ada:bob`, `ada:claudia` and `ada:tess` among them);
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
- Part B: as part A, seen in the session.

## Observe at

- Part A: stdout and `echo $?`.
- Part B: the session's tool calls (the `Skill` call naming the skill, the `Agent` call naming the
  agent) and the agent's reply.

## Regression

The plugin still lists its first six skills and three agents; a plain question picks no `ada:`
skill; a general job goes to no `ada:` agent.
