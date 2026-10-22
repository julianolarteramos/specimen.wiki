# Example: Kidney

`examples/kidney/build.mjs` · Fig 2 · [live page](https://julianolarteramos.github.io/specimen/kidney.html) · back to [Examples](Examples)

A classroom model of a left kidney with its adrenal gland, shown whole and opened on its coronal plane: cortex, medullary pyramids, calyces and renal pelvis in the sinus fat, the renal artery, renal vein and ureter at the hilum, and the adrenal cut to show cortex and medulla. It is the shortest complete organ in the repository (96 lines) and the best one to read first.

![A left kidney model opened on its coronal plane](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp)

## Views

| Key | Name | Azimuth | Field | Size (light) |
|---|---|---|---|---|
| `front` | Front | 20° | `KIDNEY_FIELD` | 47 KB |
| `side` | Turned (50°) | 70° | `KIDNEY_FIELD` | 53 KB |
| `cut` | Coronal section (square dot) | 20° | `KIDNEY_CUT` | 66 KB |

Card 520 × 600, elevation 24°. Page 219 KB (60 KB gzipped). Only the section has an image in the repository; open the [live page](https://julianolarteramos.github.io/specimen/kidney.html) for the exterior views.

## How it was built

### Frame and body

The shared `frame(45)` turns the anatomical frame; the kidney's own long axis is tilted (`AXIS = unit([-0.22, 0.05, 1])`), and `at(t, l, a)` places points along it.

```js
const POLE_UP = B.ellipsoid(W(at(24, 2)), [30, 25, 15], { axes: AXES, ...cortex });
const POLE_DOWN = B.ellipsoid(W(at(-22, 3)), [30, 24, 14.5], { axes: AXES, ...cortex });
const WAIST = B.ellipsoid(W(at(0, 4)), [26, 27, 15.5], { axes: AXES, ...cortex });
const HILUM = B.ellipsoid(W(at(0, -27, 2)), [17, 13, 12], { axes: AXES });
const KIDNEY = B.carve(B.blend(14, POLE_UP, POLE_DOWN, WAIST), HILUM, 7);
```

Three ellipsoids blended with `k = 14` give the bean; a hilum ellipsoid carved with `k = 7` gives the notch facing the midline.

### Hilum vessels and the adrenal

```js
const HILUM_C = at(0, -16, 1);
const ARTERY = cutVessel([...].map(W), 3.4, 3.2, "oxy");
const VEIN = cutVessel([...].map(W), 4.6, 4.4, "deoxy");
const URETER = cutVessel([...].map(W), 3.4, 2.2, "pelvis", { lumen: 0.5 });
const ADRENAL = B.blend(4, B.ellipsoid(..., [17, 9, 4.5], { ..., mat: "gland" }), B.ellipsoid(..., [12, 7, 4], { ..., mat: "gland" }));
const ORGAN = B.blend(2.5, B.blend(3, KIDNEY, ARTERY, VEIN, URETER), ADRENAL);
```

The vein lies in front, the artery above it and the ureter leaves downward (as the caption says). The adrenal is two flattened ellipsoids capping the upper pole.

Graded joins: cortex into each vessel and the ureter over 6 units in 3 steps, and cortex into gland with a short 2-step, 3-unit grade:

```js
const MIX = { pairs: [["cortex", "oxy"], ["cortex", "deoxy"], ["cortex", "pelvis"], ["cortex", "gland", { steps: 2, width: 3, bias: 0 }]], width: 6, steps: 3, bias: 2 };
```

### The section: everything on the cut face comes from cores

```js
const PYRAMIDS = [-36, -22, -8, 8, 22, 36].map((t, i) => B.capsule(W(base), W(tip), 7.5 - Math.abs(i - 2.5) * 0.4, 2.2));
const CALYCES = B.blend(3, B.ellipsoid(W(at(0, -9)), [26, 6, 9], { axes: AXES }), ...cupsToPyramidTips, B.capsule(W(at(0, -10)), W(HILUM_C), 6, 4));
const SINUS = B.ellipsoid(W(at(0, -6)), [32, 11, 11], { axes: AXES });
const MEDULLA_AD = B.ellipsoid(..., [12, 3.2, 1.6], ...);
const cores = [
  { ...CALYCES, mat: "pelvis" },
  { ...B.union(...PYRAMIDS), mat: "medulla" },
  { ...SINUS, mat: "fat" },
  { ...MEDULLA_AD, mat: "medulla-ad" },
  { ...B.grow(ADRENAL, 0.3), mat: "gland" },
];
const SECTION = B.carve(ORGAN, B.halfspace(W([0, 1, 0]), G.mul3(dir([0, 1, 0]), -1)), 0.3, { mat: "cut" });
export const KIDNEY_CUT = B.field(SECTION, { name: "kidney", mix: MIX, cores });
```

The section is one plane; the pyramids, calyces, pelvis, sinus fat and the adrenal's two layers never change the shape. They only colour the cut face, in the order listed (calyces win over pyramids, which win over the fat). The cut face itself (`cut`) reads as cortex.

### Paint and tissues

```js
paint: { base: "cortex", banded: ["cut", "medulla", "pelvis", "fat", "medulla-ad", "gland"], quiet: ["pelvis", "fat"] }
```

Nine tissues, each with a light and dark ramp in `palettes`, written by `tissueCss`. All cut-face tissues are banded so the white tone veils do not wash them out.

### The mount

Plinth radius 36, height 9; a post of radius 2.8 under the lower pole (`W(at(-46, 4, -6))`), 5 units into the kidney.

## Decisions

- **A left kidney with its adrenal**, because the adrenal's cortex and medulla in section are what a lesson on the stress response needs (`SKILL.md`, the idea table).
- **The coronal plane**, the standard teaching section, which opens cortex, pyramids, calyces and pelvis at once.
- **Cores, not separate solids**, for every region of the cut: one field, one item, one painter's place.

## Limits

- Six pyramids drawn as round cones; renal columns are only the cortex left between them.
- No interlobar or arcuate vessels inside the section; the renal artery and vein are cut short at the hilum.
- The adrenal is two ellipsoids; its real shape is thinner and more irregular.
- The renal capsule and perirenal fat are not modelled.

See also [Known limits](Known-limits).
