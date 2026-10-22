# Verification

A specimen is not done when it builds. `SKILL.md`, workflow step 10, asks for four kinds of evidence, and CI adds a fifth:

1. **The geometry audit** passes on every view (`--audit` ends `audit passed`).
2. **The line-end check** prints `line ends: 0` on every view, in both themes.
3. **Captures** at 1920, 1280 and 390 px, and **4× close-ups** of every junction, vessel origin, cut end, groove and tissue join, each one opened and read.
4. **Contact sheets** for anything that moves.
5. **CI** rebuilds every example from scratch and fails if any committed page changes.

`references/verify.md` is the long guide to the scripts and the review checklist; it was written for Anatomy's machines and still applies to mounts and instruments. The organ-specific questions are in `SKILL.md`: is it instantly that organ, are its proportions right, does every vessel end on something or in a cut with a lumen, is there a tone staircase, a scalloped band, a washed-out accent, a flat patch, a line that stops in mid-air?

## The audit

```sh
node examples/kidney/build.mjs --audit
```

Each view is audited in its own process with `A.audit(R, P, { organic: true })` and prints its report; the parent prints `audit passed` only if every view passed. A report lists every check with its count, and the details of each failure:

```text
--- view front
clearance: 0 problems
clearance apart: 0 problems
terminals: 0 ends not on a mount
loose ends: 0
screen folds: 0
support: 0 unsupported solids · 0 hanging tubes · 0 sunk pairs
depth order: 0 problems
...
veils: 0 veils too opaque or too faint to read through
fields without bounds: 0
lipschitz: 0 fields steeper than declared
stand-in shapes: 0 items whose recorded shape covers too little of what it draws
crowding: 0 pairs where a bend or end touches another line on screen
view passed
```

What each line means for fields, and what organic mode relaxes, is on [Kit reference: audit in organic mode](Kit-reference-audit-organic-mode). How to fix a failing line is in [FAQ and troubleshooting](FAQ-and-troubleshooting#the-audit-fails).

## Line ends

```sh
node scripts/lines.mjs examples/heart/heart-light.html --out shots/lines-heart-light.png
node scripts/lines.mjs examples/heart/heart.html --out shots/lines-heart.png
```

`lines.mjs` opens the page in headless Chrome and checks every open subpath of every `.iso-line`: each end must land on another stroke, a dot or an outline within the tolerance (1 viewBox px by default), or hide under a fill painted after it. A short straight mark (a tick) needs one rooted end. Outlines, creases, bevels and tube edges are the kit's own and are not checked. Lines drawn with a fade ramp, and ends marked `data-free`, pass. It prints `line ends: N of M ends on K lines float`, exits 1 on any failure, and with `--out` writes the card with each floating end ringed.

Options: `--tolerance <px>`, `--select <css>`, `--wait <ms>` (1500), and any `drive.mjs` flag.

For organs, the painter makes most inner contours pass on their own: an open end within three cells of the outline or another kept line snaps to it, and any other open end fades over `fade` px (see [Kit reference: blob](Kit-reference-blob#painting-paint)).

**Every view, not only the first.** Views that are not showing have opacity 0, and the check skips elements below 0.1 opacity. To check the other views, drive the page to each one first:

```sh
node scripts/drive.mjs examples/kidney/kidney-light.html \
  '[["key","ArrowRight"],["wait",1200],["lines",null],["key","ArrowRight"],["wait",1200],["lines",null]]'
```

```text
line ends: 0 of 44 ends on 11 lines float
line ends: 0 of 4 ends on 7 lines float
```

The key press also pauses the auto tour for 9 s, so the view stays put while it is checked.

## Captures and close-ups

```sh
node scripts/capture.mjs examples/heart/heart-light.html --out shots/heart-1920.png --width 1920
node scripts/capture.mjs examples/heart/heart-light.html --out shots/heart-1280.png --width 1280
node scripts/capture.mjs examples/heart/heart-light.html --out shots/heart-390.png --width 390
node scripts/capture.mjs examples/heart/heart-light.html --out shots/heart-4x-root.png --zoom 220,140,120,100
node scripts/capture.mjs examples/heart/heart-light.html --out shots/heart-still.png --reduced
```

| Option | Default | Use |
|---|---|---|
| `--out <png>` | `capture.png` | Output path (folders are created) |
| `--width`, `--height` | 1440 × 1000 | Viewport |
| `--scale` | 2 | Device pixel ratio |
| `--wait <ms>` | 2500 | Settle time before the first shot |
| `--select <css>` | `.iso-plate` | Element to clip to |
| `--zoom x,y,w,h` | | A region inside the selected element, in CSS px, for close-ups |
| `--zoom-scale` | 4 | Pixel ratio for `--zoom` shots: the 4× close-up |
| `--hover fx,fy` | | Move the mouse to a fraction of the element first |
| `--key keys` | | Press keys on the focused figure first, comma separated (`ArrowRight,ArrowRight`) |
| `--times ms,...` | | Extra shots at these delays from the first |
| `--reduced` | | Emulate `prefers-reduced-motion: reduce` |
| `--theme dark\|light` | | Emulate `prefers-color-scheme` (kit pages set their theme at build time, so capture the `-light.html` build for light) |

It prints the clip box, the readout, console errors, uncaught exceptions and whether the page scrolls sideways.

**What to look for at 4×**, in both themes: the root of every vessel (a hard line there reads as a pipe joint), every cut end (a flat face with a lumen and a contour on its rim), the start and end of every surface vessel (no flat patch at the origin, no smear at the end), every groove, every tissue join (graded, no staircase), the band edges on large vessels (no scallops), and the seam where the post enters the organ.

Keep captures in `shots/` next to the figure; the folder is ignored by git.

## Contact sheets and scripted sessions

`drive.mjs` runs a list of actions in headless Chrome. For specimens, the useful ones are:

```sh
# step through every view and shoot each
node scripts/drive.mjs examples/heart/heart-light.html \
  '[["wait",1500],["shot","shots/v0.png"],["key","ArrowRight"],["wait",900],["shot","shots/v1.png"],["key","ArrowRight"],["wait",900],["shot","shots/v2.png"]]'

# a contact sheet of about one heartbeat at 72 bpm, the page clock slowed 10 times
node scripts/drive.mjs examples/heart/heart-light.html '[["wait",1500],["slow",0.1],["sheet","shots/beat.png",420,20],["slow",1]]'
```

| Action | Use |
|---|---|
| `["wait", ms]` | Wait |
| `["key", key, sel?]` | Focus the figure and press a key |
| `["drag", sel, fx0, fy0, fx1, fy1, steps?]` | A real pointer drag (turns the views) |
| `["slow", factor]` | Run the page's animation clock at `factor` × real time |
| `["shot", out, sel?, scale?, [x,y,w,h]?]` | A screenshot of an element or a region |
| `["sheet", out, every, count, sel?, scale?, region?, columns?]` | `count` frames `every` ms, tiled into one PNG, to catch pops in the crossfade or the beat. It prints the readout of each frame (`0:"72 bpm · systole" 1:...`), a quick check that the phases follow the model |
| `["lines", out?, sel?, options?]` | The line-end check on what is showing |
| `["until", js, timeoutMs?]`, `["eval", js]` | Wait for a condition, run JS (put these in an `--actions` file) |

Flags: `--width`, `--height`, `--scale`, `--reduced`, `--theme`, `--no-webgl`, `--preload file.js`, `--actions steps.json`.

## The test suite

```sh
node --test scripts/*.test.mjs
```

37 test files; 234 tests, all passing, in the CI run for `19c9787` (on Ubuntu). The ones for the organic layer:

| File | Covers |
|---|---|
| `scripts/blob.test.mjs` | Exact distances for balls and cones; ellipsoid and blend stay below the true distance; marching finds the nearest surface; nested seamless tone regions; inner contours that fade or land; tissue layers with a seam; grouped lines and a faded line that keeps its hook; `place` |
| `scripts/audit-field.test.mjs` | The organic mode, sunk tubes, pass-throughs, stand-ins, Lipschitz, bounds, moved fields, veils ([details](Kit-reference-audit-organic-mode#planted-fault-tests)) |
| `scripts/audit-split.test.mjs` | A field that interlocks as one piece and orders cleanly when split ([details](Field-splitter#the-tests)) |

The rest come from Anatomy: the audit's machine checks, capture and drive behaviour, line-end geometry (arcs, Béziers, rounded rectangles), printable sheets, and React components. The React tests need `react`, `react-dom`, `typescript` and `esbuild`, which are not dependencies of the skill. CI installs them into a temporary folder and points `NODE_PATH` at it; do the same locally:

```sh
test_deps="$(mktemp -d)"
npm install --prefix "$test_deps" --no-audit --no-fund --ignore-scripts react@19.3.0 react-dom@19.3.0 typescript@5.9.3 esbuild@0.28.2
NODE_PATH="$test_deps/node_modules" node --test scripts/*.test.mjs
```

Some tests start headless Chrome, so they need the same Chrome as the checks.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main`, on pull requests and by hand, on `ubuntu-latest` with Node 22 and a 60-minute timeout. One job, "Rebuild the examples":

1. **Regression tests** with the React dependencies in a temporary folder (above).
2. **Rebuild every example**, dark and light: dial indicator, desk computer, arcade cabinet, ripple tank, Raptor engine, push button, heart, then kidney, brain and liver.
3. **Demo site copies match the light pages:** `cmp examples/<organ>/<organ>-light.html docs/<organ>.html` for the four organs.
4. **Committed pages are unchanged:** `git status --short`, `git diff --stat --exit-code` and an empty `git status --porcelain`.

Step 4 is the page-identity check. It makes every kit change opt-in (`CONTRIBUTING.md`: a kit change adds an option or function whose default is the old behaviour, and every existing example must rebuild byte-identical) and catches any nondeterminism in a build. The brain's gyri use a fixed seed for this reason.

**Why Ubuntu.** CI first ran on `macos-latest`. In that run the tests passed, but the rebuilt Raptor engine pages (`raptor-engine.html` and `raptor-engine-light.html`) each differed from the committed ones by one line, because the committed pages are built on Linux. Commit `bb38603` moved CI to `ubuntu-latest`, "where they are built", and every run since has passed, including the one for `19c9787`.

The audit is not run in CI; it is run by the author on every view before committing (and by the skill as part of its workflow).
