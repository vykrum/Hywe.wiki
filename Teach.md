Data collection in HYWE is user-driven through the interactive **Teach** tab. The goal of this interface is to pair the designer's exact logical setup with a high-quality natural language description of the resulting space, contributing to the HYWE architectural training dataset.

<img width="930" alt="HYWE_Teach" src="https://github.com/user-attachments/assets/fefc53ec-8bd1-47dc-ba73-9b4ce3b60ba1" />

## 1. Abstract & Spatial Tags
When designing a layout, the user categorizes their programmatic intent using descriptive tags directly in the interface:
* **Author\***: The contributor's name.
* **Exploration Description\***: The designer's idea or spatial exploration intent (minimum 3 words required to prevent generic repetitions).
* **Typology\***: *Residential, Commercial, Institutional* (Compulsory).
* **Scale**: *Layout, Building, Masterplan*
* **Flow**: *Sequential, Radial, Hierarchical*
* **Ambience**: *Organic, Structured, Intimate* (Allows for custom descriptors).
* **Stage**: *Ideation, Zoning, Massing*

## 2. The Narrative Generator
Instead of manually typing a description of every layout, the Teach interface features an automated **Summary Generator**.
* It traverses the entire `Levels` and `Nests` hierarchy.
* It calculates vertical circulation dependencies (e.g. `Level 1 (Ascending from Elevator Shaft on Level 0)`).
* It natively identifies sub-nests (e.g. `Nest 2 (Anchored in Storage on Nest 1)`).
* It blends these structural observations with the user's tags into a comprehensive "Spatial Intent Narrative".

Users can also utilize built-in **Voice Transcription** to fluidly dictate additional context or logic into the dataset narrative before committing.

## 3. Committing to Dataset
When a user clicks "Commit to Dataset," the engine generates a 2D vector SVG thumbnail, extracts the 24 pre-computed topological variations from the local cache, and fires the structured record to the Hynteract serverless endpoint.

*(For a deep dive into the strict JSONL schema and dataset philosophy, see the [[Data-Collection]] core guide).*

