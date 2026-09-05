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

All spatial coordinate triples $(x, y, z)$ on the Hygrid lattice serialize to and from a compact, bit-exact Base34 string representation.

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

