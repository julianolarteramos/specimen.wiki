# Assemblies: a model that comes apart

The full guide is [`references/assemblies.md`](https://github.com/julianolarteramos/specimen/blob/main/references/assemblies.md) in the repository. This page is the short version. The worked example is the [central nervous system](Example-Nervous-System) (34 parts, 10 views).

An assembly adds one problem to everything else in specimen: **painter's order between parts that wrap each other**.

| Topic | In one line |
|---|---|
| One field per part | Paint every part whole, as its own field, so hiding one leaves no hole. Parts meet flush, with a small gap. About 20–45 % more weight per view. |
| Exit planner | Each part leaves along a vector found greedily. It samples sparsely, cannot see the mount, and needs hand overrides in a separate file. |
| Cycles | Order is solved from the overlaps in every slider state. Break a cycle by splitting a part along the shadow of another. Cycles of three or more parts show only in the rules the solver dropped. |
| Membranes | Veils are left out of painter's order, leave first, and need `blend: ["*"]`. |
| Tolerance | Choose a raster tolerance (4 px² in the example) and declare real overlaps above it, per view. |
| Time and memory | Modes that skip slow checks, caches keyed by content (never by a display name), and a memory guard in the launcher. |
| Sections | Sample the fields on a grid and draw contours, instead of cutting the parts. |
| Framing | Compute the figure's box at many slider positions and interpolate over the table. |

Read [Sections and veils](Sections-and-veils), [Field splitter](Field-splitter) and [Verification](Verification) first.
