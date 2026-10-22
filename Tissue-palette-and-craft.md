# Tissue palette and craft

How a specimen is coloured, shaded and moved: tissue tokens, accents, graded joins, seams, the two themes, and motion (the heartbeat model and the view crossfade).

## Tissue tokens

Every tissue is a five-step ramp of CSS custom properties, per theme:

```text
--tissue-<name>-0   darkest band
--tissue-<name>-1
--tissue-<name>-2
--tissue-<name>-3
--tissue-<name>-4   top (lightest)
```

A tissue is applied with `[data-tissue="<name>"]`, which maps the ramp onto the kit's own shade tokens. `fieldSvg` writes `data-tissue` on each tissue layer, so the kit CSS paints it:

```css
.iso [data-tissue="muscle"]{--anatomy-shade-0:var(--tissue-muscle-0);--anatomy-shade-1:var(--tissue-muscle-1);
  --anatomy-shade-2:var(--tissue-muscle-2);--anatomy-shade-3:var(--tissue-muscle-3);--anatomy-top:var(--tissue-muscle-4)}
```

The organ examples write this CSS with `tissueCss(palettes)` from `examples/shared/specimen.mjs`:

```js
const palettes = {
  cortex: { light: ["#c98a7e", "#d29589", "#daa196", "#e2aea4", "#eabdb4"], dark: ["#4a2a25", "#522f2a", "#5a342e", "#623932", "#6b3f38"] },
  medulla: { light: ["#94473c", "#9c5045", "#a4594e", "#ac6257", "#b46b60"], dark: ["#451c17", "#4c201b", "#53241f", "#5a2823", "#612c27"] },
  // ...
};
run({ ..., tissue: Object.fromEntries(Object.keys(palettes).map((name) => [name, name])), css: tissueCss(palettes) });
```

`tissueCss` emits `.iso{...dark tokens}`, `.iso[data-theme="light"]{...light tokens}` and one `[data-tissue]` rule per tissue. The heart writes the same rules by hand in `examples/heart/heart.css`.

### The tissues in the examples

| Example | Tissues |
|---|---|
| Heart | `muscle`, `oxy` (aorta, pulmonary veins), `deoxy` (venae cavae, pulmonary trunk), `coronary`, `cut`, `valve`, `endo`, `veil` |
| Kidney | `cortex`, `oxy`, `deoxy`, `pelvis`, `gland` (adrenal cortex), `cut`, `medulla`, `fat`, `medulla-ad` |
| Brain | `cortex`, `cerebellum`, `stem` |
| Liver | `liver`, `bile`, `portal`, `oxy`, `deoxy`, `ligament` |

### Sober tissues, one accent

- Keep tissues sober and close in luminance. Colour is the subject only for blood (arterial red, venous blue) and for the accent.
- **One accent**: the structure the reader should follow keeps its own saturated tones in both themes. Name it in `banded` (it keeps its four tones instead of the shared white veils) and in `quiet` (it draws no crease lines). In the heart that is `coronary`; cut faces, valves and the endocardium are banded too, because white veils would wash them out.
- The card's legend marks the accent with the `lit` key (`{ mark: "lit", label: "Coronary arteries: the heart's own blood supply" }`).

The first look of the coronaries, before `banded`, was "a pale, striped ribbon": white veils over a saturated red. That is anti-pattern I.10 in `craft.md`.

## Graded joins

Where two tissues fuse, the field's `mix` grades them over a band of distance instead of a hard line:

```js
export const MIX = { pairs: [["muscle", "oxy"], ["muscle", "deoxy"], ["muscle", "coronary", { steps: 0, width: 0.3, bias: 0.05 }]], width: 9, steps: 2, bias: 3 };   // heart
```

Three to four steps across eight or nine units read as one fused surface; `bias` pushes the change up the vessel so the organ colour runs over its fillet. `steps: 0` with a small width keeps a crisp edge, for a vessel that lies on the surface. The steps are painted with `color-mix(in srgb, ...)` of the two tissues' tokens (`B.mixStyle`), so they follow the theme with no extra tokens.

## Tone veils

In `tones: "overlay"` mode (every organ example), each tissue is one flat layer and the four light bands are drawn once over all of them as nested white veils (`.sp-tone[data-tone="1..4"]`, fill `--sp-glow`, default white). Their opacities are tokens:

| Token | `FIELD_CSS` default, dark | default, light | Heart override, dark | Heart override, light |
|---|---|---|---|---|
| `--sp-tone-1` | .07 | .25 | .06 | .18 |
| `--sp-tone-2` | .08 | .33 | .07 | .26 |
| `--sp-tone-3` | .09 | .50 | .08 | .36 |
| `--sp-tone-4` | .10 | .45 | .10 | .38 |

The opacities stack: a point in band 4 is under all four veils.

## Base tissue and seams

- **`base`** names a tissue that fills the whole outline under the others (`base: "muscle"`, `"cortex"`, `"liver"`). Without it, abutting tissue layers leave hairlines of background between them; with it, `fieldSvg` needs no underlay.
- **Seams** between tissue layers are optional lines (`paint(..., { seams })`, tone `seamTone`, default `lo`). The organ examples turn them off (`seams: false`) and rely on graded joins; a seam is useful where a boundary is a real edge, such as a suture line on a model.
- **Split seams** (`halfspace(..., { seam: true })`) are a different thing: invisible joins between pieces of one field ([Field splitter](Field-splitter)).

## Light and dark

- **Light ships.** The light page is the one designed first, published and copied to the demo site; the dark page is built from the same script with the same geometry.
- Every colour is a token with a light value and a dark value. No literal colours in a figure's CSS.
- The tone veils are much stronger in light (up to .5) than in dark (about .1): white veils over dark tissue only need a hint.
- Membranes may need a different treatment per theme. The heart's pericardium is a translucent fill in light and a faint ink with a rim-lit outline in dark ([Sections and veils](Sections-and-veils#opacity-range-and-what-the-audit-does-with-veils)).
- The mount (plinth, collar, post) uses the kit's own tones (`tone: "mid"`), so it stays neutral in both themes.

## The mount

From the shared builder, for every organ: a turned plinth from a five-point profile with a 0.6 bevel, a faint engraved ring and four screws on its top, a collar where the post leaves the plinth, and a post that rises until it is inside the organ by `post.sink` units. The post is recorded with `blend: [organ name]`, its declared entry into the organ.

```js
let z = top;
while (spec.mountOn.value([px, py, z]) >= 0 && z < 400) z += 0.05;
const length = z + (post.sink ?? 5) - top - 3.6;
```

`craft.md` I.8 adds that the post must enter where the organ's surface faces away from every view: test positions with `overlapsOf` across all azimuths before building (the heart's post is at `l 10, a −10`).

## Motion

### The heartbeat model

`examples/heart/model.mjs` is a pure module; the page inlines it, and the readout and the motion both read it.

```js
export const REST_BPM = 72;
export const LIMITS = [48, 150];
export const SQUEEZE = 0.014;

export const cycleOf = (bpm) => 60 / bpm;

export function systoleOf(bpm) {
  const cycle = cycleOf(bpm);
  return Math.min(0.45 * cycle, 0.2 + 0.1 * cycle);
}

const bump = (x) => (x <= 0 || x >= 1 ? 0 : Math.sin(Math.PI * x) ** 2);

export function beatAt(time, bpm = REST_BPM) {
  const cycle = cycleOf(bpm);
  const t = ((time % cycle) + cycle) % cycle;
  const systole = systoleOf(bpm);
  const atrial = 0.12 * cycle;
  const ventricle = bump(t / systole);
  const kick = 0.22 * bump((t - (cycle - atrial)) / atrial);
  return { scale: 1 - SQUEEZE * (ventricle + kick), phase: t < systole ? "systole" : "diastole", share: t / cycle };
}
```

At 72 bpm the cycle is 0.833 s and systole 0.283 s, about a third of the cycle, which is what the caption says. The ventricles squeeze by up to 1.4% of scale, and the atria add a kick of 22% of that in the last 12% of the cycle. The page scales the heart's group about its projected centre:

```js
heart.setAttribute("transform", beat.scale === 1 ? "" : `translate(${cx} ${cy}) scale(${beat.scale.toFixed(5)}) translate(${-cx} ${-cy})`);
say(`${VIEWS[current].cut ? "four-chamber cut · " : VIEWS[current].veil ? "pericardium · " : ""}${Math.round(bpm)} bpm · ${beat.phase}`);
```

The readout shows the rate and the phase. The arrow keys up and down change the rate by 6 bpm, clamped to 48–150.

### Views and the crossfade

Rotation is a set of pre-built views. Each view is a full SVG stacked in one grid cell; only the current one is visible:

```css
.sp-stage>svg{grid-area:1/1;opacity:0;transition:opacity .5s var(--anatomy-ease);pointer-events:none}
.sp-stage>svg[data-on]{opacity:1}
@media (prefers-reduced-motion:reduce){.sp-stage>svg{transition:none}}
```

| Input | Effect |
|---|---|
| ← / → | Previous / next view |
| Home | Back to the first (default) view |
| Drag | One view per 70 px of horizontal drag |
| View dots, ‹ › buttons | Go to a view |
| ↑ / ↓ (heart only) | Rate ±6 bpm |
| Idle | A tour advances one view every 6 s; any input pauses it for 9 s |

### Calm, still, offscreen

- **Reduced motion:** no beat (scale 1, phase diastole), no tour, no crossfade transition.
- **Offscreen:** an `IntersectionObserver` (root margin 80 px) stops the animation frame loop and the tour.
- **A few percent of scale:** `craft.md` I.9 asks that motion stays at a few percent about the organ's centre and follows the model.
