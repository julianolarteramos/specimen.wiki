# Kit reference: blob

`kit/blob.mjs` is the specimen core: signed distance fields (SDFs) for organs and vessels, compiled into a fast evaluator, ray-marched at build time in the kit's isometric camera, and written out as seamless SVG with four light bands, tissue layers, an outline and inner contours. It has no runtime part: the page only receives SVG.

```js
import * as B from "../../kit/blob.mjs";
```

`references/kit.md`, section 15, is the short official reference. This page is the long one, with every export, its signature as in the source, and code from the examples.

## Contents

1. [Concepts](#concepts)
2. [Primitives](#primitives)
3. [Operators](#operators)
4. [Hand-written fields](#hand-written-fields)
5. [Compiling a field: `field`](#compiling-a-field-field)
6. [Tissues and graded joins: `mat`, `mix`, `cores`](#tissues-and-graded-joins)
7. [Moving a field: `place`](#moving-a-field-place)
8. [Splitting a field: `split`](#splitting-a-field-split)
9. [Painting: `paint`](#painting-paint)
10. [Writing SVG: `fieldSvg`, `veilSvg`, `FIELD_CSS`](#writing-svg)
11. [Shading by normal and the four bands](#shading-by-normal-and-the-four-bands)
12. [Tolerances and their defaults](#tolerances-and-their-defaults)
13. [Utilities](#utilities)
14. [Helpers in `examples/shared/specimen.mjs`](#helpers-in-examplessharedspecimenmjs)

## Concepts

- **A node** is a plain object describing a shape: `{ op: "ball", c, r, mat }`, `{ op: "blend", k, of: [...] }` and so on. Primitives and operators only build nodes; nothing is evaluated until `field()` compiles the tree.
- **Distance.** A node's value at a point is negative inside, zero on the surface, positive outside. Balls and round cones are exact distances; the ellipsoid, blends, carves and intersections are lower bounds, which is what sphere tracing needs.
- **Lipschitz bound.** Marching steps by `d / L`. Every built-in primitive and operator keeps `L = 1`; a hand-written field must declare its own `L`, and the audit checks it (`lipschitz` line, see [audit](Kit-reference-audit-organic-mode#lipschitz)).
- **World units** are millimetres in the examples, with `z` up. The kit camera (`k.fitProjection`) is the same as for every other kit part, so fields and machine parts share one projection.
- **Tissue.** Every primitive takes `mat` (a tissue name, default `"tissue"`). Tissues become separate SVG layers with `data-tissue`, coloured by CSS tokens (see [Tissue palette and craft](Tissue-palette-and-craft)).

## Primitives

### `ball(c, r, meta)`

```js
export const ball = (c, r, meta = {}) => ({ op: "ball", c, r, ...meta });
```

A sphere. Exact distance. Used for apex balls, small glands, junctions.

```js
const LV_TIP = B.ball(W([31, 15, -42]), 11, muscle);            // examples/heart/geometry.mjs
```

### `ellipsoid(c, [ra, rb, rc], { axes, ...meta })`

```js
export const ellipsoid = (c, r, { axes, ...meta } = {}) => ({ op: "ellipsoid", c, r, axes: axesOf(axes), ...meta });
```

An ellipsoid with radii along its own axes. The distance is the 1-Lipschitz bound `(|q / r| − 1) · min(r)`, exact on the surface and conservative elsewhere. `axes` is `[u, helper]`: `u` is the first axis and `helper` fixes the second (see `axesOf` under [Utilities](#utilities)); omitted, the axes are world x, y, z. Lobes, chambers and cavities are ellipsoids.

```js
const LV = B.ellipsoid(W([16, 0, -10]), [40, 27, 25], { axes: along(BASE_C, APEX, [1, 0, 0]), ...muscle });   // heart
const POLE_UP = B.ellipsoid(W(at(24, 2)), [30, 25, 15], { axes: AXES, ...cortex });                          // kidney
```

### `capsule(a, b, ra, rb = ra, meta)`

```js
export const capsule = (a, b, ra, rb = ra, meta = {}) => ({ op: "cone", a, b, ra, rb, ...meta });
```

A round cone: a segment from `a` to `b` with radius `ra` at `a` and `rb` at `b`, capped with spheres. Exact distance. With equal radii it is a capsule. Used for papillary muscles, chordae, the conus, pyramids, lumen bores.

```js
B.capsule(W(papillaTip), W(papillaBase), 1.6, 4.2, muscle)       // a papillary muscle, heart
B.capsule(W(base), W(tip), 7.5 - Math.abs(i - 2.5) * 0.4, 2.2)    // a medullary pyramid, kidney
```

### `vessel(points, radius, { k = 0, ...meta })`

```js
export function vessel(points, radius, { k = 0, ...meta } = {}) { ... }
```

A chain of round cones through `points`. `radius` is a number, an array (one radius per point) or a function of the arc-length fraction `t` in 0..1. The cones are grouped into a balanced tree of at most six children per node, so a ray only evaluates the cones it can reach. With `k = 0` (the default) the cones are a hard union; a positive `k` smooth-blends them, which `craft.md` warns against because it bulges every joint and scallops the tone bands.

Sample the path densely: every 0.4 units for a large vessel, 0.5–0.8 otherwise.

```js
const TRUNK = B.vessel(spline([[4, 19, 27], [5, 15, 38], [6, 9, 48], [6, 6, 52]].map(W), 0.4), (t) => 13.5 - 2 * t, { mat: "deoxy" });   // pulmonary trunk
const DUODENUM = B.vessel(G.resample(G.fillet(points, 4, 10), 0.6), 2.3);                                                              // endocrine talk v3
```

A vessel throws if it has fewer than two points.

## Operators

All operators take nodes and return nodes. Lists are flattened and falsy entries dropped, so `B.blend(3, BODY, ...VESSELS)` and `B.union(maybe && part)` both work.

### `blend(k, ...nodes)`: smooth union

```js
export const blend = (k, ...of) => ({ op: "blend", k, of: of.flat(Infinity).filter(Boolean) });
```

The polynomial smooth minimum, applied left to right:

```js
const smin = (a, b, k) => {
  if (k <= 0) return a < b ? a : b;
  const h = k - Math.abs(a - b);
  const m = a < b ? a : b;
  return h > 0 ? m - (h * h * 0.25) / k : m;
};
```

`k` is the width of the fillet in world units. It is a lower bound of the true distance, so marching stays safe. Large `k` (10–22) fuses lobes into one surface; small `k` (0.7–3) fuses vessels onto an organ without a bulb. `smin` itself is internal, not exported.

```js
const CHAMBERS = B.blend(9, B.blend(15, B.blend(18, LV, LV_TIP), RV, CONUS), RA, LA);                       // heart
export const HEART = B.field(B.blend(0.7, B.blend(3, B.blend(2.5, BODY, ...AURICLES), ...VESSELS), ...CORONARIES), { name: "heart", mix: MIX });
```

The nesting order matters: blends are applied innermost first, so the coronaries, added last with `k = 0.7`, sit on the finished surface instead of growing a bulb where they meet the aorta.

### `union(...nodes)`: hard union

```js
export const union = (...of) => ({ op: "union", of: of.flat(Infinity).filter(Boolean) });
```

The plain minimum. Used for vessel chains, for groups of cutters, and for cores.

### `carve(base, cutter, k = 0, meta)`: smooth subtraction

```js
export const carve = (base, cutter, k = 0, meta = {}) => ({ op: "carve", k, of: [base, cutter], ...meta });
```

Removes `cutter` from `base` with a fillet of width `k`. With `meta.mat`, the face the cutter leaves is painted in that tissue (a cut face). Grooves, hila, lumens, cavities and sections are carves.

```js
const KIDNEY = B.carve(B.blend(14, POLE_UP, POLE_DOWN, WAIST), HILUM, 7);                                     // a hilum
const SECTION = B.carve(ORGAN, B.halfspace(CUT_O, G.mul3(CUT_N, -1)), 0.3, { mat: "cut" });                   // a coronal section
```

### `clip(base, o, n, k = 0, meta)`: cut by a plane

```js
export const clip = (base, o, n, k = 0, meta = {}) => ({ op: "clip", k, o, n: unit3(n), of: [base], ...meta });
```

Keeps the part of `base` where `n · (p − o) ≤ 0`, with a fillet `k`. This is how a vessel ends in a flat cut. `meta.mat` paints the cut face.

```js
return B.clip(B.carve(tube, bore, k), last, tangent, k);                                                       // cutVessel
const HEMISPHERE = B.clip(B.blend(14, MAIN, FRONTAL, OCCIPITAL, TEMPORAL), W([0, -1, 0]), Wd([0, -1, 0]), 3);  // the brain's medial plane
```

### `halfspace(o, n, meta)`: an exact plane

```js
export const halfspace = (o, n, meta = {}) => ({ op: "half", o, n: unit3(n), ...meta });
```

The signed distance `n · (p − o)`, negative behind the plane. On its own it is unbounded, so it is used as a cutter or inside `intersect`. `meta.seam: true` marks it as a seam: the painter draws no outline or contour along it (this is how [`split`](Field-splitter) works).

### `intersect(k, ...nodes)`: smooth intersection

```js
export const intersect = (k, ...of) => ({ op: "intersect", k, of: of.flat(Infinity).filter(Boolean) });
```

The smooth maximum. It keeps only what is inside every child. Two uses in the examples:

```js
// the region removed for the four-chamber cut: in front of the plane AND below CUT_TOP, smoothed with k = 3
const REMOVE = B.intersect(3, B.halfspace(CUT.o, G.mul3(CUT.n, -1)), B.halfspace([0, 0, CUT_TOP], [0, 0, 1]));

// the liver's sharp inferior border: the body cut by an anterior and a visceral plane
const SHAPED = B.intersect(2.5, B.intersect(16, BODY, ANTERIOR), VISCERAL);
```

### `grow(base, by)`: swell or shrink

```js
export const grow = (base, by) => ({ op: "grow", by, of: [base] });
```

`f − by`: the surface moved outward by `by` units (inward for a negative value). A membrane is the organ grown by a few units; a core can be a structure grown slightly so it shows on the cut face.

```js
export const PERICARDIUM = B.field(B.clip(B.grow(B.blend(6, BODY, ...AURICLES), 3.5), [0, 0, LIFT + 46], [0, 0, 1], 1.5), { name: "pericardium" });
```

## Hand-written fields

### `custom(f, { bounds, L = 1, ...meta })`

```js
export const custom = (f, { bounds, L = 1, ...meta } = {}) => ({ op: "custom", f, bounds, L, ...meta });
```

Any function `f([x, y, z])` that returns a signed distance or a lower bound of one. Give it `bounds` (`{ min, max }`), or it is unbounded and the audit reports `fields without bounds`. Declare `L` honestly: if `|∇f|` exceeds it, marching can step through the surface, and the audit's `lipschitz` line catches it.

The brain's gyri are a custom field: a band-limited sum of seven plane waves, thresholded, and limited to a shell under the cortex so it only carves near the surface.

```js
const gyri = (p) => {
  let n = 0;
  for (const [a, b, c, phase] of WAVES) n += Math.sin(a * p[0] + b * p[1] + c * p[2] + phase);
  n /= Math.sqrt(WAVES.length);
  return Math.max(Math.abs(n) - 0.2, -(BASE.value(p) + 3.4));
};
const FOLDS = B.custom(gyri, { bounds: BASE.bounds, L: 1 });
```

The liver uses one to make its parenchyma a single exact leaf, so that tissue boundaries fall where the attached structures' own surfaces leave the liver's:

```js
export const LIVER_ONLY = B.field(LIVER);
const PARENCHYMA = B.custom((p) => LIVER_ONLY.value(p), { bounds: LIVER_ONLY.bounds, mat: "liver" });
```

`B.field(fn)` also accepts a bare function, which it wraps in `custom(fn, {})` (unbounded).

## Compiling a field: `field`

```js
export function field(root, { L, steps = 600, mat = "tissue", name, mix = null, cores = [] } = {})
```

Compiles the node tree into an evaluator. Options:

| Option | Default | Meaning |
|---|---|---|
| `L` | max of the leaves' `L`, at least 1 | Lipschitz constant used for marching and checked by the audit |
| `steps` | 600 | Maximum sphere-tracing steps per ray |
| `mat` | `"tissue"` | Tissue for leaves without their own `mat` |
| `name` | | Name used by the audit and in errors |
| `mix` | `null` | Graded joins between tissues (below) |
| `cores` | `[]` | Nodes that colour a cut face by region (below) |

The returned object `F`:

| Member | What it is |
|---|---|
| `F.value(p)` | Distance at `[x, y, z]` |
| `F.v(x, y, z)` | The same, with three numbers |
| `F.vm(x, y, z)` | Distance with the current ray mask applied (internal to marching) |
| `F.march(c, V, eps, span, track)` | Sphere-trace from `c` along `V`; returns `t` or `null` |
| `F.rayMask(c, V)` | Turns off every subtree whose bounding sphere the ray cannot reach; returns the ray's `[t0, t1]` span |
| `F.normal(x, y, z, masked)` / `F.gradient(...)` | Central-difference normal and gradient (`h = 0.01`) |
| `F.material(x, y, z, masked)` | Index into `F.materials` for the tissue at a surface point |
| `F.materials` | Tissue names: leaf tissues, cut-face tissues, core tissues, then generated mix steps |
| `F.bounds` | `{ min, max }` from the solid leaves (cutters excluded), swollen by a quarter of the largest blend reach; `null` if there are no solid leaves |
| `F.L`, `F.steps`, `F.name`, `F.root`, `F.leaves` | As compiled |
| `F.seamAt(x, y, z)`, `F.seamed` | Whether a point lies on a seam half-space, and whether the field has any |
| `F.unmask()` | Re-enables every node after masked evaluation |

**Culling.** Every node carries a bounding sphere. For each ray, `rayMask` switches off whole subtrees the ray cannot reach, and the masked evaluator skips them. This is why vessels are balanced trees, and why `craft.md` asks for short lists and a few thousand primitives per field at most.

## Tissues and graded joins

### `mat` on leaves

Every primitive takes `mat`. Wrapping a group (`{ ...node, mat }`) does not repaint its leaves; set `mat` on the primitives.

**Which tissue a surface point gets** (`F.material`), in order:

1. On a cut face (within 0.08 of a `carve`/`clip` plane that has a `mat`): the first `core` that contains the point, otherwise the cut face's tissue.
2. Otherwise the leaf whose own surface passes through the point (within 0.25 units), the nearest if several do.
3. Where no leaf surface passes (a carved wall, a blend fillet): the leaf the point lies deepest in. This keeps a carved chamber wall in its muscle tissue instead of the tissue of a valve or vena cava nearby.
4. If a `mix` pair applies between that tissue and the next-nearest one, a graded step between them.

Rule 2 came from a fix (commit `9d91d13` and the merge `19c9787`): taking the leaf with the smallest absolute distance everywhere painted the heart's carved chamber walls with valve and vena cava tissue.

### `mix`: graded joins

```js
export const MIX = { pairs: [["muscle", "oxy"], ["muscle", "deoxy"], ["muscle", "coronary", { steps: 0, width: 0.3, bias: 0.05 }]], width: 9, steps: 2, bias: 3 };
```

Each pair `[a, b, options?]` grades from tissue `a` to tissue `b` over `width` units of difference between their signed distances, in `steps` intermediate bands. `bias` shifts the change towards `b` (up the vessel), so the organ colour runs over the fillet. Per-pair options override the defaults (`width` 3, `steps` 3, `bias` 0). `steps: 0` with a small width keeps a crisp edge, as for a coronary that lies on the surface.

The generated steps are named `a~b~step~steps` in `F.materials`; `fieldSvg` paints them with `color-mix()` of the two tissues' tokens (see `mixStyle`).

### `cores`: colours on a cut face

```js
const cores = [
  { ...CALYCES, mat: "pelvis" },
  { ...B.union(...PYRAMIDS), mat: "medulla" },
  { ...SINUS, mat: "fat" },
  { ...MEDULLA_AD, mat: "medulla-ad" },
  { ...B.grow(ADRENAL, 0.3), mat: "gland" },
];
export const KIDNEY_CUT = B.field(SECTION, { name: "kidney", mix: MIX, cores });
```

On a carve or clip face, the first core that contains the point gives it its tissue. Cores never change the shape; they only colour the cut. Order matters: the first match wins. See [Sections and veils](Sections-and-veils#cores).

## Moving a field: `place`

```js
export function place(node, { scale = 1, basis = [[1, 0, 0], [0, 1, 0], [0, 0, 1]], move = [0, 0, 0] } = {})
```

Rewrites a node tree into a new position, orientation and uniform scale: `p' = move + scale · (basis · p)`. Centres, radii, axes, planes, fillet widths (`k`) and `grow` amounts are transformed; a `custom` field is wrapped so it is evaluated in its own frame and its bounds are recomputed from the transformed corners. Distances scale with `scale`, so the result stays 1-Lipschitz.

`place` exists so an organ built in its own frame and in millimetres can be reused inside a larger specimen. The heart example exports its parts for that:

```js
export const HEART_PARTS = { body: BODY, auricles: AURICLES, coronaries: CORONARIES };   // examples/heart/geometry.mjs
```

and the endocrine talk (v3) reuses them inside its torso:

```js
import { HEART_PARTS } from "../../.claude/skills/specimen/examples/heart/geometry.mjs";
const heartPart = (node) => B.place(node, { scale: HEART_SCALE, basis: HEART_BASIS, move: HEART_MOVE });   // HEART_SCALE = 0.235
```

`scripts/blob.test.mjs` checks that a placed field keeps the shape of its distances.

## Splitting a field: `split`

```js
export function split(root, seeds, { seam = true } = {})
```

Returns one root per seed: the field intersected with the half-spaces on the bisector planes between that seed and every other one, marked as seams. Each piece is recorded as its own item, so the painter can draw one piece in front of a part and another behind it. Full page: [Field splitter](Field-splitter).

## Painting: `paint`

```js
export function paint(F, P, { cell = 0.4, coarse = 3, pad = 3, eps = 0.004, light, jump = 1.2, crease = 55, refine = 7,
  smooth = 0.2, fade = 7, least = 0.15, seams = true, edge = 0.2, tones = "layers", toneSmooth, lineSmooth = 0.12,
  base = null, banded = [], quiet = banded } = {})
```

Ray-marches the field `F` in the camera `P` and returns everything needed to draw it. It throws if the field has no bounds.

**How it works.**

1. The field's bounds are projected to a screen box, padded by `pad` px.
2. A grid of rays one `cell` (viewBox units) apart is laid over it. The coarse grid (every `coarse` cells) is marched first. Each ray records hit, depth `t`, normal, light score `n · L` and tissue.
3. Coarse cells far from any hit are misses; cells whose four corners agree (same tissue, same band, depth within `0.6 · jump`, normals within 14°) are filled by interpolation; the rest are probed at full resolution.
4. Every crossing (outline, band edge, tissue edge, depth jump, crease) is bisected `refine` times along the cell edge, so boundaries are placed far more precisely than the grid.
5. The crossings are chained into rings and lines: the outline, one region per tissue, four band regions, inner contours and seams.

**Returns** `{ layers, ground, tones, outline, coverage, inner, seams, box, lineSmooth, stats }`:

| Field | What it is |
|---|---|
| `layers` | One per tissue: `{ mat, paths: { fill, shades: [cover, band0, band1, band2], top: band3, seamless: true }, seams }` |
| `ground` | Whether a `base` tissue fills the whole outline |
| `tones` | With `tones: "overlay"`: four nested band paths drawn as translucent veils over all tissues |
| `outline` | The silhouette; open where it meets a seam (a split cut) |
| `coverage` | The closed silhouette, always closed (used by veils and the audit) |
| `inner` | Inner contour lines, each with its fade at both ends and a tone |
| `seams` | Seams between tissue layers (when `seams` is on) |
| `stats` | `{ probes, grid, ms }`: rays cast, grid size, time |

**Options in use.** Every organ example paints with `cell: 0.4, coarse: 2` (or `0.7, 3` with `--quick`), `seams: false`, `smooth: 0.5`, `toneSmooth: 0.5`, `jump: 3.5` and `tones: "overlay"`:

```js
const painted = B.paint(FIELD, P, { cell: CELL, coarse: quick ? 3 : 2, seams: false, smooth: 0.5, toneSmooth: 0.5, jump: 3.5,
  tones: "overlay", base: "muscle", banded: ["coronary", "cut", "valve", "endo"], quiet: ["coronary", "valve"] });   // heart
```

| Option | Default | What it controls |
|---|---|---|
| `cell` | 0.4 | Ray spacing in viewBox units |
| `coarse` | 3 | Coarse-grid factor (examples use 2) |
| `pad` | 3 | Screen margin around the projected bounds |
| `eps` | 0.004 | Marching hit tolerance |
| `light` | `lightOf(P)` | Light direction (the kit's light for the camera) |
| `jump` | 1.2 | Depth difference, in world units, that draws an inner contour. Examples use 3.5 so a vessel lying on the organ draws no line along its side; the brain uses 5 |
| `crease` | 55 | Normal turn, in degrees, that draws a crease line |
| `refine` | 7 | Bisection steps per crossing |
| `smooth` | 0.2 | Fitting tolerance (px) for tissue rings |
| `toneSmooth` | `smooth` | Upper fitting tolerance for overlay tone rings (below) |
| `lineSmooth` | 0.12 | Simplification tolerance (px) for inner contours and their fade ramps |
| `fade` | 7 | Length (px) over which an inner line that ends on nothing fades out (at most 40% of its length) |
| `least` | 0.15 | Smallest ring area kept (px²) |
| `edge` | 0.2 | Cap on the outline's fitting tolerance |
| `seams` | `true` | Draw seams between tissue layers |
| `tones` | `"layers"` | `"layers"`: four bands per tissue; `"overlay"`: flat tissues and four shared translucent bands |
| `base` | `null` | A tissue that fills the whole outline under the others (no hairlines between abutting layers) |
| `banded` | `[]` | Tissues that keep their own four tones in overlay mode (accents and cut faces) |
| `quiet` | `banded` | Tissues that draw no crease lines |

**Inner contours.** A depth jump over `jump` draws a contour; a normal turn over `crease` draws a crease (unless one side is `quiet`). An open end within three cells of the outline or of another kept line snaps to it; any other open end fades over `fade` px. This is what makes organ pages pass the line-end check without manual work.

**Tone rings fitted by width.** In overlay mode each tone ring is fitted to a tolerance between `smooth` and `toneSmooth` that follows its width (twice its area over its perimeter, times 0.35): broad regions take `toneSmooth`, thin slivers of light keep `smooth` so they keep their shape. The brain raises `toneSmooth` to 2.5 and `lineSmooth` to 0.2 to stay near 95 KB a view (see [Performance and page weight](Performance-and-page-weight)).

**Contour simplification.** Open lines are simplified by Douglas–Peucker with the distance to each chord *segment*, not to its infinite line, so a contour that hooks back past the end of its chord keeps the hook and the lines snapped to it stay attached. Closed rings use the line distance.

## Writing SVG

### `fieldSvg(painted, { tone = "hi", tissue = {}, className, seamTone = "lo" })`

```js
R.put({ name: "heart", at: W([4, 0, 10]), svg: `<g data-part="heart" ...>${B.fieldSvg(painted, { tone: "hi", tissue: TISSUE })}</g>`, shapes: [R.solid(A.field(FIELD, { name: "heart" }))] });
```

Writes `<g class="sp-field">` with, in order:

1. an underlay in the first tissue when there is no `base` and more than one layer;
2. one `<g class="iso-solid" data-seamless data-tissue="...">` per tissue, with its shade paths and top band (mixed tissues get a `style` of `color-mix()` tokens);
3. `<g class="sp-tones">` with the four overlay veils (`<path class="sp-tone" data-tone="1..4">`), in overlay mode;
4. seams, inner lines and the outline (`iso-line iso-edge` with `data-tone`).

`tissue` maps material names to CSS tissue names (`{ muscle: "muscle", oxy: "oxy", ... }`). Inner lines that share tone, fade step and free end are merged into one `<path>` per group, instead of one element per line.

### `veilSvg(painted, { tissue = "veil", tone = "mid", className })`

Draws a membrane: one translucent fill over the field's closed `coverage` (`.sp-veil-fill`), one shine from the top light band (`.sp-veil-shine`, when the field was painted in overlay mode) and the outline. No bands. See [Sections and veils](Sections-and-veils#veils).

### `FIELD_CSS`

The CSS every page with fields needs, inlined once:

```css
.sp-tone{stroke:none;fill:var(--sp-glow,#fff)}
.sp-veil-fill{stroke:none;fill:var(--anatomy-shade-2);fill-opacity:var(--sp-veil,.32)}
.sp-veil-shine{stroke:none;fill:var(--sp-glow,#fff);fill-opacity:var(--sp-veil-shine,.22)}
.sp-fade{stroke-linecap:butt}
.sp-fade[data-fade="1"]{stroke-opacity:.1}  /* ... through data-fade="9" */
.sp-tone[data-tone="1"]{fill-opacity:var(--sp-tone-1,.07)}   /* dark: .07 .08 .09 .1 */
.iso[data-theme="light"] .sp-tone[data-tone="1"]{fill-opacity:var(--sp-tone-1,.25)}   /* light: .25 .33 .5 .45 */
```

A page can override `--sp-tone-1..4`, `--sp-veil`, `--sp-veil-shine` and `--sp-glow`; the heart does (see [Tissue palette and craft](Tissue-palette-and-craft#tone-veils)).

```js
const body = `<style>${B.FIELD_CSS}${css}</style>` + k.plateHtml({ ... });
```

## Shading by normal and the four bands

`BANDS = [0, 0.2, 0.42, 0.62]`. For each hit, the painter computes `score = n · L`, the cosine between the surface normal and the light. A point is in band *i* when its score is at least `BANDS[i]`. The four nested regions are the kit's four shade steps:

- in `tones: "layers"` mode, each tissue draws `shades: [cover, band0, band1, band2]` and `top: band3`, coloured by its own `--anatomy-shade-0..3` and `--anatomy-top`;
- in `tones: "overlay"` mode, each tissue is one flat layer and the four band regions are drawn once, over all tissues, as white veils of increasing opacity. A tissue join then no longer multiplies the band rings, and the page is much lighter. Tissues in `banded` keep their own four tones (white veils would wash out a saturated accent or a cut face).

Because bands follow the normal of a smooth field, they taper and curve with the surface: there is no staircase as long as vessels are sampled densely and not blended cone to cone.

## Tolerances and their defaults

| Where | Value | Effect |
|---|---|---|
| `ON_SURFACE` | 0.25 | A leaf "passes through" a point within this distance (tissue rule 2) |
| Cut-face test | 0.08 | A point is on a cut face within this distance of its plane |
| `paint` `eps` | 0.004 | Marching hit tolerance |
| `paint` snap | 3 × `cell` | An open inner line snaps to the outline or another line within this distance |
| Ray culling margin | 0.05 | Added to each node's bounding sphere and reach |
| Fit coordinates | 0.1 px | Paths are rounded to tenths |
| `compactPath` | `tolerance` 0.15, `corner` 28° | Polyline simplification; the shared builder calls `compactSvg` with `tolerance: 0.3` |

## Utilities

| Export | Signature | Use |
|---|---|---|
| `BANDS` | `[0, 0.2, 0.42, 0.62]` | The light-band thresholds |
| `basisOf(P)` | `→ { R, D, V, k, origin }` | Screen right, screen down and view direction of the kit camera, its scale and origin |
| `axesOf(axes)` | `→ [u, v, w]` | Orthonormal axes from `[u, helper]`; helper defaults to z (or x when `u` is near vertical) |
| `fitRing(ring, tolerance)` | `→ path` | Fits a closed ring with cubic Hermite segments through simplified points, tangents from the dense ring |
| `curvePath(points, closed)` | `→ path` | Smooth relative cubic path through points |
| `fadedPieces(points, [start, end], tone, { steps = 3, smooth = 0.04 })` | `→ [{ attrs, d }]` | A line whose ends ramp in opacity in `steps` steps (`data-fade` 1..9), with `data-free` on the outermost pieces |
| `fadedLine(points, fade, tone, options)` | `→ svg` | The same, as markup |
| `mixStyle(a, b, share)` | `→ style` | `color-mix()` of two tissues' five tokens |
| `surfaceSamples(F, spacing = 0.6, { offset })` | `→ points` | Points on the surface, about `spacing` apart, found on a coarse grid and refined by Newton steps (used by the audit) |
| `compactPath(d, { tolerance, corner })` | `→ path` | Rewrites an `M/L/Z` polyline path as simplified relative curves, keeping corners sharper than `corner` |
| `compactSvg(svg, options)` | `→ svg` | Applies `compactPath` to every `d="..."` in a string |

## Helpers in `examples/shared/specimen.mjs`

Not part of the kit, but every organ example uses them, and new figures can import or copy them.

| Helper | What it does |
|---|---|
| `frame(azimuth = 45)` | An anatomical frame turned to an azimuth: `lift(h)` maps `[l, a, s]` (left, anterior, superior) to world and lifts it by `h`; `dir` maps a direction |
| `along(dir, from, to, side)` | Ellipsoid axes along `from → to`, with `side` fixing the second axis |
| `spline(points, step = 2)` | Catmull–Rom spline through points, sampled every `step` |
| `cutVessel(points, r0, r1, mat, { lumen = 0.6, depth = 12, k = 0.5, step })` | A vessel along a spline, tapering `r0 → r1`, bored with a lumen of `lumen · r1` and clipped flat at its end. `step` is 0.4 for `r0 ≥ 6`, else 0.7 |
| `onSurface(F, p)` | Newton projection of a point onto a field: `{ p, n }` |
| `surfaceTube(F, points, r0, r1, { mat, lift, step, rise, dive, sink, taper })` | A surface vessel: projected onto `F`, lifted by its radius, tapering, rising at its origin and diving at its end |
| `groove(F, points, r, { depth = 0.5, step = 1 })` | A groove cutter that follows the surface, sunk by `depth · r`, thinning at both ends |
| `tissueCss(palettes)` | CSS for tissue tokens in both themes and the `[data-tissue]` mappings |
| `run(spec)` | The whole organ page: plinth, collar and post, views in parallel processes, audit, crossfade card. See [Examples](Examples#the-shared-builder) |

```js
const ARTERY = cutVessel([G.add3(HILUM_C, [0, 3, 6]), G.add3(HILUM_C, [-12, 4, 9]), G.add3(HILUM_C, [-30, 6, 10])].map(W), 3.4, 3.2, "oxy");   // kidney
```
