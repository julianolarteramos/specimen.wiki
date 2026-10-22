# Getting started

*English · [Español](Getting-started-es)*

This page covers what you need, how to install the skill, what happens when you ask for a first specimen, and how to build the examples that ship with it.

## Requirements

| | Needed for | Notes |
|---|---|---|
| **Claude Code** | using the skill | The skill follows the open Agent Skills format, so Antigravity, OpenCode, Codex and MiniMax Code can load it from their own skills folders. It is written for and tested with Claude Code. |
| **Node.js 20.10 or later** | builds, the kit, the checks | Built-in modules only. There is nothing to `npm install`. On Node versions without a global `WebSocket`, `capture.mjs` and `drive.mjs` restart themselves with `--experimental-websocket`. |
| **Chrome or Chromium** | `capture.mjs`, `drive.mjs`, `lines.mjs` | The scripts look in the usual install paths on macOS, Linux and Windows, and in Playwright's cache (`~/Library/Caches/ms-playwright`, `~/.cache/ms-playwright`, `AppData/Local/ms-playwright`). Set `CHROME_PATH` to use any other binary. |
| **React 18+** | React output only | `kit/react/`, `examples/test-rig/`, `examples/spot-plate/`. |

On Linux the scripts start Chrome with `--no-sandbox`, and on Windows with `--do-not-de-elevate`, so headless Chrome works from a container or an elevated terminal.

> **Linux distributions that Playwright does not support.** If `npx playwright install chromium` refuses your distribution, you do not need it: point `CHROME_PATH` at any existing Chrome or Chromium binary (for example an older Playwright download under `~/.cache/ms-playwright/chromium-*/chrome-linux64/chrome`), or leave it unset if the binary is in one of the standard paths the scripts search.

## Install

specimen is an [Agent Skill](https://agentskills.io): a folder with `SKILL.md` at its root. The repository is that folder.

### As a Claude Code plugin

The repository is also a plugin marketplace named `specimen` with one plugin, `specimen`. In a Claude Code session:

```text
/plugin marketplace add julianolarteramos/specimen
/plugin install specimen@specimen
```

Or in one step from your shell (Claude Code 2.1.275 or later):

```sh
claude plugin install specimen --marketplace julianolarteramos/specimen
```

Claude Code puts the plugin's name in front of its skills, so the skill runs as `/specimen:specimen`; Claude also loads it on its own when you ask for an anatomical figure. To update, run `/plugin marketplace update specimen` and then `/plugin update specimen@specimen`: the plugin has no fixed version, so each update brings the latest commit. The plugin copies the whole repository, examples included, into Claude Code's plugin cache.

The repository has no `plugin.json`, on purpose: a clone into a skills folder (below) still loads as the plain `/specimen` skill.

### With the skills CLI

```sh
npx skills add julianolarteramos/specimen          # into the current project
npx skills add -g julianolarteramos/specimen       # for your user, every project
npx skills add julianolarteramos/specimen -a claude-code   # skip the question about which agents
```

The CLI copies the whole repository, examples included.

### By hand

Clone it so that `SKILL.md` ends up at `<skills folder>/specimen/SKILL.md`:

```sh
# one project
git clone https://github.com/julianolarteramos/specimen.git .claude/skills/specimen

# every project
git clone https://github.com/julianolarteramos/specimen.git ~/.claude/skills/specimen
```

To update, run `git pull` inside that folder. Claude Code picks up new skills in a running session; if the `skills` folder did not exist when the session started, run `/reload-skills`.

### Per project or per user?

| | Project (`.claude/skills/specimen`) | User (`~/.claude/skills/specimen`) | Plugin |
|---|---|---|---|
| Who sees it | Everyone who opens that project | You, in every project | You, in every project (or the project, with `--scope project`) |
| Skill name | `/specimen` | `/specimen` | `/specimen:specimen` |
| Kit imports from a figure | Short relative path, e.g. `../../.claude/skills/specimen/kit/blob.mjs` | An absolute path, or copy `kit/` next to the figure | Copy `kit/` next to the figure: the plugin lives in a cache folder whose path changes with every update |
| Good for | A course or a repo of figures that should build anywhere | Trying the skill, one-off figures | Trying the skill, updates with one command |

A figure imports the kit by path, so a project install keeps a figure's build script working for anyone who clones the project. The endocrine talk in the [case study](Case-study-endocrine-system-talk) uses a project install and imports `../../.claude/skills/specimen/kit/*.mjs`.

### Other agents

`CONTRIBUTING.md` lists the personal skills folders for the other hosts: `~/.gemini/antigravity/skills/` (Antigravity), `~/.config/opencode/skills/` (OpenCode), `~/.agents/skills/` (Codex) and `~/.minimax/skills/` (MiniMax Code). In Codex, the browser checks start headless Chrome, which its sandbox may block; allow those commands or run the checks yourself in a terminal.

## Your first specimen

### 1. Ask

Type `/specimen` and say what the figure should teach. Three prompts from the README:

```text
/specimen a classroom heart model for a physiology class: it beats at 72 bpm, turns, and opens along the four-chamber plane. One HTML page, light theme.
```

```text
/specimen a left kidney opened on its coronal plane, with the adrenal gland cut to show cortex and medulla, for a slide on the stress response
```

```text
/specimen the left half of a brain on a stand, with the central sulcus and the lateral fissure clear, as a standalone SVG for an article
```

You do not have to name the skill: it also loads when you ask for an anatomical illustration, an organ diagram for a class or a slide, or an interactive figure of physiology. What helps most:

1. **Say what it should teach.** Which structures must be seen, which cut or membrane, and the real numbers (sizes in mm, rates).
2. **Say where it will live.** A standalone HTML page, a lone SVG file or a React/Next.js component; light or dark.
3. **Give exact text.** Titles, captions, legend lines and any language other than English. The example pages are in English because their strings live in each build script.
4. **Expect a long session.** The skill builds, audits and captures every view, and reads the close-ups before it calls a figure done.

### 2. What the skill does

`SKILL.md` gives a ten-step workflow. In short:

| Step | What happens |
|---|---|
| Size it | **Figure**: one organ in one or two views. **Hero**: one organ with several views, a section and a membrane, or two organs. **Epic**: a whole system (a torso, the circulation); the skill proposes a Hero and waits. |
| Truth first | Real dimensions and relations in mm, wall thicknesses, which structure lies in front, where vessels enter, the rate the readout will show. Behaviour goes into a small pure module (like `examples/heart/model.mjs`). |
| Specimen and mount | A turned plinth and rod, a dish or a cradle; the anatomical frame and the view that teaches most. |
| Parts list | Lobes, chambers, borders, grooves, hila, each vessel and what it enters, cut ends, inner parts for a section, each with its primitive and tissue. |
| Build the field | One field per organ (`B.field`), lobes blended with a large `k`, vessels as dense `B.vessel` chains with cut ends and lumens, grooves as carves, graded tissue joins with `mix`. |
| Paint and record | `B.paint` and `B.fieldSvg`; `A.field` for the organ, kit shapes for the mount; `A.settle`; audit with `{ organic: true }`. |
| Sections, membranes, pieces | Carves by half-spaces with a cut-face tissue and `cores`; veils from `B.grow`; `B.split` where a field must pass in front of one part and behind another. |
| Frame it | The card: `Fig n`, a short title, the hint and the live readout; legend keys and a true caption under it; no labels in the drawing. |
| Make it live, calmly | Motion from the model, views crossfade, reduced motion goes still, offscreen stops. |
| Verify like a critic | `--audit` passes on every view, `lines.mjs` prints `line ends: 0` on every view in both themes, captures at 1920, 1280 and 390 px and 4× close-ups, every PNG read. |

### 3. What files appear

A figure arrives as source you own. The usual layout, following the examples:

```text
figures/kidney/
├── build.mjs           writes the pages; --light for the light theme, --audit to check
├── model.mjs           the pure model behind any motion or readout (if it moves)
├── live.js             page behaviour: views, keys, readout (inlined into the page)
├── kidney.css          tissue tokens and page styles (or generated with tissueCss)
├── kidney.html         dark theme, standalone
├── kidney-light.html   light theme, standalone (the one designed first)
└── shots/              captures and line-check rings (keep it out of git)
```

The pages are single self-contained HTML files: the kit's runtime is inlined with `kitScript()`, so they open from disk or any static host.

### 4. Build, audit, check, capture

From the figure's folder (paths assume a project install):

```sh
node build.mjs                 # dark page
node build.mjs --light         # light page
node build.mjs --audit         # also runs the geometry audit; must end "audit passed"

S=../../.claude/skills/specimen/scripts
node $S/lines.mjs kidney-light.html --out shots/lines-light.png   # must print "line ends: 0"
node $S/lines.mjs kidney.html --out shots/lines.png
node $S/capture.mjs kidney-light.html --out shots/desk.png --width 1920
node $S/capture.mjs kidney-light.html --out shots/laptop.png --width 1280
node $S/capture.mjs kidney-light.html --out shots/phone.png --width 390
node $S/capture.mjs kidney-light.html --out shots/hilum-4x.png --zoom 200,180,120,100   # 4× close-up, card px
```

`lines.mjs` checks the view that is showing when the page loads. To check the other views, drive the page to each one first (see [Verification](Verification#line-ends)).

### 5. A minimal build, by hand

To see the moving parts without an agent, here is a complete build script for one small organ (two blended lobes and an artery cut short) on a turned plinth and post, audited in organic mode. It runs as written from `figures/gland/build.mjs` with the skill installed at `.claude/skills/specimen`, in about five seconds, and its audit passes.

```js
import { writeFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import * as k from "../../.claude/skills/specimen/kit/iso-kit.mjs";
import * as G from "../../.claude/skills/specimen/kit/lathe.mjs";
import * as B from "../../.claude/skills/specimen/kit/blob.mjs";
import * as A from "../../.claude/skills/specimen/kit/audit.mjs";
import { kitScript } from "../../.claude/skills/specimen/scripts/inline-kit.mjs";

const HERE = dirname(fileURLToPath(import.meta.url));
const theme = process.argv.includes("--light") ? "light" : "dark";
const LIFT = 40;

const LOBE = B.blend(10, B.ellipsoid([0, 0, LIFT], [30, 20, 16], { mat: "gland" }), B.ball([22, 4, LIFT - 6], 10, { mat: "gland" }));
const end = [-44, 0, LIFT + 18];
const ARTERY = B.clip(B.vessel(G.resample([[-12, 0, LIFT + 6], [-30, 0, LIFT + 14], end], 0.6), (t) => 4 - t, { mat: "oxy" }), end, G.unit3([-14, 0, 4]), 0.5);
const ORGAN = B.field(B.blend(3, LOBE, ARTERY), { name: "organ", mix: { pairs: [["gland", "oxy"]], width: 6, steps: 3, bias: 2 } });

const PLINTH = { r: 30, h: 8 };
const { min, max } = ORGAN.bounds;
const box = [...k.boxCorners({ x: -PLINTH.r, y: -PLINTH.r, w: 2 * PLINTH.r, d: 2 * PLINTH.r }, 0, PLINTH.h), ...k.boxCorners({ x: min[0], y: min[1], w: max[0] - min[0], d: max[1] - min[1] }, min[2], max[2])];
const P = k.fitProjection(box, 480, 420, { pad: 24, azimuth: 30, elevation: 24 });
const R = A.recorder(P);
const F0 = G.frameOf([0, 0, 0], [0, 0, 1], [1, 0, 0], [0, 1, 0]);
const plinth = [[0, PLINTH.r], [1.6, PLINTH.r], [2.8, PLINTH.r - 1.4], [PLINTH.h - 1.6, PLINTH.r - 2.6], [PLINTH.h, PLINTH.r - 4.4]];
R.put({ name: "stand.plinth", at: [0, 0, PLINTH.h / 2], svg: k.solidSvg(G.solidOf(plinth, F0, P, { bevel: 0.6, steps: 72 }), { tone: "mid" }), shapes: [R.solid(A.solid(F0, plinth, { name: "stand.plinth", ground: true }))] });
let top = PLINTH.h;
while (ORGAN.value([0, 0, top]) >= 0) top += 0.05;
const post = G.frameOf([0, 0, PLINTH.h], [0, 0, 1], [1, 0, 0], [0, 1, 0]);
const length = top + 4 - PLINTH.h;
R.put({ name: "stand.post", at: [0, 0, PLINTH.h + length / 3], svg: k.solidSvg(G.disc(0, length, 2.4, post, P), { tone: "mid" }), shapes: [R.solid(A.disc(post, 0, length, 2.4, { name: "stand.post", blend: ["organ"] }))] });
const painted = B.paint(ORGAN, P, { cell: 0.4, coarse: 2, seams: false, jump: 3.5, tones: "overlay", base: "gland" });
R.put({ name: "organ", at: [0, 0, LIFT], svg: B.fieldSvg(painted, { tone: "hi" }), shapes: [R.solid(A.field(ORGAN, { name: "organ" }))] });
A.settle(R, P);
A.auditOrExit(R, P, { organic: true });
R.items.sort((a, b) => a.key - b.key);

const TISSUES = {
  gland: { light: ["#d8b26a", "#dfbd7c", "#e5c78d", "#ebd29f", "#f1dcb1"], dark: ["#5a4524", "#634c28", "#6c532c", "#755a30", "#7e6134"] },
  oxy: { light: ["#c96f66", "#d17d74", "#d98b83", "#e09a93", "#e7aaa4"], dark: ["#5a2622", "#632a26", "#6c2f2a", "#75342e", "#7e3933"] },
};
const tokens = (t) => Object.entries(TISSUES).map(([name, p]) => p[t].map((c, i) => `--tissue-${name}-${i}:${c}`).join(";")).join(";");
const shades = ["--anatomy-shade-0", "--anatomy-shade-1", "--anatomy-shade-2", "--anatomy-shade-3", "--anatomy-top"];
const css = `.iso{${tokens("dark")}}.iso[data-theme="light"]{${tokens("light")}}` + Object.keys(TISSUES).map((name) => `.iso [data-tissue="${name}"]{${shades.map((v, i) => `${v}:var(--tissue-${name}-${i})`).join(";")}}`).join("");
const svg = B.compactSvg(k.figureSvg({ width: 480, height: 420, label: "A gland model on a turned plinth, with its artery cut short.", body: R.items.map((item) => item.svg).join("") }));
const body = `<style>${B.FIELD_CSS}${css}</style>` + k.plateHtml({ fig: "Fig 1", title: "Gland", hint: "a first specimen", readout: "at rest", caption: "A two-lobed gland and its artery, cut short.", body: `<div class="iso-stage">${svg}</div>` });
const page = k.pageHtml({ title: "Gland", theme, body, script: kitScript() });
writeFileSync(join(HERE, theme === "light" ? "gland-light.html" : "gland.html"), page);
console.log("wrote", theme, (page.length / 1024).toFixed(0), "KB");
```

```text
$ node build.mjs --light --audit
...
fields without bounds: 0
lipschitz: 0 fields steeper than declared
stand-in shapes: 0 items whose recorded shape covers too little of what it draws
crowding: 0 pairs where a bend or end touches another line on screen
audit · 0 tubes · 3 solids · 3 items · 1 depth states · 3 overlaps · 3 order rules · 0.8 s
audit passed
wrote light 77 KB
```

What each part does:

- **The field.** `B.ellipsoid` and `B.ball` make the lobe, blended with `k = 10`; `B.vessel` chains round cones along points resampled every 0.6 units; `B.clip` cuts the artery flat at its end. `B.field` compiles the tree, and `mix` grades gland into artery over 6 units in 3 steps.
- **The mount.** `G.solidOf` turns the plinth from a profile; `G.disc` is the post. The post is recorded with `blend: ["organ"]`, which tells the audit it is meant to enter the organ.
- **Paint.** `B.paint` ray-marches one ray per 0.4 viewBox units (coarse grid of 2 first) and returns tissue layers, tone rings, the outline and inner contours; `B.fieldSvg` writes them as SVG.
- **Audit.** `A.field(ORGAN)` records the true field; `A.settle` orders every overlapping pair by ray-cast depth; `A.auditOrExit(..., { organic: true })` runs only when `--audit` is on the command line and exits non-zero on any problem.
- **Tissues.** Every tissue is a five-step token ramp per theme, mapped onto the kit's shade tokens with `[data-tissue]`. `examples/shared/specimen.mjs` has a `tissueCss(palettes)` helper that writes the same CSS.

This skeleton is deliberately small. A real specimen ends a vessel in a flat cut with a bored lumen (`cutVessel` in `examples/shared/specimen.mjs`), has several audited views on one card, and a legend and caption that say what the model simplifies. The [Kidney](Example-Kidney) is the shortest complete organ to read next.

## Building the shipped examples

From the root of the skill folder (or a clone of the repository):

```sh
node examples/heart/build.mjs            # several minutes per theme
node examples/heart/build.mjs --light
for organ in kidney brain liver; do
  node examples/$organ/build.mjs
  node examples/$organ/build.mjs --light
done

node examples/kidney/build.mjs --audit   # audits every view in organic mode
```

Useful flags on the organ builds (`examples/heart/build.mjs` and the shared builder in `examples/shared/specimen.mjs`):

| Flag | Effect |
|---|---|
| `--light` | Writes `<name>-light.html` instead of `<name>.html`. |
| `--audit` | Audits each view in its child process (`{ organic: true }`) and prints a report per view, then `audit passed` or `audit failed: N problems`. |
| `--quick` | Paints at `cell: 0.7` and `coarse: 3` instead of `0.4` and `2`: faster, coarser, for iterating. |
| `--view=<key>` | Builds one view only and writes `<name>-view.html` (or `-view-light.html`). Keys: heart `15`, `45`, `75`, `105`, `cut`, `veil`; kidney `front`, `side`, `cut`; brain `lateral`, `front`, `back`; liver `front`, `right`, `back`. |

Each view is built in its own Node process, in parallel, and the parent writes the page. The machine examples from Anatomy build the same way (`node examples/dial-indicator/build.mjs`, and so on); `CONTRIBUTING.md` lists them all. The built pages are committed, so you can also open any `.html` in `examples/` directly, or use the [live demo](https://julianolarteramos.github.io/specimen/).

After a rebuild, `git status --short` must show nothing unless you meant to change a figure: CI rebuilds every example and fails on any difference. See [Verification](Verification#continuous-integration).

## Next

- [Doctrine](Doctrine): what a good specimen is.
- [Kit reference: blob](Kit-reference-blob): every primitive and operator.
- [Examples](Examples): how the four organs were built.
- [FAQ and troubleshooting](FAQ-and-troubleshooting): Chrome not found, slow builds, failing checks.
