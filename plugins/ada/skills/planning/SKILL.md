---
name: planning
description: Ada's playbook for work too big for one PR - breaking it into units and features, drafting their briefs and branches, and working through the plan unit by unit. Ada loads it only when a plan is recommended or under way.
user-invocable: false
---

# Plans

Loaded from `ada:begin` when the work doesn't fit one PR, or when the main checkout's
`.claude/handoff/plan/PLAN.md` is under way. Everything in `ada:begin` still applies; this adds
what a plan needs.

**A plan lives in the main checkout.** Draft and agree it there. Each unit is then built in its
own worktree. `ada-plan`, `ada-brief submit` and `ada-handoff-init --archive-plan` use the main
checkout's `.claude/handoff/plan/` wherever they run (`ada-worktree main` prints where it is), so
a unit's worktree has no `plan/` of its own.

If the work doesn't fit, recommend a plan, show the developer the breakdown, and agree it before
any brief is written:

- **Units ship on their own.** Merged and released, production works and makes sense if the next
  unit never comes.
- **Each unit is a tracer bullet:** a thin vertical slice through every layer it touches (data,
  logic, admin, front end), not one horizontal layer. The test: merged alone (with its setting on,
  if it has one), each unit, except a refactor's, gives something a person can see or use. A unit
  that only adds logic, or only a setting, is a layer: fold it into the slice that uses it. A unit
  that would change what a customer sees, or what other projects get, before its slice is whole
  ships behind a setting that is off until the slice is complete. A unit that is complete as it
  stands needs no setting.
- **A refactor is its own unit, before the change that needs it.** A wide one splits as expand /
  migrate / contract, each its own unit: add the new way beside the old, move the callers over,
  then remove the old way.
- **A unit fits one fresh session when its brief's `Expected review:` is small or medium** (up to
  45 minutes on `ada-size`). Split a large one. Write the level on each unit's brief; PLAN.md's
  Units table has no column for it, and `ada-plan` reads that table's columns as they are.
- **A unit small enough for one PR** is top-level: its own brief, its own branch from the
  production branch, one PR into the release branch (`PROJECT.md` names both).
- **A unit that only works whole but is too big for one PR is a feature.** Its branch, from
  production, holds its brief. Its **parts** branch from it and PR back into it, each with its
  own brief, each small and reviewable alone; they needn't ship alone, because the feature
  branch keeps them out of the release branch. When every part is in, the feature branch PRs
  into the release branch. Two levels at most: a part that needs splitting means the plan is
  wrong.
- **Each unit ships `independent`, or `after` others.** A top-level unit after another is built
  once that one is in production; a part after another, once that one is merged into the feature
  branch. Prefer independent: every `after` is a wait.
- **Each unit and part is an Asana task:** the work is an Epic, units are its subtasks, a
  feature's parts are subtasks of the feature's task. Creating tasks is the developer's call:
  with their yes, create them with the Asana tools if you have them; otherwise give them the list
  and ask for the task IDs.

Then:

1. `ada-plan init`, and fill in `.claude/handoff/plan/PLAN.md`: the Outcome, why this breakdown,
   and the Units table. `ada-plan check` until it's clean. The Unit cell may name the unit's
   approval areas, e.g. `Checkout copy (content)`, but never add them as a column: `ada-plan
   check` requires the six.
2. **Design, once per feature, before its units' briefs.** Apply the design test (`ada:begin`,
   The design step) to each feature and to each top-level unit. Where it passes, offer the design
   step for it, as a whole, before any of its briefs is written, so its parts share one design.
   Iris reads the plan's Outcome and the unit's row in place of a draft brief, and writes the
   agreed design only to `.claude/handoff/plan/DESIGN-<task id>.md` (the feature's or unit's task
   ID), which every unit's archive leaves in place. `.claude/handoff/DESIGN.md` stays the
   template until a unit that names the design is built (Working through a plan, 3).
3. `ada-plan briefs` drafts a brief per unit, `.claude/handoff/plan/<task id>.md`, with its
   branch, base, plan and order filled in. Write each one as **The brief** in `ada:begin` says,
   with the unit's areas on its `Areas:` line and `Author:` filled (`approval.md` there). A
   feature's Build order is its parts, and its Definition of Done is what the smoke test checks
   when they're all in. A brief that builds a designed unit, or part of one, is finished from its
   `plan/DESIGN-<task id>.md` as The design step says, and names that file in its Constraints.
4. Confirm the plan and the briefs with the developer.
5. `ada-plan branches` creates every unit's branch.
6. Approval, if the project needs it (`ada:begin`): run `ada-brief who <its areas>` for each
   top-level brief (`ada-brief who` with no areas table), and submit each one that says
   `required` with
   `ada-brief submit <task id> <its base> <its branch>`, without checking the branch out. Each one
   carries the plan, so the approver sees the whole breakdown. A feature's parts are submitted
   once the feature's brief is approved; `ada-brief` refuses them before then.
7. Ask the developer to link each PR to its Asana task: on the task, under Apps, GitHub, paste
   the PR's URL into "Add GitHub pull request". Give them each task with its PR URL. You can't do
   it with the Asana tools, but you can check: a linked task has an attachment whose URL is the
   PR (`get_attachments` on the task). The app may also add a block to the end of the PR's
   description; `ada-brief` keeps it when it replaces the description.
8. Write `CHECKPOINT.md`, then work through the plan.

**Name units in full.** In the plan, the briefs, the PRs, Asana and when you talk to the
developer, another unit is "Unit D", never "D" alone. The draft PRs link "Unit D" to its PR; a
bare letter doesn't link, and "A" reads as a word.

The plan is agreed like a brief: changing a unit (adding, splitting, merging, dropping or
reordering) needs the developer's yes, goes under the plan's Amendments, and the briefs it
touches are submitted again.

**Working through a plan.** Each unit is built in its own worktree, one session each. Units
that are ready at the same time can be built in parallel, each in its own session, if the
developer asks.

1. `ada-plan status` says what's ready: approved (every area approved or not needed, or no
   approval needed), and not waiting on another unit. Pick with the developer.
2. Make the unit's worktree with `ada-worktree new <its branch>`, without a base: `ada-plan
   branches` made the branch. Move the session there with `EnterWorktree`, or give the developer
   the `cd "<path>" && claude` fallback and stop, as `ada:begin` says (Session start, 8). Bring
   the branch up to date: merge `origin/<production>` into a top-level unit's branch, or the feature branch into a
   part's. Merge, never rebase: the branch is pushed. A conflict in code is Bob's, as the first
   item of the build.
3. Copy the approved brief, `.claude/briefs/<task id>.md` on the branch (or the plan's draft in
   the main checkout's `plan/` if no approval was needed), to the worktree's
   `.claude/handoff/BRIEF.md`, and fill in its `Worktree:`. Then, in the main checkout's
   `plan/<task id>.md`, add this line under its title:
   "Building in `<worktree path>`; the live brief is there."
   From then on the `plan/` copy is not edited: amendments go in the worktree's brief. If its Constraints name a `plan/DESIGN-<task id>.md`, copy that from the
   main checkout to the worktree's `.claude/handoff/DESIGN.md` too, over the template, so Bob,
   Claudia and Tess have the design. If the project's `DESIGN.md`, at the repo root,
   has uncommitted changes from that design, this unit's PR commits them (`ada:begin`, the PR
   gate). From here it is an ordinary step, with the unit's ID as step N: Tess, Bob, Claudia,
   Tess, and the PR gate. The PR goes into the brief's `PR into:` branch.
4. After its PR, write the checkpoint. The unit's worktree stays until its PR is merged or
   closed; then `/ada:begin` in the main checkout offers `ada-worktree remove`, which archives
   its handoff files there (the plan stays). Go back to 1 for the next unit.

**A feature's last PR.** When every part is merged into the feature branch, merge
`origin/<production>` into it, then spawn Tess in run mode on the feature's brief as a smoke test:
the Definition of Done, all the parts together. Claudia doesn't review it; she reviewed each
part. PIE treats it like a release: a functional smoke test, not a code review. Its PR description
lists the parts' PRs and the smoke-test result, then `ada-brief ready` as usual.

When every unit has shipped, set the plan's status to `done` and archive it:
`ada-handoff-init --archive-plan <date>-<Epic slug>`. From any checkout, it archives the main
checkout's plan into the main checkout's `.claude/handoff/archive/`.

**Branches are updated twice:** when their build starts, and before they are merged. The
developer usually does the second in GitHub; a conflict comes back to you as a fix round.
