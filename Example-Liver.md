# Example: Liver

`examples/liver/` · Fig 4 · [live page](https://julianolarteramos.github.io/specimen/liver.html) · back to [Examples](Examples)

A classroom model of a liver: the large right lobe and the left lobe tapering to the left, divided by the falciform ligament running down to the notch in the sharp inferior border, the gallbladder in its fossa with the fundus just below the border, the bile duct, hepatic artery and portal vein at the porta, and the inferior vena cava in its groove at the back.

![A liver model seen from the front](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/liver.webp)

## Files and views

| File | Role |
|---|---|
| `model.mjs` (137 lines) | The geometry: `LIVER_FIELD`, `LIVER_ONLY`, `W`, `surface`, `lobeVolumes` |
| `build.mjs` (44 lines) | Palettes, legend, caption, views, through the shared builder |

| Key | Name | Azimuth | Size (light) |
|---|---|---|---|
| `front` | Front | 55° | 39 KB |
| `right` | From the right | 100° | 36 KB |
| `back` | From behind | −120° | 45 KB |

Card 600 × 520, elevation 24°. Page 171 KB (51 KB gzipped), the lightest organ page.

## How it was built

### Lobes

```js
const RIGHT = blob([-48, -4, -12], [54, 56, 60]);
const DOME = blob([-14, -10, 12], [58, 46, 34]);
const LEFT = [
  [18, -6, 17, 26, 25, 13],
  [42, -6, 21, 22, 19, 7.5],
  [62, -4, 23, 16, 13, 4.5],
  [80, -2, 24, 8, 7, 2.2],
].map(([l, a, s, rl, ra, rs]) => blob([l, a, s], [rl, ra, rs]));
const CAUDATE = blob([-8, -36, -8], [12, 10, 16]);
const BODY = B.blend(22, RIGHT, DOME, ...LEFT, CAUDATE);
```

A thick right lobe, a dome that carries the diaphragmatic surface over to the left, and a left lobe of four shrinking ellipsoids that thins and tapers to a point, all blended with `k = 22`. The liver's mass is shifted 22 units so it sits over the plinth.

`lobeVolumes()` counts grid cells on either side of the falciform ligament: the right lobe is about 4.8 times the left by volume (84,552 against 17,642 cells at step 2).

### A sharp inferior border from two planes

```js
const ANTERIOR = B.halfspace(W(BORDER_AT), dir(across(0.68, -0.73)));
const VISCERAL = B.halfspace(W(BORDER_AT), dir(across(-0.36, -0.93)));
const SHAPED = B.intersect(2.5, B.intersect(16, BODY, ANTERIOR), VISCERAL);
```

Both planes contain the border line (`BORDER = unit([1, −0.06, 0.34])` through `BORDER_AT`), so the anterior and visceral surfaces meet along it. The anterior plane is blended in with `k = 16` (a rounded front), the visceral one with `k = 2.5` (a sharp edge).

### Falciform and round ligaments

```js
const NOTCH = B.capsule(G.add3(NOTCH_AT, dir([0, 6, -2])), G.add3(NOTCH_AT, dir([0, -8, 2])), 3.6, 1.6);
const NOTCHED = B.carve(SHAPED, NOTCH, 2.2);
const fold = Array.from({ length: 22 }, (_, i) => { /* walk out of the surface from a hub, 22 directions */ });
const FALCIFORM = B.vessel(spline(fold, 1.5), (t) => 0.8 + 0.35 * Math.sin(Math.PI * Math.min(1, t * 1.1)), { mat: "ligament" });
const TERES = B.vessel(spline(teresPath, 1.5), (t) => 1.6 - 0.4 * t, { mat: "ligament" });
```

The notch is carved into the border; the falciform ligament is a low fold traced on the surface from the top of the liver down to the notch, and continues as the round ligament through the notch and back under the liver. `surface(F, from, toward)` walks out of the field along a direction and projects onto the surface with `onSurface`.

### Gallbladder, porta and inferior vena cava

```js
const GALL = B.blend(4, B.ellipsoid(..., { axes: gbAxes, mat: "bile" }), B.capsule(W(GB_NECK), W([-5, -9, -8]), 4.6, 3, { mat: "bile" }));
const DUCT = cutVessel(down([-9, -6, -6], [-11, -3, -32]).map(W), 3, 2.8, "bile");
const ARTERY = cutVessel(down([5, -8, -6], [7, -8, -27]).map(W), 2.4, 2.2, "oxy");
const PORTAL = cutVessel(down([-2, -16, -4], [-1, -14, -34]).map(W), 6.4, 6, "portal");
const IVC = B.union(cutVessel(...upward, 10, 9.7, "deoxy"), cutVessel(...downward, 10, 9.7, "deoxy"));
const GROOVE = B.capsule(W([IVC_L, IVC_A, 50]), W([IVC_L, IVC_A, -40]), 10.3, 10.3);
```

At the porta the bile duct is in front on the right, the hepatic artery in front on the left and the portal vein behind, all leaving downward and cut short. The cystic duct joins the gallbladder neck. The inferior vena cava runs straight in a groove carved in the back of the liver, cut short above and below.

### Exact tissue boundaries: the liver as one leaf

```js
const LIVER = B.carve(NOTCHED, GROOVE, 1.5);
export const LIVER_ONLY = B.field(LIVER);
const PARENCHYMA = B.custom((p) => LIVER_ONLY.value(p), { bounds: LIVER_ONLY.bounds, mat: "liver" });
const ORGAN = B.blend(1.5, B.blend(3, B.blend(1.2, PARENCHYMA, FALCIFORM, TERES), GALL, CYSTIC, PORTAL, ARTERY, DUCT), IVC);
```

The whole carved and intersected liver is wrapped as a single `custom` leaf. Its distance is then exact at its surface, so the ligament, gallbladder and vessel tissues end where their own surfaces leave the liver's, instead of where one of the liver's many ellipsoids happens to be nearest.

```js
mix: { pairs: [["liver", "portal"], ["liver", "deoxy", { steps: 1, width: 2, bias: 0 }], ["liver", "oxy"],
  ["liver", "bile", { steps: 2, width: 3, bias: 0 }], ["liver", "ligament", { steps: 1, width: 1.2, bias: 0 }]], width: 7, steps: 3, bias: 2 }
```

### Paint

```js
paint: { base: "liver", banded: ["bile", "oxy", "ligament"], quiet: ["bile", "oxy", "ligament"] }
```

The ligament has its own banded tone, so the falciform reads as a fold while the tone bands of the liver run on across it.

## Decisions, from the history

The first liver (commit `20f6a90`) had its lobes cut by two planes into a sharp inferior border, the falciform ligament, gallbladder, porta vessels and the inferior vena cava. It was remodelled in `d778220`: the geometry moved to `model.mjs`; the right lobe became about 4.8 times the left; the falciform became a low fold with its own tone continuing as the round ligament; the liver became one exact leaf; the porta order was fixed (duct anterior-right, artery anterior-left, portal vein posterior); the inferior vena cava was straightened in its groove; the views became front, right and behind.

## Limits

- **The visceral face is simplified.** It is a single plane that meets the front of the liver at the sharp inferior border. The porta with its vessels, the gallbladder in its fossa and the inferior vena cava in its groove are there, and the caudate lobe is a single swelling; the impressions of neighbouring organs, the quadrate lobe and the fissures of the visceral face are not modelled.
- The hepatic veins are not modelled; the vena cava is a straight cut tube.
- The demo index labels the liver's views "front · from the right · from the left"; the third view is from behind (azimuth −120°).

See also [Known limits](Known-limits).
