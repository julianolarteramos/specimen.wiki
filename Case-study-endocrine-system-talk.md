# Case study: endocrine system talk

The project that produced specimen. A one-page interactive presentation for a 15-minute class, *Sistema endocrino y su relación con el SNC y el SNP* (the endocrine system and its relation to the central and peripheral nervous systems), for the course *Neurofisiología*, Psychology, U de Colombia, presented by Julián Olarte and Francy Bernal. It went through three versions; the third is drawn with specimen. Why the fork happened is on [Why specimen exists](Why-specimen-exists).

| | Figure | Built with | Live |
|---|---|---|---|
| v1 | "Neuroendocrine board": glands as instruments on a board, blood as pipes, nerves as cables, a thermostat for feedback | Anatomy, unchanged | https://julianolarteramos.github.io/sistema-endocrino/ |
| v2 | A stylised classroom model: half a plastic torso cut on the coronal plane, with zoom, pan and 7 pre-built views (32°–92°) | Anatomy, unchanged | https://julianolarteramos.github.io/sistema-endocrino/v2/ |
| v3 | The same half torso, with organs, vessels and nerves as specimen fields | specimen | https://julianolarteramos.github.io/sistema-endocrino/v3/ |

The presentation's source is not in the specimen repository; this page describes it from its build files.

## How the presentation works

All three versions share one presentation layer; only the figure changes.

### The script is the source

Every point of the speaker's script (`GUION.md`) becomes one step, with the section heading as title and the bullet, verbatim, as subtext. Quotations in the script get their own steps, styled as quotes (`cita: true`). The step list lives in `pasos.mjs`:

| Version | Steps |
|---|---|
| v1 | A cover and 46 content steps (47) |
| v2, v3 | A cover, 46 content steps and a references step (48) |

In v3 the cover is step 1 (`#paso-1`) and the references are step 48. `#paso-0`, or no hash, also opens the cover.

### Each step fixes the figure

The figure's state is a pure function of the step number, so going back restores the previous step exactly. Each step carries a `fig` object:

| Field | Meaning |
|---|---|
| `on` | Glands or pathways lit in this step (empty: calm overview) |
| `sel` | Also run the output flow of those glands |
| `ch` | Fixed levels of the flow channels (blood, nerve, afferent, neurosecretory, vagus, CRH, ACTH, cortisol, adrenaline) |
| `r` | A moment of the stress response, in seconds of playback of the stress model (`modelo.mjs`), which then drives flows, the gauge, the heart and the alarm |
| `desde` | When entering with Next from the previous step, the animation runs from `desde` to `r` |
| `solo` | Only these channels of the model are shown (the HPA axis without the nerve path) |
| `foco` (v3) | Frame only the named parts, for example one of the two adrenal glands |

```js
{ parte: P1, titulo: S12, texto: "Suprarrenales: corteza → cortisol, aldosterona; médula → adrenalina y noradrenalina.",
  fig: { on: ["corteza", "medula-sr"], sel: true, foco: ["corteza1", "medula-sr1"] } },
```

The camera zooms to the bounding box of the lit parts (or of the `foco` parts); a step with `r`, or with nothing lit, shows the whole model. The four stress-response steps play the model up to their phase and hold; the feedback step shows the cortisol brake as blue rings with "−" around the hypothalamus and pituitary.

### Presenter controls

- **Next:** →, ↓, PageDown, Space, Enter. **Back:** ←, ↑, PageUp, Backspace. **Home** and **End** go to the first and last step.
- **F** toggles fullscreen.
- The URL keeps the step as `#paso-N`, so a reload resumes in place.
- **Zoom** (v2, v3): the wheel, + − and 0 to reset, or a pinch. **Pan**: drag when zoomed in. **Turn**: [ and ], Shift+drag or right-button drag (one view per 60 px), or the slider.
- New controls never take the focus from the step keys: the slider has `tabindex="-1"` and blurs itself after use.

### Glossary, palette, references

- **Glossary.** Each step lists the abbreviations it uses (CRH, ACTH, HHA…) with their full Spanish names, from a fixed list in `live.js`, never generated.
- **Projector palette.** In the light theme (the one projected), a mid-grey background so the near-white model stands out, and Okabe–Ito colours, each paired with its own dash pattern so colour is never the only cue: yellow for what to look at in the step, vermilion adrenaline, bluish green CRH and ACTH, blue cortisol, purple CNS, amber sympathetic, sky blue vagus, grey afferent.
- **References.** The last step lists them in APA 7, read from `REFERENCIAS.md` at build time; the two course readings (Leira Permuy, 2011; Wong Carriera & Álvarez González, 2013) carry a "lectura del curso" tag. DOIs were checked in Crossref.

## v3, drawn with specimen

The figure is the same object as v2 (the posterior half of a plastic torso, cut on the coronal plane, on a stand), rebuilt with `kit/blob.mjs`. Its build imports the skill from a project install:

```js
import * as k from "../../.claude/skills/specimen/kit/iso-kit.mjs";
import * as G from "../../.claude/skills/specimen/kit/lathe.mjs";
import * as A from "../../.claude/skills/specimen/kit/audit.mjs";
import * as B from "../../.claude/skills/specimen/kit/blob.mjs";
import { HEART_PARTS, W as HEART_W } from "../../.claude/skills/specimen/examples/heart/geometry.mjs";
```

### Organs

| Organ | How it is built |
|---|---|
| Brain | The left hemisphere as one complex field with its medial face to the audience: a flat didactic medial cut carved with gyri (a band-limited field like the brain example's) and grooves, the corpus callosum, thalamus, cerebellum with folia, brainstem continuing into the spinal cord. The hypothalamus, the pituitary (anterior and posterior lobes on a stalk, with the hypophyseal portal vessels), the pineal and the amygdala are separate tissues of the same field |
| Thyroid and parathyroids | The thyroid around the trachea, the parathyroids behind it |
| Thymus | A lobulated hand-written field, carved where the great vessels pass |
| Heart | The heart example's chambers, auricles and coronary arteries (`HEART_PARTS`), placed with `B.place` at scale 0.235 and rotated 45°, with the aortic root |
| Kidneys and adrenals | The kidney example's lobes and hilum (the same ellipsoids, copied into the build), placed with `B.place` at scale 0.2, mirrored for each side, the right kidney lower; each adrenal clipped on the coronal plane to show cortex and medulla (the medulla as a core) |
| Pancreas | A lobulated field (radius varying along its length) with its head in the C of the duodenum and its tail towards the spleen, held by the splenic artery |
| Gonads | Two ellipsoids in the pelvis |
| Ear | The stimulus enters here: a small carved ellipsoid with sound waves drawn beside it |

The organs are much closer to scale than in v2, where the pituitary had to be enlarged to be seen. They are still a teaching model: the amygdala, for instance, is placed on the medial face so it can be shown.

### Vessels and nerves: fields cut along their route

The aorta, venae cavae, carotid, jugular, splenic, adrenal and pituitary portal vessels, the ureters, the sympathetic chain, the vagus and the afferent path are all `B.vessel` fields. Each is cut into short pieces along its route by half-spaces marked as seams, the mechanism behind [`B.split`](Field-splitter#the-same-mechanism-along-a-route), and each piece is recorded with `blend` naming its neighbours and the organs it enters. The pieces that enter an organ are carved by it. Each piece is a separate painter's item, so a vessel can pass in front of one organ and behind another, and v2's junction balls at every branch were no longer needed.

The afferent path runs from the ear to the brainstem, under and behind the hemisphere (not to the amygdala).

### Views, weight, checks

- **7 views** at azimuths 32°, 42°, 52°, 62° (default), 72°, 82° and 92°, built in parallel child processes, swapped with a crossfade.
- **Page:** about 2.9 MB (0.66 MB gzipped) for the published light page, with the six non-default views in `<template>` elements.
- **Audit:** every view is audited in organic mode (`SE_AZ=<azimuth> node build.mjs --audit` builds and audits one view).
- **Line ends:** 0 on the published page's default view (`node scripts/lines.mjs https://julianolarteramos.github.io/sistema-endocrino/v3/` prints `line ends: 0 of 813 ends on 456 lines float`).

## Lessons

- **Test at projector sizes:** 1920×1080, 1280×720 and 1024×768. In 16:9 a figure column tends to leave empty space in the middle of its pane.
- **Clip the figure to its pane.** In v2, the per-step camera zoom painted the figure over the corner labels and the credits footer. The fix was `overflow: hidden` and `contain: paint` on the figure column, labels and footer above it with `z-index`, and an automated walk through every step at three sizes that compares the SVG's box with the pane's.
- **Re-insert a cached view cleanly.** The default view has no `<template>`; its element is cached the first time you turn away from it. It kept the fade-out class `se-out` and came back invisible. v3 removes the class and the inline opacity when it puts the element back.
- **Give exact text.** Credits, abbreviation expansions and references were passed verbatim, so nothing was invented.
- **Look at every capture yourself.** The overflow bug above was found by reading a screenshot, not by a check.
- **Fullscreen cannot be tested headless.** Try it by hand on the room's computer.
- **Keep the step keys sacred.** Arrows, PageUp/PageDown, Space and Enter always move the steps; no new control (slider, zoom) may take their focus.

## What it showed about specimen

- `B.place` and the exported `HEART_PARTS` make the examples reusable inside a larger specimen, at another scale and orientation.
- A whole system (an Epic in the skill's terms) is possible with the kit as it is, but it is a long build: many fields per view, seven views, about 2.9 MB of page.
- Cutting vessels into seam pieces is the general answer to painter's order in a crowded specimen.

The figure alone, without the presenter layer and in English and Spanish, ships as the [endocrine system example](Example-Endocrine).
