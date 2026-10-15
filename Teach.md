The **Teach HYWE** tab empowers designers to contribute architectural spatial explorations directly to the open [HYWE Spatial Dataset](Data-Collection). Each contribution records design intent alongside its structured relational representation and deterministic spatial configurations.

> *"Contribute an architectural exploration to the HYWE Spatial Dataset. Each contribution records design intent alongside its structured relational representation and deterministic spatial configurations."*

<img width="930" alt="HYWE_Teach" src="https://github.com/user-attachments/assets/fefc53ec-8bd1-47dc-ba73-9b4ce3b60ba1" />

The active configuration indicator (`⚙ 0/24 spatial configurations explored (24 variations × 1 level)` or `⚡ All 24 spatial configurations explored & ready`) provides live transparency into the permutation engine, confirming that all alternate deterministic variations across vertical tiers are generated and ready for ingestion.

---

## 1. Identity & Session Metadata

Contributor identity and primary exploration intent are defined in the persistent **Session Metadata Bar** located at the top of the workspace directly above the clustered tab strip:
* **Weave name... (`ExplorationDescription`)\*:** A concise title capturing the spatial concept (minimum 3 words required to ensure meaningful design rationale; tracked by a live `min 3 words (x/3)` badge).
* **Woven by... (`Author`)\*:** The designer or contributor's name.

If either required field is incomplete, a contextual missing-field indicator is displayed above the **Commit to Dataset** button, preventing incomplete submissions.

---

## 2. Programmatic & Spatial Tags

Within the Teach panel, designers categorize their architectural exploration through structured design tags:
* **Typology\***: *Residential, Commercial, Institutional* (Compulsory).
* **Scale**: *Layout, Building, Masterplan*
* **Flow**: *Sequential, Radial, Hierarchical*
* **Ambience**: *Organic, Structured, Intimate* (Allows for custom descriptors).
* **Stage**: *Ideation, Zoning, Massing*

---

## 3. Spatial Description & Automated Summary

Contributors are encouraged to articulate their unique design nuances, circulation logic, or spatial experience in their own words (either typed or dictated via built-in **Voice Transcription**).

On clicking **Commit to Dataset**, HYWE automatically formats the record's `description` with both the designer's personal narrative and an automated structural breakdown:
* **Described**: Contains the user's custom spatial description (or remains empty if none was entered).
* **Generated**: Traverses the `Levels` and `Nests` hierarchy, circulation dependencies (e.g., `Level 1 (Ascending from Elevator Shaft on Level 0)`), sub-nests, and tags into an objective structural summary.

This guarantees that every dataset record maintains an informative, schema-compliant `description` while prioritizing authentic designer insights.

---

## 4. Committing to Dataset

When a user clicks **Commit to Dataset**:
1. The engine generates a clean 2D vector SVG thumbnail of the active layout.
2. It extracts the 24 pre-computed topological variations across all vertical tiers from the local cache.
3. It packages the metadata, tags, tree definition, and geometric manifests into a validated JSONL payload and submits it to the Hynteract ingestion endpoint.

*(For a deep dive into the strict JSONL schema and dataset philosophy, see the [[Data-Collection]] core guide).*
