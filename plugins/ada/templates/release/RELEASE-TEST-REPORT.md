Release ready: NO

# Release test report

Written by Tess in release mode (`/ada:release-test`). Release mode in `agents/tess.md` says when
the line above is YES. Ada posts this file on the release PR, after the developer's yes.

- Release branch:
- Commit (SHA):
- Production branch:
- Date:
- Run time (start to end):
- Site (and whether it ran this worktree):

## Run record

Each command run, in order, and its last line. `ada-clock status`'s first line, before the
PressTest run and after a `presstest run --clock`, goes here too.

| Command | Last line |
|---|---|
| | |

## Passed

| Kind | Count |
|---|---|
| Unit | |
| PressTest | |
| Clock | |

## Failed

| Test | Error | Kind |
|---|---|---|
| | | |

## Not run

A kind the project doesn't have is `none in this project`. Anything else here says why it didn't
run (no PressTest image pulled, the local site not on the release branch, a manual check nobody
has run yet).

| Kind or test | Why |
|---|---|
| | |

## Fixes needed

One line per failure, each for a normal step into the release branch. Nothing is fixed in the
run. A shared-suite failure is listed too, marked as such: those tests belong to pie/presstest.io,
so no step here fixes them.

-
