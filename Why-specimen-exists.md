# Why specimen exists

specimen started as a class project: a 15-minute talk on the endocrine system and its links to the central and peripheral nervous systems (*Neurofisiología*, Psychology, U de Colombia), built as one interactive figure with [Anatomy](https://github.com/wheresryan22/anatomy) by Ryan ([@wheresryan22](https://github.com/wheresryan22)). The talk went through three versions; the full story is in [Case study: endocrine system talk](Case-study-endocrine-system-talk).

Anatomy did what it was designed to do. The first figure (v1, a "neuroendocrine board") was a well-formed Anatomy figure, but every organ in it was a machine part: glands mounted as instruments, blood as pipes, nerves as cables, negative feedback as a thermostat.

## What pushes Anatomy towards machines

Three layers of Anatomy pull the same way. None of them is a bug; each is a design choice for drawing machines.

| Layer | Where | What it does to an organ |
|---|---|---|
| **Doctrine** | `SKILL.md`, "The object is the explanation"; `references/craft.md` | It asks for a recognisable machine made of many small, precise parts. The vocabulary is a workshop's: base plates on feet, rails, knurled knobs, dial gauges. |
| **Primitives** | `kit/iso-kit.mjs` (floor outlines extruded straight up), `kit/lathe.mjs` (bodies of revolution), `kit/tube.mjs` (pipes and cables) | A kidney, a pancreas or a brain hemisphere is neither extruded nor turned, and the kit has no free-form surface. |
| **Checks** | `kit/audit.mjs` | Tube ends must land on a flange, port or other mount; every solid must connect to a support; pipes keep clearance from everything except their own connections; depth order is solved between nearly convex parts. Vessels drawn this way read as plumbing, and organs that wrap each other are hard to order. |

## What unmodified Anatomy could still do

The second version (v2) kept the skill unchanged and moved the subject instead of fighting the doctrine. The "real physical object" became a classroom anatomy model: half a plastic torso, cut on the coronal plane, on a stand. It passed the audit and the line check with no exceptions.

- **Organs** were bodies of revolution and capsules with analytic profiles. The brain was a dome with a flat medial face and fading sulci; the thyroid was two capsules and an isthmus on a ringed trachea; the heart was a beating teardrop; the adrenals were shown in section with cortex and medulla; the lungs and liver were flat inlays.
- **Vessels and nerves had no flanges.** Each met its organ along the surface normal, sunk just far enough, which satisfies the `terminals` check. At every branch a junction ball about the vessel's own thickness let the painter's order between trunk and branch resolve.
- **Organs that floated** were held by a vessel that exists anatomically: the splenic artery carries the pancreas.
- **Rotation came from build-time views.** The kit camera accepts an `azimuth`. Seven views from 32° to 92°, each audited on its own, swap with a crossfade. For a half torso the useful range is about ±30° around the default: beyond that, the cut face is seen edge-on, or the medial face of the brain.

The result read as a **teaching toy, not an atlas**. The brain had sulci but no gyri in relief, the adrenal looked like a small house, the pituitary was enlarged and the amygdala and pineal were moved to the surface so they could be seen, the vessel network was simplified, and the small glands were about 20 px across in the full view.

## The decision

Organs that read as organs needed changes in all three layers at once: a free-form primitive, an audit that accepts organic contacts, and a doctrine about specimens instead of machines. Two routes were weighed:

1. **A variant of the skill**, with a new organic primitive (implicit surfaces that fuse ellipsoids and capsules, shaded by the normal), a field kind and an organic mode in the audit, and a "specimen or anatomical model" register in the doctrine.
2. **Existing anatomical material**: real 3D models or illustration libraries under open licences, with the presentation layer reused and only the figure swapped.

The first route was taken, as a separate fork rather than edits to Anatomy, so that Anatomy keeps its identity and its machine checks. The fork kept Anatomy's camera, renderer, card, line check and audit, and added:

- free-form organic fields, `kit/blob.mjs` ([Kit reference: blob](Kit-reference-blob));
- a `field` shape kind and an organic mode in the audit ([Kit reference: audit in organic mode](Kit-reference-audit-organic-mode));
- a field splitter for painter's order ([Field splitter](Field-splitter)), sections with cut-face tissues and veils for membranes ([Sections and veils](Sections-and-veils));
- a doctrine built around the specimen, the anatomical teaching model, as the physical object ([Doctrine](Doctrine)).

It also removed what an organ fork does not need: Anatomy's 3D `turn` mode (beta, convex parts only), replaced by pre-built audited views, and the publisher for the Anatomy community gallery.

Version 3 of the class talk is drawn with specimen. Anatomy remains the right tool for machines, and is credited throughout; its MIT licence and copyright notice are kept ([Credits and license](Credits-and-license)).
