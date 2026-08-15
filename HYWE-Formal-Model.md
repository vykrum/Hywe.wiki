# HYWE Formal Model

This document outlines the strict mathematical and computational model that drives the HYWE engine. It answers the fundamental questions of how architectural intent is formally evaluated, how topology is computed deterministically, and what guarantees the system provides.

## 1. What is the Input?

The input domain consists of a declarative, hierarchical expression of architectural intent, defined through the **HYWE Syntax**.

**Input Variables:**
- **Program:** A hierarchical list of spaces declared via Lexel nodes (e.g., `(ID/Area/Label/Extrusion/B=Base)`).
- **Sequence ($Q$):** A predefined topological permutation (one of 24 operators) that dictates the order in which adjacent spaces wrap or cluster.
- **Level ($L$):** The vertical tier or elevation index.
- **Constraints ($O, I$):** The outer boundary and internal islands, represented as strings of coordinates.

*Mathematically:*
$Input = F(P, Q, L, O, I)$ where $P$ is a rooted tree of Lexel nodes.

## 2. What is the Internal Representation?

The system does not represent spaces as floating-point polygons. It discretizes space into **Hexels** (atomic units on an integer grid) and **Coxels** (clustered hexels representing a programmed zone).

### Lexel (The Parser)
- **State**: A structured `LexelBlock` consisting of parsed properties.
- **Fields**: `Sequence`, `Level`, `Base`, `Scale`, `Entry`, `OuterBoundary`, `Islands`.
- **Node**: `{ Id, Area, Label, Extrusion, Base }`

### Coxel (The Topological Cluster)
- **State**: An aggregation of Hexels around a Base Hexel.
- **Fields**: `{ Name, Rfid, Size, Seqn, Base, Hxls }`
- **Invariants**: A Coxel cannot occupy Hexels already claimed by another Coxel on the same level (Collision Avoidance). Its topology is strictly guided by the active Sequence ($Q$).

### Goxel (The Geometric Engine)
Unlike Lexel or Coxel, the Goxel layer does not retain stateful objects. Instead, it acts as a functional utility module mapping Hexel/Coxel coordinates into standard 2D vector geometry using integer-based operations (winding normalization, collinear point removal, area checking).

### Xyxel (Planar Configurations)
- **State**: A computed `LayoutContext` defining the boundaries and constraints.
- **Invariants**: Scales node areas to fit physical boundaries (reproportioning) and resolves 2D layout geometry.

### Nexel (Nested Configurations)
- **State**: A topological router mapping parent Coxel outer boundaries into nested child bounding constraints.

### Zaxel (Stacked Configurations)
- **State**: A purely functional state loop carrying `BuildState` across multiple levels.
- **Invariants**: Preserves uniform scaling across floors to maintain volumetric logic.

## 3. What transformation produces topology?

Topology in HYWE is the non-geometric relationship of how spaces connect, border, or contain each other.

* **Layer 1 (Intent)** defines that Space A is a parent of Space B and C.
* **Layer 2 (Topology)** translates this intent by assigning a Base Hexel to Space A, and sequentially clustering Hexels for Space B and C according to the active Sequence operator ($Q$) and the adjacency rules defined in the Coxel module. The topology is deterministic: given the exact same sequence and grid parameters, the same Hexel allocation always occurs.

## 4. What transformation produces geometry?

Geometry is the physical resolution of the topology into coordinates.

* **Layer 3 (Geometry)** reads the topological Hexel allocations of a Coxel and passes them through the Goxel utility module.
* Functions like `hxlPgn` (Hexel Polygon generation) trace the outer boundaries of the Hexel cluster.
* Sawtooth artifacts (inherent to grid-based allocations) are removed using integer math (`removeSawtooth`).
* Winding orders are normalized (`normalizeWinding`), resulting in a clean, absolute physical layout that can be rendered.

## 5. What guarantees does the engine provide?

HYWE provides several absolute guarantees:

1. **Integer Constancy:** The core engine operations (including polygon evaluation, cross-products, and adjacency tracking) are executed entirely using integers or discretized states. This completely eliminates floating-point drift and guarantees precision.
2. **Absolute Determinism:** 
   $$Configuration = F(P, Q, L, O, I)$$
   Given identical inputs, the engine will produce byte-identical topological outputs every single time.
3. **Equivalence Relation:** Two configurations $A$ and $B$ are considered topologically equivalent ($A \equiv B$) if and only if their functional Adjacency Matrices (`cxlAdj`) are identical, regardless of minor geometric variations in outer boundary rendering.

---

## 6. Worked Example

**1. Architectural Intent:** A single Level (`L0`) housing a primary container (`1`) which nests a smaller room (`1.1`).
**2. HYWE syntax:** `(Q=VRCWEE/L=0) (1/100/Main) (1.1/30/SubRoom)`
**3. Lexel tree:** The Lexel parser evaluates the string and constructs a tree with node `1` as the parent and `1.1` as the child, attaching the `VRCWEE` sequence and level `0`.
**4. Hexel/Coxel topology:** `Coxel.fs` allocates a Base Hexel for `1`. It computes its cluster, then hands the child `1.1` off to `Nexel`.
**5. Xyxel configuration:** `Xyxel` evaluates the total area (130) against the parent boundaries, establishes the exact bounding parameters, and scales the area ratios.
**6. Nexel nesting:** `Nexel` determines the interior boundary of `1` and forces `1.1` to route its layout strictly inside `1`'s footprint.
**7. Zaxel massing:** `Zaxel` evaluates the thickness constraints and creates the 3D volume parameters.
**8. Analysis:** *(Currently an area of active theoretical research - a future unified evaluation function will score the layout's adjacency and circulation efficiency).*
