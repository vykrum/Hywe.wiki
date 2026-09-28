> [!NOTE]
> **Status:** IMPLEMENTED

## Overview

HYWE is not a conventional vector canvas, a floating-point drafting tool, or a wrapper for external 3D libraries. It is a **deterministic spatial logic platform** built on a strict information science ontology. Instead of storing arbitrary geometric shapes, the core engine establishes a formal framework of spatial existence, semantic intent, and topological relationships.

By compiling programmatic intent into a rigid mathematical taxonomy, HYWE ensures repeatability and algorithmic clarity. This ontology defines a formal, logical system of what can exist spatially and how those spaces are permitted to interact, ensuring that data structures carry inherent structural meaning.

---

## The Six Facets of HYWE

To eliminate conceptual ambiguity across software, research, and data domains, HYWE is formally categorized into six explicit facets:

| Facet | Formal Designation | Core Function |
| :--- | :--- | :--- |
| **HYWE as Method** | *Relational Spatial Topology* | Solves architectural space planning by resolving hierarchy, adjacency, containment, and circulation sequence *before* geometric realization. |
| **HYWE as Computational Model** | *Deterministic Hygrid Substrate* | A discrete spatial computational substrate organizing underlying integer lattice primitives through 24 deterministic directional sequence operators ($Q_0 \dots Q_{23}$) and parity constraints without probabilistic heuristics. |
| **HYWE as Syntax** | *HYWE Spatial Syntax* | A compact, tokenized alphanumeric grammar encoding design trees, spatial scales, level sequences, and boundaries into URL-safe, stateless hashes. |
| **HYWE as Software** | *HYWE Web Environment* | An edge-native, zero-install WebAssembly application built in functional F# (Bolero/Elmish) with WebGPU hardware-accelerated 3D spatial extrusion. |
| **HYWE as Dataset** | *Spatial Configuration Corpus* | A publicly indexed Hugging Face dataset ([`vykrum/hywe-spatial-dataset`](https://huggingface.co/datasets/vykrum/hywe-spatial-dataset)) providing structured pairings of architectural intent, relational syntax, and resolved geometries. |
| **HYWE as Research Program** | *Computable Spatial Reasoning* | An inquiry exploring whether spatial architectural reasoning can be formally represented, evaluated, and learned as structured relational data. |

---

## The Ontological Framework

The core engine operates on a strict separation from the user interface. While features like nodes and links exist purely to facilitate user interaction in the UI layer, the underlying core engine processes spatial reality through a strict taxonomy of mathematical primitives and relational rules.

### 1. Foundational Entities & Chronology (What Exists)

In traditional CAD, a wall or a room is a collection of fluid, arbitrary coordinates. In HYWE, space is discretized into foundational, integer-based structural classes that define a strict generational lineage:

```text
ARCHITECTURAL PROGRAM
        │
        ▼
     LEXEL
  program parsing
        │
        ▼
  SEQUENCE Q
   (24 operators)
        │
        ▼
  HEXEL ALLOCATION
   integer lattice
        │
        ▼
      COXEL
  cluster formation
        │
        ▼
      GOXEL
  boundaries & islands
        │
        ▼
      XYXEL
  planar configuration
        │
        ├──────────────┐
        ▼              ▼
      NEXEL          ZAXEL
 (Xyxel within)  (Xyxel above)
     nesting        stacking
        │              │
        └──────┬───────┘
               │
        ┌──────┴───────┐
        ▼              ▼
     GRAPHICS       ANALYSIS
  2D SVG / 3D GPU   topological
    rendering         metrics
```

#### Lexel

> [!NOTE]
> **Status:** IMPLEMENTED

The **parser and lexical interpreter** of the HYWE universe. It is responsible for parsing declarative programmatic intent (such as `.hyw` syntax strings or serialized URL state) and extracting the semantic architectural program into a logical tree node state.

**Data Model:**
- **Type**: Record (`LexelAttributes`, `LexelNode`, `LexelBlock`)
- **Fields (Node)**: `Id` (string), `Area` (int), `Label` (string), `Extrusion` (float option), `Base` (string option)
- **Fields (Attributes)**: `Sequence`, `Level`, `Base`, `Scale`, `Entry`, `OuterBoundary`, `Islands`, `Thickness`, `Width`, `Height`
- **Invariants**: All nodes must resolve to a strict hierarchical tree grouped by Dot-notation ID.

#### Hexel

> [!NOTE]
> **Status:** IMPLEMENTED

The **atomic unit** of the Hygrid substrate. It is the indivisible computational unit of spatial discretization, anchoring the system to an underlying integer lattice. The Hexel carries explicit occupancy semantics (`AV`, `RV`, `EX`) and participates in relational organization, traversal sequence resolution, and deterministic topology compilation.

**Data Model:**
- **Type**: Discriminated Union (`Hxl`)
- **States**: 
  - `AV` (Available: `x: int, y: int, z: int`)
  - `RV` (Reserved: `x: int, y: int, z: int`)
  - `EX` (Exposed/External: `x: int, y: int, z: int`)
- **Invariants**: Hexels resolve to integer coordinate triples (`x, y, z`) on the validated lattice, with relational propagation enforced by 24 predefined `Sqn` (Sequence) operators.

#### Coxel

> [!NOTE]
> **Status:** IMPLEMENTED

A higher-order spatial block or cell that **comes after the Hexel**. A Coxel is fundamentally an **aggregation of connected Hexels logically grouped around a root Base Hexel**, defining distinct spatial boundaries and hosting nested architectures. It is associated with relational continuity, grouping behavior, and computational spatial organization.

**Data Model:**
- **Type**: Record (`Cxl`)
- **Fields**: `Name` (Prp), `Rfid` (Prp), `Size` (Prp), `Seqn` (Sqn), `Base` (Hxl), `Hxls` (Hxl[])
- **Properties (Prp)**: `Label`, `Refid`, `Count`
- **Canonical Definition**: A set of connected Hexels logically grouped around a root Base Hexel, constructed sequentially by a fixed topological operator. (Note: The computational distinction is defined by the current formal model; broader geometric and semantic interpretations remain an area of research).
- **Invariants**: A Coxel is defined by a Base Hexel and an array of adjacent child Hexels. Spatial collisions must be resolved through topological rules.

#### Goxel

> [!NOTE]
> **Status:** IMPLEMENTED

The **geometry engine** of the spatial grid. It generates **Hygrid-specific geometry**, evaluating discrete grid boundaries, islands, polygon containment, and coordinate transformations between atomic cluster organization and planar layout configurations.
* **Key Responsibilities:** Hygrid-tailored polygon generation, boundary capture, island resolution, winding normalization, perimeter calculation, and geometric clipping.

#### Xyxel

> [!NOTE]
> **Status:** IMPLEMENTED

The primitive class responsible for **planar configurations**, mapping two-dimensional relationships, orientation, and structural logic across the horizontal lattice layer. It executes integer-based boundary partitioning and produces 2D layout vectors from the underlying Goxel geometry.

**Data Model:**
- **Type**: Record (`LayoutContext`, `LayoutTree`)
- **Fields**: `Seq`, `Elevation`, `Boundary`, `Islands`, `EntryFallback`, `InitialOcc`, `ScaledTree`, `Ratio`, `Parent`
- **Invariants**: Xyxel executes "reproportioning" (scaling node areas to fit physical boundaries) and enforces topological collision avoidance by validating Base Coxels against the boundary matrix before resolving the final 2D geometric configuration.

#### Zaxel

> [!NOTE]
> **Status:** IMPLEMENTED

The primitive class responsible for **stacked configurations** (*a Xyxel above a Xyxel*), resolving verticality, multi-level relationships, step-ups, and volumetric sequencing along the Z-axis. It reads thickness rules and layers 2D Xyxel layouts into vertically stacked 3D coordinates.

**Data Model:**
- **Type**: Record (`BuildState`)
- **Fields**: `Cxls`, `Bounds`, `Elvs`, `Ratio`, `RootW`, `RootH`, `RootO`, `RootI`
- **Invariants**: Zaxel operates as a purely functional state-carrying loop over Xyxel, preserving a uniform scaling ratio across all vertical layers to ensure identical massing proportions, linking multi-story `Base` nodes to their corresponding host Coxels on lower levels.

#### Nexel

> [!NOTE]
> **Status:** IMPLEMENTED

The primitive class responsible for **nesting configurations** (*a Xyxel within a Xyxel*), governing the internal recursive mechanics, self-similar containment, and programmatic structural inclusion within parent spaces. It establishes the "Nesting Context", computing how child spaces (sub-components) are generated and bounded by a parent Coxel's boundary.

**Data Model:**
- **Type**: Record (`NestData`)
- **Fields**: `Marker` (string), `BaseNodeId` (string), `Attributes` (`LexelAttributes`), `Nodes` (`LexelNode list`)
- **Invariants**: Nexel acts as a topological router, translating a parent Coxel's outer Hexel ring (`outerHxls`) into boundary constraints (`OuterStr`) before delegating internal layout generation back to the planar Xyxel engine.

### 2. Spatial Axioms (The Rules of Reality)

An ontology must define the immutable constraints of its universe. HYWE enforces these constraints to eliminate precision drift and ensure mathematical predictability:

* **Atomic Grid Constancy:** The engine rejects arbitrary floating-point coordinates. Every spatial element must resolve cleanly to the discrete, integer-based atomic Hexel lattice.
* **Pure Mathematical Determinism:** The spatial platform relies on deterministic spatial logic and custom arithmetic. Given identical program, sequence, level, boundary, island constraints, and engine version, HYWE produces the same discrete configuration every single time because the underlying atomic positions are mathematically exact.

### 3. Mereotopology (How Spaces Relate)

The core value of HYWE’s ontology is its focus on defining relationships rather than static positions, evaluating how spaces partition, aggregate, stack, nest, and evolve:

* **Recursive Self-Similar Hierarchy:** Space planning is endogenous. Higher-order spatial blocks (Coxels) dynamically host and distribute nested child spaces via Nexel routing, establishing a strict, self-similar spatial genealogy built from atomic Hexel clusters.
* **Procedural Topological Adjacency:** Rooms, circulation paths, and structural weight recognize their neighbors procedurally based on Hexel, Xyxel, Zaxel, and Nexel connectivity. The engine resolves layout logic across planar, stacked, and nested boundaries before physical lines are generated.

---

## Why a Strict Ontology Matters

* **Token-Efficient Compiling:** Because space is governed by an atomic taxonomy rather than heavy geometry, complex architectural layouts can be represented as lightweight, declarative strings referencing Hexel configurations. This makes the spatial data highly optimized for storage, transmission, and algorithmic manipulation.
* **Semantic Translation:** It bridges the gap between human intent and physical geometry. The ontology allows the engine to map a declarative hierarchical syntax directly to discrete spatial coordinates, grounding abstract programs into a rule-bound spatial reality.
* **Pure Structural Independence:** By decoupling the structural logic from external visual renderers, the engine remains highly performant, portable, and mathematically pure.

---

## Two-Layer Vocabulary Architecture

To prevent implementation terminology from obscuring architectural theory, HYWE maintains a strict two-layer vocabulary mapping architectural domain concepts to internal computational modules:

```mermaid
graph LR
    subgraph Layer 1: Architectural Domain Concepts
        A1[1. Programmatic Intent] --> A2[2. Symbolic Encoding]
        A2 --> A3[3. Flow Parsing]
        A3 --> A4[4. Lattice Quantization]
        A4 --> A5[5. Cluster Formation]
        A5 --> A6[6. Boundary Geometry]
        A6 --> A7[7. Planar Distribution]
        A7 --> A8[8. Volumetric Massing]
    end

    subgraph Layer 2: Implementation Modules
        B1[NodeTree / BoundaryEditor] --> B2[HYWE Syntax .hyw]
        B2 --> B3[Lexel]
        B3 --> B4[Hexel]
        B4 --> B5[Coxel]
        B5 --> B6[Goxel]
        B6 --> B7[Xyxel / Nexel]
        B7 --> B8[Zaxel / WebGPU]
    end

    A1 -.-> B1
    A2 -.-> B2
    A3 -.-> B3
    A4 -.-> B4
    A5 -.-> B5
    A6 -.-> B6
    A7 -.-> B7
    A8 -.-> B8
```

