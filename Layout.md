The **Layout** tab is the primary output visualization window on the lower half of the HYWE interface. It displays the live, computed spatial reality resulting from your programmatic inputs.

<img width="1763" height="1578" alt="HYWE_Layout" src="https://github.com/user-attachments/assets/d3457b62-70aa-45fe-abca-802b4f1a42f1" />

## The Spatial Canvas

When you click the `Hyweave` button, the engine calculates the deterministic geometry of your Interactive Tree and renders it here on the Spatial Canvas.

* **The Hexel Grid:** You will notice that all generated spaces align to an underlying, invisible hexagonal-orthogonal lattice. This ensures that every coordinate is a mathematically pure integer, eliminating the overlapping walls and floating-point errors common in manual drafting tools.
* **Xyxel (2D Floorplans):** The default visualization mode is a top-down, planimetric map of the spatial layout. The boundaries are "shrink-wrapped" around the constituent nodes.
* **Zaxel (3D Massing):** If you have defined Extrusion (Height) and Base (Elevation) values in your tree, the layout will extrude into a volumetric 3D massing.

## Real-Time Reconfiguration

The Spatial Canvas is not a static drawing; it is a live computational output. 
* **Dynamic Reflow:** If you increase the Area weight of a central room in the Interactive Tree and re-weave, you will watch the surrounding rooms procedurally reorganize and flow around the expanded space to maintain their adjacency constraints.
* **No Drag-and-Drop:** You cannot click and drag to alter layouts directly on the canvas. To alter the size, location, or adjacency of a space, you must change its semantic relationships in the Interactive Tree above.

