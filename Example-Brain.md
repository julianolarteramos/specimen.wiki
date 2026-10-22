# Example: Brain

`examples/brain/build.mjs` · Fig 3 · [live page](https://julianolarteramos.github.io/specimen/brain.html) · back to [Examples](Examples)

A classroom model of the left half of a brain, seen from the left: frontal, parietal, occipital and temporal lobes with gyri and sulci, the lateral fissure and the central sulcus, the cerebellum with its folia, and the brainstem.

![A model of the left half of a brain seen from the left](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/brain.webp)

## Views

| Key | Name | Azimuth | Size (light) |
|---|---|---|---|
| `lateral` | Lateral | 45° | 94 KB |
| `front` | From the front | 15° | 93 KB |
| `back` | From behind | 75° | 98 KB |

Card 600 × 540, elevation 24°. Page 335 KB (117 KB gzipped).

## How it was built

### Lobes and the medial plane

```js
const MAIN = B.ellipsoid(W([0, 30, 10]), [78, 33, 52], { axes: AX, ...grey });
const FRONTAL = B.ellipsoid(W([44, 30, 6]), [40, 31, 46], { axes: AX, ...grey });
const OCCIPITAL = B.ellipsoid(W([-58, 28, 4]), [28, 26, 34], { axes: AX, ...grey });
const TEMPORAL = B.ellipsoid(W([12, 32, -28]), [46, 27, 20], { axes: [Wd([1, 0, 0.12]), Wd([0, 1, 0])], ...grey });
const HEMISPHERE = B.clip(B.blend(14, MAIN, FRONTAL, OCCIPITAL, TEMPORAL), W([0, -1, 0]), Wd([0, -1, 0]), 3);
```

Four lobes blended with `k = 14`, clipped flat on the medial plane with a 3-unit fillet. The frame mirrors x (`W = ([x, y, z]) => [-x * L[0] + y * A[0], ...]`) so the frontal pole is at positive x in the model's own coordinates.

### Gyri: a band-limited field

The folds are not modelled one by one. A hand-written field sums seven plane waves with random directions and wavenumbers between 0.2 and 0.26 (wavelengths of about 24–31 units), normalised by √7, and thresholds it into a band pattern:

```js
let seed = 11;
const random = () => ((seed = (seed * 16807) % 2147483647) - 1) / 2147483646;
const WAVES = Array.from({ length: 7 }, () => {
  const z = random() * 2 - 1;
  const t = random() * Math.PI * 2;
  const k = 0.2 + random() * 0.06;
  return [Math.sqrt(1 - z * z) * Math.cos(t) * k, Math.sqrt(1 - z * z) * Math.sin(t) * k, z * k, random() * Math.PI * 2];
});
const gyri = (p) => {
  let n = 0;
  for (const [a, b, c, phase] of WAVES) n += Math.sin(a * p[0] + b * p[1] + c * p[2] + phase);
  n /= Math.sqrt(WAVES.length);
  return Math.max(Math.abs(n) - 0.2, -(BASE.value(p) + 3.4));
};
const FOLDS = B.custom(gyri, { bounds: BASE.bounds, L: 1 });
```

- `Math.abs(n) − 0.2` is negative along thin bands where the noise crosses zero: those bands are the sulci.
- `max(…, −(BASE + 3.4))` limits the cutter to a shell 3.4 units under the surface, so it carves grooves, not tunnels.
- The seed is fixed, so the pattern and the page are identical on every build.
- `L: 1` is declared; each wave's gradient is at most its wavenumber, and the sum over √7 stays under 1, so the audit's Lipschitz check passes.

The named sulci are grooves that follow the surface (`groove` from the shared helpers): the lateral fissure (radius 4.2, sunk 0.45 of its radius) and the central sulcus (radius 2.4, sunk 0.2):

```js
const NAMED = [
  sulcus([[44, -16], [24, -9], [4, -2], [-14, 4], [-30, 14]], 4.2, 0.45),
  sulcus([[-6, 60], [-3, 46], [3, 30], [9, 14], [13, 2]], 2.4, 0.2),
];
```

### Cerebellum and brainstem

The cerebellum is an ellipsoid carved by a sinusoidal folia field, again limited to a shell; the brainstem is a tapered capsule clipped flat at its lower end.

```js
const folia = (p) => Math.max(Math.abs(Math.sin(0.62 * (p[2] - ZC) + 0.08 * (p[0] + p[1]))) * 1.4 - 0.32, -(CEREBELLUM_FIELD.value(p) + 2.2));
const CEREBELLUM = B.carve(CEREBELLUM_BODY, B.custom(folia, { bounds: CEREBELLUM_FIELD.bounds, L: 1 }), 0.5);
const STEM = B.clip(B.capsule(W([-6, 10, -22]), W([-14, 8, -80]), 11, 9, { mat: "stem" }), W([-14, 8, -78]), Wd([-0.14, -0.03, -1]), 0.4);
const BRAIN = B.blend(4, B.carve(B.carve(HEMISPHERE, FOLDS, 1.2), B.union(...NAMED), 1), CEREBELLUM, STEM);
export const BRAIN_FIELD = B.field(BRAIN, { name: "brain", mix: { pairs: [["cortex", "stem"], ["cortex", "cerebellum", { steps: 0, width: 1, bias: 0 }]], width: 6, steps: 2, bias: 0 } });
```

### Paint: tuned for page weight

```js
paint: { base: "cortex", jump: 5, toneSmooth: 2.5, lineSmooth: 0.2 }
```

The folds produce many tone rings and contours. Raising the tone-ring tolerance to 2.5 and the contour tolerance to 0.2 px took the views from about 180–200 KB to 93–98 KB, and the page from 603 to 335 KB, with the same gyri and sulci at 1× and 4× (commit `91e7695`). `jump: 5` keeps shallow folds from drawing contour lines.

### Tissues and mount

Three tissues: `cortex`, `cerebellum` (slightly darker) and `stem`. Plinth radius 40, height 9; a post of radius 3.2 at `W([-14, 8, 0])`, 6 units into the brain.

## Decisions

- **The left half of a brain**, seen from the left, so the lateral surface with its two landmark sulci faces the reader in every view.
- **Procedural gyri** instead of hand-placed folds: the reader needs to see a folded cortex, and the two named sulci carry the anatomy that is taught.
- **A legend that names the central sulcus as the accent**, between the motor and the sensory strip.

## Limits

- **The gyri are procedural.** Only the lateral fissure and the central sulcus are placed anatomically; the pattern of the other folds is not a real brain's.
- The medial face is a flat plane (the model is a half, not a sagittal section with its structures).
- No vessels, meninges or cranial nerves.

See also [Known limits](Known-limits) and, for a brain with a didactic medial face, the [endocrine talk](Case-study-endocrine-system-talk#v3-drawn-with-specimen).
