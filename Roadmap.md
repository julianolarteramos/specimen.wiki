# Roadmap

Candidate work, not commitments. Every item comes from a limit stated in the README, a gap visible in the code or the docs, or a lesson from the [endocrine talk](Case-study-endocrine-system-talk). Nothing here is scheduled; open an issue before starting anything larger than a fix ([Contributing](Contributing)).

## Anatomy of the examples

| Item | Grounded in |
|---|---|
| Place more of the brain's sulci anatomically (precentral and postcentral, parieto-occipital, superior temporal), keeping the procedural field only for minor folds | README limit: "only the lateral fissure and the central sulcus are placed anatomically" |
| Model the liver's visceral face: impressions of neighbouring organs, the quadrate lobe, the fissures | README limit on the visceral face |
| Hepatic veins into the inferior vena cava | Not modelled in `examples/liver/model.mjs` |
| A brain view with a didactic medial face (corpus callosum, thalamus, hypothalamus, pituitary) as an example | Built in the endocrine talk v3, not in the repository |
| A whole-system example at Hero scale, reusing the organs with `B.place` | `B.place` and `HEART_PARTS` exist for this (commit `57f4ddc`); v3 shows it works |

## Skill files

| Item | Grounded in |
|---|---|
| Organ evals in `evals/evals.json` (prompts and what a good answer contains) | The five evals are Anatomy's machine prompts |
| An organ section in `references/verify.md`: 4× close-up targets for vessels, cut ends, grooves and joins; driving every view through the line check | `verify.md` is machine-oriented; organ questions live only in `SKILL.md` step 10 |
| Make the size-estimate wording in `SKILL.md` and `CHANGELOG.md` agree | `SKILL.md` gives times per size; the changelog says a Figure no longer quotes one |
| Translations of the example pages' strings | README limit: "The example pages are in English" |

## Tooling

| Item | Grounded in |
|---|---|
| A line-end check over every view of a crossfade card in one command | `lines.mjs` checks the visible view only; other views need a `drive.mjs` session |
| Run the organic audit in CI for the organ examples | CI rebuilds and compares pages but does not pass `--audit` |
| Printable sheets (`sheet.mjs`) for an organ | `print.mjs` works from selectors; only machine examples ship a sheet |
| A React organ example | The React examples are machines |
| Faster builds for large specimens | The heart takes minutes per theme; the endocrine talk's seven views are far heavier |

## Housekeeping

| Item | Grounded in |
|---|---|
| `docs/index.html` labels the liver's views "front · from the right · from the left"; the third is "from behind" | `examples/liver/build.mjs`, view `back` at −120° |
| `CHANGELOG.md` repeats the specimen entry about contour simplification under 1.1.0 and 1.0.0, which are Anatomy's releases | The entry belongs under `[Unreleased]` only |
| `references/verify.md` refers to "Every creation is highly detailed", a heading of Anatomy's `SKILL.md`; specimen's says "Every specimen is detailed and true" | Stale cross-reference |
