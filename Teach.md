The **Teach HYWE** tab empowers designers to contribute architectural spatial explorations directly to the open [HYWE Spatial Configuration Dataset](Data-Collection). By describing their design intent and rationale, contributors help HYWE learn complex hierarchical spatial arrangements.

> *"Contribute an architectural exploration to the dataset by describing your design intent. The fields below capture spatial characteristics and rationale from your active workspace, helping HYWE learn complex hierarchical arrangements."*

<img width="930" alt="HYWE_Teach" src="https://github.com/user-attachments/assets/fefc53ec-8bd1-47dc-ba73-9b4ce3b60ba1" />

The active configuration indicator (`⚙ 0/24 spatial configurations explored (24 variations × 1 level)` or `⚡ All 24 spatial configurations explored & ready`) provides live transparency into the permutation engine, confirming that all alternate deterministic variations across vertical tiers are generated and ready for ingestion.

## 1. Abstract & Spatial Tags
When designing a layout, the user categorizes their programmatic intent using descriptive tags directly in the interface:
* **Author\***: The contributor's name.
* **Exploration Description\***: The designer's idea or spatial exploration intent (minimum 3 words required to prevent generic repetitions).
* **Typology\***: *Residential, Commercial, Institutional* (Compulsory).
* **Scale**: *Layout, Building, Masterplan*
* **Flow**: *Sequential, Radial, Hierarchical*
* **Ambience**: *Organic, Structured, Intimate* (Allows for custom descriptors).
* **Stage**: *Ideation, Zoning, Massing*

## 2. Spatial Description & Automated Summary
Contributors are encouraged to articulate their unique design nuances, circulation logic, or spatial experience in their own words (either typed or dictated via built-in **Voice Transcription**).

On clicking **Commit to Dataset**, HYWE automatically formats the record's `description` with both the designer's personal narrative and the automated structural breakdown:
* **Described**: Contains the user's custom spatial description (or remains empty if none was entered).
* **Generated**: Traverses the `Levels` and `Nests` hierarchy, circulation dependencies (e.g. `Level 1 (Ascending from Elevator Shaft on Level 0)`), sub-nests, and tags into an objective structural summary.

This guarantees that every dataset record maintains an informative, schema-compliant `description` while prioritizing authentic designer insights.

## 3. Committing to Dataset
When a user clicks "Commit to Dataset," the engine generates a 2D vector SVG thumbnail, extracts the 24 pre-computed topological variations from the local cache, and fires the structured record to the Hynteract serverless endpoint.

*(For a deep dive into the strict JSONL schema and dataset philosophy, see the [[Data-Collection]] core guide).*

