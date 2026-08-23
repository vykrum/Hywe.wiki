# Interface: Teach

Data collection in HYWE is entirely user-driven through the interactive **Teach** tab. The goal of this interface is to pair the designer's exact logical setup with a high-quality natural language description of the resulting space, contributing to the HYWE architectural training dataset.

<img width="930" height="1343" alt="HYWE_Teach" src="https://github.com/user-attachments/assets/fefc53ec-8bd1-47dc-ba73-9b4ce3b60ba1" />

## 1. Abstract & Spatial Tags
When designing a layout, the user categorizes their programmatic intent using descriptive tags directly in the interface:
* **Scale**: *Layout, Building, Masterplan*
* **Typology**: *Residential, Commercial, Institutional*
* **Flow**: *Sequential, Radial, Hierarchical*
* **Character / Ambience**: *Organic, Structured, Intimate* (Allows for custom, ephemeral descriptors like *Dynamic* or *Monumental*).

## 2. The Narrative Generator
Instead of manually typing a description of every layout, the Teach interface features an automated **Summary Generator**.
* It traverses the entire `Levels` and `Nests` hierarchy.
* It calculates vertical circulation dependencies (e.g. `Level 1 (Ascending from Elevator Shaft on Level 0)`).
* It natively identifies sub-nests (e.g. `Nest 2 (Anchored in Storage on Nest 1)`).
* It blends these structural observations with the user's tags into a comprehensive "Spatial Intent Narrative".

Users can also utilize built-in **Voice Transcription** to fluidly dictate additional context or logic into the dataset narrative before committing.

## 3. Committing to Dataset
When a user clicks "Commit to Dataset," the engine instantly extracts the 24 pre-computed topological variations directly from the local UI cache and fires the structured data to the serverless endpoint.

*(For a deep dive into the strict JSONL schema and dataset philosophy, see the [[Data-Collection-and-Training]] core guide).*

