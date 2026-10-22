# Sections and veils

A specimen can be opened along a real anatomical plane, or seen through a translucent membrane. Both are further views of the same card: the heart's page has four exterior views, a four-chamber section and a view inside the pericardium, and the kidney's has two exterior views and a coronal section. This page explains how each is built with `kit/blob.mjs` and what the audit checks.

## Sections

A section is a `carve` of the organ by a region bounded by half-spaces, with a tissue for the face it leaves:

```js
B.carve(organ, B.intersect(0, B.halfspace(o, n_flipped), B.halfspace([0, 0, top], [0, 0, 1])), k, { mat: "cut" })
```

- `B.halfspace(o, n)` is the exact plane `n · (p − o)`, negative behind it.
- `B.intersect(k, ...)` keeps what is inside every half-space: here, "in front of the cut plane and below `top`".
- `B.carve(base, cutter, k, { mat })` removes that region with a fillet `k` and paints the face it leaves in `mat`.

A single plane is a `B.clip(base, o, n, k, { mat })` or a carve by one half-space. Cavities are cutters inside the organ; whatever they leave (walls, septum, leaflets as thin round cones) is seen through the cut.

### The heart's four-chamber cut

![The heart model opened along the four-chamber plane](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-cut.webp)

From `examples/heart/geometry.mjs`:

```js
const CUT_N = G.unit3([0.45, 0.6, 0.62]);
export const CUT = { o: W(G.mul3(CUT_N, 3.4)), n: Wd(CUT_N) };
const onCut = (c) => G.sub3(c, G.mul3(CUT_N, G.dot3(c, CUT_N) - 3.4));     // move a centre onto the plane

const LV_CAVITY = B.ellipsoid(W(onCut([17, 2, -6])), [30, 16, 13], { axes: LV_AXES });
const RV_CAVITY = B.carve(B.ellipsoid(W(onCut([-8, 19, -1])), [29, 20, 10], { axes: RV_AXES }), B.ellipsoid(W([16, 0, -10]), [41, 26.5, 24.5], { axes: LV_AXES }), 2);
const RA_CAVITY = B.ellipsoid(W(onCut([-34, 0, 24])), [14, 13, 19], { axes: AXES });
const LA_CAVITY = B.ellipsoid(W(onCut([6, -24, 30])), [21, 11, 11], { axes: AXES });
const CAVITIES = B.blend(2.5, LV_CAVITY, RV_CAVITY, RA_CAVITY, LA_CAVITY, B.capsule(W(MITRAL[0]), W(MITRAL[1]), 8, 8), B.capsule(W(TRICUSPID[0]), W(TRICUSPID[1]), 7, 7));

const SHELL = B.blend(3, B.blend(2.5, B.carve(BODY, CAVITIES, 1.5), ...AURICLES), ...VESSELS);
export const CUT_TOP = LIFT + 54;
const REMOVE = B.intersect(3, B.halfspace(CUT.o, G.mul3(CUT.n, -1)), B.halfspace([0, 0, CUT_TOP], [0, 0, 1]));
export const HEART_CUT = B.field(B.carve(B.blend(1.2, SHELL, ...VALVES), REMOVE, 0.25, { mat: "cut" }),
  { name: "heart.cut", mix: MIX, cores: [{ ...B.union(...LEAFLETS), mat: "valve" }, ENDO] });
```

The decisions behind it (`craft.md` I.6 and commit `099b651`):

| Decision | Why |
|---|---|
| The real plane, through all four chambers, with each cavity's centre moved onto it (`onCut`) | The plane opens every cavity fully; small loose holes read as damage, not anatomy |
| Cavities take most of the section; the left wall about three times the right | True relative wall thickness is the point of the view (why the left ventricle works harder) |
| The right ventricle cavity is carved by the left ventricle's outer surface | What the two cavities leave between them is the septum, which shows as a band |
| Mitral and tricuspid openings as capsules joining atria to ventricles | The cut shows the valves' path, not two separate boxes |
| Leaflets as thin flattened ellipsoids hinged at the annulus, chordae (radius 0.45) to tapered papillary muscles (1.6 → 4.2) | Visible through the cut, in their own tissue |
| The removed region stops at `CUT_TOP` in a smooth horizontal cut (`intersect(3, …)`) | The arch and its branches stay attached; a cut that leaves them floating, or an irregular edge under them, reads as broken |
| The cut face is its own tissue (`mat: "cut"`), banded, with an endocardial rim from `cores` | A flat face takes one tone; the rim and the outline give it its edge |
| The coronary arteries are left out of `SHELL` | Thin surface vessels crossing the cut become red specks |

The section is painted with the cut face, valves and endocardium in `banded`, so the white tone veils do not wash them out:

```js
B.paint(FIELD, P, { ..., tones: "overlay", base: "muscle", banded: ["coronary", "cut", "valve", "endo"], quiet: ["coronary", "valve"] });
```

### The kidney's coronal section

![A left kidney model opened on its coronal plane](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp)

From `examples/kidney/build.mjs`: a single plane through the organ, with the face coloured entirely by cores.

```js
const CUT_O = W([0, 1, 0]);
const CUT_N = dir([0, 1, 0]);
const SECTION = B.carve(ORGAN, B.halfspace(CUT_O, G.mul3(CUT_N, -1)), 0.3, { mat: "cut" });
export const KIDNEY_CUT = B.field(SECTION, { name: "kidney", mix: MIX, cores });
```

## Cut-face tissue

`carve(..., { mat })` and `clip(..., { mat })` register their plane (or cutter surface) as a cut face. When the painter asks for the tissue at a surface point, `F.material` first checks the cut faces: a point within 0.08 units of a registered face takes that face's tissue, unless a core contains it. Only then does it look at the leaves (see [Kit reference: blob](Kit-reference-blob#tissues-and-graded-joins)).

The cut-face tissue is an ordinary tissue with its own `--tissue-cut-0..4` ramp. Name it in `banded` so it keeps its own tones in overlay mode.

## Cores

```js
B.field(root, { cores: [node, ...] })
```

A core is any node with a `mat`. On a cut face, the **first** core that contains the point (`f < 0`) gives it its tissue. Cores never change the shape; they only colour the face. They let one flat cut show several tissues:

| Example | Cores | What the face shows |
|---|---|---|
| Heart, four-chamber cut | `{ ...B.union(...LEAFLETS), mat: "valve" }`, then `ENDO` (the cavities grown by 2.2 units, `mat: "endo"`) | Valve cross-sections in valve tissue; a darker endocardial rim along every cavity; the rest in `cut` |
| Kidney, coronal section | calyces → `pelvis`, pyramids → `medulla`, sinus → `fat`, adrenal medulla → `medulla-ad`, adrenal grown by 0.3 → `gland` | Cortex (the `cut` tissue) around dark pyramids, calyces and pelvis in sinus fat; the adrenal's yellow cortex around a darker medulla |
| Endocrine talk v3, adrenal glands | the medulla ellipsoid, passed as a core of the gland clipped at the coronal plane | Cortex and medulla of a gland in section |

Order the list from the innermost or most specific region outwards: the first match wins.

## Veils

A membrane (the pericardium, a capsule, a peritoneal fold) is drawn as a **veil**: one translucent fill, one shine, one outline, drawn after everything it covers.

![The heart model seen through a translucent pericardium](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-pericardium.webp)

### Building one

```js
export const VEIL_OPACITY = 0.32;
export const PERICARDIUM = B.field(B.clip(B.grow(B.blend(6, BODY, ...AURICLES), 3.5), [0, 0, LIFT + 46], [0, 0, 1], 1.5), { name: "pericardium" });
```

1. **Grow the organ.** `B.grow(node, d)` is `f − d`, the surface moved out by `d`. `craft.md` suggests 3–4 units; the heart uses 3.5 around the chambers and auricles (not the vessels).
2. **Clip it where vessels leave.** The pericardium is clipped by a horizontal plane at `LIFT + 46`, so it wraps the chambers and the roots of the great vessels and is open above.
3. **Paint it in overlay mode**, so its top light band is available as the shine, and with a large `jump` so it draws no inner contours:

```js
const sac = B.paint(PERICARDIUM, P, { cell: CELL, coarse: quick ? 3 : 2, tones: "overlay", jump: 99 });
R.put({ name: "pericardium", at: W([4, 0, 10]), bias: 1e4, veil: { opacity: VEIL_OPACITY },
  svg: `<g data-part="veil">${B.veilSvg(sac, { tissue: "veil" })}</g>`,
  shapes: [R.solid(A.field(PERICARDIUM, { name: "pericardium" }))] });
```

4. **Draw it last** with `bias: 1e4`, and **declare** `veil: { opacity }`.

`B.veilSvg(painted, { tissue = "veil", tone = "mid", className })` writes:

```html
<g class="sp-veil" data-tissue="veil">
  <path class="sp-veil-fill" d="(coverage)"/>      <!-- one translucent tissue fill -->
  <path class="sp-veil-shine" d="(top band)"/>     <!-- one shine -->
  <g class="iso-solid"><path class="iso-line iso-edge" data-tone="mid" d="(outline)"/></g>
</g>
```

Never stack tone bands under a translucent layer twice: the veil has no bands of its own.

### Opacity range and what the audit does with veils

| | |
|---|---|
| Declared opacity | Must be between **0.08 and 0.55**, or the `veils` line fails (`opacity undeclared` for `veil: true`). `craft.md` recommends 0.25–0.4; the heart declares 0.32 |
| Depth order | Veil items are left out of `overlapsOf`, so they never take part in depth order (they are drawn last by `bias`) |
| Cover check | Left out (a veil's recorded field is intentionally larger than the organ) |
| Sunk pairs | Left out (the membrane contains the organ) |

The declared opacity is what the audit checks; what the reader sees comes from CSS. `FIELD_CSS` sets `.sp-veil-fill` to `fill-opacity: var(--sp-veil, .32)` and `.sp-veil-shine` to `var(--sp-veil-shine, .22)`. The heart's stylesheet sets `--sp-veil: .32` to match its declaration in light, and in the dark theme draws the veil as a faint ink with a rim light instead:

```css
.iso{--sp-veil:.32}
.iso:not([data-theme="light"]) .sp-veil-fill{fill:var(--tissue-veil-4);fill-opacity:.1}
.iso:not([data-theme="light"]) .sp-veil-shine{fill-opacity:.08}
.iso:not([data-theme="light"]) .sp-veil .iso-edge{stroke:var(--anatomy-hi);stroke-opacity:.75}
```

Keep the CSS and the declaration in step when you change either.

## Sections, veils and views

Sections and veils are separate views on the same card, not toggles inside one SVG. In the heart, the `cut` and `veil` views are built at azimuth 15°, the same as the first exterior view, so switching to them looks like the same model being opened or wrapped. Their view dots are drawn square (`data-cut` / `data-square`) so the reader can tell them from the turned views. See [Tissue palette and craft](Tissue-palette-and-craft#views-and-the-crossfade).
