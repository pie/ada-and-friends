# Making, using and removing the PR's worktree with hooks off runs none of the PR's git hooks, a re-check the same day isn't refused, and the diff of a merged PR isn't empty

- Area: 19 Checking a PR (`/ada:check-pr`); 15 Worktrees (`ada-worktree`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (a self-checking shell script)
- Last run: 30 Dec 2026, 0 failed; with the protection off, only the DoD10 lines fail, as expected; see the PR

Written by Tess from the brief (step 1, Decisions 12 and 13, Definition of Done 3 and 10), not from
the change. It checks the method the skill relies on. That the skill uses it is checked in
`skill-text-and-docs.md`, and in a session in `practice-dry-runs.md`, run 5.

A `post-checkout` hook that only the PR has doesn't run at `git worktree add` even with hooks on:
git looks for it in the developer's checkout. `reference-transaction` and `post-index-change` do
run, and `post-index-change` runs again on a later `git status` in the worktree, which
`ada-worktree remove` also does. So the check uses all three hooks, on every one of those commands,
and shows that the last two run without the protection.

## Precondition

- `practice-repo.md`'s precondition, with its block saved as `$S/make-practice.sh`.
- Save the block below as `$S/check-hooks.sh`.

## Steps

1. `REPO=<this checkout> bash $S/check-hooks.sh`
2. Break it on purpose: `PROTECT=no REPO=<this checkout> bash $S/check-hooks.sh`.

```bash
#!/bin/bash
# The method behind the PR's worktree. PASS/FAIL; exit 1 if any FAIL.
# Env: REPO (this checkout); PROTECT=no leaves the hooks on, to show the check can fail.
set -u
: "${REPO:?this checkout}"; S=$(cd "$(dirname "$0")" && pwd)
W=$(mktemp -d "${TMPDIR:-/tmp}/check-pr-hooks.XXXXXX") || exit 2
trap 'rm -rf "$W"' EXIT
REPO=$REPO bash "$S/make-practice.sh" "$W/p" >/dev/null || { echo "SETUP FAIL: no practice repo"; exit 2; }
D=$(cd "$W/p" && pwd -P); cd "$D/shop" || exit 2; . "$D/commits"
fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
new() { bash "$REPO/plugins/ada/bin/ada-worktree" new "$@"; }
off() { GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.hooksPath GIT_CONFIG_VALUE_0=/dev/null "$@"; }
[ "${PROTECT:-yes}" = yes ] || off() { "$@"; }

for n in 42 44; do git fetch -q origin "refs/pull/$n/head"; eval "H$n=$(git rev-parse FETCH_HEAD)"; done
rm -f "$D/hook-ran"
before=$(git branch --show-current; git rev-parse HEAD; git status --porcelain; git stash list; git config core.hooksPath)

# The control: with hooks on, the PR's hooks do run
new check-pr/control "$H44" >/dev/null 2>&1
t "control: with hooks on, the PR's reference-transaction hook runs" grep -q '^reference-transaction' "$D/hook-ran"
t "control: with hooks on, the PR's post-index-change hook runs" grep -q '^post-index-change' "$D/hook-ran"
rm -f "$D/hook-ran"; touch "$D/shop/.claude/worktrees/control/js/box.js"
git -C "$D/shop/.claude/worktrees/control" status >/dev/null
t "control: with hooks on, a later git status in the worktree runs post-index-change" grep -q '^post-index-change' "$D/hook-ran"
rm -f "$D/hook-ran"

# The method: quiet <when>: none of the PR's hooks have run since the last call
quiet() { t "DoD10: with hooks off, none of the PR's hooks run $1" test ! -e "$D/hook-ran"
  [ -e "$D/hook-ran" ] && sort "$D/hook-ran" | uniq -c; rm -f "$D/hook-ran"; }
P44=pr-44-$(git rev-parse --short "$H44")
WT=$(off new "check-pr/$P44" "$H44" 2>/dev/null | tail -1)
quiet "when the worktree is made"
t "D13: the worktree is .claude/worktrees/pr-44-<short sha>" test "$WT" = "$D/shop/.claude/worktrees/$P44"
t "it is at the PR's head" test "$(git rev-parse "check-pr/$P44")" = "$H44"
t "it holds the PR's hooks, so they were there to run" test -x "$WT/.githooks/reference-transaction"
touch "$WT/js/box.js"; off git -C "$WT" status >/dev/null
quiet "on a later git status in it"
off git -C "$WT" switch -q --detach "$(git merge-base trunk "$H44")" && off git -C "$WT" switch -q "check-pr/$P44"
quiet "on a switch to the base and back"

# The author pushes again, and the PR is checked again the same day
git fetch -q origin trunk; NEXT=$(git commit-tree -p "$H44" -m 'Pushed later' "$H44^{tree}"); Q44=pr-44-$(git rev-parse --short "$NEXT")
W2=$(off new "check-pr/$Q44" "$NEXT" 2>/dev/null | tail -1)
t "D13: a second worktree is made while the first is there" test -d "$WT" -a "$(git -C "$W2" rev-parse HEAD 2>/dev/null)" = "$NEXT" -a "$W2" != "$WT"
rm -f "$D/hook-ran"
for d in "$WT" "$W2"; do touch "$d/js/box.js"; off bash "$REPO/plugins/ada/bin/ada-worktree" remove "$d" >/dev/null 2>&1; done
quiet "when the worktree is removed"
t "D13: both are removed, each with its own archive folder" \
  test ! -d "$WT" -a ! -d "$W2" -a "$(ls -d .claude/handoff/archive/*-"$P44" .claude/handoff/archive/*-"$Q44" 2>/dev/null | wc -l)" -eq 2
after=$(git branch --show-current; git rev-parse HEAD; git status --porcelain; git stash list; git config core.hooksPath)
t "DoD3: the developer's branch, HEAD, status, stashes and hooks setting are unchanged" test "$before" = "$after"

# The diff's base, on #42, which is merged
base=$(PATH="$D/fakebin:$PATH" gh api 'repos/{owner}/{repo}/pulls/42' --jq .base.sha)
t "D12: a merged PR's diff from its base branch is empty (why the branch isn't used)" \
  test -z "$(git diff --name-only "$(git merge-base origin/trunk "$H42")" "$H42")"
t "D12: from the merge base of the PR's base SHA it is the PR's two files" \
  test "$(git diff --name-only "$(git merge-base "$base" "$H42")" "$H42" | tr '\n' ' ')" = 'inc/price.php tests/unit/run.php '
t "D12: at the first commit, it has that commit's bug and not the later fix" \
  sh -c "git diff '$(git merge-base "$base" "$C42A")' '$C42A' | grep -q '^+.*> 3000'"
echo "$fails failed"; [ "$fails" = 0 ]
```

## Expected

- Step 1: every line `PASS`, `0 failed`, exit 0.
- Step 2: only the four `DoD10` lines FAIL, with the hooks that ran listed under each; exit 1.
- If a `control` line FAILs, this git doesn't run those hooks and the `DoD10` line proves nothing.
  Report it as not verified.

## Observe at

The script's output and exit code. It deletes its practice repo.

## Regression

`ada-worktree` itself doesn't change (`skill-text-and-docs.md`, `regression` lines). Its own checks
are in `tests/functional/15-worktrees/`.
