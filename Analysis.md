The **Analyze** panel (accessible via the `Analysis` tab in the navigation bar) evaluates the computational efficiency, compactness, spatial quality, and topological performance of generated spatial layouts in real time.

<img width="1763" alt="HYWE_Analysis" src="https://github.com/user-attachments/assets/fbc1c4f5-ce46-4447-9c33-72664ca3b1b7" />

---

## 1. Top Qualitative Architectural KPIs

The Analysis panel displays a high-level summary dashboard evaluating the synthesized plan across six core architectural descriptors:

| KPI Card | Metric / Field | Formula / Notation | Description |
| :--- | :---: | :---: | :--- |
| **Plan Compactness** | Compactness Index | $I_{\text{comp}} = \frac{4\pi A}{P^2}$ | Evaluates envelope efficiency and form factor using the isoperimetric quotient (circularity ratio) of total hexels ($A$) over outer perimeter segments ($P$):<br/>• **`Compact`**: $I_{\text{comp}} \ge 0.67$<br/>• **`Balanced`**: $0.60 \le I_{\text{comp}} < 0.67$<br/>• **`Sprawled`**: $I_{\text{comp}} < 0.60$ |
| **Exterior Access** | Perimeter Exposure | $E_{\text{ext}} = \frac{N_{\text{exposed}}}{N_{\text{total}}} \times 100\%$ | Proportion of defined programmatic spaces maintaining direct contact with the exterior boundary envelope. |
| **Circulation Hierarchy** | Spatial Depth | $D = \max(\text{depth}(v))$ | Maximum hierarchical tree depth from the primary arrival root (e.g., Foyer/Dock) to the deepest private leaf space, formatted as tiers (e.g., *3 Tiers*). |
| **Adjacency Delta** | Jaccard Graph Divergence | $\Delta J = 1 - \frac{\|E_{\text{target}} \cap E_{\text{compiled}}\|}{\|E_{\text{target}} \cup E_{\text{compiled}}\|}$ | Quantifies topological divergence between requested parent-child relational tree edges ($E_{\text{target}}$) and realized physical spatial interfaces ($E_{\text{compiled}}$) on the Hygrid lattice. A value of $0.0$ represents exact graph topology preservation. |
| **Total Area Deviation** | Net Area Delta | $\Delta A = \sum A_{\text{ach}} - \sum A_{\text{req}}$ | Net spatial unit deviation between achieved and programmed area. For canonical presets, the root seed coxel accounts for a $+1\text{ hexel}$ ($+4\text{ area units}$) adjustment at Level 0. |
| **Space Syntax (Graph)** | Integration / Centrality | `Integ`, `Ctrl`, `Btw` | Evaluates compiled physical connectivity across the layout graph, reporting mean integration, control, and betweenness centrality. |

---

## 2. Configuration Score, Fulfillment & Composite Ranking

HYWE computes both a **Configuration Score** (programmatic completeness and area fulfillment) and a **Composite Ranking Score** (`Mexel.scoreLayout`, $0.0 - 100.0$) used to rank all 24 sequence permutations across **Layout**, **Batch**, and **Report**:

### A. Configuration Score (Fulfillment Baseline)
* **Completeness (Primary Base: 60 Points):** If all programmed spaces are successfully created ($N_{\text{created}} = N_{\text{total}}$), the layout receives a baseline score of $60\%$. If any spaces are dropped or unplaced, the layout is penalized below $60\%$ ($0\% - 59\%$).
* **Target Area Fulfillment (Secondary: up to 40 Points):** Evaluates how closely each room's generated hexel count matches its requested area weight:
  $$\text{Fulfillment Ratio} = \min\left(1.0, \frac{A_{\text{ach}}}{A_{\text{req}}}\right)$$
* **Badge Classifications:**
  - **`Optimal`**: $\text{Score} \ge 99.5\%$ (full space placement with target compliance)
  - **`High Match`**: $\text{Score} \ge 85.0\%$ (all spaces placed, minor area variances)
  - **`Complete`**: All spaces placed ($60.0\% - 84.9\%$)
  - **`Incomplete`**: One or more spaces unplaced ($< 60\%$)

### B. Composite Ranking Score (`Mexel.scoreLayout`)
When ranking configurations (**Rank Configurations** in **Layout**/**Report** or automatically in **Batch**), layouts are scored across five weighted continuous criteria:

| Dimension | Default Weight | What It Evaluates |
| :--- | :---: | :--- |
| **Exterior Exposure** | `0.30` | Share of spaces with exterior boundary contact. |
| **Compactness & Convexity** | `0.25` | Per-room convexity and perimeter efficiency, penalizing protruding 1-neighbor tails and lobes. |
| **Proportion** | `0.20` | Continuous bounding aspect ratio quality across rooms. |
| **Area Fit** | `0.15` | Programmatic completeness and target area fulfillment from the Configuration Score. |
| **Space Syntax** | `0.10` | Compiled graph efficiency and connectivity. |

> [!IMPORTANT]
> **Validity Gate:** Layouts with unplaced spaces (`not AllSpacesCreated`) or missing required `Lexel` parent-child adjacencies (`not AllRequiredAdjacenciesMet`) are capped at `59.0` so faulty configurations never outrank valid ones.

---

## 3. Area Metrics & Room Proportion Logic

The **Area Metrics** table details programmatic allocation per room, reporting Index (`Rfid`), Label (`Name`), Required Area, Achieved Area, and Geometric Proportion.

### Proportion Analysis Logic
> [!NOTE]
> **Proportion is an independent geometric shape descriptor.** It does **not** factor into the baseline Configuration Score (which strictly tracks programmatic quantity and completeness), though continuous room aspect ratios do contribute `0.20` weight to the multi-criteria **Composite Ranking Score** (`Mexel.scoreLayout`).

1. **Bounding Extent Calculation:** For each room, the compiler inspects all allocated planar hexel coordinates $(x, y)$:
   $$\Delta x = (\max x - \min x) + 1$$
   $$\Delta y = (\max y - \min y) + 1$$

2. **Aspect Ratio Formulation:**
   $$\text{Aspect} = \frac{\max(\Delta x, \Delta y)}{\min(1.0, \min(\Delta x, \Delta y))}$$

3. **Classification Thresholds:**
   * **`Compact` ($\text{Aspect} \le 1.35$):** Near-isometric or concentric footprint with minimal elongation.
   * **`Proportionate` ($1.35 < \text{Aspect} \le 1.90$):** Standard rectangular room morphology suited for general domestic and commercial programs.
   * **`Elongated` ($\text{Aspect} > 1.90$):** Directional or corridor-like spatial footprint.
   * **`Unplaced`:** Space has zero generated hexels ($0.0\text{ area}$).

---

## 4. Interactive Adjacency Matrix

The **Adjacency Matrix** provides mathematical verification of dual graph contacts across the Hygrid lattice:

* **Topological Proximity Verification:** An $N \times N$ matrix mapping boundary sharing between all active rooms. Color-coded cells indicate active interfaces.
* **Emergent Circulation Interfaces:** Distinguishes between programmatic parent-child adjacencies requested in the tree and emergent lateral adjacencies that form organically through discrete 2D packing.

---

## 5. Daylight & Solar Analysis

The **Solar Analysis** table evaluates perimeter contact and environmental performance per room across all configurations:

* **Open (Contact Count):** Number of perimeter hexel edges exposed to the exterior boundary (visible across all layouts, with or without site boundary).
* **Solar Insolation Rating:** Estimated daily insolation based on room orientation and geographical site latitude ($\text{Low} < 160$, $\text{Moderate} < 235$, $\text{High} \ge 235$), populated when Map Base / site coordinates are active.

---

## 6. Hexel Coordinates (CSV Export)

Users can toggle the **Coordinates Window** to inspect raw discrete hexel arrays $(x, y, z)$ formatted as CSV data, or download the full coordinate schedule for external CAD/BIM interoperability.
