# Grammar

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
Used to declare the sequence operator and floor level parameters that apply to the subsequent nodes.
```
(Q=SequenceOperator / L=Level)
```
*Example:* `(Q=VRCWEE / L=0)`
- **Q:** The topological Sequence Operator from the 24-operator set ($S$).
- **L:** The Z-axis Level index (used by Zaxel).

---

## Example Program

A complete, parsable string combining these syntaxes looks like this:

`(Q=VRCWEE/L=0) (1/100/Main) (1.1/30/SubRoom/3.0/B=1)`

Which reads: *On level 0, using the Vertical-Clockwise-East operator, create a 100-area Main room, and nest a 30-area SubRoom inside it with a 3-unit extrusion.*

---

## Syntax Philosophy

programmatic intent is encoded in syntax; geometry is derived from that intent together with explicit computational constraints (Sequence Operators and Boundaries).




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




