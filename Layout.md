The **Layout** tab is the primary 2D output visualization canvas in the Visualizations cluster of the HYWE interface. It displays the live, computed spatial reality resulting from your programmatic inputs and site boundaries.

<img width="1763" alt="HYWE_Layout" src="https://github.com/user-attachments/assets/d3457b62-70aa-45fe-abca-802b4f1a42f1" />

## The Spatial Canvas

When you click the **hyWEAVE** button in either the **Program** or **Boundary** panel, the engine calculates the deterministic geometry of your space tree and automatically navigates here to render the generated floorplan.

* **Level Breadcrumbs & Terminal Height Bar:** Positioned at the top of the panel, this unified bar lets you switch between building levels (`L#`), nested sub-programs (`N#`), and adjust the terminal level's extrusion height across all visualization panels.
* **Alternate Configurations Slider & Rank Badges:** Positioned directly below the level bar, this scrubber allows you to cycle through the canonical sequence operators (e.g., `VRCCNE`, `HRCWWW`) to immediately evaluate alternative spatial topologies without modifying the program. When **Courts** is `Off`, upper levels can be varied independently within the base level's Vertical/Horizontal category (`12` operators); when **Courts** is `Auto`, levels remain sequence-aligned. Clicking **Rank Configurations** below the slider computes composite scores across all 24 permutations and replaces the button with per-marker rank badges beneath the slider.
* **The Hexel Grid:** All generated spaces align to an underlying, invisible hexagonal-orthogonal lattice. This ensures that every coordinate is a mathematically pure integer, eliminating overlapping walls and floating-point errors common in manual drafting tools.
* **Xyxel (2D Floorplans):** The default visualization mode is a top-down, planimetric map of the spatial layout. The boundaries are "shrink-wrapped" around the constituent nodes.
* **Volumetric Stacking (3D):** For 3D volumetric massing, height extrusions, and camera cover-locking, switch to the dedicated **[[3D]]** panel.

---

## Scale-Invariant Room Labels

Spaces on the canvas are identified with compact, scale-invariant badges rather than static text paths:
* **Short Code Badges:** Each room displays its identifier badge positioned at its computed centroid.
* **Scale Invariance:** As you pan and zoom across the layout canvas, labels scale gracefully with minimum and maximum thresholds, ensuring room tags remain legible across both macro urban site overviews and tight interior floorplans.
* **Deterministic Name Resolution:** Spaces maintain their semantic programmatic names throughout the solver pipeline, ensuring zero-achieved or constricted rooms consistently report their correct label rather than a raw numeric array index.

---

## Dynamic Layout Legend & Export

Directly below the spatial canvas sits the **Layout Legend**, providing immediate visual feedback on space distribution:

* **Synchronized Color Swatches:** Each room category and child node is assigned a color swatch matching its tree node and reporting palette.
* **Space Names & Area Percentages:** The legend displays the space name alongside its achieved percentage of total layout area.
* **Anti-Overlap Protection:** Long space names are truncated with elegant ellipsis and dot spacing, preventing legend overflow on narrow or mobile screens.
* **Direct Export:** Integrated **SVG** and **PNG** export buttons below the canvas let you download publication-ready vector or high-resolution raster files with embedded title block metadata.
* **Unified Visual Language:** The exact same legend styling, color mappings, and formatting are shared across the **Layout** tab, **3D** panel, **Batch** configurations, and generated **PDF Reports**.

---

## Real-Time Reconfiguration

The Spatial Canvas is not a static drawing; it is a live computational output. 
* **Dynamic Reflow:** If you increase the Area weight of a central room in the Program tab and re-weave, surrounding rooms procedurally reorganize and flow around the expanded space to maintain their adjacency constraints.
* **No Drag-and-Drop:** You cannot click and drag to alter layouts directly on the canvas. To alter the size, location, or adjacency of a space, you must change its semantic relationships in the **[[Input]]** (Program) tab (or adjust site envelopes in the **[[Boundary]]** tab).
