# Hygrid

> [!NOTE]
> **Status:** IMPLEMENTED
> **Role:** Spatial Substrate

**Hygrid** is HYWE's discrete spatial substrate: an integer hybrid orthogonal-hexagonal lattice used to represent, transform, and resolve spatial topology before any continuous geometric projection occurs. 

It is not the primary research proposition of HYWE, but rather the essential foundation that makes deterministic spatial computation possible.

---

## Why a Hybrid Grid? (Orthogonal + Hexagonal)

Standard coordinate systems force a choice:
- **Square grids** natively support orthogonal architectural massing but struggle with the topological flexibility required for organic spatial relationships.
- **Regular hexagonal lattices** natively support organic, 6-way topological flow but are computationally heavy and map poorly to orthogonal architectural boundaries.

The Hygrid resolves this by acting as a **hybrid**. It enforces six-way adjacency tables on an underlying Cartesian coordinate system. By sacrificing geometric isotropy for arithmetic determinism, it allows HYWE to seamlessly bridge abstract, organic topology and strict orthogonal massing.

---

## The Hexel: The Atomic Spatial Unit

The atomic unit of the Hygrid is the **Hexel** (`Hxl`), a tagged integer triple `(x, y, z)`:
- `x, y`: Planar integer coordinates mapped to a sparse valid subset.
- `z`: Elevation/layer.
- **Tags**: Semantic occupancy states (`AV` Available, `RV` Reserved, `EX` Excluded).

Because coordinates are pure integers, there is **no floating-point math** during the generation phase. This ensures perfect bit-exact reproducibility across devices and enables HYWE's dependency-free, kernel-free WebAssembly execution.

---

## Formation of Coxels

Hexels do not exist in isolation. During generation, they cluster into **Coxels** (simultaneously evolving spatial containers). Because the Hygrid substrate guarantees 6-way adjacency without complex floating-point kernels, Coxels can organically grow, collide, and negotiate boundaries purely through fast integer offset lookups.

---

## Permutations and The 24 Configurations

The exact shape a layout takes depends heavily on the orientation of the substrate. The Hygrid relies on 24 hard-coded, anisotropic neighbor tables. 

By passing an architectural program through each of these 24 distinct sequence operators, the engine exhaustively and deterministically explores spatial permutations across the substrate. The substrate dictates the discrete pathways that topology can take.

---

## From Topology to Geometry

The Hygrid operates purely in the realm of topology and integer state. It is only after the full spatial configuration (the Ensemble) is resolved on this discrete substrate that the system hands the data off to the geometry phase (Xyxel / Zaxel / Goxel).

At this final stage, the discrete topological units are projected into continuous space to generate the final SVG floor plans and WebGPU volumetric massing.
