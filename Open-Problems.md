# Open Problems

> [!NOTE]
> **Status:** RESEARCH

HYWE is an evolving research framework and many fundamental questions remain unresolved.

---

## Inhabitability vs Relational Abstraction

Can mathematically coherent organizational systems consistently produce inhabitable architectural conditions?

A fundamental open problem is that **relational and topological coherence is not equivalent to architectural quality**. A generated layout can be mathematically valid, collision-free, and deterministic while remaining a poor architectural design. 

To bridge this gap, HYWE is developing formal evaluation functions through continuous testing. The goal is to define an explicit scoring function:
$$Score(C | P, O, I)$$
measuring how well a deterministic topology ($C$) satisfies the program ($P$), boundaries ($O$), and islands ($I$). Tools like the `BenchmarkTests` suite serve as our experimental instrument—measuring Compactness, Adjacency Satisfaction, and Circulation against the 24 Sequence Operators ($S$) across canonical architectural problems. The operators provide an experimentally controlled candidate set. Identifying measurable quality metrics (e.g., flow, visibility) to score these valid configurations remains our highest priority.

---

## Evaluation and Quality Metrics

Given two or more mathematically valid topological configurations, how does HYWE measure their relative quality?

---

## Emergence vs Control

How much organizational behavior should emerge computationally versus being intentionally directed by the designer?

---

## Discrete vs Continuous Organization

Can discrete relational systems produce meaningful spatial continuity?

---

## Human Legibility

How can computationally generated organizational logic remain understandable and navigable to human occupants?

---

## Determinism vs Flexibility

How can deterministic systems preserve adaptability and ambiguity during design exploration?
