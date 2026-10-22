# Kit reference: audit in organic mode

`kit/audit.mjs` is Anatomy's geometry audit: it records every shape a figure draws, ray-casts every overlapping pair for true depth, sets the painter's order, and runs a list of checks that fail the build on any problem. specimen adds a shape kind for distance fields and an `organic` option. Everything else is Anatomy's, and the machine checks still apply to the mount and to any machine parts around the specimen.

```js
import * as A from "../../kit/audit.mjs";
```

## The flow in a build

```js
const R = A.recorder(P);                                    // collects items, shapes and routes
R.put({ name: "stand.plinth", ..., shapes: [R.solid(A.solid(F, plinth, { name: "stand.plinth", ground: true }))] });
R.put({ name: "stand.post", ..., shapes: [R.solid(A.disc(postFrame, 0, length, POST.r, { name: "stand.post", blend: ["heart"] }))] });
R.put({ name: "heart", ..., shapes: [R.solid(A.field(FIELD, { name: "heart" }))] });
A.settle(R, P);                                             // true depth for every overlapping pair, painter's keys
R.items.sort((a, b) => a.key - b.key);                      // draw in that order
const result = A.audit(R, P, { organic: true });            // every check
A.failures(result);                                         // number of problems
A.report(result);                                           // the text report
```

`A.auditOrExit(R, P, { organic: true })` does the last three when `--audit` is on the command line, prints the report and `audit passed` or `audit failed: N problems`, and sets a non-zero exit code. The heart and the shared organ builder call `A.audit` in each view's child process instead, so that every view gets its own report and the parent sums the failures.

## The `field` shape kind

```js
export const field = (F, meta = {}) => ({ kind: "field", F, offset: [0, 0, 0], ...meta });
```

`A.field(F, meta)` records a compiled `B.field` as an audit shape. `meta` is the usual shape metadata: `name`, `blend`, `ground`, `owner` and so on. For a field the audit uses:

| Need | How a field answers |
|---|---|
| Signed distance (`sdf`) | `F.v(p − offset)` |
| Bounds (`boundsOf`) | `F.bounds` plus the offset; infinite bounds become a huge box (and fail `fields without bounds`) |
| Moved copy (`moved`) | Adds to `offset`; the field itself is not rebuilt |
| Ray depth (used by `settle`) | Sphere tracing with the field's own `march`, which respects its Lipschitz bound |
| Surface points (supports, clearances) | `B.surfaceSamples(F, spacing)`, cached per spacing on the field |
| Silhouette footprint (cover check) | Surface samples projected to the screen, spaced by the field's smallest extent / 6, clamped to 0.15–1 unit |

The footprint spacing is a fix (commit `1433dd9`): with samples one unit apart, the footprint of a nerve of radius 0.4 missed most of it and its drawing looked like a stand-in.

## The `organic` option

```js
A.audit(R, P, { organic: true });                 // defaults: { depth: 1, angle: 60 }
A.audit(R, P, { organic: { depth: 1.5, angle: 45 } });
```

```js
const organicOf = (organic) => (organic ? { depth: 1, angle: 60, ...(organic === true ? {} : organic) } : null);
```

In Anatomy, a tube end must land flush on a mount: a flange face, a port, a coupling, a terminal dot. Organic mode adds one more way to land, for vessels and nerves drawn with the kit's tubes:

> A tube end may sink into a **field** up to its rim radius plus `depth`, when it enters within `angle` degrees of the field's inward normal.

The test, from `organicLanding`:

```js
if (best.high > tolerance || best.d < -(rim + organic.depth) || best.d > tolerance) return false;
const enter = index ? axis : mul3(axis, -1);
const n = fieldNormal(best.shape, best.tip);
return -dot3(enter, n) >= Math.cos((organic.angle * Math.PI) / 180);
```

`tolerance` is 0.15. In words: no point of the tube's end rim may stand more than 0.15 outside the field, the tip may be at most `rim + depth` inside it, and the tube must be heading into the surface, not grazing it. A landing that passes is recorded as `sunk`, and the clearance check then tolerates the tube's own surroundings near that tip by an extra `radius + depth`.

Organic mode does not relax anything for machine shapes: a tube end on a body, prism or box still has to land flush.

## Declared blends

Any two shapes that name each other in `blend` (glob patterns, matched in either direction, also through an `owner`) are treated as one fused body:

```js
A.disc(postFrame, 0, length, POST.r, { name: "stand.post", blend: ["heart"] })     // the post enters the heart on purpose
A.field(F, { name: `${name}:${i}`, blend: [`${name}:${i - 1}`, `${name}:${i + 1}`, ...blend] })   // v3: neighbouring vessel pieces
```

`blended(a, b)` excuses the pair from tube clearance, from the `sunk pair` part of supports, from solid-to-solid clearance, and links their routes for crowding. Declared blends work with or without `organic`; organic mode is what lets the *tube ends* land.

## Every check, and what changes for fields

`A.audit` returns one entry per check; `A.report` prints one line each. The table lists every line of the report, what it checks, and how it behaves with fields.

| Report line | Checks | With fields and `organic` |
|---|---|---|
| `clearance` | No tube passes through or too close to anything (≥ max(0.2, 0.5 r) from its surface, so about 1.5 r from its centreline) | Kept. Blended pairs excused; the zone near a sunk tip is widened |
| `clearance apart` | The same in the exploded state | Kept (organ figures have no explode, so it is usually empty) |
| `through in mid-flight` | The same in every frame of the explode | Kept |
| `terminals` | Every tube end lands on a mount | **Relaxed**: a tube end may sink into a field along its normal |
| `loose ends` | Every tube end touches something that moves with it, apart | Kept |
| `screen folds` | A route never doubles back on screen | Kept |
| `support` | Every solid connects to the ground through contacts; no hanging tubes; no **sunk pairs** (solids sunk more than 0.5 into each other) | Kept. Fields are sampled on their surface; blended pairs and veils are not sunk pairs. A specimen is held through its post (`stand.*` names and `ground: true` count as ground) |
| `depth order` | Every overlapping pair is drawn in true depth order; cycles are interlocks | Kept. Fields are ordered by sphere-traced depth. A field that must pass in front of one part and behind another is a cycle until it is split ([Field splitter](Field-splitter)) |
| `self-overlap` | A tube chunk's outline never crosses itself on screen | Kept |
| `wobble` | Smoothed lathe profiles turn monotonically | Kept (mount profiles) |
| `saddles off their host apart` | Saddle pads stay on their host when exploded | Kept |
| `crowding` | A route's bend or end does not land on another line on screen; slender solids count as lines | Kept. Blended routes are linked and do not crowd each other |
| `stand-in shapes` (cover) | The recorded shapes cover at least 60% of what the item draws on screen | Kept, and important: a drawn organ recorded with a smaller field fails it. Veils are left out |
| `items with no shape` | Every drawn item has a recorded shape | Kept |
| `veils` | **New.** A veil declares `veil: { opacity }` between 0.08 and 0.55 | See [Sections and veils](Sections-and-veils#veils) |
| `fields without bounds` | **New.** Every field has finite bounds | Always runs |
| `lipschitz` | **New.** No field is steeper than its declared `L` | Always runs |

Three new lines fail the audit on their own, with or without organic mode, whenever a field is recorded.

### Lipschitz

```js
export function lipschitz(solids, { samples = 400, slack = 0.05, h = 1e-3 } = {})
```

For each field with finite bounds, the audit samples the gradient by central differences at about 400 surface points (from `surfaceSamples` at spacing 1.5) and 400 random points inside the bounds (fixed seed, so builds are reproducible). If the largest `|∇f|` exceeds `L · 1.05`, it reports:

```text
lipschitz: 1 field steeper than declared
  steep  |∇f| reaches 3.00 > L = 1.00 at [-0.3, 0.1, -7.8]; sphere tracing would step through its surface
```

(That is the test's field `B.custom((p) => 3 * (Math.hypot(...p) - 5), { bounds })`, declared with the default `L = 1`.)

The fix is to declare the true `L` on the `custom` node (`B.custom(f, { bounds, L: 2 })`) or to make the function a proper distance bound. Built-in primitives never trip it.

### Fields without bounds

A field whose bounds are missing, non-finite or beyond 10⁸ is reported. It happens with a `custom` node without `bounds`, or a field made only of cutters (`halfspace`).

### Veils

`A.veils(items)` fails a veil item whose `veil.opacity` is undeclared or outside 0.08–0.55. Veil items are left out of `overlapsOf` (so they do not take part in depth order), out of the cover check, and out of sunk pairs.

## Planted-fault tests

`scripts/audit-field.test.mjs` builds a small scene (a ball with a fused vessel on a plate, and a tube that approaches it from a block) and plants one fault per test:

| Test | Asserts |
|---|---|
| a vessel fused into a field and a tube sunk into its side pass in organic mode | 0 failures |
| the same sunk tube fails terminals without organic mode | exactly one `terminals` failure, for that tube |
| a tube through a field is a pass-through | a `through` clearance problem against the field |
| a tip that stops short of the field's surface is not mounted | one `terminals` failure whose nearest shape is the field |
| a solid sunk into a field without a declared blend is sunk, and passes with one | one sunk pair, then none with `blend: ["heart"]` |
| a tiny field recorded for a drawn organ is caught as a stand-in | a cover failure for the organ |
| a field steeper than its declared Lipschitz bound is reported | `3·(‖p‖ − 5)` fails with the default `L`, passes with `L: 3` |
| a field with no bounds is reported | a `fields without bounds` failure |
| a moved field keeps its distances and depth | distances and bounds follow the offset |
| a veil is left out of depth order and cover, and must declare a readable opacity | no depth, cover or sunk problems with a veil at 0.3; opacity 0.9 or `veil: true` fails |

Run them with `node --test scripts/audit-field.test.mjs`.

## Reading a failing report

See [FAQ and troubleshooting](FAQ-and-troubleshooting#the-audit-fails) for the usual causes of each failing line in an organ figure, and [Verification](Verification) for where the audit sits among the other checks.
