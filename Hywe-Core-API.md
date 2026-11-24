# Hywe.Core API Reference

`Hywe.Core` is the standalone, deterministic spatial topology and integer lattice packing engine for the Hygrid Woven Ensemble (HYWE). It is distributed as a lightweight, zero-dependency .NET library supporting both **.NET 10** and **.NET 8**.

[![NuGet Version](https://img.shields.io/nuget/v/Hywe.Core.svg)](https://www.nuget.org/packages/Hywe.Core)

```bash
dotnet add package Hywe.Core
```

---

## Architectural Hierarchy

`Hywe.Core` organizes computational spatial synthesis across an explicit pipeline:

$$\text{Lexel (AST / Parsing)} \longrightarrow \text{Hexel (Atomic Lattice)} \longrightarrow \text{Coxel (Clustering)} \longrightarrow \text{Goxel (Geometry)} \longrightarrow \text{Xyxel / Nexel / Zaxel}$$

| Module | Purpose | Primary Data Structures |
| :--- | :--- | :--- |
| **`Hexel`** | Base coordinate arithmetic, parity validation, sequence tables, and atomic spatial units. | `Hxl`, `Sqn`, `Point` |
| **`Coxel`** | Relational spatial clustering, room packing, and hierarchical tree containment. | `Cxl`, `Prp` |
| **`Goxel`** | Discrete-to-continuous vector boundary tracing, polygonization, and lattice interpolation. | `hxlLin`, boundary polygons |
| **`Lexel`** | Tokenization and AST construction from architectural relational syntax (`.hyw`). | `LexelNode`, `LexelBlock` |
| **`Xyxel`** | Planar 2D spatial arrangement, room adjacency graph generation, and metrics. | Adjacency tables, 2D floorplans |
| **`Nexel`** | Recursive spatial nesting and sub-configuration containment. | Nested configurations |
| **`Zaxel`** | Multi-level vertical aggregation and volumetric 3D massing. | Elevation blocks |

---

## Module: `Hywe.Core.Hexel`

The `Hexel` module defines the atomic unit of the Hygrid lattice and implements anisotropic neighbor traversal.

### 1. Types

#### `Hxl`
Discriminated union representing an atomic lattice cell with occupancy status:
```fsharp
[<Struct>]
type Hxl =
    | AV of x: int * y: int * z: int   // Available: cell can be occupied
    | RV of x: int * y: int * z: int   // Reserved: cell occupied by engine or boundary
    | EX of x: int * y: int * z: int   // External: cell lies outside valid domain/island
```

#### `Sqn`
Discriminated union representing the **24 canonical sequence operators** ($\mathcal{Q}_{24}$). Each operator defines:
1. Grid orientation (`Vertical` vs `Horizontal`).
2. Handedness / chirality (`CW` clockwise vs `CC` counter-clockwise).
3. Primary heading / starting face (`EE`, `SE`, `SW`, `WW`, `NW`, `NE`, `NN`, `SS`).

```fsharp
[<Struct>]
type Sqn =
    // Vertical sequences (12 variations)
    | VRCWEE | VRCCEE | VRCWSE | VRCCSE | VRCWSW | VRCCSW 
    | VRCWWW | VRCCWW | VRCWNW | VRCCNW | VRCWNE | VRCCNE 
    // Horizontal sequences (12 variations)
    | HRCWNN | HRCCNN | HRCWNE | HRCCNE | HRCWSE | HRCCSE 
    | HRCWSS | HRCCSS | HRCWSW | HRCCSW | HRCWNW | HRCCNW
```

#### `Point`
```fsharp
[<Struct>]
type Point = { X: int; Y: int }
```

---

### 2. Core Functions

#### `hxlCrd`
Extracts integer coordinate components from any `Hxl` instance.
```fsharp
val inline hxlCrd : Hxl -> int * int * int
```
* **Parameters**: `h: Hxl` — The hexel instance.
* **Returns**: Tuple `(x, y, z)`.
* **C# Usage**: `var (x, y, z) = Hexel.hxlCrd(hxl);`

#### `sequence`
Retrieves the 7 relative coordinate offsets `(dx, dy)` associated with a sequence orientation. The first item is always `(0, 0)` (host origin).
```fsharp
val sequence : Sqn -> (int * int)[]
```
* **Parameters**: `sqn: Sqn` — The sequence operator.
* **Returns**: An array of 7 coordinate offset pairs.
* **Example**:
  ```fsharp
  let offsets = Hexel.sequence Hexel.Sqn.VRCWEE
  // [| (0,0); (2,0); (1,-2); (-1,-2); (-2,0); (-1,2); (1,2) |]
  ```

#### `adjacent`
Computes the 7 absolute neighbor cells centered on the given host hexel.
```fsharp
val adjacent : Sqn -> Hxl -> Hxl[]
```
* **Parameters**:
  * `sqn: Sqn` — Sequence orientation governing neighbor order.
  * `hxo: Hxl` — Host anchor hexel.
* **Returns**: Array of 7 `Hxl.AV` coordinates `[ host; neighbor_1; ...; neighbor_6 ]`.

#### `hxlVld`
Enforces lattice parity rules to ensure the hexel conforms to the discrete integer packing substrate.
```fsharp
val hxlVld : Sqn -> Hxl -> Hxl
```
* **Parameters**:
  * `sqn: Sqn` — Active sequence operator.
  * `hxl: Hxl` — Raw candidate coordinate.
* **Returns**: Validated `Hxl` snapped to the nearest legal lattice coordinates.

#### `identity`
Generates the coordinate origin hexel `RV(0, 0, elv)`.
```fsharp
val identity : elv: int -> Hxl
```

#### `hxlUni`
Uniformly converts an array of hexels to a target occupancy type.
```fsharp
val hxlUni : opt: int -> Hxl[] -> Hxl[]
```
* `opt = 1`: Converts all to `AV(x, y, z)`.
* `opt = 2`: Converts all to `RV(x, y, z)`.
* `opt = 3`: Converts all to `EX(x, y, z)`.

#### `hxlSet`
Constructs a `System.Collections.Generic.HashSet<Hxl>` from a collection of hexels for $O(1)$ occupancy verification during space packing.
```fsharp
val hxlSet : Hxl seq -> System.Collections.Generic.HashSet<Hxl>
```

#### `toBase34`
Encodes an `int64` coordinate into a compressed Base34 string (excluding ambiguous characters `I` and `O`).
```fsharp
val toBase34 : int64 -> string
```
* **Example**: `Hexel.toBase34 1024L` $\rightarrow$ `"164"`

---

## Module: `Hywe.Core.Coxel`

A **Coxel** (*Collection of Hexels*) represents a discrete spatial zone, architectural room, or functional cluster.

### 1. Types

#### `Prp`
Defines property tags associated with an architectural space:
```fsharp
type Prp = 
    | Label of string   // e.g., Label "Living"
    | Refid of string   // e.g., Refid "1.0"
    | Count of int      // e.g., Count 15 (target area in hexels)
```

#### `Cxl`
Primary data record encapsulating a resolved room cluster:
```fsharp
type Cxl = 
    {
        Name : Prp      // Space label (e.g., Label "Kitchen")
        Rfid : Prp      // Hierarchical program identifier (e.g., Refid "2.1")
        Size : Prp      // Target or resolved hexel count
        Seqn : Sqn      // Active sequence operator used during synthesis
        Base : Hxl      // Host anchor hexel for the cluster
        Hxls : Hxl[]    // Array of member hexels comprising the room footprint
    }
```

---

### 2. Core Functions

#### `prpVlu`
Extracts the raw string representation from any `Prp` union case.
```fsharp
val prpVlu : Prp -> string
```

#### `coxel`
The primary space-clustering algorithm. Sequentially grows clusters of hexels from given base seeds while preventing overlap against existing occupied cells.
```fsharp
val coxel : 
    sqn: Sqn -> 
    elv: int -> 
    ini: (Hxl * Prp * Prp * Prp)[] -> 
    occ: Hxl[] -> 
    Cxl[]
```
* **Parameters**:
  * `sqn`: Active sequence operator.
  * `elv`: Elevation level (Z-index).
  * `ini`: Initialization specifications `[| (BaseHexel, IdProp, CountProp, LabelProp) |]`.
  * `occ`: Array of currently occupied hexels (boundaries, islands, existing rooms).
* **Returns**: Array of resolved `Cxl` room clusters.

#### `coxelChildren`
Recursively expands child spaces inside or immediately adjacent to a parent `Cxl` boundary according to hierarchical program intent.
```fsharp
val coxelChildren : 
    sqn: Sqn -> 
    elv: int -> 
    bsCx: Cxl -> 
    tre: (Prp * Prp * Prp)[] -> 
    occ: Hxl[] -> 
    Cxl * Cxl[]
```
* **Returns**: Tuple `(updatedParentCoxel, arrayOfChildCoxels)`.

#### `getCxlCoordsString`
Serializes all hexel coordinates of a Coxel into space-delimited Base34 strings for compact transmission.
```fsharp
val getCxlCoordsString : Cxl -> string
```

---

## Module: `Hywe.Core.Goxel`

The `Goxel` module provides geometric translation from discrete integer lattice coordinates into planar geometry.

### Core Functions

#### `hxlLin`
Computes an interpolated discrete raster line of hexels between two points on the lattice, respecting sequence orientation.
```fsharp
val hxlLin : sqn: Sqn -> elv: int -> stt: Hxl -> enn: Hxl -> Hxl[]
```
* **Parameters**:
  * `stt`: Start `Hxl`.
  * `enn`: End `Hxl`.
* **Returns**: Discrete array of connected `Hxl` nodes forming the boundary segment.

---

## Module: `Hywe.Core.Lexel`

The `Lexel` module parses architectural program strings into strongly-typed abstract syntax trees.

### Core Types & Functions

```fsharp
type LexelNode = 
    {
        Id: string
        Count: int
        Label: string
        Parent: string option
        Children: LexelNode list
    }
```

#### `parseNodes`
Parses raw `.hyw` program tokens (e.g. `(1/15/Foyer)`, `(1.1/8/Entry)`) into hierarchical trees.
```fsharp
val parseNodes : markerPrefix: string -> blocks: string list -> LexelNode list list
```

---

## End-to-End Example

The following script initializes two adjacent architectural rooms on an integer lattice, runs collision-free clustering, and extracts room boundaries:

```fsharp
open System
open Hywe.Core

// 1. Choose sequence and starting level
let sqn = Hexel.Sqn.VRCWEE
let level = 0

// 2. Define program input: (Base, ID, TargetArea, Label)
let program = [|
    (Hexel.Hxl.AV(0, 0, level) |> Hexel.hxlVld sqn, Coxel.Refid "1.0", Coxel.Count 12, Coxel.Label "Living")
    (Hexel.Hxl.AV(6, 0, level) |> Hexel.hxlVld sqn, Coxel.Refid "2.0", Coxel.Count 8,  Coxel.Label "Dining")
|]

// 3. Synthesize spatial clusters
let initialObstacles = [||]
let rooms = Coxel.coxel sqn level program initialObstacles

// 4. Inspect results
rooms |> Array.iter (fun room ->
    printfn "Room [%s] (ID: %s)" (Coxel.prpVlu room.Name) (Coxel.prpVlu room.Rfid)
    printfn "  Total Cells Occupied: %d" (room.Hxls.Length + 1)
    printfn "  Base34 Coordinates:   %s\n" (Coxel.getCxlCoordsString room)
)
```