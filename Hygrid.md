> [!NOTE]
> **Status:** IMPLEMENTED
> **Role:** Spatial Computational Substrate

**Hygrid** is HYWE's **discrete spatial computational substrate**: an abstraction defined around an underlying integer lattice with a structured set of spatial relations and operators, through which architectural programmes can be computationally instantiated as pre-geometric configurations independently of continuous geometric modelling.

> *"The underlying coordinate representation is not proposed as a novel coordinate system. Rather, it is incorporated within Hygrid, a higher-level spatial abstraction developed to support relational architectural compilation."*

---

## Conceptual Hierarchy & Intellectual Framing

Hygrid should not be conflated with an "original coordinate system." Standard hexagonal and orthogonal integer coordinates are established mathematical primitives. Hygrid's contribution lies in the **domain-specific spatial abstraction** that organizes these primitives specifically for architectural spatial compilation:

```mermaid
graph TD
    A["<b>Spatial Compiler</b><br/><i>(Main Research Contribution)</i><br/>Maps programme trees / APT into valid configurations on Hygrid"]
    --> B["<b>Hygrid</b><br/><i>(HYWE Spatial Substrate)</i><br/>Discrete spatial abstraction: operators, occupancy semantics, boundary rules, traversal sequences"]
    --> C["<b>Coordinate Representation & Lattice</b><br/><i>(Established Primitives)</i><br/>Hexagonal/orthogonal integer lattice, coordinate triples, neighbour offset vectors"]
```

| Layer | Role | Intellectual Status / Novelty Claim | Implementation |
| :--- | :--- | :--- | :--- |
| **Coordinate representation** | Locates cells on the discrete lattice | **Established primitives** (integer indexing, vector offsets) | Integer triples `(x, y, z)` |
| **Hygrid** | Defines the computational spatial substrate, its operators, and relational semantics | **HYWE-specific formulation** (Architectural substrate) | `Hxl` occupancy tags, 24 anisotropic sequence tables, parity rules (`hxlVld`), containment |
| **Spatial compiler** | Maps an abstract programme tree (APT) into pre-geometric configurations on Hygrid | **Main research contribution** (Relational spatial synthesis) | Deterministic clustering, collision resolution, tree nesting, boundary fitting |

### What Constitutes Hygrid
Rather than claiming novelty for integer hexagonal indexing, Hygrid denotes the unified computational environment comprising:
1. **Spatial units with relational/occupancy semantics**: Explicit tracking of available, reserved, and external states (`Hxl: AV | RV | EX`).
2. **Orientation & traversal operators**: 24 deterministic sequence operators encoding rotation, handedness, and alignment simultaneously.
3. **Anisotropic parity validation**: Modular arithmetic rules (`% 2` / `% 4`) enforcing arithmetic closure and discrete connectivity.
4. **Boundary and containment semantics**: Discrete polygon clipping, void/island exclusion, and hierarchical space nesting (`Nexel`).
5. **Pre-geometric relational mapping**: Translating abstract architectural relationships (connectivity, flow, grouping) into discrete topological states before any continuous floating-point projection occurs.

---

## Why a Hybrid Grid? (Orthogonal + Hexagonal)

Standard coordinate systems force an architectural compromise:
- **Square grids** natively support orthogonal architectural massing and boundary alignment, but struggle with the topological flexibility required for multi-directional spatial relationships.
- **Regular hexagonal lattices** natively support organic, isotropic 6-way topological flow, but are computationally non-orthogonal and map poorly to standard rectilinear architectural footprints and structural grids.

The Hygrid resolves this by acting as an **architectural hybrid**. It enforces six-way adjacency tables on an underlying Cartesian coordinate system. By sacrificing geometric isotropy in favor of arithmetic determinism, it allows HYWE to seamlessly bridge abstract, organic program topology and strict orthogonal architectural boundaries.

---

## Technical Architecture and Spatial Characteristics

Hygrid is a purpose-designed **integer hybrid orthogonal-hexagonal lattice substrate** developed specifically for HYWE's spatial synthesis problem. Its primary engineering objective is bit-exact arithmetic closure and deterministic cluster growth, rather than classical geometric isotropy.

Its distinct spatial and computational characteristics include:
- It differs from standard cube, axial, offset, or doubled hexagonal coordinate systems used in games and computational geometry.
- It does not assume a regular hexagonal lattice; its directional neighbour vectors and modular parity validation rules produce a structured, sparse hybrid point set.
- It maps explicit six-way topological adjacency tables onto an underlying integer grid compatible with orthogonal architectural boundaries.

The combination of tagged integer triples, orientation-dependent parity constraints (`% 2` / `% 4`), and 24 anisotropic neighbour tables (encoding orientation, rotation, and start direction simultaneously) provides a custom coordinate substrate tailored specifically for HYWE's deterministic topology engine.

---

## Core Coordinate Type

At the lowest level, spatial coordinates are represented by the `Hxl` (Hexel) type. 

```fsharp
type Hxl =
    | AV of x: int * y: int * z: int   // Available
    | RV of x: int * y: int * z: int   // Reserved
    | EX of x: int * y: int * z: int   // Excluded
```

- `x, y`: Planar integer coordinates mapped to a sparse valid subset.
- `z`: Elevation/layer (also integer).
- The three tags carry occupancy semantics used by the growth algorithms.

Because coordinates are pure integers, there is **no floating-point math** during the generation phase. This ensures perfect bit-exact reproducibility across devices and enables HYWE's dependency-free, kernel-free WebAssembly execution.

---

## Orientation Families

The lattice exists in two orientations, selected by the active sequence operator. Because it is a topological distortion mapped to an orthogonal grid, these steps are larger and anisotropic compared to the unit vectors of a regular hexagonal lattice.

| Family | Sequence prefix | Primary axis alignment | Typical neighbour steps |
|--------|-----------------|------------------------|-------------------------|
| **Vertical** | `VR...` | columns more orthogonal | `(±2,0)`, `(±1,±2)` |
| **Horizontal** | `HR...` | rows more orthogonal | `(0,±2)`, `(±2,±1)` |

---

## Validation / Lattice Constraints (`hxlVld`)

Every coordinate is forced onto the legal lattice by a pair of parity rules that depend on the active orientation. The validation function (`hxlVld`) is applied twice for safety, resulting in a sparse integer point set that seamlessly mixes orthogonal and hexagonal connectivity.

**Vertical Rules:**
```fsharp
| b % 4 = 0          → adjust x to even/odd consistency
| a % 2 = 0          → force y even
| otherwise          → force y even
```

**Horizontal Rules:**
```fsharp
| a % 4 = 0          → adjust y
| b % 2 = 0          → force x even + nudge y
| otherwise          → force x even
```

---

## Neighbour Generation and The 24 Configurations

Neighbours are **never** computed dynamically from a universal formula. Instead, they are looked up from one of the 24 hard-coded sequence tables:

```fsharp
sequence : Sqn → (int * int)[]   // self + 6 offsets
```

For example, a Vertical, Clockwise sequence starting East (`VRCWEE`) yields:
```fsharp
VRCWEE → [| 0,0;  2,0;  1,-2; -1,-2; -2,0; -1,2;  1,2 |]
```

These six offsets already incorporate both the hybrid anisotropic spacing and the chosen rotation/start direction. Adding them to a validated host coordinate yields the six mathematically adjacent cells (subject to `Hxl` occupancy checks).

By passing an architectural program through each of these 24 hard-coded operators, the engine comprehensively explores topological possibilities deterministically. The exact same integer state combined with the exact same sequence operator yields the identical set of physical cells.

---

## Formation of Coxels and Practical Consequences

Hexels do not exist in isolation. During generation, they cluster into **Coxels** (simultaneously evolving spatial containers). Because the Hygrid substrate provides 6-way adjacency without complex floating-point kernels, Coxels can organically grow, collide, and negotiate boundaries purely through fast integer offset lookups.

| Operation | How it is performed |
|-----------|---------------------|
| **Neighbour test** | Integer offset lookup + occupancy set check. |
| **Distance / range** | Not a classic cube distance; derived purely from the growth process itself. |
| **Line drawing** | Custom integer stepping (`hxlLin`) that respects the specific orientation parity rules. |
| **Boundary clipping** | Integer point-in-polygon style tests performed directly on the validated lattice. |
| **Area** | A simple count of occupied integer cells (scaled later for display). |

---

## Relationship to Classical Systems

To appreciate the Hygrid, it is useful to compare it against conventional approaches for mapping hexagons to computer memory:

| Classical system | Hygrid relationship |
|------------------|---------------------|
| **Cube / Axial Coordinates** | Uses a different address space, different neighbour vectors, and drops the 3-axis $q+r+s=0$ constraint. |
| **Offset (odd-r / even-q)** | Shares the abstract idea of row parity, but Hygrid's actual spacing and modulo validation rules are unique. |
| **Square grid** | Orthogonal steps exist in the Hygrid, but six-way adjacency is formally retained. |
| **Regular hexagonal tiling** | Explicitly avoided. Because of the integer mapping, the cells are **not regular hexagons**. They are a topological distortion. |

---

## From Topology to Geometry

The Hygrid operates purely in the realm of topology and integer state. It is only after the full spatial configuration (the Ensemble) is resolved on this discrete substrate that the system hands the data off to the geometry phase (Xyxel / Zaxel / Goxel).

At this final stage, the discrete topological units are projected into continuous space to generate the final SVG floor plans and WebGPU volumetric massing.

