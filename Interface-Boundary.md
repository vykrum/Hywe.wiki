# Interface: Boundary

The **Boundary** tab in the lower half of the interface provides an interactive environment for defining the rigid, outer constraints of your spatial site before layout generation occurs.

## Overview

Unlike the interactive tree, which focuses on the relational program, the Boundary interface allows you to sculpt the physical container that your generated layout must conform to. This is crucial for real-world architectural applications where a building must fit within a specific property line or existing structural shell.

## Functionality

* **Defining the Polygon:** Users can trace or define the outer limits of the site. Because HYWE is deterministic, this boundary is mapped directly to the underlying `Hexel` lattice.
* **Islands and Voids:** You can define internal keep-out zones (such as existing elevator shafts or courtyards) that the generated configuration must route around.
* **Planimetric Conformance:** Once a boundary is defined, the engine's `Xyxel` layout logic ensures that all generated rooms push outward to fill the boundary completely, without ever spilling outside the designated constraints.

For deeper technical details on how boundaries are computed and enforced, see the [[Interactive-Boundary-Editor]] research page.
