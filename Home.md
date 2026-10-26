# specimen

*English · [Español](Home-es)*

**specimen** is a Claude Code skill that draws anatomy as interactive isometric SVG teaching models. An organ is built from smooth signed distance fields (lobes, chambers, vessels, grooves), ray-marched at build time into four-tone shaded SVG, painted in sober tissue colours, and mounted on a turned plinth and rod the way a classroom model is mounted. A figure can turn through a few pre-built views, open along a real anatomical plane, or show the organ through a translucent membrane. Every view is checked by a geometry audit and a line-end check before it ships.

specimen is a fork of [Anatomy](https://github.com/wheresryan22/anatomy) by Ryan ([@wheresryan22](https://github.com/wheresryan22)), MIT. Anatomy draws technical ideas as crafted isometric machines; specimen keeps its camera, renderer, card, audit and machine parts, and adds an organic layer for the body. See [Credits and license](Credits-and-license).

- **Repository:** https://github.com/julianolarteramos/specimen
- **Live demo:** https://julianolarteramos.github.io/specimen/
- **License:** MIT (© 2026 Ryan, © 2026 Julián Olarte)

<p align="center"><a href="https://julianolarteramos.github.io/specimen/heart.html"><img src="https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-card.webp" width="440" alt="A framed card, Fig 1, Heart: a classroom heart model on a turned plinth, with the aortic arch and its three branches, the pulmonary trunk, the venae cavae and red coronary arteries. Under the model are view dots and the readout 72 bpm, diastole."></a></p>

## Quick install

With the [`skills`](https://github.com/vercel-labs/skills) CLI, in the project where you want it:

```sh
npx skills add julianolarteramos/specimen
```

Add `-g` to install it for your user instead of the project, and `-a claude-code` to skip the question about which agents to set up. Or clone it by hand so that `SKILL.md` ends up at `<skills folder>/specimen/SKILL.md`:

```sh
git clone https://github.com/julianolarteramos/specimen.git .claude/skills/specimen     # this project
git clone https://github.com/julianolarteramos/specimen.git ~/.claude/skills/specimen   # every project
```

Then, in Claude Code:

```text
/specimen a classroom heart model for a physiology class: it beats at 72 bpm, turns, and opens along the four-chamber plane. One HTML page, light theme.
```

Requirements: Node.js 20.10 or later (no `npm install`), and Chrome or Chromium for the checks. Details in [Getting started](Getting-started).

## Gallery

All images are the light pages of the shipped examples, captured with the skill's own scripts. Click through to the live page.

| | |
|---|---|
| [![Heart, exterior](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart.webp)](https://julianolarteramos.github.io/specimen/heart.html) | [![Heart, four-chamber cut](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-cut.webp)](https://julianolarteramos.github.io/specimen/heart.html) |
| **Heart, exterior.** Chambers, auricles, great vessels with cut ends and coronary arteries in one field. | **Heart, four-chamber cut.** A plane through every chamber; the cut face has its own tissue and an endocardial rim. |
| [![Heart, pericardium](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-pericardium.webp)](https://julianolarteramos.github.io/specimen/heart.html) | [![Kidney, coronal section](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp)](https://julianolarteramos.github.io/specimen/kidney.html) |
| **Heart, pericardium.** The organ field grown by 3.5 units and drawn last as a veil. | **Kidney, coronal section.** Cortex, pyramids, calyces and pelvis in sinus fat; the adrenal cut to show cortex and medulla. |
| [![Brain, left hemisphere](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/brain.webp)](https://julianolarteramos.github.io/specimen/brain.html) | [![Liver](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/liver.webp)](https://julianolarteramos.github.io/specimen/liver.html) |
| **Brain, left hemisphere.** Gyri carved by a band-limited field, the lateral fissure and central sulcus, cerebellar folia. | **Liver.** Lobes, falciform ligament, gallbladder, porta vessels and the inferior vena cava. |
| [![Endocrine system](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/endocrine.webp)](https://julianolarteramos.github.io/specimen/endocrine.html) | |
| **Endocrine system.** The glands, vessels and nerves of a half torso cut on the coronal plane, playing the stress response on a loop: adrenaline fast, cortisol slow, and the cortisol brake. In English and [Spanish](https://julianolarteramos.github.io/specimen/endocrine-es.html); see [the example](Example-Endocrine). | |

## What is in the box

| Part | What it is | Page |
|---|---|---|
| `kit/blob.mjs` | Distance-field primitives and operators, build-time ray marching, tissue layers, sections, veils, splitting | [Kit reference: blob](Kit-reference-blob) |
| `kit/audit.mjs` | The geometry audit, with a `field` shape kind and an organic mode | [Kit reference: audit in organic mode](Kit-reference-audit-organic-mode) |
| `B.split` | Cuts a field into depth-sortable pieces | [Field splitter](Field-splitter) |
| Sections and veils | Cut planes with cut-face tissue, cores, membranes | [Sections and veils](Sections-and-veils) |
| Tissue tokens, motion | `--tissue-*` ramps, accents, light and dark, heartbeat, crossfade | [Tissue palette and craft](Tissue-palette-and-craft) |
| `examples/` | Heart, kidney, brain, liver, plus Anatomy's machines | [Examples](Examples) |
| `scripts/` | Headless Chrome captures, line-end check, test suite | [Verification](Verification) |

## Wiki map

**Start here**
- [Getting started](Getting-started): requirements, install, a first specimen step by step, building the examples.
- [Why specimen exists](Why-specimen-exists): what pushes Anatomy towards machines, and why this became a fork.
- [Doctrine](Doctrine): the specimen as a teaching model; what changed from Anatomy; when to use Anatomy instead.

**Reference**
- [Kit reference: blob](Kit-reference-blob)
- [Kit reference: audit in organic mode](Kit-reference-audit-organic-mode)
- [Field splitter](Field-splitter)
- [Sections and veils](Sections-and-veils)
- [Assemblies](Assemblies): parts that hide, pull apart, peel and cut.
- [Tissue palette and craft](Tissue-palette-and-craft)

**Examples**
- [Examples overview](Examples): [Heart](Example-Heart), [Kidney](Example-Kidney), [Brain](Example-Brain), [Liver](Example-Liver), [Endocrine system](Example-Endocrine), [Central nervous system](Example-Nervous-System).
- [Case study: endocrine system talk](Case-study-endocrine-system-talk): a 48-step class presentation drawn with specimen.

**Quality and operations**
- [Verification](Verification): audit, line ends, captures, tests, CI.
- [Performance and page weight](Performance-and-page-weight)
- [Known limits](Known-limits) · [Roadmap](Roadmap)
- [FAQ and troubleshooting](FAQ-and-troubleshooting)

**Project**
- [Contributing](Contributing)
- [Credits and license](Credits-and-license)

## What it is not

- **Not an atlas.** Surfaces and colours are simplified on purpose; the figures are not a medical reference. See [Known limits](Known-limits).
- **Not free 3D.** Rotation steps between views built ahead of time, with a crossfade.
- **Not a chart library.** Numbers appear as a live readout driven by a small model.
