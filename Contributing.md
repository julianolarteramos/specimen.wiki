# Contributing

Issues and pull requests are welcome. The full guide is [`CONTRIBUTING.md`](https://github.com/julianolarteramos/specimen/blob/main/CONTRIBUTING.md) in the repository; this page summarises it. specimen is judged by how its figures look at 4×, so most of the work is checking before anyone else does. By taking part you agree to follow the [Code of Conduct](https://github.com/julianolarteramos/specimen/blob/main/CODE_OF_CONDUCT.md); report security problems as described in [`SECURITY.md`](https://github.com/julianolarteramos/specimen/blob/main/SECURITY.md).

- [Report a bug](https://github.com/julianolarteramos/specimen/issues/new?template=bug_report.yml)
- [Request a figure](https://github.com/julianolarteramos/specimen/issues/new?template=figure_request.yml)

## Setup

Node.js 20.10 or later (nothing to install) and Chrome or Chromium for the browser checks (`CHROME_PATH` if it is not found).

```sh
git clone https://github.com/julianolarteramos/specimen.git
cd specimen
ln -s "$PWD" ~/.claude/skills/specimen     # use your working copy as the skill (move any installed copy away first)
```

The other agents' folders: `~/.gemini/antigravity/skills/`, `~/.config/opencode/skills/`, `~/.agents/skills/` (Codex), `~/.minimax/skills/`.

## Build everything

```sh
for ex in dial-indicator desk-computer arcade-cabinet ripple-tank raptor-engine push-button heart; do
  node examples/$ex/build.mjs
  node examples/$ex/build.mjs --light
done
for organ in kidney brain liver; do
  node examples/$organ/build.mjs
  node examples/$organ/build.mjs --light
done
```

The built pages are committed. After a build, `git status --short` must show nothing unless you meant to change a figure: CI runs exactly these builds and then `git diff --exit-code`.

After rebuilding a light organ page, refresh its copy on the demo site (`docs/`, served by GitHub Pages from `main`, folder `/docs`); CI fails when a copy differs:

```sh
for organ in heart kidney brain liver; do cp examples/$organ/$organ-light.html docs/$organ.html; done
```

## Checks

Run the ones that match what you touched, and open every PNG they write. Screenshots go in `shots/`, which is ignored.

| Touched | Run |
|---|---|
| An organ, a field, `kit/blob.mjs` | `node examples/<organ>/build.mjs --audit` (must end `audit passed`) and `lines.mjs` on every view, both themes |
| Pipes, cables, round parts | `--audit` on the affected machine example |
| Anything visual | `capture.mjs` at 1920, 1280 and 390 px, 4× `--zoom` close-ups of every joint, both themes |
| Motion, crossfades, shaders | `drive.mjs` contact sheets, slowed down |
| `scripts/drive.mjs` | `node --test scripts/drive.test.mjs` |
| Anything | `node --test scripts/*.test.mjs` (React tests need `react`, `react-dom`, `typescript`, `esbuild` via `NODE_PATH`, see [Verification](Verification#the-test-suite)) |

## House rules

From `CONTRIBUTING.md`. A pull request that breaks one will be asked to change.

- **No comments in code.** Not a header, not a note beside a tricky line, not a JSDoc. Put the explanation in names and structure. Tool directives such as `"use client"` stay.
- **Kit changes are opt-in.** A change to `kit/` or `scripts/inline-kit.mjs` adds an option or a function whose default is the old behaviour. Every existing example must rebuild byte-identical; CI checks it. If a change is meant to alter a figure, say so and commit the rebuilt pages with it.
- **Both themes work, and light ships.** Every colour is a token with a light value and a dark override.
- **No overlaps.** Nothing passes through anything; every crossing is drawn in true depth order, proved by the audit, never tuned by eye. Record the true shape of what you draw: a stand-in that quiets the audit is a bug.
- **Lines resolve and textures fade.** Curved surfaces shade smoothly, with no tone staircase.
- **Shaders never pop.**
- **Every number is true.** The readout, the motion and the caption come from one model with the real numbers. Docs follow the same rule.
- **Read every PNG.** Look at 4× close-ups of every joint in both themes before asking for a review.

## Changing the skill's text

`SKILL.md` and `references/` are instructions the agent follows: keep them short, exact and in the same plain voice. When you change a kit API, update `references/kit.md` in the same pull request. When you add an example, give it a folder under `examples/` with a `build.mjs` that writes `<name>.html` and, with `--light`, `<name>-light.html`; add it to `SKILL.md`, the README table and the build list in `.github/workflows/ci.yml`.

## Pull requests

1. Open an issue first for anything larger than a fix.
2. Fork and branch from `main`.
3. One change per pull request.
4. Rebuild every example; `git status --short` shows only what you meant to change.
5. Run the checks that apply; attach screenshots in both themes for any visual change.
6. Add a line under `Unreleased` in `CHANGELOG.md`.
7. Fill in the pull request template.

CI must pass before a merge.

## Upstream

Fixes to the machine kit, the audit's machine checks, the Chrome scripts or the React components may also matter to [Anatomy](https://github.com/wheresryan22/anatomy). If you find a bug there, consider reporting it upstream too.
