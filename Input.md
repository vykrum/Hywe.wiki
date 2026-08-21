# Input
# Interface: Input

The upper half of the HYWE interface is dedicated to the **Input Section**, where you declare your architectural program, manage your workflow, and trigger the layout generation engine. 

---

## The Interactive Tree

The Interactive Tree is a visual representation of your spatial hierarchy. It is where you build the programmatic logic of your building before it becomes physical geometry.

* **Adding Nodes:** The tree represents structural containment (governed by the `Nexel` nesting context). Child nodes can be added by clicking the + at the bottom of the node.
<img width="253" height="196" alt="node-add" src="https://github.com/user-attachments/assets/4ffe4472-502e-4296-a9a1-fda1093dd1ef" />

* **Levels & Elevation:** Organize spaces into distinct vertical tiers (e.g., `Level 0`, `Level 1`). Multi-story layouts are mapped through these tiers, allowing ascending vertical logic to be calculated deterministically on the Z-axis.

* **Modifying Node Properties:** You can define a node's target **Area/Weight** and **Label** inline.
<img width="253" height="196" alt="node-name" src="https://github.com/user-attachments/assets/72e6f339-ccb4-4f50-aa39-4fad99acb521" />


* **Moving/Reordering Nodes:** Nodes positions can be altered by dragging and dropping in the layout. A dragged node and its children will be placed to the left of the node onto which it is dropped.
<img width="540" height="207" alt="node-move" src="https://github.com/user-attachments/assets/39fb879e-853d-4b0b-b622-abad08505d33" />

* **Deleting Nodes:** On selecting _Delete_ from the node menu the node changes color. Click on **DELETE** to reconfirm.
<img width="253" height="196" alt="node-delete" src="https://github.com/user-attachments/assets/a1e3eaeb-7e12-4008-99e0-4aeea4b07917" />

---

## Core Input Controls

### Node / Code Toggle & Undo/Redo
HYWE offers two ways to interact with your architectural program:
* **Node View (Default):** The visual Interactive Tree.
* **Code View:** A raw text editor allowing you to write or edit the underlying **Hywe Syntax** directly. Advanced users can draft complex relational rules rapidly using text, which syncs back to the visual tree.
* **Undo / Redo:** Located alongside the toggle, these controls allow you to safely step backward or forward through your recent programmatic changes.

### The Hyweave Button
The primary execution trigger. Clicking **Hyweave** compiles your current tree state, invokes the deterministic geometry solver, and generates the spatial layout on the canvas below. 

### Alternate Configurations Slider
Because HYWE uses deterministic sequence rules, a single Interactive Tree can be evaluated into multiple valid topologies. This slider allows you to instantly sweep through the 24 possible topological sequences (e.g., `VRCCNE`, `HRCWWW`) to explore alternative spatial arrangements for the exact same architectural program.

### Waggle Exchange
The Waggle exchange serves as the communication and import/export mechanism. It allows you to load predefined **Presets** to quickly scaffold new layouts, completely **Reset** your current workspace, package your configurations, or share your deterministic strings across sessions.

### Install
Allows users to install HYWE locally as a Progressive Web App (PWA) for native-like performance and offline capabilities.

