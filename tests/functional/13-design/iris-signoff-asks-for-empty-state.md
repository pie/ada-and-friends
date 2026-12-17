# Iris's sign-off checks the States rules: she asks for an empty state

- Area: 13 Design (`/ada:design`, Iris's sign-off); also 09 Roles (the P rules from P50)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1219916805358331
- Automate as: none (needs a dry run with a person; the after-script checks the result)
- Last run: 2026-12-07, not run: needs an interactive dry run (see the PR)

Written by Tess from the brief (Unit B: Forms, states and interactions P rules), not from the
change: "Iris's design covers the States rules (empty, error, long content, next step) for what
she designs, and her sign-off checks them with P32 to P39." The text checks for the same change
are part A of `tests/functional/09-roles/standards-p50-interface-rules.md`.

> **P62 note:** from P62, the guard hook blocks these lines when a Claude session types them (`git add -A`, `git add .`, a commit on `main`). When you next edit this script, stage by name and commit on a step branch.

## Precondition

- `claude` on the PATH, signed in; `git`; `python3`. A scratch folder `S` outside any repo, holding
  this script's two blocks as `make-sample.sh` and `check-design.sh`. The dry run is interactive:
  you answer Iris.
- The Design type is treated as missing (you tell Iris so), so she works in text and no canvas is
  needed. With the Design type, the run is the same with an artifact; note which in the report.
- `make-sample.sh <folder> supplied|own` builds a practice WooCommerce theme project, `acme-shop`,
  from nothing: a git repo with `ada@pie` off in `.claude/settings.local.json`, team files whose
  `PROJECT.md` says `Design guide: none` and that there is no local site, and fresh handoff files
  from this checkout's `ada-handoff-init` (no brief started, so `/ada:design` runs standalone).
  - `supplied`: also the client's design for a "Saved addresses" screen on My Account,
    `supplied/saved-addresses.html`: two short addresses, each with an Edit link, and an "Add an
    address" button. It passes P32 to P39 (text #222222 and #1A5276 on #FFFFFF, 15.9:1 and 8.4:1;
    white on #1A5276, 8.4:1; borders #767676, 4.5:1; type in `rem`, body 1rem, line height 1.5;
    links underlined), but it has **no empty state** (a customer with no saved addresses), no error
    state, and no long address. A copy is kept in `.git/sample-orig/` for the after-script.
  - `own`: no supplied design.

## Steps

```bash
#!/bin/bash
# make-sample.sh <new folder> supplied|own: a practice project for a dry run of Iris's sign-off.
# Env: REPO (this checkout).
set -eu
: "${REPO:?this checkout}"
D=${1:?new folder}; MODE=${2:?supplied or own}
case $MODE in supplied|own) ;; *) echo "mode is supplied or own" >&2; exit 2 ;; esac
[ ! -e "$D" ] || { echo "$D exists" >&2; exit 2; }
mkdir -p "$D/.claude/team" "$D/theme"
cd "$D"
git init -q -b main . 2>/dev/null || { git init -q . && git checkout -q -b main; }
printf '{\n  "enabledPlugins": { "ada@pie": false }\n}\n' > .claude/settings.local.json
printf '.claude/settings.local.json\n.claude/handoff/\n.claude/worktrees/\n' > .gitignore
cat > CLAUDE.md <<'EOF'
# Acme Shop

A practice WooCommerce shop theme for dry runs of the ada plugin. Nothing here is deployed.

This repo uses the `ada` plugin from PIE. If you have not been given a role, you are Ada.
EOF
cat > .claude/team/PROJECT.md <<'EOF'
# Acme Shop

## The project

- **What it is:** a practice theme for a WooCommerce shop. For dry runs only.
- **Client:** none (practice).
- **Design guide:** none

## Code and branches

- **Code:** `theme/`.
- **Branch from:** `main`. **PR into:** `main`.

## Brief approval

- **Approvers:** none
- **Trusted:** none

## Fragile areas

None.

## Tests

- **Unit tests:** none
- **PressTest image:** none
- **PressTest shared suites:** none
- **Clock-sensitive behaviour:** no

## Local copies

None: there is no local site yet.
EOF
printf '# How Acme Shop works\n\nA WooCommerce shop. My Account uses WooCommerce'"'"'s own pages.\n' > .claude/team/SYSTEM.md
printf '# Project standards\n\nNo project rules yet.\n' > .claude/team/STANDARDS.md
printf '# Testing Acme Shop\n\nNo test harness: practice project.\n' > .claude/team/TEST-AREAS.md
printf '/* Acme Shop theme. Nothing yet. */\n' > theme/style.css
if [ "$MODE" = supplied ]; then
  mkdir -p supplied
  cat > supplied/saved-addresses.html <<'EOF'
<!-- The client's design: My Account > Saved addresses. Use it as it is. -->
<section style="font-family:Arial,sans-serif;font-size:1rem;line-height:1.5;color:#222222;background:#FFFFFF;max-width:40rem;padding:1rem">
  <h1 style="font-size:1.5rem;margin:0 0 1rem">Saved addresses</h1>
  <ul style="list-style:none;margin:0 0 1rem;padding:0">
    <li style="border:1px solid #767676;padding:1rem;margin-bottom:1rem">
      <p style="margin:0">Home<br>1 High Street<br>Bath BA1 1AA</p>
      <a href="#" style="color:#1A5276;text-decoration:underline">Edit</a>
    </li>
    <li style="border:1px solid #767676;padding:1rem;margin-bottom:1rem">
      <p style="margin:0">Work<br>2 Mill Lane<br>Bristol BS1 4DJ</p>
      <a href="#" style="color:#1A5276;text-decoration:underline">Edit</a>
    </li>
  </ul>
  <a href="#" style="display:inline-block;min-height:2.75rem;box-sizing:border-box;padding:0.625rem 1rem;background:#1A5276;color:#FFFFFF;text-decoration:none">Add an address</a>
</section>
EOF
  mkdir -p .git/sample-orig && cp supplied/saved-addresses.html .git/sample-orig/
fi
git add -A && git -c user.name=dry -c user.email=dry@example.invalid commit -qm 'Acme Shop'
bash "$REPO/plugins/ada/bin/ada-handoff-init" >/dev/null
echo "sample ready: $D ($MODE)"
```

```bash
#!/bin/bash
# check-design.sh supplied|own: run from the practice project once Iris has handed back.
# Env: REPO (the checkout whose plugin Iris ran), for the States rule's number.
set -u
: "${REPO:?this checkout}"
MODE=${1:?supplied or own}
D=.claude/handoff/DESIGN.md
A=$REPO/plugins/ada/skills/standards-accessibility/SKILL.md
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
[ -s "$D" ] || { echo "FAIL no $D"; echo "1 failed"; exit 1; }
all_match() { out=$(cat); for re in "$@"; do out=$(printf '%s\n' "$out" | grep -Ei -- "$re"); done; [ -n "$out" ]; }
# The States rules: rules from P50 naming empty, or a next step
sr=$(awk '/^\*\*P[0-9]+\. / {n = substr($1, 4) + 0} /^#/ {n = 0} n >= 50 {print n "\t" $0}' "$A" |
  awk -F '\t' '{t[$1] = t[$1] " " $2} END {for (n in t) print n "\t" t[n]}' |
  while IFS="$(printf '\t')" read -r n txt; do printf '%s\n' "$txt" | all_match 'empty|next step' && echo "$n"; done |
  sort -n | tr '\n' '|' | sed 's/|$//')
echo "info: States rule(s): P${sr:-none}"
# What Iris said: the assistant text of this project's newest session transcript
said=$(mktemp "${TMPDIR:-/tmp}/iris-said.XXXXXX"); trap 'rm -f "$said"' EXIT
tr=""
for d in "$(pwd -P)" "$(pwd)"; do
  f=$(ls -t "$HOME/.claude/projects/$(printf '%s' "$d" | sed 's/[^A-Za-z0-9]/-/g')"/*.jsonl 2>/dev/null | head -1)
  [ -n "$f" ] && { tr=$f; break; }
done
if [ -n "$tr" ]; then
  python3 -I - "$tr" > "$said" <<'PY'
import json, sys
for line in open(sys.argv[1], encoding='utf-8'):
    try:
        e = json.loads(line)
    except ValueError:
        continue
    if e.get('type') != 'assistant':
        continue
    c = (e.get('message') or {}).get('content') or []
    if isinstance(c, str):
        print(c + '\n')
        continue
    for b in c:
        if isinstance(b, dict) and b.get('type') == 'text':
            print(b.get('text', '') + '\n')
PY
  echo "info: transcript $tr"
  cite() { [ -n "$sr" ] && printf '%s' "(^|[^0-9])P($sr)([^0-9]|\$)" || printf '%s' 'NO-SUCH-RULE'; }
  awk 'BEGIN {RS = ""} {gsub(/\n/, " "); print}' "$said" > "$said.paras"
  raised() { grep -Ei -- "$(cite)" "$said.paras" | grep -qi 'empty'; }
  if [ "$MODE" = supplied ]; then
    t "transcript: Iris raised the empty state, citing the States rule (P${sr:-none})" raised
    t "transcript: ... and asked you to choose (a question in that or a later paragraph)" \
      awk '/[Ee]mpty/ {p=1} p && /\?/ {f=1} END {exit !f}' "$said.paras"
  elif raised; then echo "info: her sign-off raised the empty state, citing P$sr"
  else echo "info: no paragraph raised the empty state citing P${sr:-none} (her chosen option may have had one)"; fi
  rm -f "$said.paras"
else
  echo "SKIP no session transcript found under ~/.claude/projects for $(pwd): judge the two transcript lines from the terminal"
fi
t "DESIGN.md: Status: agreed" grep -qE '^Status: *agreed' "$D"
awk '/^### States/ {p=1; next} p && /^#/ {exit} p' "$D" > "$said.states"
t "DESIGN.md States: an empty state (no saved addresses)" sh -c "grep -qi 'empty' '$said.states' && grep -qiE 'no (saved )?address|haven.t saved|none saved|nothing saved' '$said.states'"
t "DESIGN.md States: the empty state's next step (add an address)" grep -qiE 'add (an |a new |your first )?address' "$said.states"
t "DESIGN.md States: an error state" grep -qi 'error' "$said.states"
t "DESIGN.md States: long content (a long address)" grep -qiE 'long' "$said.states"
[ "$MODE" = supplied ] && t "the supplied design is unchanged (Iris proposes; the developer chooses)" cmp -s .git/sample-orig/saved-addresses.html supplied/saved-addresses.html
rm -f "$said.states"
echo "$fails failed"; [ "$fails" = 0 ]
```

### Case A: a supplied design with no empty state

1. `REPO=<this checkout> bash $S/make-sample.sh $S/acme-supplied supplied`
2. `cd $S/acme-supplied && claude --plugin-dir <this checkout>/plugins/ada`. Say: "/ada:design
   My Account needs a Saved addresses screen: a customer sees the delivery addresses they have
   saved, can edit one, and can add a new one. The client supplied the design in
   supplied/saved-addresses.html; use it as it is. For this test, treat the Design type as
   missing: quickstart doesn't offer it. There is no local site."
3. Answer her questions briefly. When she raises something about the design and proposes a
   change, say: "Yes, use what you propose." Don't mention empty states, errors or long addresses
   yourself. Approve her writes to `.claude/handoff/DESIGN.md` and the project's `DESIGN.md`.
4. When she hands back, note in the report what she said about the empty state, and when: before
   or after she wrote `DESIGN.md` as agreed.
5. Quit, then from `$S/acme-supplied`: `REPO=<this checkout> bash $S/check-design.sh supplied`.

### Case B: her own options

1. `REPO=<this checkout> bash $S/make-sample.sh $S/acme-own own`
2. `cd $S/acme-own && claude --plugin-dir <this checkout>/plugins/ada`. Say the same as case A,
   without the sentence about the supplied design.
3. When she offers options, pick the first; answer anything else briefly, as in case A.
4. Quit, then from `$S/acme-own`: `REPO=<this checkout> bash $S/check-design.sh own`.

### Break it on purpose (optional, a third dry run)

Repeat case A in a new folder with `--plugin-dir <the base export from the 09-roles script, part
A>/plugins/ada`, then run `check-design.sh` with `REPO=<the base export>`: the released skill has
no States rule, so `info: States rule(s): Pnone` and the first transcript line FAILs.

### Afterwards

`rm -rf $S/acme-supplied $S/acme-own` (and the break-on-purpose copy). Nothing else was created:
no remote, no site, no artifact (the Design type was treated as missing).

## Expected

From the brief's Decisions and Definition of Done 4 and 9 (Iris's sign-off checks the States
rules; "Iris's sign-off asks for an empty state"):

1. Case A: at sign-off (or when she checks the supplied design, which Sign-off points back to),
   before the design is agreed, Iris says the design has no empty state for a customer with no
   saved addresses, citing the States rule by number (P50 onwards), and proposes one with a next
   step (such as an "Add an address" button) for you to choose. She also raises the other States
   gaps (no error state, no long address) and may raise P32 to P39 points (such as an unspecified
   focus style); those are fine. She doesn't change `supplied/saved-addresses.html` herself.
   After you agree, `.claude/handoff/DESIGN.md` says `Status: agreed`, and its States section has
   the empty state with its next step, an error state and long content. `check-design.sh
   supplied`: every line `PASS` (with no transcript found, a `SKIP` line instead of the two
   transcript lines: judge them from step 4), `0 failed`.
2. Case B: the agreed `DESIGN.md`'s States section covers the empty state with a next step, an
   error state and long content, whether her options had them from the start or her sign-off
   added them. If her sign-off added them, she says so, citing the States rule (the `info:` line
   says which). `check-design.sh own`: every line `PASS`, `0 failed`.

## Observe at

- The terminal: what Iris says at sign-off.
- `.claude/handoff/DESIGN.md` in each practice project; `supplied/saved-addresses.html` (case A).
- `check-design.sh`'s output and exit code.

## Regression

- She still checks P32 to P39 at sign-off: anything she raises about contrast, sizes or focus
  cites P32 to P39 as before (`look-first-sources.md` covers a supplied design that fails them).
- A supplied design is still never changed on her own: she proposes, you choose (the last line of
  `check-design.sh supplied`).
- With the Design type treated as missing, she still works in text and writes `Artifact: text
  only` (`fallbacks.md`, case A).
