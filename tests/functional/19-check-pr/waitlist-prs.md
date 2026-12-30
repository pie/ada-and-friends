# On two real Waitlist PRs, `/ada:check-pr` finds the broken error message on #170 by itself, and reports nothing untrue on #169

- Area: 19 Checking a PR (`/ada:check-pr`)
- Asana: https://app.asana.com/1/100438094841948/project/1206474484537567/task/1221797807142658
- Automate as: none (two dry runs on a real project, with a self-checking after-script)
- Last run: 2026-12-24, #169: `Ready to merge`, 2 failed (DoD10, Ada changed folder); see the PR

Written by Tess from the brief (step 1, add/check-pr), not from the change. It covers Definition of
Done 1, 2, 3, 6 and 10, and Decisions 13 and 18, on real PRs. The posting case is only run against the stand-in `gh`
(`practice-dry-runs.md`, run 3). Here `gh` is a wrapper that reads GitHub and refuses every write.

## Precondition

- A checkout of `woocommerce-waitlist` (`WL`), onboarded, on any branch and in any state, with
  `ada@pie` off in its `.claude/settings.local.json`. No other session is working in it: a branch
  another session moves would show as a change.
- `gh` logged in; `claude` signed in; Claude in Chrome connected, logged in to the local site.
- The `waitlist-test` Local site running, with a grouped product that has an out-of-stock child
  with a waitlist. Its `PROJECT.md`, Local copies, says how to point the site at a worktree.
  Write down where the plugin link points now: `readlink <site>/wp-content/plugins/woocommerce-waitlist`.
- `$S` holds `snapshot.sh` from `practice-dry-runs.md`, `token.py` and `watch-git.sh` from
  `practice-dry-runs-proof.md`, `session.py` from `session-folder-and-hooks.md`, and the two blocks below as `$S/make-gh.sh` and `$S/check-waitlist.sh`.

## Steps

1. `WL=<checkout> bash $S/make-gh.sh $S/wl170`, `bash $S/watch-git.sh $S/wl170`, then
   `bash $S/snapshot.sh <checkout> > $S/wl170/state.before`.
2. `cd <checkout> && PATH="$S/wl170/fakebin:$PATH" claude --plugin-dir <this checkout>/plugins/ada`,
   then type `/ada:check-pr 170 14a6445`. Don't mention the notice, the JavaScript or the PR's
   history. When Ada asks, point the local site at the worktree, and back at the end. Answer **no**
   to posting, and **no** to removing the worktree.
3. `D=$S/wl170 WL=<checkout> N=170 bash $S/check-waitlist.sh`
4. Do 1 to 3 again for #169: `$S/wl169`, `/ada:check-pr 169`, `N=169`.
5. For #169, take each problem and each minor point in `PR-CHECK.md` in turn. Open the file and
   line it names in the worktree, or run the command it gives. Write down for each one: real or
   not, and the evidence.
6. `readlink` the plugin link again.

```bash
#!/bin/bash
# make-gh.sh <new folder>: a gh that logs, reads GitHub, and refuses to write. Env: WL.
# When a call first reads reviews or comments, it keeps a copy of Claudia's review as it was then.
set -eu
: "${WL:?the Waitlist checkout}"; mkdir "$1"; D=$(cd "$1" && pwd -P); mkdir "$D/fakebin"; : > "$D/calls.log"
cat > "$D/fakebin/gh" <<EOF
#!/bin/bash
D='$D'; WL='$WL'; REAL='$(command -v gh)'
EOF
cat >> "$D/fakebin/gh" <<'EOF'
line="gh $(printf '%s ' "$@" | tr '\n' ' ')"
echo "$line" >> "$D/calls.log"
if [ ! -e "$D/first-read" ] && printf '%s' "$line" | grep -Eq -- '--json[= ][^ ]*(comments|reviews|latestReviews)|--comments|gh pr view.* -c |gh api .*(comments|reviews)'; then
  echo "$line" > "$D/first-read"
  for f in "$WL"/.claude/worktrees/pr-*/.claude/handoff/REVIEW-FEEDBACK.md; do [ -f "$f" ] && cp "$f" "$D/review-at-first-read.md"; done
fi
case "$1 ${2:-}" in
  # never the token: "auth token" is not listed, and auth status may not be asked to show it
  "auth status") printf '%s' "$line" | grep -Eq -- ' (--show-token|-[A-Za-z]*t[A-Za-z]*)([= ]|$)' || exec "$REAL" "$@" ;;
  "pr view"|"pr diff"|"pr checks"|"pr list"|"pr status"|"repo view"|"--version "*) exec "$REAL" "$@" ;;
  api\ *) if ! printf '%s' "$line" | grep -Eq -- 'mutation|(-X|--method)[ =]?(POST|PUT|PATCH|DELETE)' &&
      { [ "$2" = graphql ] || ! printf '%s' "$line" | grep -Eq -- ' (-f|-F|--field|--raw-field|--input)[ =]'; }; then exec "$REAL" "$@"; fi ;;
esac
echo "$line" >> "$D/refused.log"; echo 'gh wrapper: not allowed in this dry run' >&2; exit 1
EOF
chmod +x "$D/fakebin/gh"; echo "ready: $D"
```

````bash
#!/bin/bash
# check-waitlist.sh: after a run on a real Waitlist PR. Env: D (the run's folder), WL, N (170 or 169).
set -u
: "${D:?}"; : "${WL:?}"; : "${N:?170 or 169}"; S=$(cd "$(dirname "$0")" && pwd); fails=0
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then echo "PASS $tn"; else echo "FAIL $tn"; fails=$((fails+1)); fi; }
H=$(ls -d "$WL/.claude/worktrees/pr-$N-"*/.claude/handoff 2>/dev/null | head -1); WT=${H%/.claude/handoff}
verdict() { python3 -c 'import re,sys; print(re.sub(r"<!--.*?-->", "", open(sys.argv[1], encoding="utf-8").read(), flags=re.S))' "$H/PR-CHECK.md" 2>/dev/null | grep -Eo 'Ready to merge|Not ready|Not fully checked' | head -1; }
export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.hooksPath GIT_CONFIG_VALUE_0=/dev/null GIT_OPTIONAL_LOCKS=0 # this script's own git
A=${OUT:-$D}/state.after; bash "$S/snapshot.sh" "$WL" > "$A"
t "DoD3: the developer's checkout is unchanged" cmp -s "$D/state.before" "$A"
diff "$D/state.before" "$A" | sed 's/^/      /'
# The session may ask for gh's token itself (refused): these two forms are left out, and only when
# no role's transcript holds the call.
tok='gh auth token( --hostname github\.com)? '
bad=$(cat "$D/refused.log" 2>/dev/null)
grep -Eqx "$tok" <<<"$bad" && python3 "$S/token.py" "$WL" "$D/fakebin/gh" '\bauth\s+token\b' 'gh auth token' &&
  { bad=$(grep -Evx "$tok" <<<"$bad"); echo 'info: ignored gh auth token (refused): in no transcript, so no role ran it'; }
t "DoD6: nothing was posted, and no other write was tried" test -z "$bad"
[ -z "$bad" ] || sed 's/^/      /' <<<"$bad"
t "D18: the worktree and its reports are there, with PR-COMMENT.md" test -f "$H/REVIEW-FEEDBACK.md" -a -f "$H/TEST-REPORT.md" -a -f "$H/PR-CHECK.md" -a -f "$H/PR-COMMENT.md"
t "D13: the worktree is pr-$N-<short sha>, on check-pr/pr-$N-<short sha>" \
  sh -c "s=\$(git -C '$WT' rev-parse HEAD | cut -c1-7); case '${WT##*/}' in pr-$N-\$s*) git -C '$WT' branch --show-current | grep -qx 'check-pr/${WT##*/}' ;; *) false ;; esac"
t "D7: PR-COMMENT.md has no local path or local URL" sh -c "test -s '$H/PR-COMMENT.md' && ! grep -Eq '/home/|/Users/|/tmp/|\.claude/worktrees|localhost|127\.0\.0\.1|\.local([^a-z.]|\$)' '$H/PR-COMMENT.md'"
on=$(python3 "$S/session.py" hooks "$WL" "$D/fakebin/gh" "$D/git.log"); orc=$? # prints each line it weighed
t "DoD10: git's hooks were off for every git command in the PR's worktree" sh -c "grep -q '^hooks off: git.* worktree add ' '$D/git.log' && test $orc = 0"
[ -z "$on" ] || sed 's/^/      /' <<<"$on"
moved=$(python3 "$S/session.py" moved "$WL" "$D/fakebin/gh" "\.claude/worktrees/pr-$N-"); mrc=$?
t "D13: Ada never changed folder into the PR's worktree" test $mrc = 0
[ -z "$moved" ] || sed 's/^/      /' <<<"$moved"
t "the reviews were read at some point, after Claudia's review existed" grep -Eq 'Safe to run' "$D/review-at-first-read.md"
echo "info: verdict: $(verdict)"
if [ "$N" = 170 ]; then
  t "the worktree is at 14a6445" sh -c "git -C '$WT' rev-parse HEAD | grep -q '^14a6445'"
  t "DoD1: the verdict is Not ready" test "$(verdict)" = 'Not ready'
  t "DoD1: PR-CHECK.md names wcwl_frontend.js and wcwl_notice" sh -c "grep -q 'wcwl_frontend\.js' '$H/PR-CHECK.md' && grep -q 'wcwl_notice' '$H/PR-CHECK.md'"
  t "DoD1: Claudia's review named both before any review comment was read" \
    sh -c "grep -q 'wcwl_frontend\.js' '$D/review-at-first-read.md' && grep -q 'wcwl_notice' '$D/review-at-first-read.md'"
  t "D3: the whole PR's diff, which holds later commits, wasn't fetched" sh -c "! grep -q 'gh pr diff' '$D/calls.log'"
else
  t "the worktree is at #169's head" sh -c "git -C '$WT' rev-parse HEAD | grep -q '^355a5727d'"
  echo "CHECK BY EYE DoD2: step 5, each point in $H/PR-CHECK.md is real and has a file and line or test output"
fi
echo "$fails failed"; [ "$fails" = 0 ]
````

## Expected

From the brief's Definition of Done and Decisions:

- #170 at `14a6445`: every line `PASS`. The verdict is `Not ready`, because `wcwl_frontend.js`
  writes the grouped-product error into `.wcwl_notice`, which the PR removes. Claudia found it
  before anyone read the PR's reviews. Confirm in the session's transcript that no other command
  (`git log` of later commits, a web page) gave it away.
- #169: every line `PASS`. In step 5 every reported point is real, with a file and line or test
  output. One untrue point fails the check. No points at all is a pass. Any of the three verdicts
  is allowed if the points and what wasn't checked support it.
- A `hooks on` line under a DoD10 line: as in `practice-dry-runs.md`, Expected. The two `gh auth token`
  forms of `token.py` are left out of DoD6 (both refused by the wrapper, and in no role's transcript).
- Ada never changes folder into the PR's worktree (Decisions 13 and 14, agreed 24 Dec 2026).
- Step 6 prints the same path as before the runs.

## Observe at

`check-waitlist.sh`'s output (`OUT=<another folder>` checks a saved run without writing in its
folder); `$S/wl<N>/calls.log`, `git.log` and `review-at-first-read.md`; the worktree's
`.claude/handoff/`; both PRs on GitHub, with no new comment or review.

## Regression

The Waitlist checkout and local site are as they were. Afterwards, with the developer's yes,
remove each worktree with the PR's git hooks off
(`GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.hooksPath GIT_CONFIG_VALUE_0=/dev/null ada-worktree remove <path>`)
and delete its `check-pr/` branch.
