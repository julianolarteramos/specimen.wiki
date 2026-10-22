# Known limits

What specimen does not do, or does only approximately. The first group is from the README; the rest come from the code and the examples.

## By design

- **A teaching model, not an atlas.** Surfaces and colours are simplified on purpose, and the figures are not a medical reference. What a model simplifies should be said in its caption (`SKILL.md`).
- **Views are pre-built, not free 3D.** Each view is a separate SVG of about 35–125 KB; a page with three to six views weighs 170–560 KB. Turning steps between views with a crossfade. Anatomy's 3D `turn` mode (beta, convex parts only) was removed in favour of audited views.
- **Not a chart library.** No axes or data plots; numbers appear as a live readout driven by a model.
- **No runtime geometry.** All ray marching happens at build time. A page cannot cut a new section or change a view's angle; each section or angle is another view.

## In the shipped examples

- **The brain's gyri are procedural.** They come from a band-limited noise field carved into the cortex; only the lateral fissure and the central sulcus are placed anatomically. The pattern of the other folds is not a real brain's. Its medial face is a flat plane.
- **The liver's visceral face is simplified.** It is a single plane that meets the front of the liver at the sharp inferior border. The porta with its vessels, the gallbladder in its fossa and the inferior vena cava in its groove are there, and the caudate lobe is a single swelling; the impressions of neighbouring organs, the quadrate lobe and the fissures of the visceral face are not modelled. No hepatic veins.
- **The kidney** has six pyramids drawn as round cones, no vessels inside the section, no capsule or perirenal fat, and an adrenal made of two ellipsoids.
- **The heart** has four coronary branches, no cardiac veins, two leaflets per valve in the section, and a pericardium that is one grown surface clipped by a plane.
- **The example pages are in English.** Their titles, hints, legends and captions come from each build script and can be translated there.
- **There is no organ example in React.** The React components (`kit/react/`, `examples/test-rig`, `examples/spot-plate`) are Anatomy's machines; the organ examples are framework-free pages.
- **There are no printable sheets for organs.** `scripts/print.mjs` prints any built figure from CSS selectors, but only the machine examples ship a `sheet.mjs`.

## Build and tooling

- **Builds are slow.** Every view is ray-marched at build time: the heart takes several minutes per theme. Use `--quick` and `--view=<key>` while iterating ([Performance and page weight](Performance-and-page-weight#build-time)).
- **Committed pages are platform-sensitive.** CI compares rebuilt pages byte for byte; on macOS one machine example (the Raptor engine) rebuilt one line differently, so CI runs on Ubuntu, where the pages are built ([Verification](Verification#continuous-integration)).
- **The line-end check sees one view at a time.** Hidden views are skipped; drive the page to each view to check it ([Verification](Verification#line-ends)).
- **The audit is not in CI.** It runs on the author's machine and inside the skill's workflow.
- **Headless Chrome is required for the checks.** In sandboxed agents (Codex) it may be blocked; on Linux distributions that Playwright does not support, point `CHROME_PATH` at an existing binary ([FAQ and troubleshooting](FAQ-and-troubleshooting#chrome-not-found)).

## In the skill's own files

- `evals/evals.json` still holds Anatomy's five machine prompts (a rate limiter, connection pooling, a CDN, a Bunsen burner, an espresso machine); there are no organ evals yet.
- `references/verify.md` is Anatomy's checklist for machines; the organ-specific review questions are in `SKILL.md`, step 10.
- `SKILL.md` gives rough times per size (a Figure "about an hour or two"), while the changelog keeps Anatomy's note that a Figure no longer quotes a time.

## Larger specimens

A whole system is possible (the [endocrine talk](Case-study-endocrine-system-talk) is half a torso), but it is an Epic: many fields per view, long builds, and a page of about 2.9 MB for seven views. The skill proposes a smaller Hero first.
