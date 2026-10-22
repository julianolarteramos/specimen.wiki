# Field splitter

`B.split(root, seeds)` cuts one distance field into pieces that the painter can order separately. It exists because the kit draws each recorded item whole, in one place in the painter's order, and an organ or vessel often has to be in front of something at one end and behind it at the other.

```js
export function split(root, seeds, { seam = true } = {}) {
  return seeds.map((seed, i) => {
    const walls = [];
    seeds.forEach((other, j) => {
      if (i === j) return;
      const n = unit3(sub3(other, seed));
      walls.push(halfspace(mul3(add3(seed, other), 0.5), n, { seam }));
    });
    return intersect(0, root, ...walls);
  });
}
```

## The problem: painter cycles

The kit draws SVG items back to front. `A.settle` ray-casts every pair of items that overlap on screen and derives one key per item, so that whatever is nearer is drawn later. That works for any set of items where "A is in front of B" never also means "B is in front of A" somewhere else.

A vessel that passes in front of a bar and then behind it breaks that: over one patch of screen the vessel is nearer, over another the bar is. There is no single position in the list where the vessel can go. The audit's `depth order` check reports it as a **cycle** (an interlocked pair). In machines, Anatomy fixes this by cutting tubes into chunks (`tubePieces`); fields need the same for organic shapes.

## The fix: pieces on bisector planes

`split` takes the field's root node and a list of seed points. Piece *i* is the field intersected with every half-space "closer to seed *i* than to seed *j*", whose boundary is the bisector plane between the two seeds. Together the pieces are exactly the original field: at any point, the minimum over the pieces equals the whole field's value (the test checks this to 10⁻⁹).

The bisector half-spaces are marked `seam: true`. The painter treats seams specially:

- **no outline along the cut**: `painted.outline` is left open where the piece meets its cut (`painted.coverage` stays closed for the audit and for veils);
- **no inner contour on the cut face**.

So when the pieces are drawn next to each other, the join is invisible: tone bands run across it and no line marks it.

Each piece is recorded as its own audit item, with its own `A.field`, and `settle` orders them like any other parts.

## The rule: the nearer piece's cut face must face away

The cut face of each piece is a flat face on the bisector plane. Whether the pieces order cleanly depends on which way those faces point.

- **Good:** the piece that ends up nearer to the viewer (drawn later) has its cut face pointing **away** from the viewer. That face is a back face, hidden behind the piece's own front surface. The farther piece's cut face points towards the viewer, but the nearer piece is drawn on top of it and covers it.
- **Bad:** the nearer piece's cut face points **towards** the viewer. To hide it, the farther piece would have to be drawn after it, while elsewhere the nearer piece must be drawn after the farther one. The order closes into a cycle, and `depthOrder` reports it.

Choose the seeds accordingly. The cut plane is perpendicular to the line between the seeds, and each piece's cut face points towards the other seed. So put the seed of the piece that should be nearer on the side away from the viewer's line of sight across the cut, and the other seed towards it. In practice: move one seed up and towards the camera and the other down and away, and check the audit.

## The tests

`scripts/audit-split.test.mjs` plants exactly this case: a bar along x (`A.box` from `[-30, -1, 9]` to `[30, 1, 11]`) and a vessel of radius 3 along

```js
const ROUTE = [[-22, 7, 12], [-6, 7, 12], [0, 0, 16], [6, -7, 10], [22, -7, 8]];
const VESSEL = B.vessel(ROUTE, 3);
```

which crosses over the bar and ends on the other side, lower down.

| Test | What it checks |
|---|---|
| a vessel that runs in front of a bar and then behind it interlocks as one field | Recorded as one field, `depthOrder` reports a cycle |
| split into two pieces at the crossing, each piece orders cleanly | `B.split(VESSEL, [[-6, 8, 30], [6, -8, -10]])` gives two pieces and `depthOrder` reports no problems |
| a split piece draws no outline along its cut and its seam faces stay inside the field | `min(left, right)` equals the whole field at test points; a painted piece's `outline` is an open path (no `z`), its `coverage` is closed |

The seeds `[-6, 8, 30]` and `[6, -8, -10]` sit on either side of the crossing, one high and one low. The bisector plane passes through `[0, 0, 10]` and tilts so that the high piece's cut face points down, away from a viewer looking from above.

Run them with `node --test scripts/audit-split.test.mjs`.

## When to split

- A vessel tree that passes in front of one part of a specimen and behind another (a nerve around a gland, a vessel over a bar of the mount).
- An organ that wraps around another (the thyroid around the trachea).
- Any `depth order: N problems` line that names a `cycle` between a field and another item.

When not to split: a field that is only in front of or only behind its neighbours never needs it. Each extra piece is another painted field, so another few kilobytes on the page and more build time.

## The same mechanism along a route

A long vessel or nerve can be cut into short pieces along its own path instead of by seeds, with the same seam half-spaces. Version 3 of the endocrine talk does this for every vessel and nerve of its torso: each route is cut into pieces about 9 units long (8 for nerves, longer for a few short vessels), each piece is the whole vessel intersected with the half-spaces at its two ends (marked `seam: true`), and each piece is recorded with `blend` naming its neighbours, so adjacent pieces are not reported as sunk into each other.

```js
if (i > 0) walls.push(B.halfspace(G.pointAlong(route, s0), G.mul3(G.tangentAlong(route, s0), -1), { seam: true }));
if (i < count - 1) walls.push(B.halfspace(G.pointAlong(route, s1), G.tangentAlong(route, s1), { seam: true }));
if (walls.length) node = B.intersect(0, node, ...walls);
// ...
const shape = record(A.field(F, { name: `${name}:${i}`, blend: [`${name}:${i - 1}`, `${name}:${i + 1}`, ...blend] }));
```

That removed the junction balls that version 2 needed at every branch to make the painter's order resolve. See [Case study: endocrine system talk](Case-study-endocrine-system-talk#v3-drawn-with-specimen).
