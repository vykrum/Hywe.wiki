HYWE is a **deterministic spatial logic platform**. You do not draw shapes; instead, you declare *relationships* and the engine computes spatial configurations.

<img width="1763" alt="HYWE_Loading" src="https://github.com/user-attachments/assets/50aae030-61ad-41e2-8b47-d25f00a69f01" />

---

## Workspace Navigation & Clustered Panels

The HYWE interface is organized around a unified, edge-to-edge layout navigated by a **clustered tab strip** with vertical dividers:

### 1. Header & Session Metadata Bar
* **Top Toolbar:** Features **Undo** (`Ctrl+Z`), **Redo** (`Ctrl+Y`), and **Tutorial Help** (`?`) on the left, and the PWA **Install** button on the right.
* **Session Metadata Bar:** Directly above the tab strip, capturing project identity:
  * **`Weave name...`**: Minimum 3 words describing spatial exploration intent (with live `min 3 words (x/3)` badge).
  * **`Woven by...`**: Designer or researcher attribution.

---

### 2. Clustered Workspace Panels

The tab bar organizes the application into three functional clusters:

#### Inputs Cluster
* **[[Input]] (`Program` tab):** The primary space programming canvas. Houses the **Interactive Node Tree** and raw **Lexel Code View** (toggled via the floating mode button in the upper right), and the primary **hyWEAVE** execution trigger.
* **[[Boundary]] (`Boundary` tab):** Define physical site perimeters, footprint limits, and interior void islands with real-world map underlays or custom dimensions. The tab dynamically indicates enforcement status via **`Boundary (Bound)`** or **`Boundary (Unbound)`**.

#### Visualizations Cluster
* **[[Layout]] (`Layout` tab):** The live, computed planar spatial canvas (Xyxel 2D floorplans) featuring the top-mounted **Alternate Configurations Slider** to sweep through 24 deterministic topological variations.
* **[[Analysis]] (`Analyze` tab):** Quantitative compactness metrics, room perimeter exposures, and interactive topological adjacency matrices.
* **[[3D]] (`3D` tab):** Interactive WebGPU volumetric spatial massing with camera cover-lock, SVG/PNG snapshots, and synchronized room legends.
* **[[Batch]] (`Batch` tab):** Simultaneously compute and evaluate all 24 deterministic topological sequence variations in a parallel grid gallery.

#### Outputs Cluster
* **[[Teach]] (`Teach` tab):** Record design narratives, assign structured spatial tags, and commit deterministic configurations to the open HYWE Spatial Dataset.
* **[[Report]] (`Report` tab):** Algorithmically generate multi-page architectural spatial dossiers, schedules, and exported PDFs.

---

### Your First Layout

Once you've familiarized yourself with the navigation layout above, try building a simple programmatic layout:

1. **Basic Organizational Input:** In the **Program** tab (Node or Code view), define relational syntax for functional zones. For example:
   ```text
   (1/15/Foyer)
   (2/20/Living)
   (3/18/Dining)
   ```
2. **Hierarchical Expansion:** Introduce nested relationships to group spaces inside a parent boundary:
   ```text
   (3.1/12/Kitchen)
   (3.1.1/6/Utility)
   ```
3. **Boundary Interpretation:** Switch to the **Boundary** tab to configure your site constraints or footprint limits.
4. **Spatial Compilation:** Click the **hyWEAVE** button in either the **Program** or **Boundary** panel. HYWE compiles your relational tree and automatically transitions the active panel to the **Layout** tab to reveal the generated geometry.
5. **Sequence Exploration:** Use the **Alternate Configurations Slider** at the top of the **Layout** panel (or **Analyze** / **3D** tabs) to instantly sweep through the 24 different sequence variations of your exact same program!





---

## Console Application Workflow (NuGet Package)

In addition to using the interactive web platform, you can consume the deterministic spatial computation engine directly in headless or CLI environments via the [`Hywe.Core`](https://www.nuget.org/packages/Hywe.Core) NuGet package.

### Option A: F# Console Application (Native)

#### 1. Create Project and Add Package
```bash
mkdir HyweConsoleApp
cd HyweConsoleApp
dotnet new console -lang "F#"
dotnet add package Hywe.Core
```

#### 2. Implement `Program.fs`
This example demonstrates selecting a sequence orientation, defining a custom base coordinate, validating the base on the Hygrid lattice, and computing adjacent hexel coordinates:

```fsharp
open System
open Hywe.Core

[<EntryPoint>]
let main argv =
    printfn "=== HYWE F# Console Application ==="

    // 1. Choose a sequence orientation and specify a base coordinate (x, y, z)
    let sqn = Hexel.Sqn.VRCWEE
    let rawBase = Hexel.Hxl.AV(10, 20, 0)

    // 2. Validate/snap base coordinate to Hygrid integer lattice rules
    let validBase = Hexel.hxlVld sqn rawBase
    let bx, by, bz = Hexel.hxlCrd validBase
    printfn "Base Hexel: (%d, %d, %d)" bx by bz
    printfn "Sequence:   %s" (Hexel.sqnToString sqn)

    // 3. Compute adjacent hexel coordinates anchored at validBase
    let neighbors = Hexel.adjacent sqn validBase

    printfn "\nGenerated Adjacent Hexels:"
    neighbors
    |> Array.iteri (fun i h ->
        let x, y, z = Hexel.hxlCrd h
        printfn "  [%d] (%2d, %2d, %2d)" i x y z
    )

    0
```

#### 3. Run the Application
```bash
dotnet run
```

---

### Option B: C# Console Application

`Hywe.Core` is fully consumable from C# .NET console applications and services.

#### 1. Create Project and Add Package
```bash
mkdir HyweCSharpApp
cd HyweCSharpApp
dotnet new console
dotnet add package Hywe.Core
```

#### 2. Implement `Program.cs`
```csharp
using System;
using Hywe.Core;

Console.WriteLine("=== HYWE C# Console Application ===");

// 1. Choose a sequence orientation and specify a base coordinate (x, y, z)
var sqn = Hexel.Sqn.VRCWEE;
var rawBase = Hexel.Hxl.NewAV(10, 20, 0);

// 2. Validate/snap base coordinate to Hygrid integer lattice rules
var validBase = Hexel.hxlVld(sqn, rawBase);
var (bx, by, bz) = Hexel.hxlCrd(validBase);
Console.WriteLine($"Base Hexel: ({bx}, {by}, {bz})");
Console.WriteLine($"Sequence:   {Hexel.sqnToString(sqn)}");

// 3. Compute adjacent hexel coordinates anchored at validBase
var neighbors = Hexel.adjacent(sqn, validBase);

Console.WriteLine("\nGenerated Adjacent Hexels:");
for (int i = 0; i < neighbors.Length; i++)
{
    var (x, y, z) = Hexel.hxlCrd(neighbors[i]);
    Console.WriteLine($"  [{i}] ({x,2}, {y,2}, {z,2})");
}
```

#### 3. Run the Application
```bash
dotnet run
```

---

### Interactive F# Scripting (`.fsx`) Alternative

For rapid prototyping without compiling a full project:

```fsharp
#r "nuget: Hywe.Core"
open Hywe.Core

let sqn = Hexel.Sqn.VRCWEE
let baseHxl = Hexel.Hxl.AV(10, 20, 0) |> Hexel.hxlVld sqn
let neighbors = Hexel.adjacent sqn baseHxl

neighbors |> Array.iter (Hexel.hxlCrd >> printfn "Hexel: %A")
```

Execute directly with the F# interactive runner:
```bash
dotnet fsi script.fsx
```