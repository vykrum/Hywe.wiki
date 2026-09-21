> [!NOTE]
> **Status:** IMPLEMENTED

This document acts as the formal specification for HYWE's deterministic guarantees. It defines the invariants that must hold for every valid input, which the WebAssembly benchmark suite verifies.

## Mathematical Invariants

These properties follow necessarily from the definition of the algorithm itself.

### 1. Determinism

For any given input program $P$, sequence operator $Q$, level $L$, outer boundary $O$, and internal islands $I$, the topology resolution function $F$ must yield exactly the same discrete relational topology $C$ on every execution.

$$F(P, Q, L, O, I) \rightarrow C$$

**Invariant**: Identical inputs mathematically evaluated must yield the same identical output.

### 2. Adjacency Equivalence

Two configurations $A$ and $B$ are adjacency-equivalent ($A \equiv_{adj} B$) if their adjacency relationships (where regions are adjacent if any of their hexels touch) are identical.

**Invariant**: Sequence operators that result in the same physical clustering arrangement must yield mathematically identical functional Adjacency Matrices (`cxlAdj`), regardless of their absolute position or orientation on the hygrid.

## Implementation Invariants

These properties describe the behavior of the software implementation and are actively verified by the WebAssembly benchmark suite.

### 3. Integer Constancy

All core topological operations, boundary generation, and bounding-box mapping must execute using discrete integer arithmetic to avoid floating-point drift. 

**Invariant**: For every Coxel $C_i$, its total physical area $A(C_i)$ must equal its constituent hexel count multiplied by 4 square units, without rounding error.

### 4. Collision Avoidance

The topological state is built on the Hygrid, which is tessellated by atomic `Hexel` units.

**Invariant**: Let $H(C_i)$ denote the set of Hexels occupied by Coxel $C_i$. For any two distinct Coxels $C_i, C_j$ on the same level $L$:
$$H(C_i) \cap H(C_j) = \emptyset$$
*(In plain English: No two distinct Coxels on the same level can overlap or occupy the same Hexel.)*

### 5. Hierarchical Containment

Nested spaces (handled via `Nexel`) are generated within the physical boundary constraint of their parent.

**Invariant**: If $C_j$ is a child of $C_i$ ($C_j \subset C_i$), then all continuous geometric points bounded by $C_j$'s outer polygon must be contained within or on the outer polygon of $C_i$.
*(In plain English: A child space can never spill outside the physical boundaries of its parent space.)*

## System-Level Guarantees

These properties apply to the entire integrated pipeline.

### 6. Reproducibility

**Invariant**: Given identical inputs and an identical engine version, the platform generates the exact same discrete topological state.

---

## 7. Coordinate Discretization & Base34 Specification

Inside the core engine runtime, solver pipeline, and `.hyw` syntax representation, all spatial coordinates on the Hygrid lattice are represented directly as native discrete integer triples $(x, y, z) \in \mathbb{Z}^3$.

**Scope of Base34**: Base34 is **not** an internal engine coordinate format. Rather, Base34 coordinate compression is strictly employed as an external, bit-exact serialization encoding for:
1. **HuggingFace Dataset Commitment**: Compressing resolved multi-variation grid geometries into ultra-compact, bit-exact payloads for the HYWE spatial configuration dataset.
2. **URL Persistence & Deep Linking**: Serializing configurations into URL hashes and query parameters for lossless, lightweight state sharing.

Everywhere else—including the spatial solver, topological graphs, AST structures, and SVG rendering—coordinates remain native discrete integers.

### Alphabet Definition
The canonical HYWE Base34 alphabet contains **34 symbols**:
```text
0123456789ABCDEFGHJKLMNPQRSTUVWXYZ
```
* **Omission Rationale**: The Latin letters **`I`** and **`O`** are strictly omitted to eliminate visual and OCR ambiguity with numerals **`1`** and **`0`**.

### Symbol Mapping Table
| Decimal | Base34 Symbol | Description |
| :---: | :---: | :--- |
| `0` .. `9` | `0` .. `9` | Values 0 through 9 |
| `10` .. `17` | `A` .. `H` | Values 10 through 17 |
| `18` .. `22` | `J` .. `N` | Values 18 through 22 (`I` is omitted) |
| `23` .. `33` | `P` .. `Z` | Values 23 through 33 (`O` is omitted) |
| **`33`** | **`Z`** | Maximum single-character digit ($33 \times 34^0$) |
| **`34`** | **`10`** | $(1 \times 34^1) + (0 \times 34^0) = 34$ |
| **`35`** | **`11`** | $(1 \times 34^1) + (1 \times 34^0) = 35$ |
| **`36`** | **`12`** | $(1 \times 34^1) + (2 \times 34^0) = 36$ |
| **`-10`** | **`-A`** | Negative coordinates are prefixed with `-` |

### Positional Evaluation
For any multi-digit Base34 string $S = s_{n-1} \dots s_1 s_0$:
$$\text{Decimal}(S) = \sum_{i=0}^{n-1} \text{Value}(s_i) \times 34^i$$

**Invariant (Bit-Exact Bijective Encoding)**: For every integer coordinate value $v \in \mathbb{Z}$, $\text{fromBase34}(\text{toBase34}(v)) = v$ without floating-point error or precision loss.

---

## 8. Relational Vocabulary & Topological Semantics

To ensure research and architectural precision, HYWE formally distinguishes five levels of spatial association:

1. **Relationship**: A declared programmatic association between functional spaces in the hierarchical node tree (e.g., *Exhibition is a descendant of Lobby*).
2. **Connectivity**: A directed or undirected topological relation in the program graph, representing required programmatic flow.
3. **Adjacency**: A geometric and topological condition in the resolved configuration where the boundary contours of two clusters share contiguous boundary contact on the Hygrid.
4. **Access**: A navigational relation through which direct physical movement between spaces is possible.
5. **Circulation (Emergence Hypothesis)**: Navigational movement through the spatial ensemble. In HYWE, circulation is not pre-modelled as a separate static corridor layer; rather, the platform investigates whether navigational paths emerge as a natural property of spatial relationships, directional sequence rules, and lattice packing.

---

## 9. Canonical Sequence Operators ($\mathcal{Q}_{24}$)

Spatial cluster growth on the Hygrid lattice is driven by 24 deterministic sequence operators $\mathcal{Q}_{24} = \mathcal{Q}_{\text{Vertical}} \cup \mathcal{Q}_{\text{Horizontal}}$. Each operator specifies:
1. **Lattice Orientation Family**: Vertical (`V`) or Horizontal (`H`).
2. **Growth Paradigm**: Radial expansion (`R`).
3. **Rotational Direction**: Clockwise (`CW`) or Counter-Clockwise (`CC`).
4. **Starting Compass Vector**: The first of 6 adjacent positions evaluated during cluster growth.

### Operator Nomenclature & Relative Step Tables

#### Vertical Family ($\mathcal{Q}_{\text{Vertical}}$ — 12 Operators)
Primary axis alignment produces columns that are more orthogonal. Offsets evaluate across $(\pm2, 0)$ and $(\pm1, \pm2)$:

| Operator | Rotation | Start | Relative Neighbor Step Order (Offsets relative to host $(x,y)$) |
| :--- | :---: | :---: | :--- |
| `VRCWEE` | CW | East (`EE`) | `(0,0)`, `(2,0)`, `(1,-2)`, `(-1,-2)`, `(-2,0)`, `(-1,2)`, `(1,2)` |
| `VRCCEE` | CCW | East (`EE`) | `(0,0)`, `(2,0)`, `(1,2)`, `(-1,2)`, `(-2,0)`, `(-1,-2)`, `(1,-2)` |
| `VRCWSE` | CW | South-East (`SE`) | `(0,0)`, `(1,-2)`, `(-1,-2)`, `(-2,0)`, `(-1,2)`, `(1,2)`, `(2,0)` |
| `VRCCSE` | CCW | South-East (`SE`) | `(0,0)`, `(1,-2)`, `(2,0)`, `(1,2)`, `(-1,2)`, `(-2,0)`, `(-1,-2)` |
| `VRCWSW` | CW | South-West (`SW`) | `(0,0)`, `(-1,-2)`, `(-2,0)`, `(-1,2)`, `(1,2)`, `(2,0)`, `(1,-2)` |
| `VRCCSW` | CCW | South-West (`SW`) | `(0,0)`, `(-1,-2)`, `(1,-2)`, `(2,0)`, `(1,2)`, `(-1,2)`, `(-2,0)` |
| `VRCWWW` | CW | West (`WW`) | `(0,0)`, `(-2,0)`, `(-1,2)`, `(1,2)`, `(2,0)`, `(1,-2)`, `(-1,-2)` |
| `VRCCWW` | CCW | West (`WW`) | `(0,0)`, `(-2,0)`, `(-1,-2)`, `(1,-2)`, `(2,0)`, `(1,2)`, `(-1,2)` |
| `VRCWNW` | CW | North-West (`NW`) | `(0,0)`, `(-1,2)`, `(1,2)`, `(2,0)`, `(1,-2)`, `(-1,-2)`, `(-2,0)` |
| `VRCCNW` | CCW | North-West (`NW`) | `(0,0)`, `(-1,2)`, `(-2,0)`, `(-1,-2)`, `(1,-2)`, `(2,0)`, `(1,2)` |
| `VRCWNE` | CW | North-East (`NE`) | `(0,0)`, `(1,2)`, `(2,0)`, `(1,-2)`, `(-1,-2)`, `(-2,0)`, `(-1,2)` |
| `VRCCNE` | CCW | North-East (`NE`) | `(0,0)`, `(1,2)`, `(-1,2)`, `(-2,0)`, `(-1,-2)`, `(1,-2)`, `(2,0)` |

#### Horizontal Family ($\mathcal{Q}_{\text{Horizontal}}$ — 12 Operators)
Primary axis alignment produces rows that are more orthogonal. Offsets evaluate across $(0, \pm2)$ and $(\pm2, \pm1)$:

| Operator | Rotation | Start | Relative Neighbor Step Order (Offsets relative to host $(x,y)$) |
| :--- | :---: | :---: | :--- |
| `HRCWNN` | CW | North (`NN`) | `(0,0)`, `(0,2)`, `(2,1)`, `(2,-1)`, `(0,-2)`, `(-2,-1)`, `(-2,1)` |
| `HRCCNN` | CCW | North (`NN`) | `(0,0)`, `(0,2)`, `(-2,1)`, `(-2,-1)`, `(0,-2)`, `(2,-1)`, `(2,1)` |
| `HRCWNE` | CW | North-East (`NE`) | `(0,0)`, `(2,1)`, `(2,-1)`, `(0,-2)`, `(-2,-1)`, `(-2,1)`, `(0,2)` |
| `HRCCNE` | CCW | North-East (`NE`) | `(0,0)`, `(2,1)`, `(0,2)`, `(-2,1)`, `(-2,-1)`, `(0,-2)`, `(2,-1)` |
| `HRCWSE` | CW | South-East (`SE`) | `(0,0)`, `(2,-1)`, `(0,-2)`, `(-2,-1)`, `(-2,1)`, `(0,2)`, `(2,1)` |
| `HRCCSE` | CCW | South-East (`SE`) | `(0,0)`, `(2,-1)`, `(2,1)`, `(0,2)`, `(-2,1)`, `(-2,-1)`, `(0,-2)` |
| `HRCWSS` | CW | South (`SS`) | `(0,0)`, `(0,-2)`, `(-2,-1)`, `(-2,1)`, `(0,2)`, `(2,1)`, `(2,-1)` |
| `HRCCSS` | CCW | South (`SS`) | `(0,0)`, `(0,-2)`, `(2,-1)`, `(2,1)`, `(0,2)`, `(-2,1)`, `(-2,-1)` |
| `HRCWSW` | CW | South-West (`SW`) | `(0,0)`, `(-2,-1)`, `(-2,1)`, `(0,2)`, `(2,1)`, `(2,-1)`, `(0,-2)` |
| `HRCCSW` | CCW | South-West (`SW`) | `(0,0)`, `(-2,-1)`, `(0,-2)`, `(2,-1)`, `(2,1)`, `(0,2)`, `(-2,1)` |
| `HRCWNW` | CW | North-West (`NW`) | `(0,0)`, `(-2,1)`, `(0,2)`, `(2,1)`, `(2,-1)`, `(0,-2)`, `(-2,-1)` |
| `HRCCNW` | CCW | North-West (`NW`) | `(0,0)`, `(-2,1)`, `(-2,-1)`, `(0,-2)`, `(2,-1)`, `(2,1)`, `(0,2)` |

**Invariant (Permutation Space Completeness)**: For any spatial container (Level or Nest), the canonical exploration space $\mathcal{Q}_{24}$ has cardinality $|\mathcal{Q}_{24}| = 24$. Across $L$ independent spatial containers, the theoretical configuration space contains $24^L$ sequence combinations.

---

### 9.1 Mathematical Derivation, Lattice Symmetries, and Search Space Completeness

The cardinality of the canonical sequence operator space is strictly bounded at twenty-four ($|\mathcal{Q}_{24}| = 24$). Rather than representing an arbitrary heuristic cutoff or hardcoded search constraint, this fixed cardinality is a structural mathematical consequence of the symmetry group of the underlying hybrid orthogonal-hexagonal lattice.

#### 1. Algebraic Derivation from Lattice Symmetries
The cardinality $|\mathcal{Q}_{24}| = 24$ is derived directly from the fundamental symmetry group of oriented, self-avoiding radial traversals on the hybrid orthogonal-hexagonal lattice. The derivation is the product of three discrete combinatorial factors:

$$|\mathcal{Q}_{24}| = |\text{Orientations}| \times |\text{Chiralities}| \times |\text{Neighbor Vectors}| = 2 \times 2 \times 6 = 24$$

1. **Lattice Axial Alignments ($|\text{Orientations}| = 2$)**: 
   The Hygrid projects 6-way hexagonal adjacency onto a Cartesian integer coordinate system through two anisotropic parity-checking alignments:
   - **Vertical (`V`)**: Aligns primary columns orthogonally with neighbor steps evaluating across $(\pm2, 0)$ and $(\pm1, \pm2)$.
   - **Horizontal (`H`)**: Aligns primary rows orthogonally with neighbor steps evaluating across $(0, \pm2)$ and $(\pm2, \pm1)$.
2. **Rotational Chiralities ($|\text{Chiralities}| = 2$)**:
   Cluster expansion around a root Base Hexel proceeds via an ordered angular sweep:
   - **Clockwise (`CW`)**: Evaluates adjacent coordinates in descending angular order.
   - **Counter-Clockwise (`CC`)**: Evaluates adjacent coordinates in ascending angular order.
3. **Compass Starting Vectors ($|\text{Neighbor Vectors}| = 6$)**:
   Because every hexel on the lattice has exactly 6 topological neighbors (a degree-6 vertex in the planar adjacency graph), an ordered radial walk can initiate from any of the 6 cardinal directions:
   - For `V`: East (`EE`), South-East (`SE`), South-West (`SW`), West (`WW`), North-West (`NW`), North-East (`NE`).
   - For `H`: North (`NN`), North-East (`NE`), South-East (`SE`), South (`SS`), South-West (`SW`), North-West (`NW`).

#### 2. Exhaustion of the Canonical Traversal Basis
The set $\mathcal{Q}_{24}$ is therefore not an arbitrary heuristic pruning of a larger search space, but an **exhaustive basis** of the primary symmetry-breaking deterministic paths available to a single-pass radial clustering operator on this lattice. Any attempt to define a 25th canonical sequence operator would either violate integer parity closure on the Hygrid or represent a redundant duplicate of one of the 24 basic symmetry modes.

#### 3. Multi-Container Scalability ($24^L$)
The fixed cardinality of 24 applies strictly to a **single isolated spatial container** (one planar floor level or one nesting boundary). For architectural programs comprising multiple vertical levels ($L_{vertical}$) and recursive spatial nests ($L_{nest}$), the total theoretical configuration space $\mathcal{S}_{total}$ scales exponentially as:

$$|\mathcal{S}_{total}| = 24^{L} \quad \text{where } L = L_{vertical} + L_{nest}$$

For example:
- A single-story flat layout ($L = 1$): $|\mathcal{S}| = 24^1 = 24$ permutations.
- A two-story villa with 1 nested courtyard container ($L = 3$): $|\mathcal{S}| = 24^3 = 13,824$ deterministic permutations.
- A four-story institutional building ($L = 4$): $|\mathcal{S}| = 24^4 = 331,776$ deterministic permutations.

The compiler exposes 24 canonical operators as the foundational basis per container, allowing compound architectural assemblies to explore an exponentially rich, yet fully deterministic, combinatorial space.

#### 4. Topological Degeneracy in Simple Programs
While $|\mathcal{Q}_{24}| = 24$ operators are always evaluated, the number of *distinct topological graphs* produced is bounded by the relational complexity of the input tree $P$:
- For trivial programs (e.g., $N \le 2$ nodes), all 24 operators collapse to isomorphic adjacency graphs ($A_i \equiv_{adj} A_j$), because the program lacks sufficient branching to break lattice symmetry.
- As programmatic depth and node cardinality increase ($N \ge 5$, as in the multi-room residential case study), the 24 operators diverge into distinct morphological topologies, demonstrating that 24 represents the upper bound of fundamental operator modes rather than an artificial inflation of identical layouts.


