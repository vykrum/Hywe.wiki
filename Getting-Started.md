HYWE is a **deterministic spatial logic platform**. You do not draw shapes; instead, you declare *relationships* and the engine computes spatial configurations.

<img width="1763" alt="HYWE_Loading" src="https://github.com/user-attachments/assets/50aae030-61ad-41e2-8b47-d25f00a69f01" />

---

## Workspace Navigation & Clustered Panels

The HYWE interface is organized around a unified, edge-to-edge layout navigated by a **clustered tab strip** with vertical dividers:

### 1. Header & Session Metadata Bar
* **Language Selector (Header):** Switch interface, labels, voice, and reports across languages (including RTL and custom locales via `+`), layered cleanly over canonical English `.hyw` syntax.
* **Top Toolbar:** Features **Undo** (`Ctrl+Z`), **Redo** (`Ctrl+Y`), and **Tutorial Help** (`?`) on the left, and the PWA **Install** button on the right.
* **Session Metadata Bar:** Directly above the tab strip, capturing project identity:
  * **`Weave name...`**: Descriptive multi-word name for spatial exploration intent (with live `descriptive multi-word name` badge, checked in English).
  * **`Woven by...`**: Designer or researcher attribution.

---

### 2. Clustered Workspace Panels

The tab bar organizes the application into three functional clusters:

#### Inputs Cluster
* **[[Input]] (`Program` tab):** The primary space programming canvas. Houses the **Interactive Node Tree** (with zero-LLM **Voice Commands**), raw **Lexel Code View**, and **AI Describe View** (toggled via the vertical floating toolbar in the upper right), along with the primary **hyWEAVE** / **GENERATE** execution button.
* **[[Boundary]] (`Boundary` tab):** Define physical site perimeters, footprint limits, and interior void islands with real-world map underlays or custom dimensions. The tab dynamically indicates enforcement status via **`Boundary (Bound)`** or **`Boundary (Unbound)`**.

#### Visualizations Cluster
* **[[Layout]] (`Layout` tab):** The live, computed planar spatial canvas (Xyxel 2D floorplans) featuring the top-mounted **Alternate Configurations Slider** to sweep through 24 deterministic topological variations.
* **[[Analysis]] (`Analyze` tab):** Quantitative compactness metrics, room perimeter exposures, and interactive topological adjacency matrices.
* **[[3D]] (`3D` tab):** Interactive WebGPU volumetric spatial massing with camera cover-lock, SVG/PNG snapshots, and synchronized room legends.
* **[[Batch]] (`Batch` tab):** Simultaneously compute and evaluate all 24 deterministic topological sequence variations in a parallel grid gallery.

#### Outputs Cluster
* **[[Teach]] (`Teach` tab):** Record design narratives, assign structured spatial tags, and commit deterministic configurations to the open HYWE Spatial Dataset.
* **[[Report]] (`Report` tab):** Algorithmically generate multi-page architectural spatial dossiers, schedules, and exported PDFs.

---

### Your First Layout

Once you've familiarized yourself with the navigation layout above, try building a simple programmatic layout:

1. **Basic Organizational Input:** In the **Program** tab (Node or Code view), define relational syntax for functional zones. For example:
   ```text
   (1/15/Foyer)
   (2/20/Living)
   (3/18/Dining)
   ```
2. **Hierarchical Expansion:** Introduce nested relationships to group spaces inside a parent boundary:
   ```text
   (3.1/12/Kitchen)
   (3.1.1/6/Utility)
   ```
3. **Boundary Interpretation:** Switch to the **Boundary** tab to configure your site constraints or footprint limits.
4. **Spatial Compilation:** Click the **hyWEAVE** button in either the **Program** or **Boundary** panel. HYWE compiles your relational tree and automatically transitions the active panel to the **Layout** tab to reveal the generated geometry.
5. **Sequence Exploration:** Use the **Alternate Configurations Slider** at the top of the **Layout** panel (or **Analyze** / **3D** tabs) to instantly sweep through the 24 different sequence variations of your exact same program!





---

> [!TIP]
> **Developer & Headless Execution**  
> Looking to run the HYWE spatial engine directly in custom code, scripts, or console applications via NuGet? See the **[[Technical-Architecture-Expanded#direct-engine-consumption-net--nuget-workflow|Direct Engine Consumption (.NET / NuGet Workflow)]]** guide in **[[Technical-Architecture-Expanded]]**.