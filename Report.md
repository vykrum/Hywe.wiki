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
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_21" src="https://github.com/user-attachments/assets/d2877b42-c4a2-4d44-affa-ebdad273c81f" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_22" src="https://github.com/user-attachments/assets/25028e61-6cad-458e-99e4-3bc035cc8406" />

<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_23" src="https://github.com/user-attachments/assets/dbd8e64d-81bf-44e9-acd6-1951da334e94" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_24" src="https://github.com/user-attachments/assets/75595f40-7ef5-44ac-affc-3d9f269fb822" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_25" src="https://github.com/user-attachments/assets/4914b84a-68e1-4c71-bc8f-60a56a297f91" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_26" src="https://github.com/user-attachments/assets/1b5757b6-c922-43a0-b378-44253fa250b7" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_27" src="https://github.com/user-attachments/assets/b3324a06-4267-4be0-8f93-49d93bda236e" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_28" src="https://github.com/user-attachments/assets/0920ea77-af95-4cae-94be-f32a03c15101" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_29" src="https://github.com/user-attachments/assets/b72f6a60-05d1-422a-aa52-bd5a309ad6ab" />

<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_1" src="https://github.com/user-attachments/assets/a73b99bb-6d8f-40b5-b35d-7cb1ea25040a" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_2" src="https://github.com/user-attachments/assets/5d54893f-8893-4908-bb2c-c17e618749b4" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_3" src="https://github.com/user-attachments/assets/d867fd95-2f5d-429e-b9b9-7ead9b8be160" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_4" src="https://github.com/user-attachments/assets/b4be698a-1619-4bef-bf6d-91d89105da63" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_5" src="https://github.com/user-attachments/assets/4556b084-9637-4497-85d5-f2627519bc3b" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_6" src="https://github.com/user-attachments/assets/5ea1e80a-1b62-4c65-9994-3df3e111cb9c" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_7" src="https://github.com/user-attachments/assets/d8e80bc6-cb0c-4d78-8035-0ae52f5fdd94" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_8" src="https://github.com/user-attachments/assets/697630ba-4c7c-48f3-8b48-5b70151f3c53" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_9" src="https://github.com/user-attachments/assets/69c79cb1-84d5-4420-8f2b-414157e512b5" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_10" src="https://github.com/user-attachments/assets/13c11019-1045-458e-9872-80f79407976f" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_11" src="https://github.com/user-attachments/assets/668f7aca-35f6-4796-8d78-925ed0abaaf6" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_12" src="https://github.com/user-attachments/assets/d46e01e0-a886-4cb8-9820-b55735c560c0" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_13" src="https://github.com/user-attachments/assets/d2a9b3b4-4511-431b-9ec6-0b919ca586b7" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_14" src="https://github.com/user-attachments/assets/9cdc57bb-b8bd-4d90-87b1-ed536f0d4a61" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_15" src="https://github.com/user-attachments/assets/02015657-0906-4959-9367-9d2a6e98fc83" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_16" src="https://github.com/user-attachments/assets/6ec04174-f4bd-4f6d-9d33-4a5fec3b04c3" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_17" src="https://github.com/user-attachments/assets/a69f612d-a52f-439c-8c58-f601ba0d2b52" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_18" src="https://github.com/user-attachments/assets/d1558185-3449-4fe7-8ff0-726d3309b8a3" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_19" src="https://github.com/user-attachments/assets/4d11cfae-9708-472a-bf84-c1c03ee48d9d" />
<img width="1024" height="724" alt="1787903617855-49e3fda7-f448-48a9-9e86-41eb82db6962_20" src="https://github.com/user-attachments/assets/c4809eef-8eda-401d-bbd2-5790cf69d249" />

