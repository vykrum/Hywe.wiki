# Hywe.Core API Guide

`Hywe.Core` is the zero-dependency spatial topology and integer lattice packing engine for the Hygrid Woven Ensemble (HYWE), available on NuGet for **.NET 10** and **.NET 8**.

[![NuGet Version](https://img.shields.io/nuget/v/Hywe.Core.svg)](https://www.nuget.org/packages/Hywe.Core)

```bash
dotnet add package Hywe.Core
```

> [!TIP]
> **Live API Documentation (`fsdocs`)**  
> For the complete, interactive type-level API reference (including all module members, XML doc summaries, and function signatures generated directly from source code), visit:  
> 🔗 **[hywe.in/api](https://hywe.in/api/)**

---

## Engine Modules Overview

The compilation pipeline transforms abstract relationships into discrete spatial configurations across four core stages:

$$\text{Lexel (AST)} \longrightarrow \text{Hexel (Lattice)} \longrightarrow \text{Coxel (Clustering)} \longrightarrow \text{Goxel (Geometry)}$$

| Module | Architectural Role | Key Concepts |
| :--- | :--- | :--- |
| **`Hexel`** | Base lattice substrate & coordinate arithmetic | 24 sequence operators ($\mathcal{Q}_{24}$), parity validation (`hxlVld`), neighbor offsets |
| **`Coxel`** | Relational clustering & room packing | Multi-seed expansion (`coxel`), hierarchical space nesting, collision resolution |
| **`Goxel`** | Planar geometry & boundary tracing | Discrete-to-continuous vector conversion, polygonization, lattice lines (`hxlLin`) |
| **`Lexel`** | Relational DSL parsing & AST generation | Syntax tokenization (`.hyw`), hierarchical tree structures (`LexelNode`) |

---

## Quickstart

```fsharp
open Hywe.Core

// 1. Choose sequence and define base coordinate
let sqn = Hexel.Sqn.VRCWEE
let baseHxl = Hexel.Hxl.AV(10, 20, 0) |> Hexel.hxlVld sqn

// 2. Synthesize spatial cluster
let program = [| (baseHxl, Coxel.Refid "1.0", Coxel.Count 12, Coxel.Label "Living") |]
let rooms = Coxel.coxel sqn 0 program [||]

printfn "Generated %d room(s) anchored at %A" rooms.Length (Hexel.hxlCrd rooms.[0].Base)
```

---

## Further Reading
- **[[Technical-Architecture-Expanded]]** — Deep dive into the compilation pipeline, discrete modules, and downstream CAD/BIM workflows.
- **[[Hygrid]]** — Theoretical foundations, hybrid orthogonal-hexagonal geometry, and integer lattice parity rules.
- **[Full Code Reference (hywe.in/api)](https://hywe.in/api/)** — Interactive signatures, types, and XML comments.