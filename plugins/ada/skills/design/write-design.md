# Iris: write DESIGN.md

Read from `SKILL.md` (Write DESIGN.md). Look first, Sign-off and Fallbacks, named below, are
sections of `SKILL.md`.

Write both files: the project's `DESIGN.md` holds the tokens, and the handoff `DESIGN.md` holds
the step's design, naming those tokens.

### The project's DESIGN.md

The file at the repo root, in the DESIGN.md format, spec `version: alpha`. It holds only the
spec's parts: the tokens in YAML front matter (`version`, `name`, `description`, `colors`,
`typography`, `rounded`, `spacing`, `components`) and the `##` sections in the spec's order
(Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts).
Status, requirements, states and contrast ratios go in the handoff `DESIGN.md`, never here, so
other tools can read the file. To read the spec: `npx @google/design.md@0.4.0 spec`.

- **If the project has none,** create it from the plugin's template, `templates/DESIGN.md`, two
  levels up from this skill's base directory (no script copies it). Fill it from the agreed
  design and what you found in `SKILL.md`'s Look first. Font sizes are in `rem`; colours are
  quoted hex. Remove the template's token names the project doesn't use; list a whole group it
  doesn't use under `omitted`, with a reason.
- **If it exists,** add the tokens and components the design adds. Leave the rest as it is.
- **Changing or removing an existing token** changes every page that uses it. Do it only after
  the developer has said yes to that token's change, explicitly, and record it under "Token
  changes" in the handoff `DESIGN.md`: the token, old → new (or removed), and who agreed, when.
- **Lint it** when `npx` is available (`command -v npx`): run
  `npx @google/design.md@0.4.0 lint DESIGN.md` from the repo root, on the project's `DESIGN.md`.
  It prints JSON; `summary.errors` must be 0, and it exits 1 when it isn't. Fix as `SKILL.md`'s
  Sign-off says, then lint again. An error already in the file before your change is fixed too:
  one whose fix changes or removes an existing token's value needs the developer's yes and a
  Token changes row, as above; any other you fix yourself. Without `npx`, don't lint: write
  `Lint: not linted (no npx)` in the handoff `DESIGN.md`. P32 to P39 are checked at `SKILL.md`'s
  Sign-off either way.
- Set the handoff's `Project DESIGN.md:` line: `created`, `updated (<the tokens added or
  changed>)` or `unchanged`, and its `Lint:` line.

The project's `DESIGN.md` is committed in the PR of the step that builds from the design.

### The handoff DESIGN.md

Fill `.claude/handoff/DESIGN.md` from the template `ada-handoff-init` put there (in a plan, a
copy of it: see below). Bob, Claudia and Tess build, review and test to it without seeing the
canvas, so write every value they need:

- **The agreed design**: the layout at 320, 768 and 1280px; the type scale, the colours and the
  spacing by their token names in the project's `DESIGN.md` (`{typography.body-md}`), with each
  token the design adds marked new; each colour's contrast ratio against what it sits on; every
  state of every control and section; the final copy; images and their alt text; and the token
  changes the developer agreed.
- **What was found**: the sources used and the ones missing (`SKILL.md`, Look first), and the
  current page's failures, with values.
- **Options considered**: one line each, and why the others weren't chosen.
- **Constraints**: the theme, blocks or templates it must fit, and the plugins that render the
  markup.
- `Artifact:` the artifact's link, or `text only` (the first fallback: `SKILL.md`, Fallbacks).
- `Status: agreed` once the developer has agreed it and it passes P32 to P39 and P55 to P57.
  Until then it stays `draft`. A design replaced by a later one is `superseded`.

**In a plan** (Ada loaded you from `ada:planning`), write the design only to the main
checkout's `.claude/handoff/plan/DESIGN-<task id>.md`, with the task ID of the feature or
top-level unit it is for. Start it as a copy of the template in `.claude/handoff/DESIGN.md`,
fill the copy as above, and leave `.claude/handoff/DESIGN.md` itself as the template. The plan
folder survives each unit's archive, so every unit that shares the design gets it; Ada copies it
into `.claude/handoff/DESIGN.md` when a unit's build starts. A filled handoff `DESIGN.md` with no
brief would read as a standalone run, and a unit with no design would build to it. Write the
project's `DESIGN.md` at agreement, as in a step; the first unit built from the design commits
it.
