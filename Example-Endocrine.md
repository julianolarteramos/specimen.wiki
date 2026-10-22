# Example: Endocrine system

`examples/endocrine/build.mjs` · Fig 5 · live pages: [English](https://julianolarteramos.github.io/specimen/endocrine.html) · [Español](https://julianolarteramos.github.io/specimen/endocrine-es.html) · back to [Examples](Examples)

A classroom model of the endocrine system, set in the back half of a torso that is cut on the coronal plane and stands on a plinth. It is the figure from the [endocrine system class presentation](Case-study-endocrine-system-talk), without the presenter layer: no steps, panel, glossary or references. A pure model plays the stress response on a loop: first the fast sympathetic path to the adrenal medulla and adrenaline, then the slow path CRH → ACTH → cortisol, and last the cortisol brake on the hypothalamus and pituitary.

![The endocrine system model, light theme](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/endocrine.webp)

The 48-step presentation that uses the same figure, in Spanish: https://julianolarteramos.github.io/sistema-endocrino/v3/

## What it shows

- **Brain:** the medial face of the left hemisphere, with gyri on the lateral face, the corpus callosum in low relief, the hypothalamus, the pituitary (anterior and posterior) on its stalk with the portal vessels, and the pineal gland.
- **Neck and chest:** the thyroid and four parathyroids on a ringed trachea, the thymus, and the heart. The heart reuses `HEART_PARTS` from the [heart example](Example-Heart).
- **Abdomen:** the pancreas inside the duodenal loop, both kidneys, and the adrenal glands cut open to show cortex and medulla.
- **Pelvis:** the gonads.
- **Vessels and nerves:** the aorta and vena cava, the sympathetic chains with their ganglia, the vagus nerve, and an afferent path from the ear to the brainstem.
  - Vessels and nerves are fields cut into depth-sortable pieces along their route (see [Field splitter](Field-splitter)).
  - Hormone flows are drawn on the pieces.

## Views

Five views at 32°, 47°, 62°, 77° and 92° (±30° in steps of 15°). The default is 62°. Turn with ← →, Home, drag, or the dots; views crossfade.

| | |
|---|---|
| Page | about 990 KB per language and theme (about 250 KB gzipped) |
| Per view | 172–183 KB |
| Pieces | about 64 drawn parts per view |

## The model

`examples/endocrine/model.mjs` is pure and has no DOM. Each signal follows first-order kinetics toward a goal:

```js
export const TAU = { nerve: 0.4, adrenalineUp: 1.5, adrenalineDown: 90, crh: 20, acth: 150, cortisol: 600 };
export const BRAKE = { crh: 0.9, acth: 0.7 };

export function step(s, t, dt) {
  const signal = threat(t);
  return {
    nerve: toward(s.nerve, signal, dt, TAU.nerve),
    adrenaline: toward(s.adrenaline, s.nerve, dt, s.nerve > s.adrenaline ? TAU.adrenalineUp : TAU.adrenalineDown),
    crh: toward(s.crh, Math.max(0, (BASAL + signal) * (1 - BRAKE.crh * s.cortisol)), dt, TAU.crh),
    acth: toward(s.acth, Math.max(0, s.crh * (1 - BRAKE.acth * s.cortisol)), dt, TAU.acth),
    cortisol: toward(s.cortisol, s.acth, dt, TAU.cortisol),
  };
}
```

- The build integrates the model into a table of about 260 samples on a log time axis, up to 3 hours.
- A 30-second loop maps the clock onto model time with `modelTime(r)`: the first 7 s of the loop show the first 10 s of the response, 21 s reach 45 min, and 30 s reach 3 h.
- The readout shows the model time and the step under way, for example `t 15 min · cortisol brakes CRH and ACTH`.
- Five bars under the stand show the sympathetic, adrenaline, CRH, ACTH and cortisol levels.
- The heart rate follows adrenaline, from `REST_BPM` 66 to `PEAK_BPM` 118.
- The glands that act at each moment are lit, and blue rings around the hypothalamus and pituitary show the cortisol brake.
- With reduced motion, the figure stays still at 14 s into the loop (about 2.7 min of model time), with both paths visible.

The model is didactic: its time constants are chosen so each phase reads on screen. They are not fitted to data.

## Two languages from one build

Each build writes both languages: `node examples/endocrine/build.mjs` writes `endocrine.html` and `endocrine-es.html`, and `--light` writes both light pages. The geometry is ray-marched once and shared. `text.mjs` holds the hint, readout, legend, footer, ARIA labels and view names in English and Spanish.

## Verification

- `audit passed` in all five views, in both themes. The SVG is the same in both languages.
- `lines.mjs` reports 0 loose line ends in every view of all four pages.
- The CI rebuilds both themes and checks the committed pages and the `docs/` copies with `cmp`.

## Limits

- The hypothalamus and pituitary are close to true scale, so they are only a few pixels across in the full view.
- The dark theme is muted: the tissues read as greys and browns and are harder to tell apart than in the light theme.
- The weight per view is above the heart's (about 110 KB). Most of it is the torso and stand (about 45 KB per view) and the vessel and nerve pieces (about 80 KB).
- With three views instead of five, the page would be about 620 KB.
- The medial face of the brain is a flat teaching face, without real medial gyri.
