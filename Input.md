The **Program** tab (labeled with the bee-palette honeycomb canopy tree icon) is HYWE's primary environment for declaring your architectural program, managing structural containment, and compiling spatial layouts.

## Switching and Navigating

### Top-Right Floating Mode Toolbar
HYWE offers three synchronized ways to outline architectural intent, accessed from a vertical **floating toolbar** (`#tree-mode-toolbar`) in the top-right corner of the **Program** canvas:

1. **Node / Code Toggle (`#tree-floating-mode-btn`):**
   * **Node View (Default):** The visual Interactive Node Tree graph for direct structural manipulation.
<img width="837" alt="Node" src="https://github.com/user-attachments/assets/93640a3f-065c-4ecc-bf2f-1e6d300cacd9" />

   * **Code View:** A raw text editor allowing you to write or edit the underlying **Hywe Syntax** directly. Advanced users can draft complex relational rules rapidly using text, which syncs back to the visual tree and boundary editor (including site perimeters `O=` and island voids `I=`).
<img width="837" alt="Code" src="https://github.com/user-attachments/assets/6687df0a-128c-4904-aa70-57a397934e27" />

2. **AI Describe View (`#tree-floating-describe-btn`, Astroid icon):**
   * Describe a layout in natural language—from **vague** (*"Cozy 2-bedroom house with a central courtyard"*) to **detailed** (*"L0: Living 20 leading to Kitchen 12 and Entry 8"*)—via text or voice dictation.
   * **Context-Aware Edits & Safety Check:** Passes your current HYWE syntax as context for incremental changes; if the generated layout differs significantly (< 25% room label overlap), HYWE prompts with a **Replace Layout?** confirmation dialog before overwriting.
   * **Execution:** Uses **Chrome Built-in AI (`LanguageModel`)** locally on supported desktop Chrome builds (with a one-time download progress bar) and automatically falls back to the serverless `Hynteract` `/api/generate` endpoint on other browsers and mobile devices.

3. **Voice Input (`#tree-floating-voice-btn`, Mic icon):**
   * In **Describe View**, dictates directly into the prompt box.
   * In **Node View**, executes **zero-LLM deterministic voice commands** directly on the interactive tree (e.g., *"create child"*, *"add bedroom 15 to living"*, *"make study a child of living"*, *"move kitchen before dining"*, *"rename study to office"*, *"resize kitchen to 14"*, *"set height of atrium to 6"*, *"elevate study"*, *"nest into master bedroom"*, *"delete pantry"*, *"select living"*, *"level 1"*, *"undo"*, *"redo"*, *"weave"*). Synonyms, filler words, and spoken numbers are defined in `VoiceTreeVocabulary.fs`.

### Top Toolbar
Located at the top edge of the window above the Session Metadata Bar:
* **Undo (`Ctrl+Z`) & Redo (`Ctrl+Y`):** Safely step backward or forward through your programmatic and geometric changes.
* **Tutorial Help (`?`):** Launches interactive guided onboarding walkthroughs highlighting relevant buttons and actions.
* **Install:** Located on the top-right edge, allows users to install HYWE locally as a Progressive Web App (PWA) for native-like performance and offline capabilities. Automatically hides if the app is already installed.

### The Session Metadata Bar
Positioned directly below the top toolbar and above the clustered tab strip, the **Session Metadata Bar** acts as the unified, single source of truth for workspace metadata across the application:

* **Weave name... (`ExplorationDescription`):** The conceptual title and spatial exploration intent for the design. 
  * Features a real-time validation chip: `min 3 words (x/3)` that appears during typing and clears when the minimum description length is satisfied.
* **Woven by... (`Author`):** The designer or contributor attribution.
* **Global Synchronization:** Values entered in the session bar automatically populate dataset ingestion payloads in [[Teach]], title blocks on exported [[Report]] PDFs, and saved project files.
* **Author Attribution Lifecycle:** Loading a layout from the Community Gallery or preset library preserves the original creator's attribution. Modifying any node or parameter in the tree immediately reassigns the author to the active local session user.
* **Missing-Field Alerts:** Clear warnings appear above action buttons if the design is missing required title or author metadata.

---

## The Interactive Tree

The Interactive Tree is a visual representation of your spatial hierarchy. It is where you build the programmatic logic of your building before it becomes physical geometry.

* **Add Node:** The tree represents structural containment. Child nodes can be added by clicking the `+` at the bottom of the node.
<img width="253" alt="node-add" src="https://github.com/user-attachments/assets/b7115fcc-c2b9-452b-a5f6-1c4e23684198" />

* **Modify Node:** Define a node's target **Area/Weight** and **Label** inline.
<img width="253" alt="node-name" src="https://github.com/user-attachments/assets/72e6f339-ccb4-4f50-aa39-4fad99acb521" />

* **Move Node:** Reposition nodes by dragging and dropping within the tree layout. A dragged node and its sub-hierarchy will be placed to the left of the target node.
<img width="303" alt="node-move" src="https://github.com/user-attachments/assets/6b91af7c-e533-4cae-8e94-2d38eb2427bf" />

* **Delete Node:** Selecting *Delete* from the node menu primes the node. Click **DELETE** to confirm removal.
<img width="253" alt="node-delete" src="https://github.com/user-attachments/assets/4d3aedee-7e69-4f63-a60e-6dfdcb0447f8" />

* **Elevate Node:** Organize spaces into distinct vertical tiers (e.g., `Level 0`, `Level 1`). Multi-story layouts are mapped through these tiers, calculating ascending vertical logic deterministically along the Z-axis while preserving base anchors.
<img width="253" alt="node-elevate" src="https://github.com/user-attachments/assets/4eadb9bc-58f7-4350-b74b-df288336e166" />

* **Nest Node:** Sub-divide individual spaces at a level into smaller compartments. Nodes with children cannot be nested.
<img width="253" alt="node-nest" src="https://github.com/user-attachments/assets/516855db-979d-4a26-ba1b-4eefb047fc67" />

* **Node Color Attribution:** Tree nodes dynamically reflect assigned palette colors, maintaining visual parity between programmatic tree nodes, canvas room polygons, and the layout legend.

---

## The Hyweave Button

Positioned at the base of the **Program** panel (beneath the active tree or code view), the **hyWEAVE** button is the primary execution trigger:

<img width="1856" height="122" alt="hyweave-1" src="https://github.com/user-attachments/assets/33e11681-6293-4f86-aba6-f4c01ad91681" />

* **Automatic Navigation to Layout:** Clicking **hyWEAVE** compiles your tree state, executes the deterministic geometry solver, and **automatically switches the active workspace view to the [[Layout]] tab** to display the generated floorplan. *(In **Describe View**, this button becomes **GENERATE** to compile your natural-language description into HYWE syntax and update the Interactive Tree.)*
* **Change Notification:** When uncommitted edits exist in the tree or code, the button visually updates to prompt compilation:
<img width="1852" height="117" alt="hyweave-2" src="https://github.com/user-attachments/assets/6d234af3-46af-4160-ae6e-2840cd4137ca" />

---

## Sequence Variations & The Alternate Configurations Slider
Because HYWE uses deterministic sequence rules, a single Interactive Tree can be evaluated into 24 distinct valid topologies (e.g., `VRCCNE`, `HRCWWW`). 

Once compiled, this exploration is performed using the **Alternate Configurations Slider** positioned at the top of the **[[Layout]]**, **[[Analysis]]**, and **[[3D]]** visualization panels (or evaluated simultaneously in the **[[Batch]]** matrix).

<img width="960" alt="alternateConfigurations" src="https://github.com/user-attachments/assets/c9723e79-8257-4ac9-97b7-c7279e37d344" />

---

## Waggle Exchange & Community Gallery

### Waggle Exchange
The Waggle Exchange serves as the primary communication and import/export drawer:

<img width="342" height="487" alt="waggleExchange" src="https://github.com/user-attachments/assets/852a6510-1447-4c3d-9035-2a71d7edd180" />

* **Presets:** Load curated architectural programs to quickly scaffold layouts.
* **Reset Workspace:** Clears the active canvas and tree to start fresh.
* **File Operations:** Export or import configuration packages (`.hyw`) and deterministic syntax strings.

### Community Gallery
Accessible via the prominent **Gallery** link inside the Waggle Exchange drawer, the Community Gallery showcases spatial explorations shared by researchers and designers:

<img width="587" height="842" alt="communityGallery-1" src="https://github.com/user-attachments/assets/cfecf95e-33c8-484a-bea4-320690ada779" />

* **Live Search & Filtering:** Filter submissions in real-time by architectural intent (*Exploration Description*), author name, typology (*Residential*, *Commercial*, *Institutional*), circulation flow (*Sequential*, *Radial*, *Hierarchical*), scale, or stage.
* **Vector SVG Thumbnails:** Inspect 2D vector preview thumbnails of each layout's resolved planar geometry directly within the gallery cards.
* **Exploration Metadata & Featured Cards:** View contributor attribution, relative submission time, level and node counts, spatial summary snippets, design classification badges, and curated **FEATURED** indicators.
* **1-Click Load:** Click the **LOAD ↵** button on any gallery card to load the configuration into your active Interactive Tree and canvas (guarded by a confirmation prompt to prevent losing unsaved workspace edits).
* **12-Item Pagination:** Browse through submissions with dynamic 12-item page sets, direct page number jumps, ellipsis compression (`1 ... 4 5 6 ... 20`), and first/last navigation controls.
