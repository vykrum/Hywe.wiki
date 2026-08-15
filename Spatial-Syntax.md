# Spatial Syntax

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
