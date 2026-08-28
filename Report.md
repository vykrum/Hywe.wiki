The **Report** tab extracts precise, mathematically reliable spatial analytics from the deterministic grid without relying on manual drafting measurements or floating-point CAD area tools. 

Because the environment is built on a rigid `Hexel` lattice and processed through the `Goxel` geometry engine, spatial reporting is inherently algorithmic and robust.

<img width="907" alt="HYWE_Report" src="https://github.com/user-attachments/assets/6876bbd0-85a2-4ef3-bc26-1400cf5e70cb" />

---

## 1. Geometric Area Calculation

In traditional drafting tools, the area is calculated from drawn polygons that may have precision errors or tiny, overlapping boundaries. In HYWE, the spatial area is a direct, computable consequence of the active layout. 

* **The Goxel Engine:** The reporting module relies on the `Goxel` primitives to evaluate the exact geometric footprint of any given space. When a `Coxel` is flattened into a 2D `Xyxel` layout, `Goxel` cleans the boundary polygon, removes intersections or overlaps, and returns an exact, deterministic area.
* **Formatted Outputs:** These raw spatial measurements are then formatted and pushed to the reporting dashboard, which handles rounding, unit conversion, and visual presentation (e.g., color-coded legends) mapped to the semantic labels defined during the architectural program creation.

## 2. Adjacency and Topology Matrices

Because HYWE doesn't just store coordinates but *maintains the relational graph* of how spaces connect, it can automatically generate true topological matrices.

* **Topological Continuity:** When `Coxels` expand or compress against one another, their adjacency is logged computationally.
* **Reporting Adjacencies:** The reporting dashboard presents matrix-style views of which programmed spaces border one another. This ensures that adjacency requirements from an initial architectural program can be validated mathematically against the active spatial model.

## 3. Nesting Analytics (Nexel Integration)

With the introduction of the "Nesting Context" (governed by `Nexel`), reporting also computes hierarchical spatial data. 
When child spaces are deployed within a parent boundary:
* The report calculates the gross area of the parent space.
* It calculates the net usable area allocated to the nested child spaces.
* It evaluates spatial efficiency and ensures that child spaces fit within the mathematically generated `Xyxel` boundary of their parent.

# Sample Report 
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_1" src="https://github.com/user-attachments/assets/a73b99bb-6d8f-40b5-b35d-7cb1ea25040a" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_2" src="https://github.com/user-attachments/assets/5d54893f-8893-4908-bb2c-c17e618749b4" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_3" src="https://github.com/user-attachments/assets/d867fd95-2f5d-429e-b9b9-7ead9b8be160" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_6" src="https://github.com/user-attachments/assets/5ea1e80a-1b62-4c65-9994-3df3e111cb9c" />

[Sample Report.pdf](https://github.com/user-attachments/files/31548827/Sample.Report.pdf)

