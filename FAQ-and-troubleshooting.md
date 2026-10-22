# FAQ and troubleshooting

## Install and loading

**`/specimen` does not appear.** The skill must be at `<skills folder>/specimen/SKILL.md`: `.claude/skills/specimen/SKILL.md` in the project, or `~/.claude/skills/specimen/SKILL.md` for your user. Claude Code picks up new skills in a running session; if the `skills` folder did not exist when the session started, run `/reload-skills`.

**Do I need to install anything with npm?** No. The kit, the builds and the checks use only Node's built-in modules (Node 20.10 or later). Only the React tests in the test suite need `react`, `react-dom`, `typescript` and `esbuild`, installed into a temporary folder ([Verification](Verification#the-test-suite)).

**Can I have Anatomy and specimen installed together?** Yes: they are separate skills (`/anatomy`, `/specimen`) with separate folders. Each figure imports the kit from one of them by path; do not mix kits in one build.

**Which agent hosts work?** It is written for and tested with Claude Code. Antigravity, OpenCode, Codex and MiniMax Code can load it from their skills folders ([Getting started](Getting-started#other-agents)).

## Chrome not found

```text
No Chrome found. Set CHROME_PATH to a Chrome or Chromium binary.
```

`capture.mjs`, `drive.mjs` and `lines.mjs` look for Chrome in this order: `CHROME_PATH`, the usual install paths (on Linux `/usr/bin/google-chrome`, `google-chrome-stable`, `chromium`, `chromium-browser`; the standard locations on macOS and Windows), then Playwright's caches (`~/Library/Caches/ms-playwright`, `~/.cache/ms-playwright`, `AppData/Local/ms-playwright`), newest first.

```sh
export CHROME_PATH=/path/to/chrome
node scripts/capture.mjs page.html --out shots/page.png
```

**Playwright does not support my Linux distribution.** If `npx playwright install chromium` refuses to run, you do not need it. Point `CHROME_PATH` at any Chrome or Chromium you already have, for example an older Playwright download (`~/.cache/ms-playwright/chromium-<n>/chrome-linux64/chrome`, which the scripts also find without `CHROME_PATH`), or a distribution package.

**WSL.** Headless Chrome inside WSL works like Linux. To look at a page in the Windows browser, open it through the `\\wsl.localhost\<distro>\...` path or a `file://wsl.localhost/<distro>/...` URL.

## Sandboxes

- **Linux and containers:** the scripts pass `--no-sandbox` to Chrome on Linux automatically.
- **Windows, elevated terminal:** they pass `--do-not-de-elevate`; without it Chrome relaunches itself without elevation and the check stops with `Chrome exited before startup: 0`.
- **Codex:** its sandbox may block starting Chrome. Allow those commands, or run the checks yourself in a terminal.
- **Chrome left a request unanswered:** `capture.mjs` and `drive.mjs` give up with an error after 60 s instead of hanging, and both wait for the page to load before touching it (`drive.mjs` up to 10 s).

## Slow builds

**The heart takes minutes.** Expected: every view is ray-marched at build time, and the heart has six. While iterating:

```sh
node examples/heart/build.mjs --quick              # cell 0.7, coarse 3: much faster, coarser
node examples/heart/build.mjs --view=cut --quick   # one view, written to heart-view.html
```

For your own figure, copy the same flags, or temporarily raise `cell` and `coarse` in `paint`. Always do the final build at `cell: 0.4, coarse: 2`.

**Views run in parallel.** Each view is its own Node process, so a machine with more cores builds a multi-view page faster. A field with thousands of primitives is slow in every view: keep lists short, keep vessels as `B.vessel` chains (balanced trees), and avoid one huge `blend` of many small parts (`craft.md` I.3).

**`paint` throws "the field has no bounds".** The field has no solid primitives (only half-spaces) or a `custom` node without `bounds`. Pass `bounds` to `B.custom`.

## Line-end failures

A failing check prints a non-zero count in the form `line ends: N of M ends on K lines float` and exits 1. Run with `--out shots/lines.png` and open the image: each floating end is ringed.

| Ringed end on | Usual cause | Fix |
|---|---|---|
| An inner contour of a field | A contour that ends near, but not on, the outline or another line (beyond three cells) | Usually a depth jump just over `jump`: raise `jump` (3.5 for vessels lying on an organ, 5 for the brain), or let it fade: the painter fades unattached ends over `fade` px |
| A contour that used to attach | Contour simplified past its hook | Fixed in `03a5c77` (distance to segment, not to the line); rebuild with the current kit |
| A groove or sulcus | The groove cutter ends in the middle of the surface with a hard edge | Taper it to nothing at both ends (`groove` already does) |
| A seam on the mount | A kit seam that stops on a face | Anatomy's rules: wrap corners, end on seams, `fadeLineSvg`, or mark a deliberate stop `free` |
| Only in one view | The check sees the visible view only | Drive to each view and check it ([Verification](Verification#line-ends)) |

## The audit fails

The report names each problem. For organ figures:

| Report line | Usual cause in a specimen | Fix |
|---|---|---|
| `terminals: N ends not on a mount` | A kit tube (nerve, cable, pipe on the mount) ends near a field but grazes it, stops short, or sinks too deep; or the build was audited without `organic: true` | Audit with `{ organic: true }`; enter along the surface normal (within 60°), sink at most rim + 1 unit; or draw the vessel as part of the field |
| `support: … sunk pairs` | Two solids sunk more than 0.5 into each other: the post into the organ, two organs, two vessel pieces | Declare it: `blend: ["organ"]` on one of them (names may be globs like `aorta*`) |
| `support: … unsupported solids` | An organ that touches nothing grounded | Hold it on the post, or on a vessel that exists anatomically (v2 held the pancreas by the splenic artery) |
| `depth order: N problems`, with `cycle` | A field in front of one part and behind another | Split it ([Field splitter](Field-splitter)), with the nearer piece's cut face facing away |
| `stand-in shapes` | The recorded shape is smaller than the drawing (a placeholder field, a thin nerve sampled too coarsely) | Record the true field you painted: `A.field(F)` with the same `F` |
| `lipschitz: N fields steeper than declared` | A `custom` field steeper than its `L` | Declare the real `L`, or rewrite the function as a distance bound |
| `fields without bounds` | A `custom` node without `bounds`, or a field of cutters only | Pass `bounds` |
| `veils: N veils too opaque or too faint` | A veil item without `veil: { opacity }`, or outside 0.08–0.55 | Declare `veil: { opacity: 0.32 }` (and keep the CSS in step) |
| `clearance` | A kit tube through or too close to a field or a mount part | Re-route; or, if it is meant to fuse, declare a `blend` |
| `crowding` | A route's bend or end lands on another line on screen | Approach across the other line; move the bend |

Nothing is "tuned by eye": a pair that cannot be ordered is fixed in the geometry (a cut, a split, a contact), never with a key bias ([Contributing](Contributing#house-rules)).

## CI fails on "Committed pages are unchanged"

The rebuilt page differs from the committed one.

- **You changed the kit.** Kit changes must be opt-in: the default must reproduce every existing page byte for byte. Either make the change an option, or commit the rebuilt pages and say why.
- **You rebuilt on another OS.** The committed pages are built on Linux; CI runs on `ubuntu-latest` for that reason (macOS rebuilt the Raptor pages one line differently). Rebuild on Linux.
- **You forgot the demo copies.** `cp examples/<organ>/<organ>-light.html docs/<organ>.html` for each organ you rebuilt; CI compares them.
- **Your build is not deterministic.** Use a seeded random generator (the brain's `seed = 11`, `16807` multiplier), never `Math.random()`.

## Figures

**Can I get the figure in Spanish (or another language)?** Yes. The strings (title, hint, readout, legend, caption, ARIA labels) live in the build script. Ask for them in your language when you request the figure.

**Can I get a single SVG instead of a page?** Yes: `figureSvg({ standalone: "dark" | "light" })` embeds the kit's styles (`ISO_CSS`) in a lone `.svg`. A specimen also needs `B.FIELD_CSS` and its tissue tokens, which `standalone` does not add, so put them in the SVG's `<style>` too. Ask for "a standalone SVG". A multi-view card needs the page.

**React?** The kit has server-safe React components and client hooks (`kit/react/`); `references/react.md` explains the split. There is no organ example in React yet.

**Print?** `scripts/print.mjs` prints any built page to A4 or Letter PDFs from a `sheet.mjs` spec; see `references/print.md`. The shipped sheets are for machine examples.

**Is it anatomically accurate?** It is a teaching model at true proportions and positions, with simplified surfaces and colours, and it says what it simplifies. It is not a medical reference ([Known limits](Known-limits)).
