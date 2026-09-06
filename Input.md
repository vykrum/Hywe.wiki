The upper half of the HYWE interface is dedicated to the **Input Section**, where you declare your architectural program, manage your workflow, and trigger the layout generation engine. 

## Switching and Navigating

### Node / Code Toggle
HYWE offers two ways to outline your intent. The control to switch between the two is located at the top right corner:
* **Node View (Default):** The visual Interactive Tree.
<img width="837" alt="Node" src="https://github.com/user-attachments/assets/93640a3f-065c-4ecc-bf2f-1e6d300cacd9" />

* **Code View:** A raw text editor allowing you to write or edit the underlying **Hywe Syntax** directly. Advanced users can draft complex relational rules rapidly using text, which syncs back to the visual tree and boundary editor (including site perimeters `O=` and island voids `I=`).
<img width="837" alt="Code" src="https://github.com/user-attachments/assets/6687df0a-128c-4904-aa70-57a397934e27" />

### Undo/Redo
Located alongside the toggle, these controls allow you to safely step backward or forward through your recent programmatic changes.

### Install
Located on the top right, allows users to install HYWE locally as a Progressive Web App (PWA) for native-like performance and offline capabilities. Will not be visible if app is already installed.

## The Interactive Tree

The Interactive Tree is a visual representation of your spatial hierarchy. It is where you build the programmatic logic of your building before it becomes physical geometry.

* **Add Node:** The tree represents structural containment. Child nodes can be added by clicking the + at the bottom of the node.
<img width="253" alt="node-add" src="https://github.com/user-attachments/assets/b7115fcc-c2b9-452b-a5f6-1c4e23684198" />

* **Modify Node:** You can define a node's target **Area/Weight** and **Label** inline.
<img width="253" alt="node-name" src="https://github.com/user-attachments/assets/72e6f339-ccb4-4f50-aa39-4fad99acb521" />


* **Move Node:** Nodes positions can be altered by dragging and dropping in the layout. A dragged node and its children will be placed to the left of the node onto which it is dropped.
<img width="303" alt="node-move" src="https://github.com/user-attachments/assets/6b91af7c-e533-4cae-8e94-2d38eb2427bf" />

* **Delete Node:** On selecting _Delete_ from the node menu the node changes color. Click on **DELETE** to reconfirm.
<img width="253" alt="node-delete" src="https://github.com/user-attachments/assets/4d3aedee-7e69-4f63-a60e-6dfdcb0447f8" />

* **Elevate Node:** Organize spaces into distinct vertical tiers (e.g., `Level 0`, `Level 1`). Multi-story layouts are mapped through these tiers, allowing ascending vertical logic to be calculated deterministically on the Z-axis.
<img width="253" alt="node-elevate" src="https://github.com/user-attachments/assets/4eadb9bc-58f7-4350-b74b-df288336e166" />

* **Nest Node:** Sub divide individual spaces at a level into smaller compartments. Nodes with children cannot be nested.
<img width="253" alt="node-nest" src="https://github.com/user-attachments/assets/516855db-979d-4a26-ba1b-4eefb047fc67" />

---
### The Hyweave Button
The primary execution trigger. Clicking **Hyweave** compiles your current tree state, invokes the deterministic geometry solver, and generates the spatial layout on the canvas below.
<img width="1856" height="122" alt="hyweave-1" src="https://github.com/user-attachments/assets/33e11681-6293-4f86-aba6-f4c01ad91681" />
When there are uncommitted changes the button state indicates the same.
<img width="1852" height="117" alt="hyweave-2" src="https://github.com/user-attachments/assets/6d234af3-46af-4160-ae6e-2840cd4137ca" />

### Alternate Configurations Slider
Because HYWE uses deterministic sequence rules, a single Interactive Tree can be evaluated into multiple valid topologies. This slider allows you to instantly sweep through the 24 possible topological sequences (e.g., `VRCCNE`, `HRCWWW`) to explore alternative spatial arrangements for the exact same architectural program.
<img width="960" alt="alternateConfigurations" src="https://github.com/user-attachments/assets/c9723e79-8257-4ac9-97b7-c7279e37d344" />


### Waggle Exchange
The Waggle exchange serves as the communication and import/export mechanism.
 
<img width="342" height="487" alt="waggleExchange" src="https://github.com/user-attachments/assets/852a6510-1447-4c3d-9035-2a71d7edd180" />

It allows you to load predefined **Presets** to quickly scaffold new layouts, **Reset** your current workspace, explore shared designs in the **Community Gallery**, package your configurations (`.hyw`), or share your deterministic strings across sessions.

### Community Gallery
Accessible via the **Gallery** link inside the Waggle Exchange drawer, the Community Gallery provides a live showcase of spatial layouts and explorations submitted by designers and researchers via the [[Teach]] panel:

<img width="587" height="842" alt="communityGallery-1" src="https://github.com/user-attachments/assets/cfecf95e-33c8-484a-bea4-320690ada779" />

* **Live Search & Filtering:** Filter submissions in real-time by architectural intent (*Exploration Description*), author name, typology (*Residential*, *Commercial*, *Institutional*), circulation flow (*Sequential*, *Radial*, *Hierarchical*), scale, or stage.
* **Vector SVG Thumbnails:** Inspect 2D vector preview thumbnails of each layout's resolved planar geometry directly within the gallery cards.
* **Exploration Metadata & Featured Cards:** View contributor attribution, relative submission time, level and node counts, spatial summary snippets, design classification badges, and curated **FEATURED** indicators.
* **1-Click Load:** Click the **LOAD ↵** button on any gallery card to load the configuration into your active Interactive Tree and canvas (guarded by a confirmation prompt to prevent losing unsaved workspace edits).
* **12-Item Pagination:** Browse through submissions with dynamic 12-item page sets, direct page number jumps, ellipsis compression (`1 ... 4 5 6 ... 20`), and first/last navigation controls.


