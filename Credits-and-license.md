# Credits and license

## Anatomy, by Ryan

specimen is a fork of **[Anatomy](https://github.com/wheresryan22/anatomy)** by Ryan ([@wheresryan22](https://github.com/wheresryan22)), released under the MIT license. Anatomy is a skill that explains technical ideas as crafted isometric machines, and everything specimen does stands on it: the camera, the renderer, the card, the audit and its painter's-order solver, the Chrome checks, and most of the craft. The fork keeps Anatomy's full commit history, including the contributions merged into Anatomy before the fork; `CHANGELOG.md` keeps Anatomy's entries for 1.1.0 and earlier as its history.

If your subject is a machine, use Anatomy ([Doctrine](Doctrine#when-to-use-anatomy-instead)).

## License

specimen is MIT, with both copyright notices kept. The `LICENSE` file:

```text
MIT License

Copyright (c) 2026 Ryan
Copyright (c) 2026 Julián Olarte (specimen fork: organic primitives)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

When you copy the kit into a project (`kit/` into `components/iso/`, say), keep this notice with it, as the license asks for copies and substantial portions. Built pages also contain kit code, inlined by `kitScript()`.

## What was kept, removed and added

### Kept from Anatomy

- The isometric camera and SVG renderer (`kit/iso-kit.mjs`, `kit/iso-kit.ts`), the card and page builders and their CSS (`kit/iso.css`).
- Round parts, pipes and cables (`kit/lathe.mjs`, `kit/tube.mjs`).
- The geometry audit and its painter's-order solver (`kit/audit.mjs`), with every machine check.
- The WebGL layer (`kit/gl.mjs`) and the React components (`kit/react/`).
- The headless Chrome checks (`scripts/capture.mjs`, `scripts/drive.mjs`, `scripts/lines.mjs`) and their tests.
- Printable sheets (`scripts/print.mjs`, `scripts/print-sheet.mjs`, `references/print.md`).
- The machine examples: `dial-indicator`, `desk-computer`, `arcade-cabinet`, `push-button`, `raptor-engine`, `ripple-tank`, `test-rig`, `spot-plate`.
- Most of the craft rules, now part II of `references/craft.md`; `references/motion.md`, `references/webgl.md`, `references/react.md`, `references/verify.md`, `references/walkthrough.md`.
- The full commit history.

### Removed

| What | Files | Why |
|---|---|---|
| The 3D `turn` mode (beta, convex parts only) | `kit/turn.mjs`, `turn-build.mjs`, `turn-audit.mjs`, `turn-fixed.mjs`, `canvas-painter.mjs`, `gl-shared.mjs`; `GLSL_TURN` and `glslPose` in `kit/gl.mjs`; `turnScript` and `fixedScript` in `scripts/inline-kit.mjs`; the `turn` and `orbit` actions of `drive.mjs`; `scripts/turn-check.mjs`, `turn-fidelity.mjs`, `turn-bench.mjs` and their tests; `examples/turning-dial/`; `references/3d.md` | Rotation in specimen is a set of pre-generated azimuth views with a crossfade, each view audited (commit `2462fae`) |
| The Anatomy community gallery publisher | `scripts/publish.mjs`, `references/publish.md`, `scripts/session.mjs`, `scripts/fingerprint.mjs` and their tests | specimen has no gallery; share a figure by sharing its build script and page (commit `95b13f9`) |

### Added in specimen

- **Organic fields**, `kit/blob.mjs`: balls, ellipsoids, round cones and vessels; smooth union, union, carve, clip, half-spaces, intersection, grow, custom fields; `place`; `split`; build-time ray marching with coarse-to-fine grids and per-ray subtree culling; four-tone shading in layers or overlay veils; tissue layers with graded mixes; cut-face tissues and cores; veils; compact SVG output ([Kit reference: blob](Kit-reference-blob)).
- **The audit's organic mode**: the `field` shape kind, sunk tube ends along a field's normal, and three new failing lines: fields without bounds, Lipschitz violations, veils with an unreadable opacity ([Kit reference: audit in organic mode](Kit-reference-audit-organic-mode)).
- **The field splitter** ([Field splitter](Field-splitter)), **sections** and **veils** ([Sections and veils](Sections-and-veils)).
- **The shared organ builder** (`examples/shared/`) and four organs: heart, kidney, brain, liver ([Examples](Examples)).
- **The specimen doctrine**: `SKILL.md` and `references/craft.md` part I rewritten ([Doctrine](Doctrine)); `references/kit.md` section 15.
- **The demo site** (`docs/`, GitHub Pages), a Spanish README, project files (issue forms, security policy, code of conduct) pointing to this repository.
- **Tests**: `scripts/blob.test.mjs`, `scripts/audit-field.test.mjs`, `scripts/audit-split.test.mjs`.

`CHANGELOG.md`, under `[Unreleased]`, lists every change marked "Specimen fork".

## Other credits

- The Okabe–Ito colour-blind-safe palette used in the [endocrine talk](Case-study-endocrine-system-talk) is by Masataka Okabe and Kei Ito.
- The `skills` CLI used for installation is [vercel-labs/skills](https://github.com/vercel-labs/skills).
