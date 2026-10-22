# Performance and page weight

A specimen page carries every view as finished SVG, so its weight is the sum of its views plus the inlined kit. Builds are the slow part: every view is ray-marched at build time. This page has the numbers and the techniques behind them.

All sizes are in KB of 1024 bytes, as the build scripts print them, measured on the committed light pages unless noted.

## Current numbers (`19c9787`)

| Page | Views | Per view (KB) | Page (KB) | Gzipped (KB) |
|---|---|---|---|---|
| Heart | 6 | 78, 79, 65, 66, 126 (cut), 86 (pericardium) | 556 | 175 |
| Brain | 3 | 94, 93, 98 | 335 | 117 |
| Kidney | 3 | 47, 53, 66 (section) | 219 | 60 |
| Liver | 3 | 39, 36, 45 | 171 | 51 |

So a view is about 35–125 KB, and a page with three to six views 170–560 KB. The rest of each page (about 50–60 KB) is the inlined kit runtime, the CSS and the card.

The endocrine talk in the [case study](Case-study-endocrine-system-talk), seven views of a whole torso with dozens of fields each, is about 2.9 MB (0.66 MB gzipped).

## History: the heart page

| Commit | Heart page (light) | Per view | What changed |
|---|---|---|---|
| `c2cf468` | 748 KB, 4 views | 160–188 KB | First heart: four tone bands per tissue, kit polylines |
| `ef012a8` | 371 KB, 4 views | 72–87 KB | Tones as overlay veils, base tissue, cubic ring fitting, compacted paths, faded ends in opacity steps |
| `afe936a` | 488 KB, 5 views | | The four-chamber cut added |
| `099b651` | 601 KB, 6 views | | The pericardium added; the cut rebuilt |
| `20f6a90` | 610 KB, 6 views | | Valves and the higher cut |
| `03a5c77` | 554 KB, 6 views | | Grouped lines, simplified contours, width-aware tone rings |
| `19c9787` | 556 KB, 6 views | 65–126 KB | Tissue by leaf surface (a few pixels differ) |

The first heart page was the "pages of 750 KB" that `craft.md` lists as an anti-pattern; each view then weighed about 170 KB. The page grew again later only because it gained two more views.

The brain, the page with the most folds, was tuned on its own in `91e7695`: views from about 180–200 KB to 93–98 KB, the page from 603 to 335 KB, "with the same gyri and sulci at 1× and 4×".

## Techniques, in order of effect

### 1. Tones as shared veils (`tones: "overlay"`)

In `tones: "layers"` mode every tissue draws its own four band regions. A heart with four tissues and graded joins between them multiplies the number of band rings at every join. In overlay mode each tissue is one flat layer, and the four light bands are drawn once as nested translucent white veils over all tissues (`.sp-tone[data-tone]`). The rings are the same for the whole field, whatever the tissues.

### 2. A base tissue fills the outline

`paint(..., { base: "muscle" })` makes the base tissue fill the whole outline, so the other tissues are drawn on top of it and no underlay is needed, and abutting layers leave no hairlines.

### 3. Rings fitted with cubic segments

Each ring is fitted by `fitRing`: simplified points, with cubic Hermite segments whose tangents come from the dense contour, coordinates rounded to tenths of a pixel, written as relative curves. A ring of hundreds of grid points becomes a handful of `c` segments.

### 4. Width-aware tone rings, and a looser tolerance where it does not show

Tone rings are fitted to a tolerance that follows their width (twice the area over the perimeter, times 0.35), between `smooth` and `toneSmooth`. Broad, soft regions take the looser tolerance; thin slivers of light keep the finer one so they keep their shape. A page with many folds raises `toneSmooth` (the brain uses 2.5) and `lineSmooth` (0.2) to stay near 100 KB a view.

### 5. Grouped lines and simplified contours

`fieldSvg` merges inner lines that share tone, fade step and free end into one `<path>`. Contours and their fade ramps are simplified to `lineSmooth` (0.12 px by default) with a Douglas–Peucker that measures the distance to each chord segment, not to its infinite line, so a contour that hooks back at its end keeps its hook (and the lines snapped to it stay attached, which the line-end check would otherwise catch).

### 6. Faded ends in steps, not gradients

A line that ends on nothing fades out in three short pieces of rising or falling `stroke-opacity` (`data-fade="1..9"` classes in `FIELD_CSS`) instead of one SVG gradient per line.

### 7. Compacted kit paths

The kit's own solids (plinth, collar, post) are polylines. `B.compactSvg` rewrites every `M/L/Z` path in the figure as simplified relative curves, keeping corners sharper than 28°. The shared builder uses `tolerance: 0.3`.

### 8. No contour along vessels

`jump: 3.5` (5 for the brain) means depth differences of one or two vessel radii draw no line. Besides looking right, this removes a contour along every vessel.

## Build time

Painting is the cost: one ray per `cell` (0.4 viewBox units), sphere-traced through the field. What keeps it practical:

| Technique | Where |
|---|---|
| **Coarse to fine.** The grid is marched every `coarse` cells first; cells that are uniform (same tissue, same band, similar depth and normal) are interpolated, and only the rest are probed at full resolution | `paint` |
| **Bisection, not resolution.** Every crossing is located by 7 bisection steps along its cell edge, so the grid can stay coarse while edges are precise | `paint` |
| **Culling subtrees per ray.** Every node has a bounding sphere; for each ray, subtrees it cannot reach are switched off | `field`, `rayMask` (commit `3cba940`) |
| **Balanced vessel trees.** `vessel` groups its cones into nodes of at most six | `vessel` |
| **One process per view.** Views are built in parallel child processes; the parent only assembles | `examples/heart/build.mjs`, `examples/shared/specimen.mjs` |
| **`--quick`** | `cell: 0.7, coarse: 3` while iterating |
| **`--view=<key>`** | Build one view only |

`craft.md` I.3 adds: keep each field to a few thousand primitives at most, and keep lists short.

Rough times from the docs: the heart takes several minutes per theme, the Raptor engine a few minutes, the other examples seconds to a minute. The build prints the time and ray count per view:

```text
$ node examples/kidney/build.mjs --light --audit
view front: 4 items · 457357 rays · 47.4 KB · 23.0 s
view passed
view side: 4 items · 472349 rays · 52.6 KB · 25.4 s
view passed
view cut: 4 items · 694354 rays · 66.0 KB · 15.4 s
view passed
audit passed
wrote kidney-light.html · 219 KB · 3 views · 39.4 s
```

That run was on a 16-thread machine under WSL, with the three views in parallel (about 105 s of CPU time for 39 s of wall time), and it rebuilt the committed page byte for byte. The time printed per view covers building, painting and settling it; the audit runs after it, inside the same total.

## Page-side cost

- Only the current view is visible; the others are stacked with opacity 0 and no pointer events. The crossfade is a 0.5 s CSS opacity transition.
- The heartbeat rewrites one `transform` attribute per frame, on one group; the loop stops offscreen and under reduced motion.
- No WebGL, no runtime geometry: a specimen page costs little to run once loaded.

If a page is too heavy for its host: fewer views, a looser `toneSmooth`/`lineSmooth`, a larger `jump`, or a smaller card. Serve it compressed: these pages gzip to about a third.
