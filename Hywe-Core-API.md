# Hywe.Core API Guide

`Hywe.Core` is the zero-dependency spatial topology and integer lattice packing engine for the Hygrid Woven Ensemble (HYWE), available on NuGet for **.NET 10** and **.NET 8**.

[![NuGet Version](https://img.shields.io/nuget/v/Hywe.Core.svg)](https://www.nuget.org/packages/Hywe.Core)

```bash
dotnet add package Hywe.Core
```

> [!TIP]
> **Live API Documentation (`fsdocs`)**  
> For the complete, interactive type-level API reference (including all module members, XML doc summaries, `<example>` blocks, and function signatures generated directly from `src/Hywe.Core/*.fs`), visit:  
> 🔗 **[api.hywe.in](https://hywe.in/api/)**

---

## Engine Modules Overview

The compilation pipeline transforms abstract relationships into discrete spatial configurations across seven decoupled modules:

$$\text{Lexel (AST)} \longrightarrow \text{Hexel (Lattice)} \longrightarrow \text{Coxel (Clustering)} \longrightarrow \text{Goxel (Geometry)} \longrightarrow \text{Xyxel / Nexel / Zaxel}$$

| Module | Architectural Role | Key Concepts |
| :--- | :--- | :--- |
| **`Hexel`** | Base lattice substrate & coordinate arithmetic | 24 sequence operators ($\mathcal{Q}_{24}$), parity validation (`hxlVld`), neighbor offsets, $O(1)$ `HashSet` checks |
| **`Coxel`** | Relational clustering & room packing | Multi-seed expansion (`coxel`), hierarchical space nesting, perimeter exposure, adjacency matrices (`cxlAdj`) |
| **`Goxel`** | Planar geometry & boundary tracing | Discrete-to-continuous vector conversion, polygonization, hole-area calculation, lattice lines (`hxlLin`) |
| **`Lexel`** | Relational DSL parsing & AST generation | Syntax tokenization (`.hyw`), hierarchical tree structures (`LexelNode`), attribute blocks |
| **`Xyxel`** | 2D planar floorplan layout engine | Boundary fitting, keep-out void avoidance, proportional area scaling |
| **`Nexel`** | Recursive spatial nesting | Sub-layouts confined within parent room boundaries (`N#` markers) |
| **`Zaxel`** | Multi-level 3D volumetric massing | Floor-to-floor vertical stacking and building state (`generateMultiLevelLayout`) |

---

## Quickstart

### F# Interactive / Scripting (`.fsx`)

Run directly with `dotnet fsi` (or `Alt+Enter` via Ionide in VS Code) without creating a `.fsproj`:

```fsharp
#r "nuget: Hywe.Core"                              // Standalone script from NuGet
// #r "src/Hywe.Core/bin/Debug/net10.0/Hywe.Core.dll" // Local repository build

open Hywe.Core

let hyweCode =
    "L0(Q=VRCWEE/W=30/H=20)(1/20/Living)(1.1/10/Entry)(1.2/12/Kitchen)" +
    "L1(Q=HRCWNN/W=30/H=20)(1/15/MasterBed)(1.1/6/Ensuite)"

let rooms, _, _, _ =
    Zaxel.generateMultiLevelLayout hyweCode "0,0" [||] None None None

rooms
|> Array.iter (fun cxl ->
    let coords = cxl.Hxls |> Array.map Hexel.hxlCrd
    printfn "%s (%s) [%d hexels]: %A"
        (Coxel.prpVlu cxl.Name)
        (Coxel.prpVlu cxl.Rfid)
        coords.Length
        coords)
```

### F# (Project)

```fsharp
open Hywe.Core

// 1. Choose sequence and define base coordinate
let sqn = Hexel.Sqn.VRCWEE
let baseHxl = Hexel.Hxl.AV(10, 20, 0) |> Hexel.hxlVld sqn

// 2. Synthesize spatial cluster
let program = [| (baseHxl, Coxel.Refid "1.0", Coxel.Count 12, Coxel.Label "Living") |]
let rooms = Coxel.coxel sqn 0 program [||]

rooms
|> Array.iter (fun room ->
    printfn "Room %s anchored at %A (%d hexels)"
        (Coxel.prpVlu room.Name)
        (Hexel.hxlCrd room.Base)
        (room.Hxls.Length + 1))
```

### C#

```csharp
using System;
using Hywe.Core;

var sqn = Hexel.Sqn.VRCWEE;
var baseHxl = Hexel.hxlVld(sqn, Hexel.Hxl.NewAV(10, 20, 0));

var program = new[]
{
    Tuple.Create(baseHxl, Coxel.Prp.NewRefid("1.0"), Coxel.Prp.NewCount(12), Coxel.Prp.NewLabel("Living"))
};

var rooms = Coxel.coxel(sqn, 0, program, Array.Empty<Hexel.Hxl>());

Array.ForEach(rooms, room =>
    Console.WriteLine($"Room {Coxel.prpVlu(room.Name)} anchored at {Hexel.hxlCrd(room.Base)} ({room.Hxls.Length + 1} hexels)"));
```

---

## Repository & Solution Structure

`Hywe.Core` is intentionally kept **pure and zero-dependency**—all tests, benchmarks, and web UI layers live in separate projects so NuGet consumers and Blazor WebAssembly trimming/AOT stay clean:

| Path | Role | Notes |
| :--- | :--- | :--- |
| `src/Hywe.Core` | Core deterministic engine (`net10.0;net8.0`) | Published to NuGet; XML comments drive `hywe.in/api/`. |
| `src/Hywe.Web`, `Hywe.Tree`, `Hywe.Site` | Blazor WebAssembly + WebGPU frontend | Hosts the browser app and WASM benchmark runner (`App/Benchmarks.fs`). |
| `tests/Hywe.Core.Tests` | `xUnit` + `FsCheck` test suite | Verifies lattice/clustering/geometry invariants and XML `<example>` symbol resolution (`dotnet test`). |
| `benchmarks/Hywe.Core.Benchmarks` | Native `BenchmarkDotNet` CLI harness | Shares canonical workloads (`BenchmarkCases.fs`) with `Hywe.Web` for CPU & allocation profiling (`dotnet run -c Release --project benchmarks/Hywe.Core.Benchmarks`). |

---

## Further Reading
- **[[Technical-Architecture-Expanded]]** — Deep dive into the compilation pipeline, discrete modules, and downstream CAD/BIM workflows.
- **[[Hygrid]]** — Theoretical foundations, hybrid orthogonal-hexagonal geometry, and integer lattice parity rules.
- **[[Benchmarks]]** — In-browser WebAssembly and native `.NET` `BenchmarkDotNet` workflows.
- **[Full Code Reference (api.hywe.in)](https://hywe.in/api/)** — Interactive signatures, types, and XML comments.
