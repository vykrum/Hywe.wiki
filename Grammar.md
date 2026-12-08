> [!NOTE]
> **Status:** IMPLEMENTED

The HYWE **Grammar** defines the strict structural rules by which programmatic architectural intent is transcribed into machine-readable strings. The **Lexel** (Lexical Element) module is responsible for parsing strings conforming to this grammar into relational trees that the permutation engine can evaluate.

## Core Structure

A HYWE program string is constructed as a sequence of discrete programmatic **nodes** (or expressions). Each node is wrapped in parentheses `()` and separated by commas or whitespace.

The grammar enforces a strict hierarchical ordering scheme defined by the ID structure (e.g., `1`, `1.1`, `1.1.1`), establishing clear parent/child containment and relational lineage.

## Grammar Components

To fully understand how to read and write HYWE intent, the grammar is broken down into three core concepts:

1. **Tokens**: The individual semantic units inside a node (e.g., ID, Area Weight, Label, Extrusion).
2. **Spatial Syntax**: The structural arrangement of these tokens within the parentheses to form valid Context, Minimal, or Extended nodes.
3. **Spatial Encoding**: The methodology for translating complex, real-world architectural programs into concise, well-formed grammar strings.

## The Parser (Lexel)

The Lexel parses this grammar linearly. It reads the string, validates the token structure against the formal grammar, and constructs an abstract syntax tree (AST) of the relational hierarchy.

If the grammar is malformed (e.g., missing a required token like Area Weight, or providing a child ID `2.1` before the parent `2` exists), the compilation will fail predictably during the Lexel stage before any spatial geometry is generated.



## Spatial Syntax

> [!NOTE]
> **Status:** IMPLEMENTED

HYWE uses a lightweight relational syntax to describe programmatic intent through hierarchy, adjacency, and organizational relationships.

The syntax does not directly define geometry. Instead, it establishes computational relationships from which spatial configurations may emerge.

---

## Canonical Syntax

To accommodate varying levels of detail, the HYWE parser (Lexel) accepts three forms of syntax:

### 1. Minimal Syntax
Used for rapid programmatic sketching where only the core hierarchy is needed.
```
(ID / RequestedAreaWeight / Label)
```
*Example:* `(1 / 100 / LivingRoom)`
- **RequestedAreaWeight:** Represents relative weight, not necessarily exact square units. Xyxel reproportions weights to fit the physical boundary area.

### 2. Extended Syntax
Used when specific 3D volume or nested containment rules must be established.
```
(ID / RequestedAreaWeight / Label / Extrusion / B=Base)
```
*Example:* `(1.1 / 30 / Kitchen / 3.0 / B=1)`
- **Extrusion (Optional):** Defines Z-axis thickness.
- **Base (Optional):** Defines the parent ID for nesting logic (used by Nexel).

### 3. Context / Header Syntax
Used to declare the sequence operator, boundary constraints, voids, viewport dimensions, and floor level parameters that govern subsequent nodes within that tier or nest container.
```
(Q=Sequence / L=Level / W=Width / H=Height / X=Mode / E=Entry / B=Base / O=OuterBoundary / I=Islands / T=Thickness / C=AutoCourts)
```
*Minimal Header Example:* `(Q=VRCWEE / L=0)`
*Full Header Example with Site Boundary & Central Courtyard Void:*
```
L0(Q=HRCCNW/L=0/W=30/H=30/X=0/E=0/B=0/O=0,0,30,0,30,30,0,30/I=10,10,20,10,20,20,10,20/T=3)
```

**Header Parameter Reference:**
- **`Q` (Sequence Operator):** The topological Sequence Operator from the 24-operator set ($S$).
- **`L` (Level Index):** Integer Z-axis vertical elevation tier (e.g. `0`, `1`).
- **`W` / `H` (Dimensions):** Logical bounding viewport dimensions in meters / grid units (e.g. `W=30/H=30`).
- **`X` (Boundary Constraint Mode):** Defines how boundaries are enforced:
  - `0`: Active custom boundary and islands mode.
  - `1`: Unbounded absolute placement (standard open-field mode).
  - `2`: Contextual map underlay mode.
- **`E` (Entry Point):** Coordinates (`x,y`) or anchor index defining the main entrance threshold.
- **`B` (Base Reference):** Vertical anchor ID or parent reference.
- **`O` (Outer Boundary):** Comma-separated coordinate pairs defining the closed site polygon: `x1,y1,x2,y2,x3,y3,...`.
- **`I` (Interior Islands / Voids):** Comma-separated coordinate pairs defining keep-out zones / voids (courtyards, lightwells). Multiple distinct island polygons are delimited by hyphens (`-`), e.g., `x1,y1,x2,y2,...-x3,y3,x4,y4,...`.
- **`T` (Extrusion Thickness):** Z-axis vertical volume height (default `3.0`).
- **`C` (Automatic Courts):** Enables automatic consolidated lightwell/court insertion (`C=1` or `C=true`, default off). Nudges boundary access or carves proportional consolidated courts for landlocked spaces while protecting elevated circulation anchors and propagating courts upward across upper levels.

---

## Example Program

### Example 1: Basic Nested Program
`(Q=VRCWEE/L=0) (1/100/Main) (1.1/30/SubRoom/3.0/B=1)`

Reads: *On level 0, using the Vertical-Clockwise-East operator, create a 100-area Main room, and nest a 30-area SubRoom inside it with a 3-unit extrusion.*

### Example 2: Bounded Courtyard Villa Program
`L0(Q=HRCCNW/L=0/W=30/H=30/X=0/E=0/B=0/O=0,0,30,0,30,30,0,30/I=10,10,20,10,20,20,10,20/T=3)(1/15/EntryFoyer)(1.1/20/WestVerandah)(1.2/18/EastVerandah)(1.1.1/22/LivingHall)(1.1.2/16/DiningLoggia)(1.1.1.1/20/MasterSuite)(1.1.1.2/14/Kitchen)(1.2.1/18/GuestSuite)(1.2.2/12/TeaPavilion)`

Reads: *On level 0, within a 30×30m perimeter boundary having a central 10×10m courtyard void (`I=...`), weave a 9-room villa around the courtyard island using the Horizontal-Clockwise-Northwest operator.*

---

## Syntax Philosophy

Programmatic intent is encoded in syntax; geometry is derived from that intent together with explicit computational constraints (Sequence Operators and Boundaries).

---

## Architectural Semantics of HYWE Grammar

The HYWE grammar is not merely a syntax for coordinate generation; every syntactic token encodes an architectural proposition:

| Syntactic Token | Grammar Representation | Architectural Meaning | Computational & Geometric Consequence |
| :--- | :--- | :--- | :--- |
| **`1`** | Root Node ID | Primary programmatic anchor (e.g., Foyer, Core, Lobby). | Seeds the initial Base Hexel at origin `(0,0,0)`. |
| **`1.1`**, **`1.1.2`** | Hierarchical Branch ID | Secondary / tertiary programmatic dependency or suite containment. | Enforces parent-to-child growth vector and spatial clustering around the parent anchor. |
| **`/14/`** | Target Capacity / Size | Relative spatial capacity or target area budget. | Allocates the count of contiguous Hexels to be woven into the node's Coxel cluster. |
| **`/Bed-1/`** | Program Label | Functional room identification and grouping semantics. | Tags generated polygon metadata and boundary edge attributes. |
| **`(1.1.1.2.1/8/Bath-1)`** | Enclosed Node Tuple | A dedicated sub-service space (e.g., en-suite bath attached to Bed-1). | Restricts initial growth seeds to the perimeter of parent node `1.1.1.2`. |
| **`L0`**, **`L1`**, **`N1`** | Container Marker | Vertical level stacking (`L`) or internal nested precinct (`N`). | Defines independent coordinate planes resolved vertically via Zaxel or locally via Nexel. |
| **`VRCWEE`** | Sequence Operator (6-char) | Directional layout sweep (Vertical/Horizontal, Clockwise/Counter, Cardinal entry/exit). | Dictates deterministic tie-breaking during lattice expansion. |
| **`O=0,0,30,0...`** | Outer Boundary Polygon | Rigid site perimeter or envelope constraint. | Clamps room growth inside the polygon envelope. |
| **`I=10,10,20,10...`** | Island Void Polygon(s) | Internal keep-out zones (courtyards, lightwells, atriums). | Voids cells within the island polygon, forcing rooms to wrap around them. |
| **`X=0`** | Boundary Enforcement Flag | Rigid boundary mode toggle (`0` = Bounded, `1` = Unbounded). | Activates boundary/island solver logic and polygon editor view. |




## Spatial Encoding

> [!NOTE]
> **Status:** IMPLEMENTED

HYWE explores how programmatic intent may be encoded computationally through relationships, hierarchy, adjacency, and organizational logic before formal geometry is fully resolved.

---

## Encoding Philosophy

Rather than directly modeling fixed shapes, the system investigates relational encoding as an alternative starting point for spatial exploration.

---

## Encoding Structure

Spatial information is currently represented through lightweight relational syntax.

Example:

(1/17/Foyer)

This encodes:

- relational position
- organizational hierarchy
- relative spatial weight
- programmatic identity

---

## Current Focus

Current investigations focus on:

- discrete spatial topology
- graph-driven organization
- adjacency interpretation
- deterministic configuration generation
- alternate organizational sequencing




