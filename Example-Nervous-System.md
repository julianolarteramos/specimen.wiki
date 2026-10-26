# Example: Central nervous system

Its own repository: <https://github.com/julianolarteramos/sistema-nervioso-central> · live page: <https://julianolarteramos.github.io/sistema-nervioso-central/> · back to [Examples](Examples)

A classroom model of the brain and spinal cord that comes apart, in 34 parts and ten views. It was built with specimen as a plugin and is **not** part of this repository: it needs an engine for parts that hide, fade, isolate and pull apart, and that engine lives in the model's own repo (`lib/assembly.mjs`). What it learned is written up in [Assemblies](Assemblies).

![The central nervous system model, with a coronal plane and its section](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/nervous-system.webp)

The page is in Spanish. It was made for the Neurophysiology course (U de Colombia, Psychology).

## What it does

- **Turn:** ten views, eight every 45° plus top and bottom.
- **Pull apart:** a slider separates the 34 parts one after another. Each can be hidden, isolated or faded.
- **Peel:** 13 steps from the outside in, from the dura to the brainstem, naming what comes off.
- **Cut:** a mid-sagittal cut, and a section viewer for coronal (21 positions) and axial (26) planes. The plane is drawn on the model and the real section appears beside it.
- **Pathways:** six animated flows (corticospinal, dorsal column, spinothalamic, visual, Papez circuit, cerebrospinal fluid).
- **Labels and fact sheets:** leader lines, and a sheet per part with a free reference image, its author and licence.

## What it needed from specimen

- **One field per part,** painted whole, so a part can leave without leaving a hole. Parts meet flush, with a 0.8 mm gap.
- **Membranes as veils** (dura, arachnoid, falx, tentorium), left out of painter's order.
- **A brainstem cut from one body** with shared planes, so the three levels line up at the joints.
- **Sections sampled from the fields** (marching squares) instead of cutting the parts, which would have created new order cycles.

## Numbers

| | |
|---|---|
| Page | about 5 MB, one self-contained HTML file |
| Parts | 34 |
| Views | 10 |
| Order tolerance | 4 px², with four documented exceptions (the largest is pons against temporal lobe in one view, 417 px²) |
| Full build | hours the first time; about 20 s with warm caches when only the page changes |

## Limits

- The right half of the brain is one part, so its section is a homogeneous block.
- The lobes are thick caps, not a 3 mm cortex.
- The full audit of all 34 parts has not been passed in every view (one takes about 100 minutes).
- Pathways are schematic routes and show only with the model assembled.

## Also in that repository

The [process diary](https://julianolarteramos.github.io/sistema-nervioso-central/proceso/) (22 milestones with captures) and the [image bank](https://julianolarteramos.github.io/sistema-nervioso-central/referencias/) (206 free reference images with author and licence).
