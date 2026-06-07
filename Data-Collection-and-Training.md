# Data Collection and Training

**[Access the HYWE Architectural Training Dataset on Hugging Face 🔗](https://huggingface.co/datasets/vykrum/hywe-training-data)**

HYWE operates a continuous, deterministic data collection workflow supporting the generation of structural architectural training datasets. This data is entirely sourced from the **Teach Panel**, HYWE's dedicated spatial data collection interface.

---

## 1. Data Philosophy

Rather than storing heavy boundary representations (like OBJ, IFC, or DXF) or unstructured pixel matrices, HYWE captures compact, relational intent through its proprietary syntax encoding. 

This approach enables:
- **Lightweight representation**: Massive buildings defined in a few kilobytes of Base36 alphanumeric tokens.
- **Deterministic regeneration**: Guaranteed identical layout recreation on any device without float drifting.
- **Procedural variation**: A single relational intent node tree evaluated across 24 distinct topology sequences.
- **Efficient dataset structuring**: Pure, token-dense arrays perfect for LLM and spatial AI ingestion.

---

## 2. The "Teach" Interface (Input)

Data collection is entirely user-driven through the interactive **Teach Panel** in the HYWE editor. The goal is to pair the designer's exact logical setup with a high-quality natural language description of the resulting space.

### Abstract & Spatial Tags
When designing a layout, the user categorizes their architectural intent using descriptive tags:
- **Scale**: *Layout, Building, Masterplan*
- **Typology**: *Residential, Commercial, Institutional*
- **Flow**: *Sequential, Radial, Hierarchical*
- **Character / Ambience**: *Organic, Structured, Intimate* (Allows for custom, ephemeral descriptors like *Dynamic* or *Monumental*).

### The Narrative Generator
Instead of manually typing a description of every layout, the Teach Panel features an automated **Summary Generator**.
- It traverses the entire `Levels` and `Nests` hierarchy.
- It calculates vertical circulation dependencies (e.g. `Level 1 (Ascending from Elevator Shaft on Level 0)`).
- It natively identifies sub-nests (e.g. `Nest 2 (Anchored in Storage on Nest 1)`).
- It blends these structural observations with the user's tags into a comprehensive "Spatial Intent Narrative".

Users can also utilize built-in **Voice Transcription** to fluidly dictate additional context or logic into the dataset narrative before committing.

---

## 3. Data Collection Pipeline

When a user clicks "Commit to Dataset," the engine processes the layout using a closed-loop pipeline:

`Designer Intent (Tags & Voice)` ➔ `HYWE Syntax Generation` ➔ `Cache Retrieval (24 Variations)` ➔ `Hynteract Ingestion` ➔ `JSONL Dataset Commit`

1. **Procedural Extraction**: The engine extracts the Base36 syntax and the final intent narrative.
2. **Zero-Compute Cache Fetch**: Instead of recalculating geometry for all sequences, the Teach engine instantly extracts the 24 pre-computed topological variations directly from the local UI `LayoutCache`.
3. **Hynteract API**: The data is fired to the **Hynteract** serverless endpoint, which structures the raw geometry into token-efficient JSON Lines.

---

## 4. Dataset Format & Logic (Output)

The finalized records pushed to Hugging Face follow a strict JSONL schema designed for machine learning.

Each record contains three top-level fields:
1. `definition`: The source-of-truth **HYWE Syntax** (Base36 rules, node specifications, and constraints).
2. `description`: The natural language narrative generated in the Teach panel.
3. `configuration`: An array of container-scoped strings representing the actual layout coordinates.

### Sequence Sweeps
Every committed record contains **all 24 deterministic sequence variations** (e.g. `VRCCNE`, `HRCWWW`) for every container, regardless of which sequence the user was actively looking at. This ensures the AI can learn how sequence rules physically alter the exact same topological requirements.

### Container-First Payload Format
Each string in the `configuration` array strictly follows this delimiter-based, Base36 format:

```
Marker(ID_1;ID_2;...;ID_N | Variation_0 | Variation_1 | ... | Variation_23)
```
*Example:* `L0(1;1.1 | F,5,H,5 | G,6,I,6 | ...)`

- **Marker**: Identifies the space (`L0` for Base Level, `N1` for Nest, etc.).
- **IDs**: A semicolon-separated list of local nodes in the container (e.g. `1;1.1;1.2`).
- **Positional Variations**: Inside each of the 24 variation blocks, the coordinate strings are semicolon-separated and **strictly align** by index with the `IDs` listed in the header.
- **Base36 Coordinates**: Raw hexel spaces are encoded as a flat list of interleaved X,Y coordinates (e.g. `F,5,H,5`).

### Decoding Base36 to Base10

Base36 is a positional numeral system using 36 as the radix. It utilizes standard numerals `0-9` for values 0-9, and the Latin letters `A-Z` for values 10-35.

**Conversion Logic:**
1. **Character Mapping:** Identify the base value of each character. `0`-`9` equals 0-9. `A` equals 10, `B` equals 11, continuing sequentially up to `Z` which equals 35.
2. **Positional Weight:** For multi-character strings, multiply each digit by 36 raised to the power of its positional index (counting from right to left, starting at 0).
   - E.g., `10` → `(1 × 36^1) + (0 × 36^0)` = `36`.
   - E.g., `1A` → `(1 × 36^1) + (10 × 36^0)` = `46`.
3. **Negative Values:** If a coordinate string begins with a `-` (e.g., `-F`), calculate the positive value first (`F` = 15), then apply the negative sign (`-15`).

*(Note: Most modern programming languages provide built-in parsing functions to handle this conversion automatically).*

---

## Current Goal

The current goal is to investigate whether relational architectural intent, combined with rich ephemeral descriptors and multi-sequence caching, may contribute to alternative forms of computational spatial training data. You can track the progress of this data collection ecosystem on our **[Hugging Face Dataset Card](https://huggingface.co/datasets/vykrum/hywe-training-data)**.
