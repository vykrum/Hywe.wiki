> [!NOTE]
> **Status:** ACTIVE

**[Access the HYWE Spatial Configuration Dataset on Hugging Face 🔗](https://huggingface.co/datasets/vykrum/hywe-training-data)**

HYWE operates a continuous, deterministic data collection workflow supporting the generation of structural architectural spatial configuration datasets. This data is sourced from the **Teach Panel**, HYWE's dedicated spatial data collection interface.

---

## 1. Data Philosophy

HYWE does not attempt to train generative models to produce spatial geometry "from scratch." Instead, it operates on a much cleaner experimental setup:

`Deterministic candidate generation` &rarr; `Measurable features` &rarr; `Human preference data`

The dataset is designed to answer a specific, highly constrained question: *Given a finite set of deterministic spatial alternatives generated from the exact same programmatic intent, which organizational configurations do humans prefer and why?*

This approach enables:
- **A constrained experimental setup**: Evaluating complete, procedurally generated topologies rather than hallucinating unstructured geometry.
- **Lightweight representation**: Massive buildings defined in a few kilobytes of alphanumeric tokens.
- **Deterministic regeneration**: Guaranteed identical layout recreation on any device without float drifting.
- **Procedural variation**: A single relational intent node tree evaluated across 24 distinct topology sequences.
- **Efficient dataset structuring**: Pure, token-dense arrays perfect for future spatial analysis.

---

## 2. The "Teach" Interface (Input)

Data collection is user-driven through the interactive **Teach** interface in the HYWE editor. The interface acts as an active preference-collection tool, allowing designers to tag and describe *why* a specific deterministic variation is successful. The goal is to pair the designer's logical selection with a high-quality natural language description.

*(For a detailed guide on how to use the Narrative Generator, Spatial Tags, and Voice Transcription tools, please see the dedicated [[Teach]] guide).*

---

## 3. Data Collection Pipeline

When a user clicks "Commit to Dataset," the engine processes the layout using a closed-loop pipeline:

`Designer Intent (Tags & Voice)` ➔ `HYWE Syntax Generation` ➔ `Cache Retrieval (24 Variations)` ➔ `Hynteract Ingestion` ➔ `JSONL Dataset Commit`

1. **Procedural Extraction**: The engine extracts the HYWE syntax and the final intent narrative.
2. **Zero-Compute Cache Fetch**: Instead of recalculating geometry for all sequences, the Teach engine instantly extracts the 24 pre-computed topological variations directly from the local UI `LayoutCache`.
3. **Hynteract API**: The data is fired to the **Hynteract** serverless endpoint, which structures the raw geometry into token-efficient JSON Lines.

---

## 4. Dataset Format & Schema Reference

Each record in the dataset is stored in JSON Lines (`.jsonl`) format within the `data/` directory. The schema incorporates explicit top-level columns designed for machine learning research and computational spatial analysis:

### Top-Level Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `explorationDescription` | `string` | The designer's idea or spatial exploration description. |
| `author` | `string` | The author of the exploration. |
| `definition` | `string` | The single source of truth **HYWE Syntax** representation containing design constraints, block attributes, boundaries, and cell specs. |
| `description` | `string` | A natural language spatial narrative combining designer notes (`Described:`) and the structural summary breakdown (`Generated:`). |
| `configuration` | `string[]` | An array of container-scoped geometry strings, each encoding 24 layout variations in Base34-compressed form. |
| `svgThumbnail` | `string` | 2D vector SVG floorplan silhouette thumbnail generated at commit time. |
| `typology` | `string` | Architectural typology (Residential, Commercial, Institutional, etc.). |
| `scale` | `string` | Scope scale (Layout, Building, Masterplan). |
| `stage` | `string` | Architectural stage (Ideation, Zoning, Massing). |
| `flow` | `string` | Spatial circulation flow (Sequential, Radial, Hierarchical). |
| `ambience` | `string` | Spatial ambience (Organic, Structured, Intimate). |
| `levelsCount` | `int` | Total count of vertical levels in the design. |
| `spacesCount` | `int` | Total count of functional spaces / nodes in the design graph. |
| `isFeatured` | `boolean` | Optional curation flag (defaults to `false`) indicating whether the submission is highlighted as a featured exemplar in the Community Gallery. |
| `createdAt` | `string` | ISO 8601 UTC timestamp of when the record was committed. |

---

### 1. The `definition` Field (HYWE Syntax)

The `definition` contains the declarative syntax of the project. It outlines levels, nests, attributes, and cell specs.

#### Format
`L[LevelNum]([Attributes])([CellSpecs]) ... | N[NestNum]([Attributes])([CellSpecs])`

- **Levels (`L#`)**: Denotes logical levels (elevations). E.g., `L0(...)` for the ground level, `L1(...)` for the second.
- **Nests (`N#`)**: Denotes nested spaces inside host nodes. E.g., `N1(...)`.
- **Attributes**: Key-value pairs inside parenthesis:
  - `Q`: Sequence query key / active orientation (e.g., `HRCCNW`).
  - `L`: Elevation index (integer), used for physical height reference.
  - `W` / `H`: Dimensions of the viewport bounds (e.g., `W=30/H=30`).
  - `X`: Boundary constraint mode (`0` = active boundary/islands, `1` = unbounded absolute, `2` = contextual map base).
  - `E` / `B`: Entry cell coordinates and base level anchor references.
  - `O`: Outer boundary polygon coordinates (comma-separated $(x,y)$ vertex pairs).
  - `I`: Interior island void coordinates (comma-separated $(x,y)$ vertex pairs; multiple voids delimited by `-`).
  - `T`: Extrusion thickness (default `3.0`).
- **Cell Specs**: Formatted as `(ID/HexelCount/Label)` defining functional spaces. E.g., `(1/75/Root)` represents Node `1` with a budget of `75` hexels labeled `Root`.

> [!NOTE]
> **Preference Signal & Permutation Storing**: `definition.Q` identifies the sequence variation actively selected by the contributor at the time of export — it is the **preferred configuration** within that submission. The `configuration` field retains the resolved layout coordinates for **all 24 possible sequence permutations**, providing the complete candidate set from which that selection was made. Together, these two fields encode the preference experiment: a researcher can read `definition.Q` as the chosen alternative and `configuration` as the full evaluated space.

---

### 2. The `configuration` Field (Container-Scoped Sequence Sweeps)

The `configuration` field is an array of strings — one per architectural container (Level or Nest). Each string encodes the resolved geometry of all nodes inside that container across all 24 sequence permutations, using a **Base34 hyper-compressed, container-first format**.

#### Sequence Mappings (Index 0 to 23)

The 24 variation slots inside each container string correspond to the following sequence rules (in order):

| Index | Sequence Name | Index | Sequence Name | &nbsp; | Index | Sequence Name | Index | Sequence Name |
| :---: | :--- | :---: | :--- | :--- | :---: | :--- | :---: | :--- |
| **0** | `VRCWEE` | **6** | `VRCWWW` | | **12** | `HRCWNN` | **18** | `HRCWSS` |
| **1** | `VRCCEE` | **7** | `VRCCWW` | | **13** | `HRCCNN` | **19** | `HRCCSS` |
| **2** | `VRCWSE` | **8** | `VRCWNW` | | **14** | `HRCWNE` | **20** | `HRCWSW` |
| **3** | `VRCCSE` | **9** | `VRCCNW` | | **15** | `HRCCNE` | **21** | `HRCCSW` |
| **4** | `VRCWSW` | **10** | `VRCWNE` | | **16** | `HRCWSE` | **22** | `HRCWNW` |
| **5** | `VRCCSW` | **11** | `VRCCNE` | | **17** | `HRCCSE` | **23** | `HRCCNW` |

---

### 3. Configuration String Format

Each string in the `configuration` array follows this structure:

```
Marker(ID_1;ID_2;...;ID_N | Variation_0 | Variation_1 | ... | Variation_23)
```

#### Components

| Part | Description |
| :--- | :--- |
| **Marker** | The architectural container: `L0`, `L1`, `N1`, `N2`, etc. |
| **IDs** | Semicolon-separated list of structural node IDs within this container (e.g. `1;1.1;1.2`). IDs are relative to the container (prefix stripped). |
| **Variations** | 24 variation blocks separated by ` \| `. Each block contains the resolved Base34 geometry for all nodes in the container under that specific sequence sweep. |

#### Variation Block Detail

Each variation block is a semicolon-separated list of node coordinate strings, **positionally aligned with the ID list** in the header:

```
[Node1_Coords];[Node2_Coords];[Node3_Coords];...
```

- The **Nth** semicolon-separated group in a variation block **always corresponds** to the **Nth** node ID in the header.
- If a node could not be resolved for a given variation, its slot contains an empty string (e.g. `;;`).

#### Node Coordinate Format

Each node's coordinates are a flat, comma-separated list of interleaved Base34-encoded X and Y values:

```
X1,Y1,X2,Y2,X3,Y3,...
```

#### Base34 Encoding

All coordinate values on the hexagonal grid are encoded in Base34 as defined in the [Canonical Conformance Specification](Canonical-Conformance-Specification). HYWE utilizes a 34-symbol alphabet that deliberately omits the letters **`I`** and **`O`** to prevent visual confusion with numerals `1` and `0`:

```text
0123456789ABCDEFGHJKLMNPQRSTUVWXYZ
```

Negative values use a leading `-`:

| Decimal | Base34 | Derivation |
| :---: | :---: | :--- |
| `0` | `0` | Index 0 |
| `10` | `A` | Index 10 |
| `18` | `J` | Index 18 (`I` omitted) |
| `23` | `P` | Index 23 (`O` omitted) |
| `33` | `Z` | Index 33 (maximum single symbol) |
| `34` | `10` | $(1 \times 34^1) + (0 \times 34^0) = 34$ |
| `35` | `11` | $(1 \times 34^1) + (1 \times 34^0) = 35$ |
| `36` | `12` | $(1 \times 34^1) + (2 \times 34^0) = 36$ |
| `-10` | `-A` | Negative value prefix |

#### Decoding Base34 to Base10

Base34 is a positional numeral system using 34 as the radix.

**Conversion Logic:**
1. **Character Mapping:** Identify the value of each symbol against the alphabet. `0`–`9` maps to 0–9. `A`–`H` maps to 10–17. `J`–`N` maps to 18–22 (`I` is omitted). `P`–`Z` maps to 23–33 (`O` is omitted).
2. **Positional Weight:** For multi-character strings, multiply each digit by 34 raised to the power of its positional index (counting from right to left, starting at 0).
   - E.g., `10` → $(1 \times 34^1) + (0 \times 34^0)$ = `34`.
   - E.g., `1A` → $(1 \times 34^1) + (10 \times 34^0)$ = `44`.
3. **Negative Values:** If a coordinate string begins with a `-` (e.g., `-F`), calculate the positive value first (`F` = 15), then apply the negative sign (`-15`).

---

### 4. Full Example

```text
L0(1;1.1;1.2 | F,5,H,5;K,B,L,D;8,7,6,7 | F,5,H,5;K,B,N,D;D,D,E,F | ... )
```

**Reading this:**
- **Container**: `L0` (Base Level 0)
- **IDs**: `1`, `1.1`, `1.2` (3 nodes)
- **Variation 0** (sequence `VRCWEE`):
  - Node `1` hexel coordinates (Base34): `(F,5)`, `(H,5)` → `(15,5)`, `(17,5)`
  - Node `1.1` hexel coordinates: `(K,B)`, `(L,D)` → `(19,11)`, `(20,13)`
  - Node `1.2` hexel coordinates: `(8,7)`, `(6,7)` → `(8,7)`, `(6,7)`
- **Variation 1** (sequence `VRCCEE`): next block after the `|` separator, same positional order.

> [!IMPORTANT]
> The semicolon-separated groups within each variation block are **strictly positionally aligned** with the ID list in the header. The 3rd node group always maps to the 3rd node ID, across all 24 variations.

---

## 5. Ingestion Pipeline, Quality Gates & Moderation

To ensure the integrity, safety, and scientific utility of the dataset, HYWE and Hynteract enforce a hardened two-tier ingestion and moderation architecture.

```mermaid
flowchart LR
    A["Teach UI\n(Browser UX Mirror)"] -->|"POST (Enriched Payload)"| B["Hynteract\n(Authoritative Gate)"]
    B -->|"Safety, Format, Bot Checks"| C{"Valid?"}
    C -->|"No (4xx + Error Code)"| A
    C -->|"Yes (Pull Request)"| D["Hugging Face PR\n(vykrum/hywe-training-data)"]
    D -->|"Admin Merge"| E["Official Train Split\n& Community Gallery"]
```

### 1. Two-Tier Validation Architecture
* **Client UX Mirror**: Lightweight, instant client-side checks in the Teach panel (URL detection pattern, 3-word minimum, pre-flight cache readiness). The browser warns the user immediately and disables the commit button if links are present.
* **Server Authoritative Gate**: The Hynteract serverless endpoint remains the sole authority. It executes deep text normalization, leetspeak decoding, offensive language blocklists, SVG DOM sanitization, grammar validation, and bot defense.

### 2. Dataset Hygiene for "Other" Tags
* When a designer selects **"Other..."** on an architectural classification (`Flow`, `Scale`, `Ambience`, `Stage`), they are prompted to type a custom tag.
* If a custom term is provided (e.g., *"Airport"*, *"Braided"*, *"Courtyard"*), it is sanitized against URLs/profanity, title-cased, and preserved in the dataset.
* If left blank or uncustomized, it safely normalizes to `"N/A"` rather than polluting the dataset with raw `"Other"` placeholder noise.
* For the mandatory `Typology` field, an explicit classification or custom term is strictly required before submission is enabled.

### 3. Safety, Anti-Spam & Bot Defenses
* **Zero-Dependency Honeypot Trap**: Invisible form trap (`website`) catches and rejects automated scrapers (`BOT_DETECTED`).
* **Sliding-Window IP Rate Limiting**: Capped at 3 submissions per 5-minute sliding window per IP, with a mandatory 10-second burst pause between consecutive requests.
* **SHA-256 Deduplication**: Identical spatial syntax submitted within a 10-minute window is rejected (`DUPLICATE_SUBMISSION`).
* **SVG Vector Sanitization**: Thumbnails are strictly capped at 64 KB, enclosed in `<svg>...</svg>`, and stripped of `<script>`, `<foreignObject>`, `<iframe>`, `<a>`, `<link>`, and inline event handlers (`onload`, `onclick`).

### 4. Structured Machine-Readable Error Codes
Failed submissions return structured JSON envelopes displaying exact inline error notifications in the Teach interface:

| Error Code | HTTP Status | Meaning |
| :--- | :--- | :--- |
| `URL_DETECTED` | `400` | Prohibited protocol, domain, or invite link detected |
| `PROFANITY_DETECTED` | `400` | Obscene, abusive, or slur terminology detected |
| `FIELD_REQUIRED` | `400` | Mandatory field missing or unconfigured (e.g., blank Typology) |
| `TEXT_TOO_SHORT` | `400` | Minimum character or word threshold not satisfied |
| `TEXT_TOO_LONG` | `400` | Maximum character limit exceeded |
| `INVALID_SYNTAX` | `400` | Definition string does not begin with `L0(` or violates grammar |
| `INVALID_SVG_FORMAT` | `400` | SVG thumbnail not properly enclosed or formatted |
| `SVG_SIZE_EXCEEDED` | `400` | SVG thumbnail exceeds 64 KB limit |
| `PROHIBITED_HTML_TAGS` | `400` | SVG contains forbidden tags (`<script>`, `<iframe>`, etc.) |
| `BOT_DETECTED` | `400` | Hidden honeypot field populated by an automated agent |
| `BURST_RATE_LIMIT` | `429` | Requests arriving faster than the 10-second minimum burst pause |
| `RATE_LIMIT_EXCEEDED` | `429` | IP exceeded 3 submissions per 5-minute sliding window |
| `DUPLICATE_SUBMISSION` | `409` | Identical spatial definition submitted within 10-minute window |
| `UNAUTHORIZED` | `401` | Invalid or missing API key when required |

### 5. Pre-Gallery Review (Pull Request Mode)
Submissions from community contributors do not commit directly to the `main` branch. Instead, they automatically open a **Hugging Face Pull Request (Discussion)** under `vykrum/hywe-training-data`. Once merged by an administrator, the record enters the training split and surfaces in the live Community Gallery.

---

## Current Goal

The data collection pipeline is currently active, but it is focused on *collection*. The goal is to build a robust dataset mapping human preference to deterministic topological outputs. By investigating whether relational programmatic intent, combined with rich descriptors and multi-sequence variations, can yield structured human preference data, HYWE provides a scientifically grounded foundation for future spatial analysis. You can track the progress of this data collection ecosystem on our **[Hugging Face Dataset Card](https://huggingface.co/datasets/vykrum/hywe-training-data)**.



