# Input
# Interface: Input

The upper half of the HYWE interface is dedicated to the **Input Section**, where you declare your architectural program, manage your workflow, and trigger the layout generation engine. 

---

## The Interactive Tree

The Interactive Tree is a visual representation of your spatial hierarchy. It is where you build the programmatic logic of your building before it becomes physical geometry.

* **Adding and Grouping Nodes:** The tree represents structural containment (governed by the `Nexel` nesting context). Grouping nodes together (e.g., placing "Office A" under "Department Zone") tells the engine to physically nest those spaces inside a shared parent boundary on the canvas.
* **Levels & Elevation:** Organize spaces into distinct vertical tiers (e.g., `Level 0`, `Level 1`). Multi-story layouts are mapped through these tiers, allowing ascending vertical logic to be calculated deterministically on the Z-axis.
* **Creating Adjacency:** Nodes that share a parent in the tree will be evaluated as adjacent peers in the layout.
* **Modifying Node Properties:** You can define a node's target **Area/Weight**, **Base (Elevation)**, and **Extrusion (Height)** directly from the tree UI.

---

## Core Input Controls

### Node / Code Toggle & Undo/Redo
HYWE offers two ways to interact with your architectural program:
* **Node View (Default):** The visual Interactive Tree.
* **Code View:** A raw text editor allowing you to write or edit the underlying **Lexel Syntax** (Base34 strings) directly. Advanced users can draft complex relational rules rapidly using text, which instantly syncs back to the visual tree.
* **Undo / Redo:** Located alongside the toggle, these controls allow you to safely step backward or forward through your recent programmatic changes.

### The Hyweave Button
The primary execution trigger. Clicking **Hyweave** compiles your current tree state, invokes the deterministic geometry solver, and generates the spatial layout on the canvas below. 

### Alternate Configurations Slider
Because HYWE uses deterministic sequence rules, a single Interactive Tree can be evaluated into multiple valid topologies. This slider allows you to instantly sweep through the 24 possible topological sequences (e.g., `VRCCNE`, `HRCWWW`) to explore alternative spatial arrangements for the exact same architectural program.

### Waggle Exchange
The Waggle exchange serves as the communication and import/export mechanism. It allows you to load predefined **Presets** to quickly scaffold new layouts, completely **Reset** your current workspace, package your configurations, or share your deterministic strings across sessions.

### Install
Allows users to install HYWE locally as a Progressive Web App (PWA) for native-like performance and offline capabilities.

