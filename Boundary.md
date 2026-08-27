The **Boundary** tab in the lower half of the interface provides an interactive environment for defining the rigid, outer constraints of your spatial site before layout generation occurs.

Unlike the interactive tree, which focuses on the relational program, the Boundary interface allows you to sculpt the physical container that your generated layout must conform to. This is crucial for real-world architectural applications where a building must fit within a specific property line or existing structural shell.

<img width="875" alt="HYWE_Boundary" src="https://github.com/user-attachments/assets/831a790c-f01a-4e0e-a08f-5c1a6d9628a5" />
![HYWE_Boundary](assets/HYWE_Boundary.png)

### What is a Boundary?
In HYWE, a **Boundary** is the closed polygonal limit within which the 2D floor plan is generated. It serves as the physical container that defines the outer extents of the site or architectural footprint.

### What is an Island?
An **Island** is a void or "keep-out" zone located *inside* the outer boundary. Islands represent areas where no building mass is allowed to be placed. Common use cases include preserving existing features or designating unbuildable areas.

### Why are they needed?
In real-world applications, designs must often conform to specific site constraints or existing structural shells. The Boundary provides this definition, ensuring the generated layout has a specific context and physical extent. Islands are required for scenarios where certain areas within that context must remain empty, allowing for amenities, natural features, or circulation paths that pierce through the building mass.

## Functionality

* **Defining the Polygon:** Users can trace or define the outer limits of the site. Because HYWE is deterministic, this boundary is mapped directly to the underlying `Hexel` lattice.
* **Islands and Voids:** You can define internal keep-out zones (such as existing elevator shafts or courtyards) that the generated configuration must route around.
* **Planimetric Conformance:** Once a boundary is defined, the engine's `Xyxel` layout logic ensures that all generated rooms push outward to fill the boundary completely, without ever spilling outside the designated constraints.

For deeper technical details on how boundaries are computed and enforced, see the [[Interactive-Boundary-Editor]] research page.


## Interactive Boundary Editor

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


