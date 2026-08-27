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

**Invariant**: For every Coxel $C_i$, its total physical area $A(C_i)$ must strictly equal its constituent hexel count multiplied by exactly 4 square units, without rounding error.

### 4. Collision Avoidance

The topological state is built on the Hygrid, which is tessellated by atomic `Hexel` units.

**Invariant**: Let $H(C_i)$ denote the set of Hexels occupied by Coxel $C_i$. For any two distinct Coxels $C_i, C_j$ on the same level $L$:
$$H(C_i) \cap H(C_j) = \emptyset$$
*(In plain English: No two distinct Coxels on the same level can overlap or occupy the same Hexel.)*

### 5. Hierarchical Containment

Nested spaces (handled via `Nexel`) are generated within the physical boundary constraint of their parent.

**Invariant**: If $C_j$ is a child of $C_i$ ($C_j \subset C_i$), then all continuous geometric points bounded by $C_j$'s outer polygon must be contained strictly within or on the outer polygon of $C_i$.
*(In plain English: A child space can never spill outside the physical boundaries of its parent space.)*

## System-Level Guarantees

These properties apply to the entire integrated pipeline.

### 6. Reproducibility

**Invariant**: Given identical inputs and an identical engine version, the platform guarantees generation of the exact same discrete topological state.

