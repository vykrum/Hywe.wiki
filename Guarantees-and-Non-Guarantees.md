> [!NOTE]
> **Status:** IMPLEMENTED

As an experimental spatial computing engine, HYWE provides a very specific set of mathematical and computational guarantees. It is equally important to understand what the engine does *not* currently guarantee, in order to clearly separate its deterministic topological solver from broader architectural requirements.

---

## Epistemic Demarcation Framework

To maintain scientific integrity across the HYWE documentation, Wiki, and research publications, all technical statements adhere to a strict four-tier epistemic demarcation:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       EPISTEMIC DEMARCATION RUBRIC                          │
├─────────────────┬───────────────────────────────────────────────────────────┤
│ [IS]            │ Implemented & Verified in Code                            │
│                 │ Pure computational mechanisms, AST structures, or algorithms│
│                 │ directly verifiable in the source codebase.              │
├─────────────────┼───────────────────────────────────────────────────────────┤
│ [DEMONSTRATES]  │ Empirically Observed & Verified on Tested Domain          │
│                 │ Empirical performance, topology hash matches, or         │
│                 │ benchmark results over canonical test sets. (Must NOT be  │
│                 │ generalized into unverified universal proofs).          │
├─────────────────┼───────────────────────────────────────────────────────────┤
│ [HYPOTHESIZES]  │ Theoretical Proposition Awaiting Testing                  │
│                 │ Mathematical, topological, or architectural hypotheses   │
│                 │ whose general boundaries remain under active study.       │
├─────────────────┼───────────────────────────────────────────────────────────┤
│ [HORIZON]       │ Future Practice & Vision                                  │
│                 │ Hypothesized workflows, design studio integrations, and   │
│                 │ long-term architectural practice applications.            │
└─────────────────┴───────────────────────────────────────────────────────────┘
```

### Documentation Authoring Guidelines
- **Avoid Universal Claims on Empirical Evidence**: Never state that a test suite *"ensures universal invariants across all possible inputs"*. State instead: *"provides empirical verification of topological consistency across the tested canonical input suite under engine build X"*.
- **Distinguish Design Intent from UX Claims**: Distinguish between UX goals (*"HYWE is designed to eliminate the need for manual coordinate drafting"*) and unsupported empirical claims (*"has no learning curve"*).

---

## What is Guaranteed

The HYWE core engine stratifies its guarantees into three layers of rigor:

### Mathematical Invariants
Properties proven from the algorithm itself:
1. **Deterministic sequence evaluation:** Given the same sequence operator ($Q \in S$), the engine will always execute the same topological routing logic.

### Implementation Invariants
Properties verified by the WebAssembly benchmark suite:
2. **Discrete/integer topological operations:** Core operations like adjacency tracking and polygon generation are handled via integer math, preventing floating-point rounding errors at the topological layer.
3. **Collision avoidance:** Two Coxels on the same level ($L$) will never claim the same underlying Hexel coordinate.
4. **Hierarchical interpretation:** A nested child node in the syntax will be routed to exist within the boundary footprint of its parent node.

### System-level Guarantees
Properties of the complete pipeline under stated version conditions:
5. **Reproducibility:** Given identical inputs and an identical engine version, the engine will produce the exact same discrete topological state.

> [!NOTE]
> The WebAssembly benchmark suite continuously verifies the Implementation Invariants and System-level Guarantees across the tested input space, ensuring exact one-to-one area scaling mapping without rounding loss. Formal mathematical proofs for specific algorithms (Mathematical Invariants) are detailed in the `Canonical-Conformance-Specification`.

## What is NOT Guaranteed

HYWE currently makes no claims regarding the following properties:

1. **24 unique outputs for every input:** The 24 Sequence Operators will not necessarily yield 24 *unique* topological configurations. For simple programs with few nodes, multiple sequence operators may result in the exact same adjacency matrix.
2. **Architectural optimality:** The engine produces geometrically valid layouts based on intent, but it does not guarantee that the result is the "best" or most efficient layout for human habitation.
3. **Continuous geometric exactness:** While the discrete integer grid is mathematically exact, transforming that grid into 2D vectorized boundaries introduces unavoidable discretization approximation relative to true continuous geometry. Certain architectural phenomena cannot be represented naturally by the lattice, such as:
   - Diagonal or curved circulation and walls
   - Irregular or non-orthogonal room proportions
   - Radial spatial organizations
   - Organic site boundaries
   - Fine-grained furniture-scale constraints and turning radii
4. **Structural validity:** The engine calculates topology and massing but performs no physics or structural load-bearing analysis.
5. **Circulation quality:** Passageways and adjacencies are mapped, but the *quality* or code-compliance of that circulation is not evaluated.
6. **Universal feasibility:** The generated layout may be topologically correct while remaining practically unbuildable due to site context or material constraints.
7. **Semantic architectural correctness:** A "Bathroom" node and a "Living Room" node are treated identically by the topology solver (differentiated only by area and hierarchy), regardless of their real-world semantic requirements (e.g., plumbing walls, natural light).

---

## Pre-Geometric Ideation vs. Metric Habitability

A foundational design principle of HYWE is the deliberate distinction between early **pre-geometric topological exploration** and final **metric habitability**. Resolving spatial adjacencies and packing schemas during schematic design does not equate to enforcing construction-level habitability.

### 1. The Distinction Between Topological Partitioning and Metric Habitability
In architectural theory, it is essential to distinguish between **topological organization** and **metric habitability**:

- **Topological Spatial Partitioning**: The discrete mathematical relationships of enclosure, hierarchy, shared boundaries, and connectivity ($A \sim B, A \subset B$). Resolving whether a Study is adjacent to a Foyer, or whether a Bedroom nests inside a private wing, is a relational question that can be solved purely on an integer lattice.
- **Metric Habitability**: The ensemble of physical, material, and regulatory constraints necessary for human occupation—such as minimum corridor clear-widths (e.g., $\ge 1.2\text{ m}$), egress travel distances, plumbing wet-wall vertical alignments, door swing clearances, daylight illumination factors, and structural load-bearing span limits.

HYWE intentionally and strictly isolates the former from the latter.

### 2. The Failure Mode of Continuous Solvers: Premature Metric Commitment
Traditional geometric solvers (such as genetic algorithms or continuous relaxation engines) fail to support early ideation effectively because they conflate topological organization with metric habitability from the outset. By attempting to solve for exact wall thicknesses, continuous dimensions, and code compliance simultaneously during schematic brainstorming, continuous solvers over-constrain the design space. This frequently leads to:
- Optimization stagnation in awkward local minima.
- Unusable "compromise" layouts where rooms have distorted, non-orthogonal shapes.
- High computational friction that prevents rapid lateral exploration under design uncertainty.

### 3. "Pre-Geometric" Ideation as a Seed for Downstream Curation
When HYWE describes its schematic output as "provisional and non-habitable," it explicitly emphasizes that the engine produces **pre-geometric topological scaffolds** rather than finished, permit-ready construction documents. 

The generated configurations establish valid programmatic adjacencies, relative area massing, and volumetric envelopes on a clean integer lattice. These outputs are valuable for "downstream architectural curation" precisely because they provide an unconstrained, diverse set of topological options that the human architect can inspect, select, and import into production CAD environments for metric and habitability detailing.


