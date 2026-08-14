# Platform Ontology

## Overview

HYWE is not a conventional vector canvas, a floating-point drafting tool, or a wrapper for external 3D libraries. It is a **deterministic spatial logic platform** built on a strict information science ontology. Instead of storing arbitrary geometric shapes, the core engine establishes a formal framework of spatial existence, semantic intent, and topological relationships.

By compiling architectural intent into a rigid mathematical taxonomy, HYWE ensures absolute repeatability and algorithmic clarity. This ontology defines a formal, logical system of what can exist spatially and how those spaces are permitted to interact, ensuring that data structures carry inherent structural meaning.

---

## The Ontological Framework

The core engine operates on a strict separation from the user interface. While features like nodes and links exist purely to facilitate user interaction in the UI layer, the underlying core engine processes spatial reality through a strict taxonomy of mathematical primitives and relational rules.

### 1. Foundational Entities & Chronology (What Exists)

In traditional CAD, a wall or a room is a collection of fluid, arbitrary coordinates. In HYWE, space is discretized into foundational, integer-based structural classes that define a strict generational lineage:

```mermaid
graph TD
    L["Lexel (Parser / Interpreter)"] --> H
    H["Hexel (Atomic Unit)"] --> C["Coxel (Aggregation)"]
    C --> G["Goxel (Geometry Engine)"]
    G --> X["Xyxel (Planar Configurations)"]
    G --> Z["Zaxel (Stacked Configurations)"]
    G --> N["Nexel (Nesting Configurations)"]
```

#### Lexel
The **parser and lexical interpreter** of the HYWE universe. It is responsible for parsing declarative architectural intent (such as structural strings or Base34 URLs) and extracting the semantic architectural program into a logical tree node state.
* **Areas of Investigation:** Syntax parsing, state serialization, and declarative string evaluation.

#### Hexel
The absolute **atomic unit** of the HYWE universe. It is the first and most basic indivisible building block of spatial discretization, anchoring the system to an underlying orthogonal-hexagonal grid. The Hexel functions primarily as a conceptual and computational spatial unit participating in relational organization and topology generation.
* **Areas of Investigation:** Adjacency participation, local organizational behavior, topology propagation, spatial continuity, and clustering interaction.
* *Note: The Hexel should currently be understood as an evolving computational abstraction rather than a finalized geometric or structural system.*

#### Coxel
A higher-order spatial block or cell that **comes after the Hexel**. A Coxel is fundamentally a **collection of Hexels**, aggregating these atomic units to define distinct spatial boundaries and host nested architectures. It is associated with relational continuity, grouping behavior, and computational spatial organization.
* **Areas of Investigation:** Relational grouping, adjacency continuity, topology propagation, organizational clustering, and nested relational behavior.
* *Note: Rather than representing a fixed geometric object, the Coxel describes broader organizational conditions emerging from interconnected relationships. The precise distinction between Hexel and Coxel remains an active area of exploration.*

#### Goxel
The **geometry engine** of the spatial grid. It translates aggregate Coxel relationships into strict geometric primitives. It handles line generation, polygon cleaning, graph relationship maintenance, winding normalization, and geometric area calculations.
* **Areas of Investigation:** Deterministic geometry solving, spatial coordinate extraction, polygon evaluation, and boundary logic.

#### Xyxel
The primitive class responsible for **planar configurations**, mapping two-dimensional relationships, orientation, and structural logic across the horizontal lattice layer. It executes integer-based boundary partitioning and produces 2D layout vectors from the underlying Goxel geometry.
* **Areas of Investigation:** Planimetric boundary conformance, 2D layout generation, orientation mapping, and planar clustering logic.

#### Zaxel
The primitive class responsible for **stacked configurations**, resolving verticality, multi-level relationships, step-ups, and volumetric sequencing along the Z-axis. It reads thickness rules and layers 2D Xyxel layouts into vertically stacked 3D coordinates.
* **Areas of Investigation:** Z-axis stacking logic, elevation mapping, vertical continuity, and 3D volume derivation.

#### Nexel
The primitive class responsible for **nesting configurations**, governing the internal recursive mechanics, self-similar containment, and programmatic structural inclusion within parent spaces. It establishes the "Nesting Context", computing how child spaces (sub-components) are generated and bounded by a parent Coxel's boundary.
* **Areas of Investigation:** Parent-child boundary containment, recursive topological distribution, nesting constraints, and internal layout generation.

### 2. Spatial Axioms (The Rules of Reality)

An ontology must define the immutable constraints of its universe. HYWE enforces these constraints to eliminate precision drift and ensure absolute mathematical predictability:

* **Atomic Grid Constancy:** The engine rejects arbitrary floating-point coordinates. Every spatial element must resolve cleanly to the discrete, integer-based atomic Hexel lattice.
* **Pure Mathematical Determinism:** The spatial platform relies on deterministic spatial logic and custom arithmetic. Given the same seed and structural parameters, the engine will compile identical spatial layouts every single time because the underlying atomic positions are mathematically absolute.

### 3. Mereotopology (How Spaces Relate)

The core value of HYWE’s ontology is its focus on defining relationships rather than static positions, evaluating how spaces partition, aggregate, stack, nest, and evolve:

* **Recursive Self-Similar Hierarchy:** Space planning is endogenous. Higher-order spatial blocks (Coxels) dynamically host and distribute nested child spaces via Nexel routing, establishing a strict, self-similar spatial genealogy built entirely out of atomic Hexel clusters.
* **Procedural Topological Adjacency:** Rooms, circulation paths, and structural weight recognize their neighbors procedurally based on Hexel, Xyxel, Zaxel, and Nexel connectivity. The engine resolves layout logic across planar, stacked, and nested boundaries before physical lines are generated.

---

## Why a Strict Ontology Matters

* **Token-Efficient Compiling:** Because space is governed by an atomic taxonomy rather than heavy geometry, complex architectural layouts can be represented as lightweight, declarative strings referencing Hexel configurations. This makes the spatial data highly optimized for storage, transmission, and algorithmic manipulation.
* **Semantic Translation:** It bridges the gap between natural language design intent and physical geometry. The ontology allows a translation layer to map declarative architectural prompts directly to discrete spatial coordinates, grounding abstract human programs into a rule-bound spatial reality.
* **Pure Structural Independence:** By decoupling the structural logic from external visual renderers, the engine remains highly performant, portable, and mathematically pure.