# Hygrid Coordinate System

> [!NOTE]
> **Status:** IMPLEMENTED

The **Hygrid** is the foundational spatial framework for HYWE. It is a custom discrete lattice designed so that every spatial operation in the engine stays inside pure integer arithmetic. It is neither a regular hexagonal lattice nor a simple square grid; it is a unique hybrid structure that supports six-way adjacency while remaining compatible with orthogonal boundaries.

---

## 1. A Custom Discrete Geometry

The Hygrid is an **integer hybrid lattice designed for deterministic topology-driven spatial synthesis**. It is a sparse, orientation-dependent point set on ℤ³ with 6-way anisotropic adjacency, using modular validation rules to maintain strict integer closure during generative design operations.

By deliberately **sacrificing geometric isotropy for arithmetic determinism**, HYWE achieves something crucial for web-based spatial planning: **dependency-free, kernel-free execution in WebAssembly**.

While it shares concepts with conventional coordinate systems, it diverges structurally to meet HYWE's specific architectural requirements:
- **Unlike standard hexagonal systems** (such as cube, axial, or offset coordinates), the Hygrid relies on orientation-dependent parity constraints (`% 2` / `% 4`) rather than uniform offset math or 3-axis vectors.
- **Unlike a regular hexagonal lattice**, its neighbour vectors and modular validation rules produce a sparse hybrid point set rather than regular hexagons.
- **Unlike a simple square grid**, it explicitly enforces six-way adjacency tables mapped onto Cartesian coordinates.

This specific combination of tagged integer triples and 24 hard-coded anisotropic neighbour tables allows HYWE to maintain orthogonal boundary compatibility while achieving the topological flexibility of a hex grid, without relying on continuous floating-point math.

---

## 2. Core Coordinate Type

At the lowest level, spatial coordinates are represented by the `Hxl` (Hexel) type. 

```fsharp
type Hxl =
    | AV of x: int * y: int * z: int   // Available
    | RV of x: int * y: int * z: int   // Reserved
    | EX of x: int * y: int * z: int   // Excluded
```

- `x, y`: Planar integer coordinates.
- `z`: Elevation/layer (also integer).
- The three tags carry occupancy semantics used by the growth algorithms.

Only a specific sparse subset of integer pairs `(x, y)` are legal on the Hygrid; the rest are rejected by strict validation rules. 

Additionally, the exact center of the grid on any given elevation `(0, 0, elv)` is explicitly reserved as the **Identity Hexel** (`RV(0,0, elv)`) and acts as the structural root for coordinate mapping.

---

## 3. Orientation Families

The lattice exists in two orientations, selected by the active sequence operator. Because it is a topological distortion mapped to an orthogonal grid, these steps are larger and anisotropic compared to the unit vectors of a regular hexagonal lattice.

| Family | Sequence prefix | Primary axis alignment | Typical neighbour steps |
|--------|-----------------|------------------------|-------------------------|
| **Vertical** | `VR...` | columns more orthogonal | `(±2,0)`, `(±1,±2)` |
| **Horizontal** | `HR...` | rows more orthogonal | `(0,±2)`, `(±2,±1)` |

---

## 4. Validation / Lattice Constraints (`hxlVld`)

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

## 5. Neighbour Generation and The 24 Configurations

Neighbours are **never** computed dynamically from a universal formula. Instead, they are looked up from one of the 24 hard-coded sequence tables:

```fsharp
sequence : Sqn → (int * int)[]   // self + 6 offsets
```

For example, a Vertical, Clockwise sequence starting East (`VRCWEE`) yields an array of exactly 7 coordinate offsets (`self` + 6 neighbours):
```fsharp
VRCWEE → [| 0,0;  2,0;  1,-2; -1,-2; -2,0; -1,2;  1,2 |]
```

These six offsets already incorporate both the hybrid anisotropic spacing and the chosen rotation/start direction. Adding them to a validated host coordinate yields the six mathematically adjacent cells (subject to `Hxl` occupancy checks).

By passing an architectural program through each of the 24 hard-coded operators, the engine comprehensively explores topological possibilities deterministically.

---

## 6. Why the Hygrid Design Exists

- **Integer Closure:** All arithmetic stays in pure `int`. No floating-point coordinates or rounding errors exist until the final SVG/WebGPU geometric rendering phase.
- **Orthogonal Compatibility:** Site boundaries, rectangular rooms, and strict architectural constraints map cleanly onto the lattice.
- **Six-Way Topology:** Each cell still has up to six neighbours, granting the smooth, organic adjacency flexibility of a hexagonal grid.
- **Deterministic Growth:** The exact same integer state combined with the exact same sequence operator mathematically guarantees the identical set of physical cells.
- **Kernel-Free WASM Execution:** Because there is no dependency on a floating-point geometry kernel or heavy math libraries, the entire spatial engine compiles cleanly and executes extremely fast in WebAssembly.

---

## 7. Practical Consequences

| Operation | How it is performed |
|-----------|---------------------|
| **Neighbour test** | Fast `O(1)` offset lookup using a `HashSet`. Semantic tags (`RV`, `EX`) are normalized to `AV` before hashing to ensure pure coordinate equality checks. |
| **Distance / range** | Not a classic cube distance; derived purely from the growth process itself. |
| **Line drawing** | Custom integer stepping (`hxlLin`) that respects the specific orientation parity rules. |
| **Boundary clipping** | Integer point-in-polygon style tests performed directly on the validated lattice. |
| **Area** | A simple count of occupied integer cells (scaled later for display). |
| **Serialization** | Because the grid is purely integer-based, coordinates and topological states are heavily compressed into **Base34 strings** (excluding 'I' and 'O') for clean, deterministic sharing. |

---

## 8. Relationship to Classical Systems

To appreciate the Hygrid, it is useful to compare it against conventional approaches for mapping hexagons to computer memory:

| Classical system | Hygrid relationship |
|------------------|---------------------|
| **Cube / Axial Coordinates** | Uses a completely different address space, different neighbour vectors, and drops the 3-axis $q+r+s=0$ constraint entirely. |
| **Offset (odd-r / even-q)** | Shares the abstract idea of row parity, but Hygrid's actual spacing and modulo validation rules are entirely unique. |
| **Square grid** | Orthogonal steps exist in the Hygrid, but six-way adjacency is formally retained. |
| **Regular hexagonal tiling** | Explicitly avoided. Because of the integer mapping, the cells are **not regular hexagons**. They are a topological distortion. |

### Summary

Hygrid’s integer coordinate system is a sparse, orientation-dependent lattice defined by:
1. Tagged integer triples (`x, y, z`).
2. Strict modular validation parity rules.
3. 24 sequence-specific, hard-coded neighbour offset tables.
4. Pure integer arithmetic throughout the core engine.

Its ultimate purpose is not geometric elegance, but **bit-exact, deterministic, kernel-free spatial computation**. All higher stages of HYWE ([Coxel](file:///c:/Users/vykru/source/repos/Hywe.wiki/Terminology.md#coxel) growth, Xyxel packing, Zaxel massing, and the 24-configuration permutation sweep) rest entirely on this integer foundation.
