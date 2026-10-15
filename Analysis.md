The **Analyze** tab (labeled `Analyze` in the Visualizations cluster) evaluates the computational efficiency, compactness, and topological performance of generated spatial layouts in real time.

<img width="1763" alt="HYWE_Analysis" src="https://github.com/user-attachments/assets/fbc1c4f5-ce46-4447-9c33-72664ca3b1b7" />

## Analytical Metrics & Adjacency Verification

### 1. Embedded Sequence Slider
Located at the top of the Analyze panel, the **Alternate Configurations Slider** lets you scrub through all 24 deterministic sequence operators (e.g., `VRCCNE`, `HRCWWW`) to immediately inspect how different growth sequences impact room adjacencies and perimeter exposures for the exact same programmatic program.

---

### 2. Metric Schedule & Daylight Exposure (`Open`)
* **Area & Allocation Ratios:** Compares target programmatic area weights against mathematically achieved discrete `Hexel` allocations.
* **Daylight Perimeter Exposure (`Open`):** Calculates room boundary contact (`Coxel.cxlExp`). Rooms with zero exterior hexel exposure are flagged in red as enclosed interior spaces without direct perimeter access.

---

### 3. Interactive Adjacency Matrix (`cxlAdj`)
* **Topological Proximity Verification:** Renders an interactive, color-coded adjacency matrix confirming which spaces share physical boundaries on the discrete Hygrid lattice.
* **Emergent Circulation Detection:** Identifies unrequested but topologically necessary boundary interfaces that emerge from 2D discrete packing.



