# Doctrine

*English · [Español](Doctrine-es)*

The doctrine is the part of the skill that decides what a figure should be before any code is written. It lives in `SKILL.md` ("The one idea that matters", the workflow and the short craft rules) and in `references/craft.md`, part I ("Specimens"). Part II of `craft.md` is Anatomy's machine craft, kept for mounts and instruments. This page summarises both and says what changed from Anatomy.

## The one idea: the specimen is the explanation

Don't draw a textbook diagram with arrows and labels. Build the real thing a teacher would put on the desk: a model of the organ, at true proportions, with the parts a student must name, mounted the way such models are mounted. The concept is carried by the anatomy itself and by what the figure does.

| Idea to teach | Specimen |
|---|---|
| Two circuits, one pump | A heart model with the aorta and pulmonary trunk leaving it, arteries and veins in their own tissue colours |
| Why the left ventricle works harder | The same heart opened along the four-chamber plane, its thick left wall beside the thin right one |
| Filtering blood into urine | A kidney opened on its coronal plane: cortex, medullary pyramids, calyces, pelvis, ureter, renal artery and vein |
| A stress response | The adrenal gland on the kidney's pole, cut to show cortex and medulla |
| Surface area folded into a skull | A brain hemisphere with deep sulci, the central sulcus and the lateral fissure |

### Two ways it fails

Both were seen while building the fork.

- **A machine with organ names.** Prisms, cylinders and tubes with flanges, glued together, read as plumbing. Organs come from smooth fused fields (`kit/blob.mjs`), never from the lathe and tube parts.
- **A blob.** One smooth shape with a colour and a label teaches nothing. Every organ is built from its real parts (lobes, chambers, grooves, hila, vessels with cut ends), each where it belongs.

### Detailed and true

At 1× the specimen reads at once as that organ, from its silhouette and a few landmarks. At 4× every region still has something true: a groove with its vessel, a cut end with its lumen, a fissure, the seam where two tissues meet. Proportions and positions come from anatomy (sizes in mm as world units, the apex where the apex is), never from what was easy to model. What the model simplifies is said in the caption.

## What a good specimen is

From `craft.md` I.1:

1. **It is that organ at a glance.** Its silhouette and two or three landmarks (an apex, an arch with three branches, a hilum, a lateral fissure) name it before anything is read.
2. **True proportions and relations.** Sizes in mm as world units; which part lies in front, where each vessel enters, how thick each wall is. A teaching model simplifies surfaces and colours, never positions.
3. **Parts a student must name.** Each lobe, chamber, groove and vessel is modelled where it is, with its own tissue; nothing is painted on.
4. **A real mount.** A turned plinth and a rod into the posterior or inferior surface, a dish, a cradle: kit parts, audited, with the rod declared as a `blend` into the organ.
5. **Calm truth in motion.** What moves follows a model (rate, timing), at a few percent of scale.

## The organ parts vocabulary

`craft.md` I.2 maps each anatomical part to the way it is built. The table below is that vocabulary, with where each recipe can be seen in the examples.

| Part | How to build it | Seen in |
|---|---|---|
| Lobe, chamber, body | `B.ellipsoid` and `B.ball` along the organ's own axes, blended with a large `k` (10–18 for heart chambers) | Heart chambers `blend(18/15/9)`; liver lobes `blend(22)` |
| Apex, pole, tip | A ball blended into the lobe with a larger `k`, so the lobe tapers rather than ends | Heart `LV_TIP` |
| Border, margin | The lobe's flattening plus a crease-free blend; a sharp margin is a `B.intersect` with a large ellipsoid or a plane | Liver inferior border (two half-spaces) |
| Groove, sulcus, fissure | A `B.carve` of a thin capsule chain that follows the surface, sunk by half its radius | Brain lateral fissure and central sulcus (`groove`) |
| Appendage (auricle, lobule) | A flattened lobe draped on the surface: a vessel chain projected onto the organ with a large radius and a small lift | Heart auricles (`draped`) |
| Hilum | A shallow carve where vessels enter, the vessels starting inside it | Kidney `HILUM` |
| Surface vessel | A vessel chain on the surface, lifted by its radius, tapering monotonically, diving into the surface over its last tenth | Heart coronaries (`coronary`) |
| Great vessel leaving the specimen | `B.vessel` along a spline, `B.clip` flat at the end, bored with a lumen capsule | `cutVessel` (heart, kidney, liver) |
| Cavity | An ellipsoid cutter inside the organ | Heart four-chamber cut |
| Septum | What two cavities leave between them: carve one cavity by the neighbour's outer surface | Heart `RV_CAVITY` carved by the left ventricle |
| Valve leaflet | A thin flattened ellipsoid in the valve tissue, hinged at the orifice, with `cores` so its cut face keeps its colour | Heart mitral and tricuspid leaflets |
| Papillary muscle, chorda | A tapered capsule from the wall, a thin capsule to the leaflet | Heart `valveSet` |
| Cortex and medulla | An outer field with `cores` that colour the cut face by region | Kidney section |
| Membrane | `B.grow(organ, d)` clipped where vessels leave, drawn as a veil | Heart pericardium |

## Craft rules for organs (short form)

From `SKILL.md`:

- **Fields, not parts.** An organ is one field of fused primitives; separate solids sunk into each other are never an organ.
- **Proportions are anatomy.** Sizes in mm, landmarks where they are; the model may simplify, never relocate.
- **Tissues are sober, one accent.** Each tissue is a five-step token ramp (`--tissue-<name>-0..4`). One accent (the structure the reader should follow) keeps its own tones (`banded`), saturated in both themes.
- **Joins grade.** Where two tissues fuse, `mix` grades them over a band of distance; a hard line at a vessel's root reads as a pipe joint.
- **Vessels are tubes, sampled densely.** Union consecutive cones without smoothing; sample a large vessel every 0.4 units. Surface vessels sit on the surface, taper monotonically and dive in where they end; their origin is hidden under a lobe or rises out of its parent.
- **Cut ends have lumens.**
- **Sections are planes through every chamber**, with walls at their true relative thickness, a cut-face tissue, a darker endocardial rim from `cores` and a clear edge.
- **Membranes are veils**: one tissue, one shine, one outline, an opacity between 0.08 and 0.55, drawn last.
- **Inner contours fade.** Depth jumps under a few units draw no line; the rest snap to the outline or fade where they end.

The craft for mounts and instruments is Anatomy's, unchanged: solids not wireframes, the kit's tone hierarchy, small precise detail, lines that resolve, nothing passing through anything, every crossing in true depth order, smooth shading on curved surfaces. See [Tissue palette and craft](Tissue-palette-and-craft) for colour and motion, and the anti-patterns at the end of this page.

## Sizes of a request

`SKILL.md`, workflow step 1:

| Size | Scope | Rough effort stated in `SKILL.md` |
|---|---|---|
| **Figure** | One organ in one or two views | About an hour or two of build and check |
| **Hero** | One organ with several views, a section and a membrane, or two organs together | 3–6 hours |
| **Epic** | A whole system (a torso, the circulation) | The skill gives the estimate, proposes a Hero, and waits |

## What changed from Anatomy's doctrine

| | Anatomy | specimen |
|---|---|---|
| The one idea | "The object is the explanation": a real machine (a test rig, a dial gauge, a cabinet of drawers, a plotter, a lock) | "The specimen is the explanation": a classroom teaching model of the organ on a real mount |
| Primitives for the subject | Extruded prisms, bodies of revolution, tubes | Signed distance fields: balls, ellipsoids, round cones, vessels, blends, carves, clips (`kit/blob.mjs`) |
| Primitives for the mount | Same | Same (Anatomy's kit, unchanged) |
| Colour | Monochrome tone hierarchy; colour only when colour is the subject | Sober tissue ramps per tissue, arterial red and venous blue, one saturated accent |
| Contacts | Flanges, ports, saddles, ball tees; nothing sunk | Vessels and rods may sink into a field along its normal, and declared blends are excused (organic mode) |
| Sections and membranes | Exploded views, cutaways of machines | Carves by anatomical planes with cut-face tissues and `cores`; translucent veils |
| Rotation | 3D `turn` mode (beta, convex parts only) | Removed; a few audited azimuth views crossfade |
| Size estimates | A Figure no longer quotes a time (Anatomy changelog) | `SKILL.md` gives rough efforts per size again (table above) |
| `references/craft.md` | Machine craft | Part I: specimen doctrine; part II: Anatomy's machine craft for mounts and instruments |

What stayed: the card (`Fig n`, title, hint, live readout, legend and caption), the camera and renderer, the light theme designed first, "every number is true", the audit and line-end check as gates, reading every capture at 4×.

## When to use Anatomy instead

Use [Anatomy](https://github.com/wheresryan22/anatomy) when the subject is a machine or a technical idea best explained as one: a rate limiter as a bucket rig, a gauge, an engine, a lab instrument. specimen still contains Anatomy's machine kit and examples, and its five evals (`evals/evals.json`) are still Anatomy's machine prompts, but its doctrine, examples and maintenance are aimed at organs. Anatomy also keeps things specimen removed: the 3D `turn` mode and publishing to the Anatomy community gallery.

Use specimen when the subject is the body: an organ, a section, a membrane, a physiological process shown on the organ that carries it.

## Anti-patterns found in this fork

From `craft.md` I.10, each with the fix that came out of it:

| Fault seen | Cause and fix |
|---|---|
| Flat-sided cone ventricles with a double tip | Lobes are ellipsoids blended with a large `k`, with one apex ball |
| A staircase of tones on the aorta, stripes on the cava | Cone joints too far apart and a blend between consecutive cones: sample every 0.4 units and union, don't blend |
| A grey patch of vessel colour on the ventricle | The vessel's buried base was the nearest primitive: start vessels at the surface and bias the join |
| Straight cuts where grey met pink | Tissues without `mix` |
| A pulmonary trunk like a pipe elbow of constant radius | Thick at its base, short, splitting under the arch |
| Coronaries like flat jagged ribbons, a wedge at a branch, a bulb at the origin | Paths not on the surface, a branch beside its parent, a large blend with the aorta, lift instead of taper at the end |
| An auricle like a cone tip or a pale lens | Draped lobes, not capsules standing off the surface |
| A washed-out, striped accent; a grey highlight on red | Accent tissues go in `banded` and keep their own tones |
| A four-chamber section with small loose holes, invisible valves, red specks | Large cavities on the plane, a septum carved by the neighbour, leaflets with `cores`, an endocardial rim, no surface vessels in the section |
| Hairlines between abutting tissue layers | A base tissue that fills the whole outline under the others |
| Pages of 750 KB | Tone bands per tissue and uncompressed polylines: see [Performance and page weight](Performance-and-page-weight) |
