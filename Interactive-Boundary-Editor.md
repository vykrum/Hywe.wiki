# Interactive Boundary Editor

The **Interactive Boundary Editor** in HYWE allows you to define physical site boundaries, footprint constraints, and plot limits. To support both real-world and conceptual design workflows, HYWE provides an optional **Contextual Background Map** system.

## Boundary Editor Modes

HYWE supports two complementary approaches to defining site boundaries:

---

### 1. Blank Canvas Mode

For conceptual studies, speculative projects, or abstract topological investigations, boundaries may be created on an empty canvas without any geographic reference.

<img width="550" height="841" alt="BoundaryEditor-blank" src="https://github.com/user-attachments/assets/9c05f23d-3a1d-42e6-9c8a-22f065f9d778" />

**Benefits**

* Complete geometric freedom.
* Faster exploration of conceptual layouts.
* Suitable for early-stage design thinking.
* Independent of any specific geographic location.

In this mode, users define dimensions, proportions, and footprint limits entirely through geometric input.

---

### 2. Contextual Map Mode

When enabled, a geographic map layer is displayed beneath the boundary editor, allowing designers to trace and align boundaries using real-world spatial information.

<img width="566" height="849" alt="BoundaryEditor-map" src="https://github.com/user-attachments/assets/d7d77bc9-ec90-43aa-b605-fa1b52556420" />

**Benefits**

* Trace existing parcels, campuses, or development sites.
* Align boundaries with roads, topography, and surrounding urban context.
* Quickly establish realistic site proportions and dimensions.
* Maintain accurate spatial relationships while defining design constraints.

**Workflow**

1. Open the **Interactive Boundary Editor**.
2. Enable **Map Context Mode**.
3. Pan and zoom to the desired site location.
4. Draw or edit the boundary directly over the map.
5. Generate the HYWE syntax as usual.

> The map serves purely as a visual reference. Once the boundary is defined, the geographic layer is decoupled from the computational workflow.

---

## What is Map Context?

Map Context provides a geographic underlay—such as street, topographic, or satellite imagery—that can be used as a visual guide while creating site boundaries.

The map helps establish:

* Existing site extents.
* Neighbouring infrastructure.
* Urban relationships.
* Real-world scale and orientation.

The contextual layer is intended solely as a design aid and does not influence the underlying syntactical generation process.

---

## Topological Independence

HYWE remains fundamentally a **topological design engine**.

While maps may assist in defining geometric constraints, the generated spatial logic is driven by:

* Programmatic relationships.
* Sequence logic.
* Exchange structures.
* Topological syntax.

The geographic background itself is never used as computational input.

Only the resulting boundary geometry becomes part of the HYWE generation process.

> **Important:** Maps are entirely optional. Whether a boundary is drawn using a real-world map or on a blank canvas, HYWE computes spatial organization from the defined topology and geometric constraints—not from the map imagery itself.
