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

