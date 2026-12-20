The **Batch** tab allows users to explore the full computational breadth of HYWE's deterministic layout engine across all sequence permutations.

A single architectural program defined in the Interactive Tree does not have a single "correct" layout. Because HYWE is driven by sequential placement logic, changing the sequence in which nodes are mapped onto the `Hexel` grid results in radically different, yet valid, topologies.

<img width="1763" alt="HYWE_Batch" src="https://github.com/user-attachments/assets/bbb8bfeb-e096-4177-975a-d4fe8458afc4" />

---

## Batch Processing & Matrix Sweeps

* **Simultaneous 24-Sequence Evaluation:** Instead of manually toggling through alternate configurations one by one using the Alternate Configurations Slider at the top of the **[[Layout]]**, **[[Analysis|Analyze]]**, or **[[3D]]** panels, the Batch tab computes and evaluates all 24 deterministic topological sequences (e.g., `VRCCNE`, `HRCWWW`) simultaneously.
* **Composite Scoring & Rank Badges:** Each of the 24 configuration cards displays a `#rank · score` badge computed by `Mexel.scoreLayout` (weighted across exterior exposure, tail/lobe-free room convexity, proportion, area fit, and space syntax). Clicking any rank badge jumps directly to the **[[Layout]]** panel with that configuration selected.
* **Best Score Sorting:** Toggle between **Sequence** order and **Best Score** order to surface the highest-ranking spatial layouts first.
* **Side-by-Side Comparison:** Designers can review a gallery of generated spatial configurations side-by-side, quickly identifying optimal floorplans, assessing boundary conformance, and discarding inefficient variations.
* **Multi-Level Support:** Batch evaluation sweeps across all defined vertical levels (`L0`, `L1`) and nested sub-tiers (`N0`, `N1`), keeping multi-story circulation links coordinated across permutations.

---

## Unified Legend & Label Integrity

* **Shared Legend & Palette:** Each batch card displays a compact version of the **Layout Legend**, retaining the exact same color mappings, swatches, and area percentages as the primary **Layout** canvas and **Report** exports.
* **Consistent Semantic Labeling:** If an aggressive sequence or tight site boundary causes a space to achieve zero or negligible area in a particular variation, the card and legend reliably display its programmed label name rather than falling back to an unmapped numeric index.
* **Scale-Invariant Thumbnails:** Each tile renders crisp vector SVG outlines with centroids and badges matching the primary canvas viewport.
