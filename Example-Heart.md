# Example: Heart

`examples/heart/` · Fig 1 · [live page](https://julianolarteramos.github.io/specimen/heart.html) · back to [Examples](Examples)

The reference specimen. A classroom heart model on a turned plinth: one distance field with four chambers, draped auricles, the great vessels with cut ends and lumens, and four coronary arteries fused on the surface, in four tissues with graded joins. Four turned views, a four-chamber section and a view through the pericardium crossfade on one card, and a pure model drives a calm heartbeat and the bpm readout.

| Exterior | Four-chamber cut | Pericardium |
|---|---|---|
| ![Heart exterior](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart.webp) | ![Heart four-chamber cut](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-cut.webp) | ![Heart pericardium](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-pericardium.webp) |

## Files

| File | Lines | Role |
|---|---|---|
| `geometry.mjs` | 175 | The fields: `HEART`, `HEART_CUT`, `PERICARDIUM`, plus `W`, `PLINTH`, `POST`, `POST_TOP`, `HEART_PARTS` |
| `model.mjs` | 22 | The heartbeat: `REST_BPM`, `LIMITS`, `SQUEEZE`, `cycleOf`, `systoleOf`, `beatAt` |
| `build.mjs` | 137 | Views in parallel child processes, audit, the card and the page |
| `live.js` | 76 | Views, keys, drag, tour, beat and readout in the page |
| `heart.css` | | Tissue tokens in both themes, tone and veil overrides, view-dot styles |

## Views

| Key | Azimuth | Field | Size (light) |
|---|---|---|---|
| `15` (default) | 15° | `HEART` | 78 KB |
| `45` | 45° | `HEART` | 79 KB |
| `75` | 75° | `HEART` | 65 KB |
| `105` | 105° | `HEART` | 66 KB |
| `cut` | 15° | `HEART_CUT` | 126 KB |
| `veil` | 15° | `HEART` + `PERICARDIUM` as a veil | 86 KB |

All views use elevation 24° on a 560 × 620 card. The page weighs 556 KB (175 KB gzipped). Each view is audited in organic mode (`node examples/heart/build.mjs --audit`).

## How it was built

### The frame

The heart is modelled in a local anatomical frame `[l, a, s]` (left, anterior, superior), turned 45° and lifted 92 units above the plinth by `W`:

```js
export const AZ0 = 45;
const LW = [Math.sin(AZ0 * rad), -Math.cos(AZ0 * rad), 0];
const AW = [Math.cos(AZ0 * rad), Math.sin(AZ0 * rad), 0];
export const LIFT = 92;
export const W = ([l, a, s]) => [l * LW[0] + a * AW[0], l * LW[1] + a * AW[1], s + LIFT];
```

### Chambers

Ellipsoids along each chamber's own axis, blended with large `k`, and one apex ball:

```js
const LV = B.ellipsoid(W([16, 0, -10]), [40, 27, 25], { axes: along(BASE_C, APEX, [1, 0, 0]), ...muscle });
const LV_TIP = B.ball(W([31, 15, -42]), 11, muscle);
const RV = B.ellipsoid(W([-7, 17, -2]), [34, 24, 15], { axes: along([-14, 16, 14], [18, 26, -36], [1, -0.4, 0]), ...muscle });
const CONUS = B.capsule(W([-2, 18, 8]), W([4, 19, 28]), 14.5, 13.5, muscle);
const RA = B.ellipsoid(W([-34, 0, 24]), [17, 16, 22], { axes: AXES, ...muscle });
const LA = B.ellipsoid(W([6, -26, 30]), [24, 14, 14], { axes: AXES, ...muscle });
const CHAMBERS = B.blend(9, B.blend(15, B.blend(18, LV, LV_TIP), RV, CONUS), RA, LA);
```

The apex points down and to the model's left (`APEX = [34, 20, -52]`).

### Great vessels

Every vessel that leaves the specimen is a `cutVessel`: a spline sampled every 0.4 units (radius ≥ 6) or 0.7, a taper from `r0` to `r1`, a lumen bored 12 units deep at `0.6 · r1`, and a flat clip at the end.

```js
const AORTA = cutVessel([[-4, 8, 22], [-12, 12, 56], [-9, 6, 78], [1, -8, 89], [14, -22, 87], [22, -31, 74], [24, -35, 52], [24, -36, 30]], 13, 11.5, "oxy");
const BRACHIOCEPHALIC = cutVessel([[-8, 3, 82], [-13, 5, 100], [-17, 7, 117]], 6.8, 6.2, "oxy");
const CAROTID = cutVessel([[2, -8, 86], [3, -8, 104], [4, -8, 119]], 4.6, 4.3, "oxy");
const SUBCLAVIAN = cutVessel([[12, -19, 85], [17, -23, 100], [21, -26, 114]], 5.2, 4.8, "oxy");
```

The aortic arch gives off the brachiocephalic trunk, the left common carotid and the left subclavian. The pulmonary trunk is thick at its base (13.5 → 11.5), short, and splits under the arch into the left and right pulmonary arteries. The superior and inferior venae cavae and four pulmonary veins complete the set: 13 vessels in `deoxy` and `oxy`.

### Coronary arteries and auricles

The coronaries (LAD, a diagonal, the right coronary and the circumflex) follow the surface: the guide path is projected onto the body's field by Newton steps, resampled every 1.2 units, and each centre is lifted by its radius along the normal, tapering monotonically, rising at its origin and diving into the surface over its last part:

```js
const LAD = coronary([[10, 14, 30], [10, 28, 14], [12, 36, -4], [18, 36, -22], [26, 30, -38], [33, 22, -50]], 1.7, 0.9);
const RCA = coronary([[-15, 21, 34], [-12, 20, 28], [-22, 22, 18], [-32, 19, 7], [-38, 11, -4], [-39, 0, -14]], 1.7, 1);
```

The right coronary starts under the right auricle instead of rising out of a flat patch (commit `ef012a8`). The auricles use the same routine in muscle tissue with a large radius and a small lift (`draped`), so they lie on the surface like flattened lobes.

### One field, four tissues

```js
export const MIX = { pairs: [["muscle", "oxy"], ["muscle", "deoxy"], ["muscle", "coronary", { steps: 0, width: 0.3, bias: 0.05 }]], width: 9, steps: 2, bias: 3 };
export const HEART = B.field(B.blend(0.7, B.blend(3, B.blend(2.5, BODY, ...AURICLES), ...VESSELS), ...CORONARIES), { name: "heart", mix: MIX });
```

The nesting is deliberate: auricles fuse with `k = 2.5`, vessels with `k = 3`, and the coronaries last with `k = 0.7` so no bulb grows where they meet the aorta.

### Paint

```js
B.paint(FIELD, P, { cell: CELL, coarse: quick ? 3 : 2, seams: false, smooth: 0.5, toneSmooth: 0.5, jump: 3.5,
  tones: "overlay", base: "muscle", banded: ["coronary", "cut", "valve", "endo"], quiet: ["coronary", "valve"] });
```

`jump: 3.5` stops a contour line from running along each coronary. `banded` keeps the accent and the cut-face tissues in their own tones.

### The mount

A plinth of radius 46 and height 10 with an engraved ring and four screws, a collar, and a post of radius 3.2 at `[l 10, a −10]`, rising until it is 5 units inside the heart (`POST_TOP`), recorded with `blend: ["heart"]`. The position was chosen so the post enters where the heart's surface faces away from every view.

### Section and pericardium

See [Sections and veils](Sections-and-veils): the four-chamber plane `CUT_N = unit([0.45, 0.6, 0.62])`, cavities centred on it, the septum carved by the left ventricle, leaflets and papillary muscles with `cores`, the endocardial rim, the removal stopping at `LIFT + 54`; the pericardium as the chambers and auricles grown by 3.5, clipped at `LIFT + 46`, opacity 0.32.

### Motion and controls

The beat and the readout come from `model.mjs` ([Tissue palette and craft](Tissue-palette-and-craft#the-heartbeat-model)). ← → turn, ↑ ↓ change the rate by 6 bpm (48–150), Home returns to 15°, drag turns one view per 70 px, and an idle tour advances every 6 s. Reduced motion stops the beat and the tour.

### Reuse

`geometry.mjs` exports `HEART_PARTS = { body, auricles, coronaries }` so another specimen can place the heart with `B.place` ([Kit reference: blob](Kit-reference-blob#moving-a-field-place)); the endocrine talk does this at scale 0.235.

## Decisions, from the history

| Commit | Decision |
|---|---|
| `c2cf468` | First heart: one field, four views, organic audit, heartbeat model. Four views of 160–188 KB; page 748 KB |
| `ef012a8` | Tones as overlay veils over flat tissue layers, cubic ring fitting, compacted kit paths, faded ends in opacity steps: about 80 KB a view. The right coronary starts under the auricle; vessels sampled every 0.4 units |
| `afe936a` | A fifth view opened along the four-chamber plane; accent tissues keep their own tones |
| `099b651` | A sixth view inside the pericardium; the section rebuilt (large cavities on the plane, septum, thicker leaflets, endocardial rim, no surface vessels, a horizontal stop under the arch) |
| `20f6a90` | Leaflets hung from the annulus and inclined to the apex, chordae to papillary muscles; the great vessels in front of the atria removed up to a higher cut; the dark pericardium as a thin rim-lit ink |
| `03a5c77` | Lighter markup: page 610 → 554 KB with the same look |
| `57f4ddc` | `HEART_PARTS` exported for reuse |
| `19c9787` | Tissue by leaf surface, so carved chamber walls keep muscle tissue; the heart differs by a few pixels (556 KB) |

## Limits

- The model simplifies surfaces and colours: no fat, no surface texture, a smooth myocardium.
- The pericardium is a single grown surface clipped by a plane, not the fibrous and serous layers.
- Four coronary branches are modelled; smaller branches and the cardiac veins are not.
- The section shows two leaflets per valve.
- Views are pre-built: 15°, 45°, 75°, 105°.

See also [Known limits](Known-limits).
