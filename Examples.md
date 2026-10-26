# Examples

*English · [Español](Examples-es)*

specimen ships four organ examples and keeps Anatomy's machine examples as the reference for mounts and instruments. Every example is a Node build script that writes standalone pages next to itself; the built pages are committed, and the light organ pages are copied to the [demo site](https://julianolarteramos.github.io/specimen/).

## The organs

| | Example | Views | Page (light) | Live |
|---|---|---|---|---|
| ![Heart](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart.webp) | **[Heart](Example-Heart)**, Fig 1. The reference: chambers, draped auricles, great vessels with cut ends and lumens, coronary arteries; a beating model and a bpm readout | 15°, 45°, 75°, 105°, four-chamber cut, pericardium (6) | 556 KB | [heart.html](https://julianolarteramos.github.io/specimen/heart.html) |
| ![Kidney](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp) | **[Kidney](Example-Kidney)**, Fig 2. A left kidney with its adrenal gland, whole and in coronal section | front, turned 50°, coronal section (3) | 219 KB | [kidney.html](https://julianolarteramos.github.io/specimen/kidney.html) |
| ![Brain](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/brain.webp) | **[Brain](Example-Brain)**, Fig 3. The left half of a brain: gyri and sulci, the lateral fissure and the central sulcus, the cerebellum and the brainstem | lateral, from the front, from behind (3) | 335 KB | [brain.html](https://julianolarteramos.github.io/specimen/brain.html) |
| ![Liver](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/liver.webp) | **[Liver](Example-Liver)**, Fig 4. Lobes, falciform ligament, gallbladder, the porta vessels and the inferior vena cava | front, from the right, from behind (3) | 171 KB | [liver.html](https://julianolarteramos.github.io/specimen/liver.html) |
| ![Endocrine system](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/endocrine.webp) | **[Endocrine system](Example-Endocrine)**, Fig 5. The endocrine system in a half torso cut on the coronal plane, with the stress response on a loop: adrenaline fast, cortisol slow, and the cortisol brake. English and Spanish pages | 5 turned views | about 990 KB | [endocrine.html](https://julianolarteramos.github.io/specimen/endocrine.html) · [endocrine-es.html](https://julianolarteramos.github.io/specimen/endocrine-es.html) |
| ![Central nervous system](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/nervous-system.webp) | **[Central nervous system](Example-Nervous-System)**, Fig 6. A brain and spinal cord in 34 parts that hide, fade, isolate, pull apart, peel and cut. Lives in [its own repository](https://github.com/julianolarteramos/sistema-nervioso-central) | 10 | [Live](https://julianolarteramos.github.io/sistema-nervioso-central/) |

Sizes are those printed by the build scripts (1 KB = 1024 bytes) for the committed light pages at `19c9787`. Every view of every organ is audited in organic mode, and the committed pages are rebuilt and compared byte for byte in CI.

### Build

```sh
node examples/heart/build.mjs [--light] [--audit] [--quick] [--view=<key>]
node examples/kidney/build.mjs [--light] [--audit] [--quick] [--view=<key>]
node examples/brain/build.mjs  [--light] [--audit] [--quick] [--view=<key>]
node examples/liver/build.mjs  [--light] [--audit] [--quick] [--view=<key>]
```

The heart takes several minutes per theme; the other organs take seconds to a minute. Flags are explained in [Getting started](Getting-started#building-the-shipped-examples).

### Which one to read first

- **To learn the API in the fewest lines:** [Kidney](Example-Kidney) (96 lines): a field, a section, cores and the shared builder.
- **For surface vessels, draped appendages, a section with valves and a membrane:** [Heart](Example-Heart) (`geometry.mjs`, 175 lines).
- **For a hand-written field (procedural folds) and page-weight tuning:** [Brain](Example-Brain).
- **For sharp borders from planes, ligaments on the surface, and exact tissue boundaries:** [Liver](Example-Liver) (`model.mjs`).

## The shared builder

The kidney, brain and liver are built by one function, `run(spec)` in `examples/shared/specimen.mjs`. The heart predates it and has its own `build.mjs`, which does the same things.

```js
run({
  self: fileURLToPath(import.meta.url),
  here: dirname(fileURLToPath(import.meta.url)),
  name: "kidney", prefix: "kidney", fig: "Fig 2", title: "Kidney",
  aria: "Model of a left kidney with its adrenal gland: left and right arrows change the view",
  width: 520, height: 600,
  plinth: { r: 36, h: 9 },
  post: { at: [POST_AT[0], POST_AT[1]], r: 2.8, sink: 5 },
  mountOn: KIDNEY_FIELD,
  bounds: KIDNEY_FIELD.bounds,
  centre: W(at(0, 2)),
  tissue: Object.fromEntries(Object.keys(palettes).map((name) => [name, name])),
  paint: { base: "cortex", banded: ["cut", "medulla", "pelvis", "fat", "medulla-ad", "gland"], quiet: ["pelvis", "fat"] },
  css: tissueCss(palettes),
  keys: [ /* legend */ ],
  caption: "A classroom model of a left kidney with its adrenal gland. ...",
  views: [
    { key: "front", name: "Front", azimuth: 20, field: KIDNEY_FIELD, say: "left kidney · front", label: "..." },
    { key: "side", name: "Turned", azimuth: 70, field: KIDNEY_FIELD, say: "left kidney · turned 50°", label: "..." },
    { key: "cut", name: "Coronal section", azimuth: 20, field: KIDNEY_CUT, square: true, say: "coronal section", label: "..." },
  ],
});
```

What it does, per view, in a child process (`--child=<key>,<out.json>`):

1. Fits the camera to the plinth and the field's bounds at the view's azimuth (elevation 24° unless the view sets one).
2. Records the plinth (`stand.plinth`, ground), the collar and a post that rises into the organ by `post.sink`, declared as a blend.
3. Paints the field with the shared defaults (`cell 0.4`, `coarse 2`, `smooth 0.5`, `toneSmooth 0.5`, `jump 3.5`, `tones: "overlay"`), merged with `spec.paint` and the view's own `paint`, and records it with `A.field`.
4. Paints any `extras` (further fields, or veils with `veil: { opacity }`).
5. Settles, sorts and writes the SVG with `compactSvg(..., { tolerance: 0.3 })`; with `--audit`, audits in organic mode and returns the report.

The parent runs all views in parallel, prints `view <key>: N items · N rays · N KB · N s` for each (and the audit report), then writes the card: the stacked views, the view dots (square for `square: true`), the legend `keys`, the caption, the inlined kit and `shared/live.js`.

## The machine examples

Kept from Anatomy, unchanged in substance, as the reference for mounts, instruments and the kit's other parts:

| Example | What it shows |
|---|---|
| `dial-indicator` | The smallest framework-free figure: a dial gauge on a stand over gauge blocks |
| `desk-computer` | A desk computer |
| `arcade-cabinet` | An arcade cabinet with its side panel off; printable sheets |
| `push-button` | A push button; printable sheets and a PDF button on the card |
| `raptor-engine` | A rocket engine with a WebGL exhaust shader; printable sheets |
| `ripple-tank` | A ripple tank with WebGL water |
| `test-rig`, `spot-plate` | React components (no build script) |

![Dial indicator](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/dial-indicator.webp)

They build the same way (`node examples/dial-indicator/build.mjs [--light] [--audit]`), and CI rebuilds them all.

## Elsewhere

- The [endocrine system talk](Case-study-endocrine-system-talk) is a larger specimen built outside the repository: half a torso with brain, glands, heart, kidneys, vessels and nerves, reusing the heart's parts with `B.place`.
