The **Boundary** tab (located in the **Inputs** cluster of the tab navigation strip alongside the **[[Input]]** tab) provides an interactive environment for defining rigid site boundaries, plot constraints, and interior void islands before layout generation occurs.

Unlike the space program tree, which focuses on relational topology, the Boundary interface allows you to sculpt the physical container that your generated layout must conform to. This is crucial for real-world architectural applications where a building must fit within a specific property line or existing structural shell.

### Dynamic Tab Status & Compilation Trigger

* **Dynamic Bound / Unbound Indicator:** The tab button dynamically communicates boundary enforcement state:
  * **`Boundary (Bound)`**: Rendered with an emerald green highlight and closed-polygon icon when boundary enforcement is active.
  * **`Boundary (Unbound)`**: Rendered with a red highlight and open dashed-polygon icon when site constraints are disabled.
* **Dedicated hyWEAVE Trigger:** At the bottom of the Boundary panel, a dedicated **hyWEAVE** button alerts whenever boundaries or islands have been modified (`boundary altered - hyWEAVE to apply changes`). Clicking it compiles the layout and immediately switches to the **[[Layout]]** tab.
* **Automatic Re-weave on Navigation:** Switching from the Boundary panel to any other panel with uncommitted boundary edits automatically executes `hyWEAVE` and updates the spatial canvas.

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
* **Planimetric Conformance:** Once a boundary is defined, the engine's `Xyxel` layout logic ensures that all generated rooms push outward to fill the boundary, without spilling outside the designated constraints.

---

## Interactive Boundary Editor

The **Interactive Boundary Editor** in HYWE allows you to define physical site boundaries, footprint constraints, and plot limits through an interactive SVG viewport and dedicated ribbon controls.

### Toolbar Modes & Toggles

The ribbon header above the boundary canvas provides four primary mode selectors:

* **Site (`None` / `Boundary`):**
  * `None`: Generates unconstrained, natural layouts without perimeter boundary clipping.
  * `Boundary`: Actively restricts space generation within the outer perimeter polygon and wraps around all internal island voids.
* **Count (`Relative` / `Absolute`):**
  * `Relative`: Dynamically reproportions space area weights to fit within the available net site footprint.
  * `Absolute`: Allocates the exact numerical module/hexel counts defined in the interactive tree, even if they underfill or challenge the boundary perimeter.
* **Base (`None` / `Map`):**
  * `None`: Blank canvas mode driven by user-specified dimensions (`Width`, `Height`, and `Scale`).
  * `Map`: Contextual OpenStreetMap underlay with real-world spatial positioning and geographic scaling.
* **Courts (`Off` / `Auto`):**
  * `Off`: Generates layouts without automatic court carving and allows independent level-wise sequence operator selection on upper levels.
  * `Auto`: Automatically nudges perimeter access or carves consolidated, height-proportional lightwells/courts for landlocked rooms (`C=1`), protecting elevated vertical-circulation anchors, propagating courts upward to upper levels, and keeping levels sequence-aligned.

### Dimensions & Scale Controls

When in blank canvas mode (`Base: None`), explicit dimension inputs become editable:
* **Width & Height:** Numerical inputs defining the boundary canvas bounding box in metric grid units.
* **Scale Ratio:** Displays the current spatial ratio (`Scale : 1`), automatically calculated from canvas geometry or geographic map zoom.

### Toolbar Actions

The right column of the toolbar provides crucial editing tools:
* **Boundary Guide:** Opens an in-app reference dialog detailing all toolbar modes and direct canvas interaction shortcuts.
* **Reset Boundary:** Instantly restores the perimeter polygon to the default rectangular bounding envelope around the site canvas.
* **Undo (`Ctrl+Z`) & Redo (`Ctrl+Y`):** Full transaction history with pre-drag snapshots, allowing designers to safely revert vertex edits, island moves, or deletions.
* **Lock / Locked:** Freezes boundary editing to prevent accidental changes during navigation or when tweaking tree parameters.

---

## Direct Canvas & Vertex Interactions

The boundary SVG editor supports direct, intuitive manipulation:

| Action | Interaction Method |
| :--- | :--- |
| **Select Vertex** | Click or tap a vertex handle (turns highlighted). |
| **Delete Vertex** | Press `Delete` or `Backspace` on a selected vertex, or **double-click / double-tap** the vertex. |
| **Add Vertex** | Hover near any perimeter or island edge to reveal the **ghost vertex**, then click/tap to insert. |
| **Move Whole Island** | Click and drag inside the interior body of an island to translate the entire void without altering its shape. |
| **Add Island** | Double-click any empty area inside the outer boundary to insert a new square void island. |
| **Delete Island** | Double-click inside the body of an existing island to remove it. |
| **Relocate Entrance** | Click and drag the entrance marker along the perimeter to re-anchor the primary ingress point. |
| **Scale-Invariant Elements** | Vertex handles, ghost vertices, and entrance points maintain a consistent, touch-friendly physical hit target regardless of zoom level. |

---

## Boundary Editor Modes

HYWE supports two complementary approaches to defining site boundaries:

### 1. Blank Canvas Mode

For conceptual studies, speculative projects, or abstract topological investigations, boundaries may be created on an empty canvas without any geographic reference.

<img width="550" height="841" alt="BoundaryEditor-blank" src="https://github.com/user-attachments/assets/9c05f23d-3a1d-42e6-9c8a-22f065f9d778" />

**Benefits**
* Complete geometric freedom.
* Faster exploration of conceptual layouts.
* Suitable for early-stage design thinking.
* Independent of any specific geographic location.

In this mode, users define dimensions, proportions, and footprint limits through geometric input.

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
2. Set **Base** to **Map**.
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

The geographic background itself is never used as computational input. Only the resulting boundary geometry becomes part of the HYWE generation process.

> **Important:** Maps are optional. Whether a boundary is drawn using a real-world map or on a blank canvas, HYWE computes spatial organization from the defined topology and geometric constraints—not from the map imagery itself.

---

## Boundary Syntax & Code Ingestion

Boundary and island constraints are encoded directly into the container header of the HYWE string:

```
L0(Q=HRCCNW/L=0/W=30/H=30/X=0/E=0/B=0/O=0,0,30,0,30,30,0,30/I=10,10,20,10,20,20,10,20/T=3)...
```

### Syntax Format
- **Outer Boundary (`O=`):** Comma-separated $(x,y)$ vertex coordinates of the perimeter polygon in clockwise or counter-clockwise order:
  `O=0,0,30,0,30,30,0,30`
- **Islands / Voids (`I=`):** Comma-separated $(x,y)$ vertex coordinates of keep-out zones. Multiple independent island voids are separated with hyphens (`-`):
  `I=10,10,20,10,20,20,10,20` (single courtyard)
  `I=5,5,10,5,10,10,5,10-20,20,25,20,25,25,20,25` (multiple atriums)
- **Constraint Mode (`X=`):** Setting `X=0` (or providing non-empty `O=` or `I=`) activates boundary enforcement mode, restricting layout growth within the perimeter and outside the void islands.

### Pasting & Synchronizing
When pasting complete HYWE syntax containing `O=` and `I=` into the **Code View** (Syntax editor):
1. **Immediate Hydration:** The boundary editor automatically parses the outer perimeter vertices and island polygons.
2. **Boundary Tab Activation:** Switching to the **Boundary** panel displays the loaded polygon and island voids with their exact metric dimensions and interactive vertex drag-handles.
3. **Layout Conformance:** Triggering **Hyweave** produces a layout that strictly conforms to the perimeter envelope while completely wrapping around the island voids.
