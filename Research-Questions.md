HYWE operates primarily as an experimental apparatus to investigate computational architectural design. Rather than just being software that executes a specific workflow, it is designed to explore foundational questions.

## Core Research Questions

* **Can architectural spatial intent be represented independently of geometric realization?**
* **Can relational architectural descriptions be deterministically compiled into spatial topologies?**
* **Can discrete spatial representations provide useful design-space exploration without relying on stochastic optimization?**
* **How does configuration space grow as spatial intent becomes more complex?**
* **What architectural knowledge can be encoded in the compiler without reducing design to predefined templates?**
* **Can the resulting representation become an intermediate representation for subsequent analysis, structure, fabrication, or machine learning?**

By explicitly framing HYWE around these questions, the project maintains a persistent distinction between:
1. **What HYWE is:** The current theory and implementation.
2. **What HYWE demonstrates:** Things supported by experiments.
3. **What HYWE hypothesizes:** Interesting propositions that haven't yet been demonstrated.
4. **What HYWE might become:** Future research.

---

## Research Trajectory

HYWE's long-term ambition is not to immediately declare a new architectural design methodology, but to proceed through a rigorous sequence of exploration:

1. **HYWE 1 — Spatial Compiler**: Establish the core computational model.
2. **HYWE 2 — Configuration Space**: Understand what kinds of spatial possibilities the model produces.
3. **HYWE 3 — Spatial Behaviour**: Understand sensitivity, convergence, equivalence, hierarchy, density, topology, etc.
4. **HYWE 4 — Design Practice**: Investigate how architects actually design *with* this computational model.
5. **HYWE 5 — Emergent Language**: Determine whether repeated application produces recognizable spatial characteristics.

Only after progressing through this trajectory might an alternative design approach, or even an emergent architectural style, become evident.

---

## Open Problems in Development

### Inhabitability vs Relational Abstraction
Can mathematically coherent organizational systems consistently produce inhabitable architectural conditions?

A fundamental open problem is that **relational and topological coherence is not equivalent to architectural quality**. A generated layout can be mathematically valid, collision-free, and deterministic while remaining a poor architectural design. 

To bridge this gap, HYWE is developing formal evaluation functions through continuous testing. The goal is to define an explicit scoring function:
$$Score(C | P, O, I)$$
measuring how well a deterministic topology ($C$) satisfies the program ($P$), boundaries ($O$), and islands ($I$). Identifying measurable quality metrics (e.g., flow, visibility) to score valid configurations remains our highest priority.

### Emergence vs Control
How much organizational behavior should emerge computationally versus being intentionally directed by the designer?

### Discrete vs Continuous Organization
Can discrete relational systems produce meaningful spatial continuity?

### Human Legibility
How can computationally generated organizational logic remain understandable and navigable to human occupants?

### Determinism vs Flexibility
How can deterministic systems preserve adaptability and ambiguity during design exploration?

---

## Future Research & Speculative Modules

> [!NOTE]
> The following areas remain conceptual or speculative and are not currently implemented.

### Structural Logic
HYWE currently does not implement structural analysis or engineering validation systems. However, future research may investigate whether relational spatial organization can also support distributed structural interpretation, including:
- cumulative structural behavior
- local relational transfer
- topology-aware structural organization
- distributed continuity systems

### DFMA Integration (Design for Manufacture and Assembly)
DFMA Integration explores how the deterministic spatial logic of HYWE can be translated into manufacturable components. Because HYWE space is discretized and rigorously bound by the atomic `Hexel` grid, structural outputs do not suffer from the floating-point inconsistencies that plague traditional CAD-to-CAM workflows. The conceptual goal is to map `Xyxel` and `Zaxel` configurations directly to a library of standardized physical components, allowing for seamless, algorithmic generation of a Bill of Materials (BOM) and assembly logic.

### Adaptive Aggregation
Adaptive Aggregation investigates how spatial organization may evolve through relational interaction rather than fixed composition. HYWE explores whether larger spatial organizations may emerge gradually through adjacency, hierarchy, relational continuity, and topology propagation. HYWE does not treat adaptive systems as replacements for architectural authorship, but rather as computational systems to assist designers in navigating complexity, evaluating alternatives, and exploring spatial variation while preserving intentional design direction.
