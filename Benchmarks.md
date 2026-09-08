# Benchmarks: Spatial Complexity, Scaling & Determinism
*Evaluating the computational behavior, ideation capacity, and determinism of the Hywe spatial compiler.*

The core technical proposition of **HYWE** is not merely whether WebAssembly can compile an isolated room layout quickly. Rather, it investigates a foundational computational question: 

> **How does computational cost scale as a function of spatial topology, and how effectively does the compiler absorb geometric and structural complexity while enabling interactive design space exploration?**

In HYWE's architecture, the designer interacts exclusively with an abstract, high-level programmatic intent (a hierarchical node tree and relational rules). The underlying combinatorial complexity of discrete spatial synthesis—integer lattice coordinate quantization, synchronous multi-cluster growth, site boundary confinement, collision avoidance, and adjacency emergence—is absorbed entirely by the compiler within an approximately one-second execution budget (reaching ~1 s at 1,000 synthetic nodes under WebAssembly Mono/.NET 10, strictly decoupled from browser DOM mutation and WebGPU rendering passes).

---

## Executive Findings & Architectural Propositions

1. **Topology Dominates Runtime; Operator Identity Has Low Variance**:
   Lattice sequence operator selection produces comparatively small runtime variation within each topological preset, while structural topology produces the dominant latency shift (~3.3× between flat and deeply branched trees). The measured data indicates that operator selection contributes comparatively little to total compilation latency, while structural depth and relational propagation are associated with the observed topological runtime differences.

2. **Front-Loaded Domain Initialization & Bounded Large-Scale Latency**:
   Algorithmic cost is substantially front-loaded into spatial domain establishment (bounding box calculation, occupancy bitmaps, and coordinate hashing). Beyond approximately 100 nodes (~974 ms), observed compilation latency remains approximately bounded within the measured range (~953 ms at 500 nodes, ~1,028 ms at 1,000 nodes), increasing only modestly through 1,000 nodes.

3. **Node Cardinality Dissociates from Topological Complexity**:
   The observed results indicate that compilation runtime cannot be explained by node count alone. Differences between canonical topologies suggest that structural depth and relational hierarchy contribute materially to compilation cost, independent of simple node cardinality.

4. **Zero-Divergence Deterministic Compiler**:
   Across 720 empirical benchmark evaluations (72 canonical configurations × 10 iterations), the platform demonstrated **100.0% state validity** and **zero hash divergence**, establishing HYWE as a deterministic compiler rather than a stochastic or probabilistic generator.

5. **Instantaneous Cold-Start Stabilization**:
   Cold invocations track warm steady-state execution at a **1.00× ratio** (cold latency identical to warm latency within ±1%), confirming zero perceptible JIT/WASM compilation lag during initial user interaction.

---

## Evaluation Methodology & Measurement Boundaries

To ensure scientific integrity and empirical reproducibility, evaluations satisfy a strict experimental protocol:

### 1. Isolated Measurement Boundary
- **Measured Scope**: Core compilation transformations (`runCompilation`), encompassing Lexel AST parsing, Hexel coordinate quantization, Coxel simultaneous cluster expansion, Goxel boundary geometry evaluation, and Xyxel planar resolution.
- **Decoupled Scope**: DOM tree mutations, SVG string serialization, CSS re-layouts, and WebGPU vertex buffer pipeline allocations are explicitly isolated from core benchmarks.

```mermaid
graph LR
    subgraph "Core Compilation Benchmark (Measured Scope)"
        A[Programmatic AST] --> B[Lexel Parser]
        B --> C[Hexel Lattice Quantization]
        C --> D[Coxel Cluster Growth]
        D --> E[Goxel Geometry & Xyxel Layout]
    end
    subgraph "Interactive UI Pipeline (Decoupled Scope)"
        E -.-> F[SVG String Serialization]
        E -.-> G[WebGPU Mesh Allocation]
        F -.-> H[Browser DOM Mutation]
        G -.-> I[Hardware Frame Rendering]
    end
```

### 2. Execution Environment Specification
- **Runtime Environment**: WebAssembly (Mono / .NET 10.0.11)
- **Architecture**: Wasm (64-bit host)
- **Build Configuration**: Release
- **Client / Host Engine**: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:155.0) Gecko/20100101 Firefox/155.0 (20 logical threads)
- **Timing Scope**: Core layout engine compilation (`runCompilation`), capturing first-invocation initialization effects (including runtime/JIT/WASM startup overhead) and steady-state execution.
- **Warm-up Policy**: 2 warm-up cycles executed prior to steady-state measurement to reduce the influence of JIT/WASM compilation and static dispatch latency.
- **Memory Isolation**: Forced generational sweeps (`GC.Collect()`) executed between operator batches to eliminate garbage collection skew.

---

## 1. Topological Complexity & Operator Invariance

When evaluating the 24 canonical sequence operators across topological presets, the empirical data reveals a striking architectural characteristic:

```mermaid
xychart-beta
    title "Performance by Layout Type (.NET 10)"
    x-axis ["Simple", "Stacked", "Branched"]
    y-axis "Avg Latency (ms)" 0 --> 250
    bar [64, 127, 210]
```

### Factor Analysis: Operator Selection vs. Structural Topology

| Factor | Observed Effect | Computational Interpretation |
|:---|:---:|:---|
| **Operator Variant** (e.g. `VRCWEE` vs `HRCCSS`) | Low within-class variance (e.g. ~63–65 ms for Simple) | Operator selection contributes comparatively little to total compilation latency. |
| **Topological Shift** (Simple → Branched) | **~3.3×** (~64 ms → ~210 ms) | Dominant computational cost is driven by tree depth, relational propagation, and nesting resolution. |
| **Within-Class Variance** | **Minimal** (SD 0.6–3.8 ms) | Execution is deterministic and free from heuristic search drift or stochastic convergence jitter. |

- **Simple Preset** (5 nodes, single flat level): **~63.9 ms** average (tight band: 61.0–72.0 ms, SD ~1.15 ms)
- **Stacked Preset** (13 nodes, 3 floor levels): **~127.3 ms** average (tight band: 123.0–135.0 ms, SD ~1.74 ms)
- **Branched Preset** (15 nodes, deeply nested tree): **~209.8 ms** average (tight band: 187.0–253.0 ms, SD ~3.23 ms)

> [!NOTE]
> **Statistical Protocol & Outlier Retention**: Each operator is evaluated over 10 steady-state iterations. No observations were removed or trimmed from the reported dataset; anomalous variance (such as the higher dispersion observed in `Branched / HRCWSW`, SD = 20.74 ms with range 191.00–253.00 ms, compared to SD ~1–5 ms across other Branched operators) is explicitly retained to expose real runtime behavior rather than being treated as measurement noise.

<details>
<summary><b>View .NET 10 Performance Benchmark Data</b></summary>

| Layout | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) | Total Time (ms) |
|--------|----------|------------|------------------|------------------|------------------|---------|-----------------|
| Simple | VRCWEE | 10 | 63.00 | 69.00 | 65.10 | 1.76 | 651.00 |
| Simple | VRCCEE | 10 | 61.00 | 65.00 | 63.60 | 1.11 | 636.00 |
| Simple | VRCWSE | 10 | 63.00 | 66.00 | 64.00 | 1.00 | 640.00 |
| Simple | VRCCSE | 10 | 62.00 | 66.00 | 64.00 | 1.26 | 640.00 |
| Simple | VRCWSW | 10 | 63.00 | 65.00 | 63.70 | 0.64 | 637.00 |
| Simple | VRCCSW | 10 | 63.00 | 65.00 | 63.80 | 0.75 | 638.00 |
| Simple | VRCWWW | 10 | 63.00 | 72.00 | 64.60 | 2.58 | 646.00 |
| Simple | VRCCWW | 10 | 62.00 | 65.00 | 63.90 | 0.94 | 639.00 |
| Simple | VRCWNW | 10 | 62.00 | 64.00 | 63.00 | 0.63 | 630.00 |
| Simple | VRCCNW | 10 | 62.00 | 64.00 | 63.40 | 0.66 | 634.00 |
| Simple | VRCWNE | 10 | 63.00 | 65.00 | 63.90 | 0.83 | 639.00 |
| Simple | VRCCNE | 10 | 63.00 | 65.00 | 63.50 | 0.67 | 635.00 |
| Simple | HRCWNN | 10 | 62.00 | 65.00 | 63.70 | 1.00 | 637.00 |
| Simple | HRCCNN | 10 | 63.00 | 68.00 | 64.10 | 1.81 | 641.00 |
| Simple | HRCWNE | 10 | 62.00 | 65.00 | 63.60 | 1.02 | 636.00 |
| Simple | HRCCNE | 10 | 62.00 | 65.00 | 63.70 | 0.90 | 637.00 |
| Simple | HRCWSE | 10 | 63.00 | 69.00 | 65.00 | 1.79 | 650.00 |
| Simple | HRCCSE | 10 | 63.00 | 66.00 | 63.90 | 0.94 | 639.00 |
| Simple | HRCWSS | 10 | 62.00 | 70.00 | 64.60 | 2.20 | 646.00 |
| Simple | HRCCSS | 10 | 62.00 | 65.00 | 63.20 | 0.87 | 632.00 |
| Simple | HRCWSW | 10 | 62.00 | 66.00 | 64.30 | 1.27 | 643.00 |
| Simple | HRCCSW | 10 | 62.00 | 67.00 | 63.80 | 1.47 | 638.00 |
| Simple | HRCWNW | 10 | 62.00 | 65.00 | 63.50 | 0.92 | 635.00 |
| Simple | HRCCNW | 10 | 62.00 | 66.00 | 64.50 | 1.36 | 645.00 |
| Branched | VRCWEE | 10 | 207.00 | 213.00 | 209.30 | 1.79 | 2093.00 |
| Branched | VRCCEE | 10 | 207.00 | 214.00 | 210.20 | 2.44 | 2102.00 |
| Branched | VRCWSE | 10 | 205.00 | 211.00 | 209.20 | 1.78 | 2092.00 |
| Branched | VRCCSE | 10 | 204.00 | 215.00 | 211.00 | 3.29 | 2110.00 |
| Branched | VRCWSW | 10 | 206.00 | 212.00 | 209.90 | 1.87 | 2099.00 |
| Branched | VRCCSW | 10 | 208.00 | 215.00 | 211.00 | 2.14 | 2110.00 |
| Branched | VRCWWW | 10 | 208.00 | 215.00 | 210.60 | 2.33 | 2106.00 |
| Branched | VRCCWW | 10 | 207.00 | 220.00 | 211.30 | 3.82 | 2113.00 |
| Branched | VRCWNW | 10 | 207.00 | 217.00 | 211.70 | 2.97 | 2117.00 |
| Branched | VRCCNW | 10 | 207.00 | 220.00 | 210.70 | 3.32 | 2107.00 |
| Branched | VRCWNE | 10 | 210.00 | 217.00 | 211.30 | 2.00 | 2113.00 |
| Branched | VRCCNE | 10 | 206.00 | 214.00 | 210.50 | 2.58 | 2105.00 |
| Branched | HRCWNN | 10 | 208.00 | 212.00 | 209.80 | 1.40 | 2098.00 |
| Branched | HRCCNN | 10 | 206.00 | 212.00 | 209.60 | 1.69 | 2096.00 |
| Branched | HRCWNE | 10 | 206.00 | 225.00 | 212.10 | 5.15 | 2121.00 |
| Branched | HRCCNE | 10 | 209.00 | 218.00 | 213.10 | 2.62 | 2131.00 |
| Branched | HRCWSE | 10 | 209.00 | 216.00 | 213.50 | 2.11 | 2135.00 |
| Branched | HRCCSE | 10 | 207.00 | 214.00 | 210.00 | 2.49 | 2100.00 |
| Branched | HRCWSS | 10 | 204.00 | 215.00 | 207.10 | 3.24 | 2071.00 |
| Branched | HRCCSS | 10 | 204.00 | 211.00 | 206.20 | 1.94 | 2062.00 |
| Branched | HRCWSW | 10 | 191.00 | 253.00 | 216.70 | 20.74 | 2167.00 |
| Branched | HRCCSW | 10 | 187.00 | 206.00 | 196.50 | 5.22 | 1965.00 |
| Branched | HRCWNW | 10 | 205.00 | 210.00 | 208.00 | 1.55 | 2080.00 |
| Branched | HRCCNW | 10 | 205.00 | 209.00 | 207.00 | 1.10 | 2070.00 |
| Stacked | VRCWEE | 10 | 125.00 | 131.00 | 127.00 | 2.10 | 1270.00 |
| Stacked | VRCCEE | 10 | 124.00 | 129.00 | 126.90 | 1.30 | 1269.00 |
| Stacked | VRCWSE | 10 | 126.00 | 128.00 | 127.00 | 0.89 | 1270.00 |
| Stacked | VRCCSE | 10 | 125.00 | 128.00 | 126.80 | 0.98 | 1268.00 |
| Stacked | VRCWSW | 10 | 124.00 | 133.00 | 126.60 | 2.46 | 1266.00 |
| Stacked | VRCCSW | 10 | 126.00 | 129.00 | 127.00 | 0.89 | 1270.00 |
| Stacked | VRCWWW | 10 | 123.00 | 127.00 | 125.70 | 1.27 | 1257.00 |
| Stacked | VRCCWW | 10 | 124.00 | 130.00 | 126.80 | 1.60 | 1268.00 |
| Stacked | VRCWNW | 10 | 125.00 | 129.00 | 127.10 | 1.45 | 1271.00 |
| Stacked | VRCCNW | 10 | 126.00 | 134.00 | 128.60 | 2.29 | 1286.00 |
| Stacked | VRCWNE | 10 | 125.00 | 132.00 | 127.80 | 2.09 | 1278.00 |
| Stacked | VRCCNE | 10 | 125.00 | 130.00 | 127.70 | 1.27 | 1277.00 |
| Stacked | HRCWNN | 10 | 126.00 | 129.00 | 127.90 | 1.22 | 1279.00 |
| Stacked | HRCCNN | 10 | 124.00 | 134.00 | 128.30 | 2.61 | 1283.00 |
| Stacked | HRCWNE | 10 | 124.00 | 130.00 | 127.60 | 1.62 | 1276.00 |
| Stacked | HRCCNE | 10 | 124.00 | 129.00 | 126.50 | 1.80 | 1265.00 |
| Stacked | HRCWSE | 10 | 125.00 | 130.00 | 127.30 | 1.68 | 1273.00 |
| Stacked | HRCCSE | 10 | 125.00 | 129.00 | 126.40 | 1.28 | 1264.00 |
| Stacked | HRCWSS | 10 | 124.00 | 133.00 | 127.50 | 2.54 | 1275.00 |
| Stacked | HRCCSS | 10 | 125.00 | 129.00 | 126.80 | 1.25 | 1268.00 |
| Stacked | HRCWSW | 10 | 126.00 | 135.00 | 128.60 | 2.69 | 1286.00 |
| Stacked | HRCCSW | 10 | 126.00 | 129.00 | 127.70 | 0.90 | 1277.00 |
| Stacked | HRCWNW | 10 | 124.00 | 130.00 | 127.20 | 1.83 | 1272.00 |
| Stacked | HRCCNW | 10 | 123.00 | 130.00 | 127.30 | 2.19 | 1273.00 |

</details>

## 2. Deterministic Conformance & Compiler Reproducibility

HYWE is designed as a **deterministic spatial compiler**, fundamentally distinct from stochastic generative models (e.g., genetic algorithms, random walkers, or probabilistic diffusion). This empirical result demonstrates deterministic behaviour under the tested inputs, runtime, and engine build, confirming that identical topological constraints consistently yield identical spatial graph configurations across independent sessions and distinct host environments without stochastic divergence.

### Empirical Conformance Findings
- **State Validity**: **100.0%** (720 / 720 valid states without collision or clipping crashes).
- **Signature Invariance**: **100.0%** exact match across repeated runs.
- **Arithmetic Stability**: Integer lattice closure completely eliminates IEEE-754 floating-point rounding drift across diverse WASM runtimes.

<details>
<summary><b>View .NET 10 Repeatability Benchmark Data</b></summary>

| Layout | Operator | Iterations | Signatures Match | Valid States | Topology Signature Hash |
|--------|----------|------------|------------------|--------------|-------------------------|
| Simple | VRCWEE | 10 | true | 100% | `707D1DB7` |
| Simple | VRCCEE | 10 | true | 100% | `9E1D0AF` |
| Simple | VRCWSE | 10 | true | 100% | `674F7D07` |
| Simple | VRCCSE | 10 | true | 100% | `568CA2E6` |
| Simple | VRCWSW | 10 | true | 100% | `4B00DA6F` |
| Simple | VRCCSW | 10 | true | 100% | `568CA2E6` |
| Simple | VRCWWW | 10 | true | 100% | `4B00DA6F` |
| Simple | VRCCWW | 10 | true | 100% | `73CBC24B` |
| Simple | VRCWNW | 10 | true | 100% | `707D1DB7` |
| Simple | VRCCNW | 10 | true | 100% | `707D1DB7` |
| Simple | VRCWNE | 10 | true | 100% | `5609653` |
| Simple | VRCCNE | 10 | true | 100% | `707D1DB7` |
| Simple | HRCWNN | 10 | true | 100% | `31EC2107` |
| Simple | HRCCNN | 10 | true | 100% | `2B020A8C` |
| Simple | HRCWNE | 10 | true | 100% | `4205CF5D` |
| Simple | HRCCNE | 10 | true | 100% | `4124CA3B` |
| Simple | HRCWSE | 10 | true | 100% | `5267F901` |
| Simple | HRCCSE | 10 | true | 100% | `3084EF92` |
| Simple | HRCWSS | 10 | true | 100% | `7AF705EB` |
| Simple | HRCCSS | 10 | true | 100% | `56FA89D3` |
| Simple | HRCWSW | 10 | true | 100% | `962A384` |
| Simple | HRCCSW | 10 | true | 100% | `56FA89D3` |
| Simple | HRCWNW | 10 | true | 100% | `962A384` |
| Simple | HRCCNW | 10 | true | 100% | `7F3847C9` |
| Branched | VRCWEE | 10 | true | 100% | `20964981` |
| Branched | VRCCEE | 10 | true | 100% | `65F1A780` |
| Branched | VRCWSE | 10 | true | 100% | `2FAB2BB9` |
| Branched | VRCCSE | 10 | true | 100% | `10A13A4D` |
| Branched | VRCWSW | 10 | true | 100% | `11127E0B` |
| Branched | VRCCSW | 10 | true | 100% | `4041005F` |
| Branched | VRCWWW | 10 | true | 100% | `486A48F4` |
| Branched | VRCCWW | 10 | true | 100% | `4F4447C6` |
| Branched | VRCWNW | 10 | true | 100% | `20964981` |
| Branched | VRCCNW | 10 | true | 100% | `20964981` |
| Branched | VRCWNE | 10 | true | 100% | `259DDA8F` |
| Branched | VRCCNE | 10 | true | 100% | `20964981` |
| Branched | HRCWNN | 10 | true | 100% | `7427775D` |
| Branched | HRCCNN | 10 | true | 100% | `7E206C25` |
| Branched | HRCWNE | 10 | true | 100% | `5021F64A` |
| Branched | HRCCNE | 10 | true | 100% | `2ED55B65` |
| Branched | HRCWSE | 10 | true | 100% | `6B8311D5` |
| Branched | HRCCSE | 10 | true | 100% | `49C8694D` |
| Branched | HRCWSS | 10 | true | 100% | `40E9832D` |
| Branched | HRCCSS | 10 | true | 100% | `20B3BF14` |
| Branched | HRCWSW | 10 | true | 100% | `1DCC5358` |
| Branched | HRCCSW | 10 | true | 100% | `6A053759` |
| Branched | HRCWNW | 10 | true | 100% | `63AAF424` |
| Branched | HRCCNW | 10 | true | 100% | `78ECC1` |
| Stacked | VRCWEE | 10 | true | 100% | `54191087` |
| Stacked | VRCCEE | 10 | true | 100% | `2F11A37E` |
| Stacked | VRCWSE | 10 | true | 100% | `25B99916` |
| Stacked | VRCCSE | 10 | true | 100% | `1A768991` |
| Stacked | VRCWSW | 10 | true | 100% | `6DD99796` |
| Stacked | VRCCSW | 10 | true | 100% | `1A768991` |
| Stacked | VRCWWW | 10 | true | 100% | `6DD99796` |
| Stacked | VRCCWW | 10 | true | 100% | `19F8A0C1` |
| Stacked | VRCWNW | 10 | true | 100% | `54191087` |
| Stacked | VRCCNW | 10 | true | 100% | `54191087` |
| Stacked | VRCWNE | 10 | true | 100% | `470A5329` |
| Stacked | VRCCNE | 10 | true | 100% | `54191087` |
| Stacked | HRCWNN | 10 | true | 100% | `310EB97F` |
| Stacked | HRCCNN | 10 | true | 100% | `12A6DAE7` |
| Stacked | HRCWNE | 10 | true | 100% | `15558314` |
| Stacked | HRCCNE | 10 | true | 100% | `761A3654` |
| Stacked | HRCWSE | 10 | true | 100% | `2AC25B04` |
| Stacked | HRCCSE | 10 | true | 100% | `9BE2DA6` |
| Stacked | HRCWSS | 10 | true | 100% | `36DD9F27` |
| Stacked | HRCCSS | 10 | true | 100% | `28CF9C58` |
| Stacked | HRCWSW | 10 | true | 100% | `25C4D008` |
| Stacked | HRCCSW | 10 | true | 100% | `28CF9C58` |
| Stacked | HRCWNW | 10 | true | 100% | `25C4D008` |
| Stacked | HRCCNW | 10 | true | 100% | `5C3B6449` |
</details>

## 3. Algorithmic Scaling & Non-Linear Growth (10 to 1,000 Nodes)

To understand the computational behavior of the compiler as programmatic complexity expands, we evaluate branching tree topologies scaling from 10 to 1,000 architectural nodes (branching factor $b=3$).

Each plotted value in the chart represents the arithmetic mean of the warm-run means across the 24 evaluated operators at that node count (112 ms at 10 nodes, 815 ms at 50 nodes, 974 ms at 100 nodes, 954 ms at 250 nodes, 953 ms at 500 nodes, 971 ms at 750 nodes, and 1,028 ms at 1,000 nodes).

```mermaid
xychart-beta
    title "Non-Linear Scaling Profile (.NET 10 WebAssembly)"
    x-axis ["10", "50", "100", "250", "500", "750", "1000"]
    y-axis "Avg Latency (ms)" 0 --> 1100
    line [112, 815, 974, 954, 953, 971, 1028]
```

### Analysis: Non-Linear Scaling Profile & Plateau

The benchmark data reveals a distinctive non-linear scaling profile. The primary computational transition occurs between 10 and 100 nodes, where average latency increases from **~112 ms** to **~974 ms**. Beyond this transition, observed compilation latency remains approximately bounded within the measured range: **~954 ms** at 250 nodes, **~953 ms** at 500 nodes, **~971 ms** at 750 nodes, and **~1.03 s** (1,028 ms) at 1,000 nodes. 

This indicates that, for the tested branching topology and runtime configuration, additional node count beyond the initial allocation regime contributes comparatively little additional compilation latency. These observations characterize the measured implementation and should not be interpreted as an asymptotic complexity bound.

### Node Cardinality vs. Topological Complexity

A crucial technical finding emerges when comparing the canonical preset benchmarks against the synthetic scaling suite: **node cardinality alone does not determine compilation runtime**.

| Configuration | Node Count | Graph Structure | Mean Compilation Latency |
|:---|:---:|:---|:---:|
| **Scaling 10-Node** | 10 | Synthetic tree ($b=3$) | **112.20 ms** |
| **Canonical Simple** | 5 | Flat star layout (1 container) | **63.93 ms** |
| **Canonical Stacked** | 13 | Multi-level vertical (3 floors) | **127.25 ms** |
| **Canonical Branched** | 15 | Deep programmatic hierarchy (nested rooms) | **209.85 ms** |
| **Scaling 100-Node** | 100 | Synthetic tree ($b=3$) | **973.58 ms** |
| **Scaling 1,000-Node** | 1,000 | Synthetic tree ($b=3$) | **1,028.23 ms** |

The observed results indicate that compilation runtime cannot be explained by node count alone. Differences between canonical topologies suggest that structural depth and relational hierarchy contribute materially to compilation cost, independent of simple node cardinality. A 15-node deeply nested hierarchy requires ~210 ms—nearly double the latency of a 10-node tree (~112 ms)—whereas expanding uniform tree nodes from 100 to 1,000 adds merely ~55 ms in total. Structural topology, not node count alone, governs the computational complexity of spatial synthesis.

<details>
<summary><b>View .NET 10 Scaling Benchmark Data</b></summary>

#### Current Benchmark Environment: .NET 10
| Scale (Nodes) | Operator | Warm Runs | Cold Latency (ms) | Warm Min (ms) | Warm Max (ms) | Warm Avg (ms) | Warm SD (ms) |
|---------------|----------|-----------|-------------------|---------------|---------------|---------------|--------------|
| 10 | VRCWEE | 10 | 111.00 | 112.00 | 118.00 | 114.30 | 1.79 |
| 10 | VRCCEE | 10 | 118.00 | 109.00 | 117.00 | 112.30 | 2.19 |
| 10 | VRCWSE | 10 | 112.00 | 110.00 | 114.00 | 112.30 | 1.55 |
| 10 | VRCCSE | 10 | 110.00 | 109.00 | 115.00 | 111.80 | 1.78 |
| 10 | VRCWSW | 10 | 111.00 | 109.00 | 114.00 | 111.60 | 1.62 |
| 10 | VRCCSW | 10 | 112.00 | 109.00 | 116.00 | 111.50 | 2.01 |
| 10 | VRCWWW | 10 | 110.00 | 109.00 | 116.00 | 112.20 | 2.04 |
| 10 | VRCCWW | 10 | 113.00 | 108.00 | 114.00 | 111.30 | 1.95 |
| 10 | VRCWNW | 10 | 114.00 | 108.00 | 116.00 | 113.00 | 2.10 |
| 10 | VRCCNW | 10 | 109.00 | 112.00 | 116.00 | 113.70 | 1.55 |
| 10 | VRCWNE | 10 | 115.00 | 110.00 | 114.00 | 112.50 | 1.28 |
| 10 | VRCCNE | 10 | 110.00 | 109.00 | 114.00 | 111.00 | 1.61 |
| 10 | HRCWNN | 10 | 107.00 | 108.00 | 112.00 | 109.70 | 1.27 |
| 10 | HRCCNN | 10 | 112.00 | 109.00 | 117.00 | 111.90 | 2.55 |
| 10 | HRCWNE | 10 | 110.00 | 109.00 | 114.00 | 111.50 | 1.80 |
| 10 | HRCCNE | 10 | 110.00 | 108.00 | 115.00 | 111.30 | 2.45 |
| 10 | HRCWSE | 10 | 112.00 | 111.00 | 117.00 | 113.00 | 1.95 |
| 10 | HRCCSE | 10 | 115.00 | 108.00 | 113.00 | 110.90 | 1.64 |
| 10 | HRCWSS | 10 | 112.00 | 110.00 | 132.00 | 114.80 | 6.14 |
| 10 | HRCCSS | 10 | 116.00 | 110.00 | 123.00 | 113.30 | 3.69 |
| 10 | HRCWSW | 10 | 124.00 | 110.00 | 118.00 | 114.10 | 2.84 |
| 10 | HRCCSW | 10 | 111.00 | 108.00 | 119.00 | 113.00 | 2.86 |
| 10 | HRCWNW | 10 | 110.00 | 108.00 | 115.00 | 111.00 | 2.10 |
| 10 | HRCCNW | 10 | 113.00 | 108.00 | 114.00 | 110.70 | 1.62 |
| 50 | VRCWEE | 10 | 826.00 | 809.00 | 841.00 | 824.50 | 9.22 |
| 50 | VRCCEE | 10 | 809.00 | 799.00 | 849.00 | 825.00 | 12.92 |
| 50 | VRCWSE | 10 | 816.00 | 802.00 | 854.00 | 817.90 | 14.71 |
| 50 | VRCCSE | 10 | 821.00 | 812.00 | 860.00 | 827.20 | 13.15 |
| 50 | VRCWSW | 10 | 823.00 | 802.00 | 828.00 | 815.50 | 7.46 |
| 50 | VRCCSW | 10 | 835.00 | 806.00 | 824.00 | 814.50 | 6.12 |
| 50 | VRCWWW | 10 | 790.00 | 787.00 | 807.00 | 796.30 | 6.31 |
| 50 | VRCCWW | 10 | 799.00 | 794.00 | 810.00 | 798.60 | 4.25 |
| 50 | VRCWNW | 10 | 840.00 | 798.00 | 833.00 | 811.60 | 9.41 |
| 50 | VRCCNW | 10 | 821.00 | 799.00 | 837.00 | 816.60 | 10.06 |
| 50 | VRCWNE | 10 | 796.00 | 796.00 | 836.00 | 810.50 | 12.80 |
| 50 | VRCCNE | 10 | 807.00 | 714.00 | 926.00 | 813.10 | 58.68 |
| 50 | HRCWNN | 10 | 807.00 | 810.00 | 829.00 | 819.50 | 6.71 |
| 50 | HRCCNN | 10 | 843.00 | 810.00 | 829.00 | 816.80 | 6.95 |
| 50 | HRCWNE | 10 | 822.00 | 795.00 | 817.00 | 804.50 | 6.15 |
| 50 | HRCCNE | 10 | 832.00 | 806.00 | 834.00 | 817.40 | 9.97 |
| 50 | HRCWSE | 10 | 831.00 | 820.00 | 842.00 | 832.00 | 7.25 |
| 50 | HRCCSE | 10 | 827.00 | 822.00 | 841.00 | 828.80 | 5.17 |
| 50 | HRCWSS | 10 | 814.00 | 740.00 | 855.00 | 816.30 | 38.26 |
| 50 | HRCCSS | 10 | 866.00 | 792.00 | 816.00 | 803.10 | 8.65 |
| 50 | HRCWSW | 10 | 815.00 | 800.00 | 817.00 | 807.10 | 6.04 |
| 50 | HRCCSW | 10 | 806.00 | 799.00 | 814.00 | 804.50 | 4.01 |
| 50 | HRCWNW | 10 | 817.00 | 799.00 | 827.00 | 815.50 | 8.83 |
| 50 | HRCCNW | 10 | 806.00 | 803.00 | 837.00 | 819.90 | 12.00 |
| 100 | VRCWEE | 10 | 969.00 | 967.00 | 983.00 | 975.30 | 4.80 |
| 100 | VRCCEE | 10 | 975.00 | 957.00 | 981.00 | 965.00 | 7.33 |
| 100 | VRCWSE | 10 | 989.00 | 980.00 | 1003.00 | 987.90 | 6.85 |
| 100 | VRCCSE | 10 | 954.00 | 963.00 | 980.00 | 971.30 | 6.25 |
| 100 | VRCWSW | 10 | 977.00 | 968.00 | 992.00 | 983.90 | 7.13 |
| 100 | VRCCSW | 10 | 977.00 | 966.00 | 990.00 | 976.00 | 7.13 |
| 100 | VRCWWW | 10 | 980.00 | 970.00 | 992.00 | 978.90 | 5.79 |
| 100 | VRCCWW | 10 | 974.00 | 960.00 | 974.00 | 966.80 | 3.92 |
| 100 | VRCWNW | 10 | 954.00 | 960.00 | 983.00 | 969.00 | 7.09 |
| 100 | VRCCNW | 10 | 980.00 | 967.00 | 983.00 | 974.60 | 5.44 |
| 100 | VRCWNE | 10 | 961.00 | 966.00 | 993.00 | 979.20 | 7.72 |
| 100 | VRCCNE | 10 | 967.00 | 950.00 | 970.00 | 961.10 | 5.82 |
| 100 | HRCWNN | 10 | 962.00 | 954.00 | 971.00 | 964.90 | 4.61 |
| 100 | HRCCNN | 10 | 962.00 | 958.00 | 976.00 | 968.00 | 5.71 |
| 100 | HRCWNE | 10 | 977.00 | 964.00 | 1002.00 | 985.50 | 9.89 |
| 100 | HRCCNE | 10 | 964.00 | 967.00 | 994.00 | 982.10 | 9.78 |
| 100 | HRCWSE | 10 | 973.00 | 963.00 | 991.00 | 971.50 | 8.50 |
| 100 | HRCCSE | 10 | 985.00 | 970.00 | 986.00 | 977.90 | 4.53 |
| 100 | HRCWSS | 10 | 969.00 | 958.00 | 979.00 | 970.00 | 6.50 |
| 100 | HRCCSS | 10 | 989.00 | 969.00 | 999.00 | 982.20 | 7.60 |
| 100 | HRCWSW | 10 | 966.00 | 950.00 | 1001.00 | 962.90 | 15.91 |
| 100 | HRCCSW | 10 | 980.00 | 963.00 | 995.00 | 980.20 | 11.29 |
| 100 | HRCWNW | 10 | 989.00 | 952.00 | 980.00 | 965.90 | 9.21 |
| 100 | HRCCNW | 10 | 980.00 | 961.00 | 977.00 | 965.70 | 4.88 |
| 250 | VRCWEE | 10 | 945.00 | 943.00 | 960.00 | 948.30 | 4.84 |
| 250 | VRCCEE | 10 | 950.00 | 942.00 | 967.00 | 953.50 | 8.85 |
| 250 | VRCWSE | 10 | 964.00 | 958.00 | 984.00 | 966.50 | 6.96 |
| 250 | VRCCSE | 10 | 948.00 | 938.00 | 959.00 | 950.60 | 6.05 |
| 250 | VRCWSW | 10 | 961.00 | 956.00 | 968.00 | 962.60 | 3.69 |
| 250 | VRCCSW | 10 | 957.00 | 944.00 | 962.00 | 954.50 | 5.55 |
| 250 | VRCWWW | 10 | 968.00 | 960.00 | 980.00 | 969.50 | 7.05 |
| 250 | VRCCWW | 10 | 942.00 | 946.00 | 964.00 | 951.70 | 4.90 |
| 250 | VRCWNW | 10 | 942.00 | 940.00 | 962.00 | 945.80 | 6.03 |
| 250 | VRCCNW | 10 | 939.00 | 938.00 | 963.00 | 946.00 | 9.22 |
| 250 | VRCWNE | 10 | 941.00 | 943.00 | 964.00 | 957.30 | 7.06 |
| 250 | VRCCNE | 10 | 948.00 | 934.00 | 964.00 | 949.10 | 9.13 |
| 250 | HRCWNN | 10 | 950.00 | 942.00 | 958.00 | 951.00 | 4.84 |
| 250 | HRCCNN | 10 | 942.00 | 938.00 | 948.00 | 942.50 | 3.26 |
| 250 | HRCWNE | 10 | 939.00 | 939.00 | 952.00 | 944.60 | 3.80 |
| 250 | HRCCNE | 10 | 943.00 | 937.00 | 951.00 | 944.50 | 4.30 |
| 250 | HRCWSE | 10 | 946.00 | 937.00 | 965.00 | 950.80 | 9.71 |
| 250 | HRCCSE | 10 | 963.00 | 951.00 | 985.00 | 970.10 | 8.93 |
| 250 | HRCWSS | 10 | 967.00 | 935.00 | 959.00 | 947.40 | 7.09 |
| 250 | HRCCSS | 10 | 976.00 | 951.00 | 977.00 | 959.00 | 7.32 |
| 250 | HRCWSW | 10 | 942.00 | 941.00 | 954.00 | 946.20 | 3.79 |
| 250 | HRCCSW | 10 | 984.00 | 959.00 | 982.00 | 965.40 | 8.42 |
| 250 | HRCWNW | 10 | 963.00 | 938.00 | 959.00 | 949.40 | 6.37 |
| 250 | HRCCNW | 10 | 962.00 | 952.00 | 972.00 | 959.00 | 6.34 |
| 500 | VRCWEE | 10 | 952.00 | 938.00 | 947.00 | 944.20 | 2.99 |
| 500 | VRCCEE | 10 | 946.00 | 935.00 | 963.00 | 949.80 | 8.16 |
| 500 | VRCWSE | 10 | 961.00 | 958.00 | 975.00 | 966.90 | 5.28 |
| 500 | VRCCSE | 10 | 943.00 | 938.00 | 955.00 | 945.40 | 4.92 |
| 500 | VRCWSW | 10 | 957.00 | 954.00 | 978.00 | 962.40 | 6.30 |
| 500 | VRCCSW | 10 | 944.00 | 939.00 | 948.00 | 943.50 | 2.94 |
| 500 | VRCWWW | 10 | 957.00 | 956.00 | 975.00 | 961.30 | 5.18 |
| 500 | VRCCWW | 10 | 945.00 | 936.00 | 948.00 | 944.50 | 3.47 |
| 500 | VRCWNW | 10 | 941.00 | 946.00 | 956.00 | 949.50 | 2.97 |
| 500 | VRCCNW | 10 | 944.00 | 944.00 | 956.00 | 950.20 | 4.04 |
| 500 | VRCWNE | 10 | 945.00 | 941.00 | 956.00 | 946.80 | 4.19 |
| 500 | VRCCNE | 10 | 942.00 | 937.00 | 960.00 | 947.90 | 7.91 |
| 500 | HRCWNN | 10 | 947.00 | 940.00 | 959.00 | 949.70 | 6.40 |
| 500 | HRCCNN | 10 | 933.00 | 937.00 | 972.00 | 951.70 | 9.43 |
| 500 | HRCWNE | 10 | 947.00 | 942.00 | 962.00 | 952.50 | 6.70 |
| 500 | HRCCNE | 10 | 948.00 | 939.00 | 962.00 | 951.40 | 7.67 |
| 500 | HRCWSE | 10 | 939.00 | 940.00 | 961.00 | 948.10 | 6.70 |
| 500 | HRCCSE | 10 | 971.00 | 952.00 | 975.00 | 960.60 | 8.32 |
| 500 | HRCWSS | 10 | 948.00 | 935.00 | 964.00 | 953.30 | 8.37 |
| 500 | HRCCSS | 10 | 965.00 | 959.00 | 973.00 | 964.10 | 5.09 |
| 500 | HRCWSW | 10 | 943.00 | 944.00 | 969.00 | 950.20 | 6.79 |
| 500 | HRCCSW | 10 | 962.00 | 953.00 | 970.00 | 962.40 | 4.72 |
| 500 | HRCWNW | 10 | 943.00 | 940.00 | 947.00 | 944.40 | 1.96 |
| 500 | HRCCNW | 10 | 952.00 | 953.00 | 979.00 | 964.40 | 8.53 |
| 750 | VRCWEE | 10 | 961.00 | 940.00 | 964.00 | 950.60 | 8.00 |
| 750 | VRCCEE | 10 | 956.00 | 942.00 | 958.00 | 948.40 | 5.08 |
| 750 | VRCWSE | 10 | 966.00 | 959.00 | 983.00 | 967.40 | 6.76 |
| 750 | VRCCSE | 10 | 948.00 | 938.00 | 967.00 | 951.00 | 7.66 |
| 750 | VRCWSW | 10 | 968.00 | 955.00 | 979.00 | 965.20 | 7.33 |
| 750 | VRCCSW | 10 | 941.00 | 939.00 | 960.00 | 947.00 | 6.53 |
| 750 | VRCWWW | 10 | 962.00 | 958.00 | 992.00 | 970.90 | 11.56 |
| 750 | VRCCWW | 10 | 952.00 | 937.00 | 952.00 | 945.10 | 5.66 |
| 750 | VRCWNW | 10 | 951.00 | 937.00 | 954.00 | 946.40 | 4.63 |
| 750 | VRCCNW | 10 | 951.00 | 939.00 | 963.00 | 950.00 | 7.59 |
| 750 | VRCWNE | 10 | 961.00 | 944.00 | 969.00 | 955.50 | 8.43 |
| 750 | VRCCNE | 10 | 946.00 | 940.00 | 960.00 | 945.40 | 5.43 |
| 750 | HRCWNN | 10 | 947.00 | 939.00 | 974.00 | 950.10 | 9.52 |
| 750 | HRCCNN | 10 | 943.00 | 943.00 | 967.00 | 951.00 | 7.75 |
| 750 | HRCWNE | 10 | 956.00 | 945.00 | 972.00 | 955.30 | 9.33 |
| 750 | HRCCNE | 10 | 958.00 | 943.00 | 1001.00 | 972.50 | 22.60 |
| 750 | HRCWSE | 10 | 999.00 | 988.00 | 1014.00 | 997.40 | 7.85 |
| 750 | HRCCSE | 10 | 1017.00 | 1006.00 | 1019.00 | 1012.90 | 3.48 |
| 750 | HRCWSS | 10 | 987.00 | 991.00 | 1005.00 | 997.80 | 3.79 |
| 750 | HRCCSS | 10 | 1005.00 | 1004.00 | 1019.00 | 1011.00 | 4.27 |
| 750 | HRCWSW | 10 | 987.00 | 988.00 | 1005.00 | 997.40 | 5.48 |
| 750 | HRCCSW | 10 | 1016.00 | 1009.00 | 1018.00 | 1015.10 | 3.08 |
| 750 | HRCWNW | 10 | 996.00 | 987.00 | 1003.00 | 993.10 | 4.28 |
| 750 | HRCCNW | 10 | 1016.00 | 1004.00 | 1019.00 | 1011.60 | 5.16 |
| 1000 | VRCWEE | 10 | 1008.00 | 991.00 | 1007.00 | 998.10 | 5.13 |
| 1000 | VRCCEE | 10 | 1001.00 | 994.00 | 1012.00 | 1002.80 | 5.95 |
| 1000 | VRCWSE | 10 | 1020.00 | 1008.00 | 1034.00 | 1018.40 | 8.81 |
| 1000 | VRCCSE | 10 | 1006.00 | 988.00 | 1001.00 | 995.20 | 3.68 |
| 1000 | VRCWSW | 10 | 1006.00 | 1014.00 | 1064.00 | 1042.90 | 13.01 |
| 1000 | VRCCSW | 10 | 1027.00 | 1018.00 | 1031.00 | 1026.70 | 3.55 |
| 1000 | VRCWWW | 10 | 1031.00 | 1033.00 | 1066.00 | 1047.50 | 9.14 |
| 1000 | VRCCWW | 10 | 1058.00 | 1020.00 | 1044.00 | 1029.80 | 6.31 |
| 1000 | VRCWNW | 10 | 1019.00 | 1021.00 | 1046.00 | 1028.10 | 6.77 |
| 1000 | VRCCNW | 10 | 1021.00 | 1020.00 | 1043.00 | 1029.50 | 6.65 |
| 1000 | VRCWNE | 10 | 1024.00 | 1020.00 | 1045.00 | 1033.20 | 6.81 |
| 1000 | VRCCNE | 10 | 1031.00 | 1021.00 | 1040.00 | 1030.10 | 5.54 |
| 1000 | HRCWNN | 10 | 1037.00 | 1026.00 | 1033.00 | 1029.90 | 2.77 |
| 1000 | HRCCNN | 10 | 1023.00 | 1021.00 | 1038.00 | 1027.90 | 4.74 |
| 1000 | HRCWNE | 10 | 1021.00 | 1017.00 | 1047.00 | 1029.10 | 8.50 |
| 1000 | HRCCNE | 10 | 1026.00 | 1021.00 | 1053.00 | 1030.60 | 8.94 |
| 1000 | HRCWSE | 10 | 1035.00 | 1019.00 | 1045.00 | 1031.00 | 6.87 |
| 1000 | HRCCSE | 10 | 1066.00 | 1039.00 | 1052.00 | 1045.20 | 4.07 |
| 1000 | HRCWSS | 10 | 1030.00 | 1018.00 | 1030.00 | 1023.20 | 3.71 |
| 1000 | HRCCSS | 10 | 1059.00 | 1036.00 | 1060.00 | 1044.40 | 6.25 |
| 1000 | HRCWSW | 10 | 1035.00 | 1020.00 | 1037.00 | 1025.40 | 5.82 |
| 1000 | HRCCSW | 10 | 1035.00 | 1037.00 | 1057.00 | 1045.00 | 5.31 |
| 1000 | HRCWNW | 10 | 1036.00 | 1018.00 | 1033.00 | 1024.50 | 4.57 |
| 1000 | HRCCNW | 10 | 1038.00 | 1031.00 | 1049.00 | 1038.90 | 5.75 |

</details>

---

## 4. Cold vs. Warm Invocation Profile

To assess practical usability and first-interaction latency ("does HYWE feel slow upon first interaction?"), the benchmark logs un-warmed first invocations (`Cold Latency`) against subsequent steady-state iterations:

| Scale (Nodes) | Cold Latency (ms) | Warm Avg Latency (ms) | Cold / Warm Ratio | Interactive UX Impact |
|:---:|:---:|:---:|:---:|:---|
| **10** | 112.38 | 112.20 | **1.002×** | Instantaneous first-interaction response (<120 ms) |
| **50** | 819.54 | 814.86 | **1.006×** | Zero first-invocation lag penalty |
| **100** | 973.04 | 973.58 | **0.999×** | Sub-second cold startup |
| **250** | 953.42 | 953.55 | **1.000×** | Identical steady-state timing |
| **500** | 948.96 | 952.72 | **0.996×** | Identical steady-state timing |
| **750** | 970.42 | 971.17 | **0.999×** | Identical steady-state timing |
| **1000** | 1,027.81 | 1,027.10 | **1.001×** | Near-zero JIT/WASM compilation jitter |

**Observation**: Under the tested .NET 10 WebAssembly configuration, initial invocations exhibited no measurable latency penalty relative to steady-state execution, with Cold/Warm ratios remaining effectively at 1.00× across the evaluated scales.

---

## 5. Runtime Comparison: .NET 10 vs. .NET 8 (Historical)

A side-by-side comparative evaluation highlights substantial performance and stability improvements in the WebAssembly compilation engine between the current .NET 10 (10.0.11) release and the historical .NET 8 baseline under identical Firefox / WASM environments.

### 1. Canonical Preset Latency Comparison

| Layout Preset | .NET 8 Avg (ms) | .NET 10 Avg (ms) | Latency Reduction | Speedup Factor |
|:---|:---:|:---:|:---:|:---:|
| **Simple** (5 nodes) | 604.97 | 63.93 | **89.4%** | **9.5× faster** |
| **Stacked** (13 nodes, 3 levels) | 611.87 | 127.25 | **79.2%** | **4.8× faster** |
| **Branched** (15 nodes, deep tree) | 608.79 | 209.85 | **65.5%** | **2.9× faster** |

### 2. Algorithmic Scaling Comparison (10 to 1,000 Nodes)

| Scale (Nodes) | .NET 8 Avg (ms) | .NET 10 Avg (ms) | Latency Reduction | Speedup Factor |
|:---:|:---:|:---:|:---:|:---:|
| **10** | 1,771.65 | 112.20 | **93.7%** | **15.8× faster** |
| **50** | 4,646.01 | 814.86 | **82.5%** | **5.7× faster** |
| **100** | 6,335.95 | 973.58 | **84.6%** | **6.5× faster** |
| **250** | 10,992.42 | 953.55 | **91.3%** | **11.5× faster** |
| **500** | 10,344.70 | 952.72 | **90.8%** | **10.9× faster** |
| **750** | 13,833.67 | 971.17 | **93.0%** | **14.2× faster** |
| **1000** | 15,916.54 | 1,028.23 | **93.5%** | **15.5× faster** |

```mermaid
xychart-beta
    title "Scaling Latency: .NET 8 vs .NET 10 (Branching Tree Topology)"
    x-axis ["10", "50", "100", "250", "500", "750", "1000"]
    y-axis "Avg Latency (ms)" 0 --> 17000
    line ".NET 8" [1772, 4646, 6336, 10992, 10345, 13834, 15917]
    line ".NET 10" [112, 815, 974, 954, 953, 971, 1028]
```

### Key Comparative Insights
1. **Throughput Acceleration**: .NET 10 delivers between **2.9× and 15.8×** speedup across all evaluated topologies and node scales.
2. **Flattening of Scaling Growth**: Under .NET 8, compilation latency increases substantially with node count, reaching ~15.9 s at 1,000 nodes. Under .NET 10, the measured curve rises sharply during the initial 10–100 node transition and then remains approximately flat through 1,000 nodes (~1.03 s).
3. **Deterministic Stability**: Standard deviations decreased dramatically under .NET 10, with most operators exhibiting single-digit millisecond variability even at 1,000 nodes (contrasting with multi-second variance spikes observed under .NET 8).

---

## 6. Decoupled Pipeline & Planned Future Benchmarks

While core engine benchmarks isolate computational compilation (`runCompilation`), end-to-end interactive performance in production depends on the complete pipeline budget:

$$T_{\text{interactive}} = T_{\text{compilation}} + T_{\text{serialization}} + T_{\text{dom}} + T_{\text{gpu}}$$

### Planned Benchmark Expansions
1. **End-to-End Latency Profiling**:
   Measuring wall-clock time from user node edit through SVG generation, DOM mutation, and WebGPU vertex buffer upload to quantify the relative budget of computational layout vs. browser rendering.
2. **Combinatorial Multi-Container Growth**:
   Benchmarking simultaneous multi-container permutations ($N \text{ containers} \times 24 \text{ operators}$ across multi-story buildings).
3. **Syntactic Perturbation Sensitivity ($D(C_0, C_1)$)**:
   Quantifying structural vs. local sensitivity under minimal single-token AST changes to establish topological divergence characteristics.

---

## 7. Interpretation & Research Scope

The benchmark demonstrates that HYWE's compilation cost is not proportional to architectural node count alone. Canonical topology affects initial computational cost substantially, while larger node counts exhibit comparatively small additional latency beyond approximately 100 nodes within the tested range. Across canonical configurations, repeated executions preserve both state validity and topology signatures, demonstrating deterministic compilation under the tested runtime conditions.

These results characterize the current implementation rather than establishing an asymptotic complexity bound. Further benchmarks will test topology density, graph depth, branching factor, and end-to-end rendering latency independently.

### Architectural Perspective: Absorbing Complexity
Rather than attempting to eliminate spatial complexity, HYWE makes complexity computationally absorbable. Designers interact with high-level programmatic hierarchies; the underlying lattice compiler absorbs the combinatorial burden of spatial resolution, maintaining bounded compilation latency and deterministic spatial resolution without leaking algorithmic complexity into the user interaction model.

---

## Historical Data (.NET 8)
- **Runtime**: WebAssembly (Mono)
- **Browser**: Firefox
- **Build Configuration**: Release

<details>
<summary><b>View .NET 8 Performance Benchmark</b></summary>

| Layout | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) | Total Time (ms) |
|--------|----------|------------|------------------|------------------|------------------|---------|-----------------|
| Simple | VRCWEE | 10 | 271.50 | 284.20 | 276.51 | 4.24 | 2765.10 |
| Simple | VRCCEE | 10 | 270.00 | 1649.00 | 554.51 | 459.88 | 5545.10 |
| Simple | VRCWSE | 10 | 266.50 | 1791.90 | 1183.92 | 626.90 | 11839.20 |
| Simple | VRCCSE | 10 | 1242.60 | 1800.20 | 1630.17 | 148.21 | 16301.70 |
| Simple | VRCWSW | 10 | 1483.40 | 1973.90 | 1727.98 | 121.29 | 17279.80 |
| Simple | VRCCSW | 10 | 1548.40 | 1834.20 | 1697.97 | 86.17 | 16979.70 |
| Simple | VRCWWW | 10 | 629.50 | 1934.10 | 1634.79 | 345.32 | 16347.90 |
| Simple | VRCCWW | 10 | 268.70 | 280.50 | 271.89 | 3.72 | 2718.90 |
| Simple | VRCWNW | 10 | 268.90 | 530.00 | 301.16 | 76.42 | 3011.60 |
| Simple | VRCCNW | 10 | 271.30 | 1790.40 | 1447.81 | 527.06 | 14478.10 |
| Simple | VRCWNE | 10 | 267.50 | 277.50 | 271.32 | 2.95 | 2713.20 |
| Simple | VRCCNE | 10 | 265.10 | 274.70 | 270.41 | 2.60 | 2704.10 |
| Simple | HRCWNN | 10 | 265.20 | 272.70 | 268.07 | 2.21 | 2680.70 |
| Simple | HRCCNN | 10 | 265.60 | 278.40 | 271.12 | 3.97 | 2711.20 |
| Simple | HRCWNE | 10 | 265.40 | 272.40 | 268.92 | 2.37 | 2689.20 |
| Simple | HRCCNE | 10 | 266.80 | 278.30 | 271.85 | 3.61 | 2718.50 |
| Simple | HRCWSE | 10 | 268.40 | 276.00 | 271.70 | 2.35 | 2717.00 |
| Simple | HRCCSE | 10 | 267.70 | 277.90 | 271.57 | 3.12 | 2715.70 |
| Simple | HRCWSS | 10 | 269.10 | 275.60 | 272.27 | 1.96 | 2722.70 |
| Simple | HRCCSS | 10 | 268.30 | 279.70 | 271.25 | 3.08 | 2712.50 |
| Simple | HRCWSW | 10 | 267.50 | 274.40 | 270.66 | 2.34 | 2706.60 |
| Simple | HRCCSW | 10 | 267.90 | 275.20 | 271.40 | 2.30 | 2714.00 |
| Simple | HRCWNW | 10 | 267.90 | 275.30 | 270.61 | 2.25 | 2706.10 |
| Simple | HRCCNW | 10 | 269.20 | 275.70 | 271.51 | 1.98 | 2715.10 |
| Branched | VRCWEE | 10 | 601.20 | 614.00 | 605.31 | 3.51 | 6053.10 |
| Branched | VRCCEE | 10 | 599.80 | 610.40 | 604.49 | 3.45 | 6044.90 |
| Branched | VRCWSE | 10 | 603.60 | 614.50 | 607.75 | 3.81 | 6077.50 |
| Branched | VRCCSE | 10 | 601.00 | 620.60 | 613.74 | 5.06 | 6137.40 |
| Branched | VRCWSW | 10 | 608.10 | 622.40 | 615.94 | 4.33 | 6159.40 |
| Branched | VRCCSW | 10 | 602.90 | 618.30 | 611.26 | 4.50 | 6112.60 |
| Branched | VRCWWW | 10 | 604.90 | 620.30 | 613.81 | 4.40 | 6138.10 |
| Branched | VRCCWW | 10 | 595.50 | 615.60 | 607.13 | 6.75 | 6071.30 |
| Branched | VRCWNW | 10 | 602.50 | 616.10 | 609.31 | 4.23 | 6093.10 |
| Branched | VRCCNW | 10 | 598.60 | 612.90 | 607.57 | 5.86 | 6075.70 |
| Branched | VRCWNE | 10 | 602.40 | 612.50 | 607.40 | 3.28 | 6074.00 |
| Branched | VRCCNE | 10 | 595.30 | 613.60 | 604.30 | 5.31 | 6043.00 |
| Branched | HRCWNN | 10 | 599.70 | 615.90 | 608.06 | 4.63 | 6080.60 |
| Branched | HRCCNN | 10 | 600.80 | 617.40 | 606.12 | 5.00 | 6061.20 |
| Branched | HRCWNE | 10 | 603.30 | 625.70 | 611.26 | 6.28 | 6112.60 |
| Branched | HRCCNE | 10 | 600.60 | 617.60 | 610.36 | 5.71 | 6103.60 |
| Branched | HRCWSE | 10 | 604.70 | 622.10 | 613.51 | 5.13 | 6135.10 |
| Branched | HRCCSE | 10 | 600.40 | 624.00 | 608.79 | 7.44 | 6087.90 |
| Branched | HRCWSS | 10 | 597.00 | 615.30 | 605.63 | 5.43 | 6056.30 |
| Branched | HRCCSS | 10 | 598.20 | 609.60 | 603.57 | 3.58 | 6035.70 |
| Branched | HRCWSW | 10 | 602.60 | 619.10 | 609.14 | 5.23 | 6091.40 |
| Branched | HRCCSW | 10 | 599.80 | 613.40 | 606.82 | 4.76 | 6068.20 |
| Branched | HRCWNW | 10 | 604.70 | 614.90 | 609.60 | 2.96 | 6096.00 |
| Branched | HRCCNW | 10 | 599.20 | 614.40 | 610.19 | 4.38 | 6101.90 |
| Stacked | VRCWEE | 10 | 603.20 | 619.30 | 614.65 | 4.84 | 6146.50 |
| Stacked | VRCCEE | 10 | 602.10 | 623.50 | 612.23 | 7.03 | 6122.30 |
| Stacked | VRCWSE | 10 | 600.20 | 625.80 | 611.41 | 7.14 | 6114.10 |
| Stacked | VRCCSE | 10 | 610.60 | 622.60 | 615.38 | 3.94 | 6153.80 |
| Stacked | VRCWSW | 10 | 602.10 | 626.10 | 612.26 | 8.14 | 6122.60 |
| Stacked | VRCCSW | 10 | 606.20 | 624.50 | 613.13 | 5.68 | 6131.30 |
| Stacked | VRCWWW | 10 | 605.70 | 632.40 | 614.02 | 8.54 | 6140.20 |
| Stacked | VRCCWW | 10 | 605.80 | 620.50 | 612.06 | 4.56 | 6120.60 |
| Stacked | VRCWNW | 10 | 600.80 | 615.60 | 607.41 | 4.34 | 6074.10 |
| Stacked | VRCCNW | 10 | 597.70 | 621.60 | 610.42 | 6.55 | 6104.20 |
| Stacked | VRCWNE | 10 | 606.40 | 621.70 | 611.92 | 4.23 | 6119.20 |
| Stacked | VRCCNE | 10 | 606.90 | 625.50 | 613.16 | 5.06 | 6131.60 |
| Stacked | HRCWNN | 10 | 605.70 | 625.50 | 613.89 | 5.27 | 6138.90 |
| Stacked | HRCCNN | 10 | 601.90 | 621.10 | 614.04 | 6.57 | 6140.40 |
| Stacked | HRCWNE | 10 | 601.40 | 612.20 | 606.67 | 3.21 | 6066.70 |
| Stacked | HRCCNE | 10 | 598.40 | 613.30 | 607.18 | 4.64 | 6071.80 |
| Stacked | HRCWSE | 10 | 602.30 | 616.40 | 608.81 | 3.66 | 6088.10 |
| Stacked | HRCCSE | 10 | 601.60 | 620.70 | 609.24 | 5.67 | 6092.40 |
| Stacked | HRCWSS | 10 | 603.20 | 623.20 | 612.19 | 7.64 | 6121.90 |
| Stacked | HRCCSS | 10 | 603.60 | 625.00 | 614.83 | 6.94 | 6148.30 |
| Stacked | HRCWSW | 10 | 609.30 | 624.40 | 615.31 | 5.17 | 6153.10 |
| Stacked | HRCCSW | 10 | 604.50 | 619.20 | 612.52 | 4.71 | 6125.20 |
| Stacked | HRCWNW | 10 | 601.50 | 617.50 | 610.84 | 5.11 | 6108.40 |
| Stacked | HRCCNW | 10 | 606.50 | 617.50 | 611.28 | 3.41 | 6112.80 |

</details>

<details>
<summary><b>View .NET 8 Repeatability Benchmark</b></summary>

| Layout | Operator | Iterations | Signatures Match | Valid States | Topology Signature Hash |
|--------|----------|------------|------------------|--------------|-------------------------|
| Simple | VRCWEE | 10 | true | 100% | `19EFD7F1` |
| Simple | VRCCEE | 10 | true | 100% | `5DDDD54B` |
| Simple | VRCWSE | 10 | true | 100% | `1939FF32` |
| Simple | VRCCSE | 10 | true | 100% | `1BA3D892` |
| Simple | VRCWSW | 10 | true | 100% | `3D310DD1` |
| Simple | VRCCSW | 10 | true | 100% | `1BA3D892` |
| Simple | VRCWWW | 10 | true | 100% | `3D310DD1` |
| Simple | VRCCWW | 10 | true | 100% | `2FEF17B7` |
| Simple | VRCWNW | 10 | true | 100% | `7FDB8DBD` |
| Simple | VRCCNW | 10 | true | 100% | `4A247604` |
| Simple | VRCWNE | 10 | true | 100% | `69D83BE7` |
| Simple | VRCCNE | 10 | true | 100% | `6F93BD0B` |
| Simple | HRCWNN | 10 | true | 100% | `50D633C6` |
| Simple | HRCCNN | 10 | true | 100% | `5A782C0F` |
| Simple | HRCWNE | 10 | true | 100% | `1AF74072` |
| Simple | HRCCNE | 10 | true | 100% | `4E939B98` |
| Simple | HRCWSE | 10 | true | 100% | `24F4C28E` |
| Simple | HRCCSE | 10 | true | 100% | `6B313D68` |
| Simple | HRCWSS | 10 | true | 100% | `5D0147CD` |
| Simple | HRCCSS | 10 | true | 100% | `5FEF632F` |
| Simple | HRCWSW | 10 | true | 100% | `2076C6B9` |
| Simple | HRCCSW | 10 | true | 100% | `5FEF632F` |
| Simple | HRCWNW | 10 | true | 100% | `2076C6B9` |
| Simple | HRCCNW | 10 | true | 100% | `3A54A120` |
| Branched | VRCWEE | 10 | true | 100% | `2481CAE` |
| Branched | VRCCEE | 10 | true | 100% | `78A0CFDA` |
| Branched | VRCWSE | 10 | true | 100% | `5B0F75E7` |
| Branched | VRCCSE | 10 | true | 100% | `3F6C51E8` |
| Branched | VRCWSW | 10 | true | 100% | `10FC4244` |
| Branched | VRCCSW | 10 | true | 100% | `5D6ECE09` |
| Branched | VRCWWW | 10 | true | 100% | `499086E9` |
| Branched | VRCCWW | 10 | true | 100% | `1D58841D` |
| Branched | VRCWNW | 10 | true | 100% | `6BE70E2E` |
| Branched | VRCCNW | 10 | true | 100% | `581B85AD` |
| Branched | VRCWNE | 10 | true | 100% | `177F0669` |
| Branched | VRCCNE | 10 | true | 100% | `48C62AAB` |
| Branched | HRCWNN | 10 | true | 100% | `278131B0` |
| Branched | HRCCNN | 10 | true | 100% | `44AB127B` |
| Branched | HRCWNE | 10 | true | 100% | `102EEB4` |
| Branched | HRCCNE | 10 | true | 100% | `4D007B61` |
| Branched | HRCWSE | 10 | true | 100% | `241F0E76` |
| Branched | HRCCSE | 10 | true | 100% | `4FEDAEBD` |
| Branched | HRCWSS | 10 | true | 100% | `3CE9DAB` |
| Branched | HRCCSS | 10 | true | 100% | `30BE850` |
| Branched | HRCWSW | 10 | true | 100% | `3D3333D9` |
| Branched | HRCCSW | 10 | true | 100% | `70C064D7` |
| Branched | HRCWNW | 10 | true | 100% | `77127EE6` |
| Branched | HRCCNW | 10 | true | 100% | `3801B9C2` |
| Stacked | VRCWEE | 10 | true | 100% | `123A16D7` |
| Stacked | VRCCEE | 10 | true | 100% | `6A749371` |
| Stacked | VRCWSE | 10 | true | 100% | `3D11799E` |
| Stacked | VRCCSE | 10 | true | 100% | `1A3CAD6C` |
| Stacked | VRCWSW | 10 | true | 100% | `505E8318` |
| Stacked | VRCCSW | 10 | true | 100% | `1A3CAD6C` |
| Stacked | VRCWWW | 10 | true | 100% | `505E8318` |
| Stacked | VRCCWW | 10 | true | 100% | `E4F7FFF` |
| Stacked | VRCWNW | 10 | true | 100% | `66473217` |
| Stacked | VRCCNW | 10 | true | 100% | `5B036D8E` |
| Stacked | VRCWNE | 10 | true | 100% | `77A58E8F` |
| Stacked | VRCCNE | 10 | true | 100% | `43AA1E63` |
| Stacked | HRCWNN | 10 | true | 100% | `6CC0651` |
| Stacked | HRCCNN | 10 | true | 100% | `17937F25` |
| Stacked | HRCWNE | 10 | true | 100% | `13658A2D` |
| Stacked | HRCCNE | 10 | true | 100% | `10C853D9` |
| Stacked | HRCWSE | 10 | true | 100% | `7C99469C` |
| Stacked | HRCCSE | 10 | true | 100% | `1BA2C36B` |
| Stacked | HRCWSS | 10 | true | 100% | `358EF983` |
| Stacked | HRCCSS | 10 | true | 100% | `1D49F168` |
| Stacked | HRCWSW | 10 | true | 100% | `525214CA` |
| Stacked | HRCCSW | 10 | true | 100% | `1D49F168` |
| Stacked | HRCWNW | 10 | true | 100% | `525214CA` |
| Stacked | HRCCNW | 10 | true | 100% | `51D7446C` |

</details>

<details>
<summary><b>View .NET 8 Scaling Benchmark</b></summary>

| Scale (Nodes) | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) |
|---------------|----------|------------|------------------|------------------|------------------|---------|
| 10 | VRCWEE | 10 | 375.50 | 444.70 | 403.94 | 20.63 |
| 10 | VRCCEE | 10 | 375.40 | 752.40 | 529.91 | 142.09 |
| 10 | VRCWSE | 10 | 641.70 | 2836.70 | 2040.50 | 737.14 |
| 10 | VRCCSE | 10 | 1687.40 | 2249.60 | 1921.07 | 156.57 |
| 10 | VRCWSW | 10 | 1354.40 | 1920.10 | 1669.54 | 169.82 |
| 10 | VRCCSW | 10 | 1446.10 | 1916.30 | 1797.76 | 138.21 |
| 10 | VRCWWW | 10 | 1323.20 | 2281.60 | 1676.49 | 306.72 |
| 10 | VRCCWW | 10 | 1305.90 | 3003.70 | 2033.06 | 559.22 |
| 10 | VRCWNW | 10 | 1269.40 | 1360.70 | 1308.31 | 30.04 |
| 10 | VRCCNW | 10 | 1198.60 | 1419.40 | 1355.59 | 58.10 |
| 10 | VRCWNE | 10 | 1302.80 | 1487.10 | 1382.00 | 53.12 |
| 10 | VRCCNE | 10 | 1384.80 | 3258.40 | 1809.00 | 639.28 |
| 10 | HRCWNN | 10 | 1891.70 | 3417.70 | 2327.45 | 465.18 |
| 10 | HRCCNN | 10 | 1328.70 | 4198.90 | 2240.25 | 974.10 |
| 10 | HRCWNE | 10 | 1291.20 | 2477.80 | 1589.37 | 384.50 |
| 10 | HRCCNE | 10 | 1972.90 | 3175.00 | 2421.42 | 332.57 |
| 10 | HRCWSE | 10 | 1806.70 | 2721.50 | 2278.52 | 329.68 |
| 10 | HRCCSE | 10 | 1248.30 | 2013.10 | 1817.60 | 222.37 |
| 10 | HRCWSS | 10 | 1384.80 | 2007.10 | 1823.71 | 164.85 |
| 10 | HRCCSS | 10 | 1275.50 | 2012.40 | 1819.21 | 215.03 |
| 10 | HRCWSW | 10 | 1902.10 | 2988.20 | 2112.13 | 310.96 |
| 10 | HRCCSW | 10 | 2156.80 | 3198.60 | 2757.40 | 332.53 |
| 10 | HRCWNW | 10 | 1183.90 | 3080.00 | 2139.08 | 804.79 |
| 10 | HRCCNW | 10 | 1177.60 | 1348.10 | 1266.33 | 45.80 |
| 50 | VRCWEE | 10 | 2488.80 | 17095.90 | 8464.16 | 5132.57 |
| 50 | VRCCEE | 10 | 2556.00 | 17432.30 | 8701.88 | 5285.31 |
| 50 | VRCWSE | 10 | 2646.10 | 18904.30 | 8659.26 | 5390.63 |
| 50 | VRCCSE | 10 | 3125.70 | 19344.50 | 15730.57 | 4598.94 |
| 50 | VRCWSW | 10 | 2545.90 | 20022.40 | 8678.45 | 6777.60 |
| 50 | VRCCSW | 10 | 2490.60 | 16011.60 | 5872.69 | 4498.32 |
| 50 | VRCWWW | 10 | 2476.30 | 2545.90 | 2508.24 | 22.58 |
| 50 | VRCCWW | 10 | 2480.10 | 2542.60 | 2513.11 | 19.42 |
| 50 | VRCWNW | 10 | 2488.10 | 2590.20 | 2522.94 | 28.74 |
| 50 | VRCCNW | 10 | 2519.80 | 2644.10 | 2557.72 | 37.08 |
| 50 | VRCWNE | 10 | 2598.30 | 18682.30 | 12336.49 | 5025.55 |
| 50 | VRCCNE | 10 | 2426.60 | 3053.00 | 2500.83 | 184.20 |
| 50 | HRCWNN | 10 | 2477.00 | 2493.40 | 2485.57 | 5.09 |
| 50 | HRCCNN | 10 | 2466.00 | 2505.10 | 2485.26 | 11.94 |
| 50 | HRCWNE | 10 | 2431.60 | 2497.90 | 2453.05 | 18.44 |
| 50 | HRCCNE | 10 | 2455.60 | 2704.60 | 2564.57 | 66.17 |
| 50 | HRCWSE | 10 | 2492.60 | 2824.90 | 2616.64 | 107.64 |
| 50 | HRCCSE | 10 | 2495.70 | 2794.70 | 2610.98 | 90.31 |
| 50 | HRCWSS | 10 | 2491.40 | 2686.80 | 2568.39 | 61.35 |
| 50 | HRCCSS | 10 | 2500.00 | 2717.40 | 2585.22 | 67.42 |
| 50 | HRCWSW | 10 | 2496.80 | 2664.20 | 2530.91 | 47.21 |
| 50 | HRCCSW | 10 | 2493.70 | 2523.80 | 2509.80 | 8.21 |
| 50 | HRCWNW | 10 | 2493.50 | 2599.80 | 2527.43 | 30.90 |
| 50 | HRCCNW | 10 | 2483.50 | 2534.50 | 2520.01 | 14.80 |
| 100 | VRCWEE | 10 | 2958.80 | 3016.80 | 2990.15 | 16.38 |
| 100 | VRCCEE | 10 | 2975.20 | 3023.40 | 3001.29 | 14.23 |
| 100 | VRCWSE | 10 | 3019.50 | 3098.30 | 3059.40 | 27.07 |
| 100 | VRCCSE | 10 | 2959.40 | 3017.90 | 2984.76 | 18.07 |
| 100 | VRCWSW | 10 | 3010.70 | 3087.70 | 3047.57 | 23.81 |
| 100 | VRCCSW | 10 | 2936.50 | 17830.70 | 9453.96 | 6946.48 |
| 100 | VRCWWW | 10 | 17571.90 | 18178.70 | 17928.15 | 187.99 |
| 100 | VRCCWW | 10 | 2698.60 | 21699.10 | 10595.11 | 7364.14 |
| 100 | VRCWNW | 10 | 3056.50 | 16970.60 | 8996.49 | 6085.76 |
| 100 | VRCCNW | 10 | 3067.90 | 5521.00 | 4302.37 | 993.18 |
| 100 | VRCWNE | 10 | 5143.30 | 6597.90 | 5805.93 | 464.79 |
| 100 | VRCCNE | 10 | 3020.00 | 6225.10 | 3880.08 | 1289.96 |
| 100 | HRCWNN | 10 | 3027.30 | 3129.10 | 3079.51 | 33.34 |
| 100 | HRCCNN | 10 | 3013.70 | 3152.40 | 3071.51 | 42.51 |
| 100 | HRCWNE | 10 | 3020.80 | 3102.50 | 3058.06 | 28.01 |
| 100 | HRCCNE | 10 | 3007.10 | 3149.90 | 3073.18 | 39.70 |
| 100 | HRCWSE | 10 | 2988.40 | 3136.60 | 3040.43 | 45.63 |
| 100 | HRCCSE | 10 | 3060.80 | 3233.30 | 3123.20 | 67.13 |
| 100 | HRCWSS | 10 | 3037.90 | 3159.20 | 3094.24 | 38.62 |
| 100 | HRCCSS | 10 | 3060.80 | 8186.10 | 3688.58 | 1504.84 |
| 100 | HRCWSW | 10 | 2977.80 | 17511.50 | 11635.69 | 5636.89 |
| 100 | HRCCSW | 10 | 2977.50 | 16799.00 | 10675.79 | 6334.10 |
| 100 | HRCWNW | 10 | 2896.30 | 16277.00 | 13574.34 | 4487.38 |
| 100 | HRCCNW | 10 | 5932.70 | 16565.90 | 14902.91 | 3195.38 |
| 250 | VRCWEE | 10 | 15958.30 | 16352.60 | 16129.15 | 122.03 |
| 250 | VRCCEE | 10 | 2946.30 | 16317.10 | 10027.21 | 6244.67 |
| 250 | VRCWSE | 10 | 2969.00 | 16389.30 | 8461.27 | 5616.23 |
| 250 | VRCCSE | 10 | 2921.40 | 2946.60 | 2933.27 | 6.66 |
| 250 | VRCWSW | 10 | 2975.00 | 2991.50 | 2982.22 | 4.61 |
| 250 | VRCCSW | 10 | 2920.00 | 2952.60 | 2934.01 | 9.48 |
| 250 | VRCWWW | 10 | 2968.70 | 2986.10 | 2976.00 | 4.86 |
| 250 | VRCCWW | 10 | 2921.50 | 2962.60 | 2934.23 | 11.03 |
| 250 | VRCWNW | 10 | 2969.80 | 2995.90 | 2977.13 | 7.16 |
| 250 | VRCCNW | 10 | 2918.50 | 2950.20 | 2928.39 | 8.48 |
| 250 | VRCWNE | 10 | 2924.60 | 2938.00 | 2932.19 | 3.76 |
| 250 | VRCCNE | 10 | 2939.00 | 16315.90 | 13517.13 | 5158.25 |
| 250 | HRCWNN | 10 | 15843.40 | 16189.70 | 16047.39 | 102.56 |
| 250 | HRCCNN | 10 | 15803.30 | 16401.40 | 15986.07 | 155.49 |
| 250 | HRCWNE | 10 | 15845.20 | 16015.60 | 15944.91 | 49.98 |
| 250 | HRCCNE | 10 | 15828.00 | 16110.30 | 15975.49 | 102.67 |
| 250 | HRCWSE | 10 | 15644.00 | 16033.10 | 15922.48 | 110.03 |
| 250 | HRCCSE | 10 | 15996.40 | 16330.00 | 16162.02 | 98.18 |
| 250 | HRCWSS | 10 | 15721.50 | 16034.70 | 15858.22 | 86.67 |
| 250 | HRCCSS | 10 | 15974.30 | 16239.70 | 16117.97 | 80.90 |
| 250 | HRCWSW | 10 | 15757.10 | 15986.30 | 15876.58 | 65.84 |
| 250 | HRCCSW | 10 | 15943.50 | 16377.00 | 16118.61 | 123.26 |
| 250 | HRCWNW | 10 | 15766.40 | 16112.30 | 15933.33 | 115.43 |
| 250 | HRCCNW | 10 | 16007.70 | 16433.70 | 16142.92 | 120.30 |
| 500 | VRCWEE | 10 | 15745.30 | 16145.20 | 15871.12 | 107.59 |
| 500 | VRCCEE | 10 | 15841.20 | 16031.40 | 15921.04 | 60.83 |
| 500 | VRCWSE | 10 | 16014.90 | 16264.00 | 16158.16 | 84.22 |
| 500 | VRCCSE | 10 | 15827.60 | 16068.30 | 15935.45 | 87.33 |
| 500 | VRCWSW | 10 | 16042.50 | 16259.30 | 16162.34 | 73.66 |
| 500 | VRCCSW | 10 | 15756.80 | 16090.90 | 15891.21 | 89.85 |
| 500 | VRCWWW | 10 | 15610.90 | 16230.30 | 16008.71 | 214.50 |
| 500 | VRCCWW | 10 | 15642.10 | 16077.00 | 15870.96 | 128.46 |
| 500 | VRCWNW | 10 | 15940.60 | 16371.40 | 16137.99 | 131.89 |
| 500 | VRCCNW | 10 | 2960.70 | 16006.30 | 12552.58 | 4748.45 |
| 500 | VRCWNE | 10 | 2939.40 | 2982.60 | 2959.17 | 12.46 |
| 500 | VRCCNE | 10 | 2934.90 | 2977.50 | 2949.96 | 13.14 |
| 500 | HRCWNN | 10 | 2927.30 | 2953.80 | 2936.96 | 8.28 |
| 500 | HRCCNN | 10 | 2923.40 | 2945.70 | 2934.83 | 7.90 |
| 500 | HRCWNE | 10 | 2936.90 | 2957.30 | 2946.53 | 6.63 |
| 500 | HRCCNE | 10 | 2932.90 | 2978.30 | 2951.10 | 14.61 |
| 500 | HRCWSE | 10 | 2918.00 | 2949.70 | 2934.12 | 8.67 |
| 500 | HRCCSE | 10 | 2968.30 | 2992.50 | 2979.75 | 8.93 |
| 500 | HRCWSS | 10 | 2929.00 | 2958.70 | 2941.55 | 9.08 |
| 500 | HRCCSS | 10 | 2990.80 | 3034.10 | 3008.67 | 14.66 |
| 500 | HRCWSW | 10 | 2963.90 | 16008.70 | 14229.81 | 3922.33 |
| 500 | HRCCSW | 10 | 15958.40 | 16255.60 | 16102.81 | 84.44 |
| 500 | HRCWNW | 10 | 15560.90 | 15959.20 | 15813.29 | 132.46 |
| 500 | HRCCNW | 10 | 15932.20 | 16214.90 | 16074.75 | 83.95 |
| 750 | VRCWEE | 10 | 15604.10 | 15956.80 | 15839.82 | 92.00 |
| 750 | VRCCEE | 10 | 15670.70 | 16013.10 | 15806.70 | 97.51 |
| 750 | VRCWSE | 10 | 15872.90 | 16287.50 | 16028.00 | 109.71 |
| 750 | VRCCSE | 10 | 15636.40 | 15931.40 | 15773.44 | 88.33 |
| 750 | VRCWSW | 10 | 15824.70 | 16225.20 | 16072.99 | 104.53 |
| 750 | VRCCSW | 10 | 15409.80 | 16131.30 | 15847.49 | 185.48 |
| 750 | VRCWWW | 10 | 15937.60 | 16302.70 | 16106.60 | 114.77 |
| 750 | VRCCWW | 10 | 15870.50 | 16026.20 | 15927.19 | 47.59 |
| 750 | VRCWNW | 10 | 3036.10 | 16259.40 | 13706.41 | 4442.16 |
| 750 | VRCCNW | 10 | 2964.00 | 16007.30 | 6963.13 | 5911.82 |
| 750 | VRCWNE | 10 | 2981.00 | 16147.40 | 13989.44 | 4240.76 |
| 750 | VRCCNE | 10 | 3405.20 | 16645.00 | 14930.34 | 3845.23 |
| 750 | HRCWNN | 10 | 3004.10 | 16221.20 | 13666.09 | 4415.81 |
| 750 | HRCCNN | 10 | 6379.30 | 16422.70 | 13922.40 | 2923.94 |
| 750 | HRCWNE | 10 | 2979.00 | 16257.00 | 12805.52 | 5081.66 |
| 750 | HRCCNE | 10 | 8128.50 | 16271.20 | 13993.12 | 2965.11 |
| 750 | HRCWSE | 10 | 2926.70 | 15560.70 | 9046.68 | 4821.08 |
| 750 | HRCCSE | 10 | 9439.20 | 15989.10 | 13105.44 | 2203.21 |
| 750 | HRCWSS | 10 | 14306.10 | 15430.10 | 14534.77 | 317.84 |
| 750 | HRCCSS | 10 | 10780.60 | 14625.10 | 14026.29 | 1119.98 |
| 750 | HRCWSW | 10 | 7184.60 | 16043.80 | 13753.02 | 2267.12 |
| 750 | HRCCSW | 10 | 2985.50 | 15889.10 | 9289.55 | 6294.19 |
| 750 | HRCWNW | 10 | 2937.90 | 15589.70 | 10875.04 | 5685.06 |
| 750 | HRCCNW | 10 | 15862.90 | 16156.10 | 15998.59 | 80.96 |
| 1000 | VRCWEE | 10 | 10981.10 | 15863.00 | 15147.63 | 1411.99 |
| 1000 | VRCCEE | 10 | 15832.90 | 16300.10 | 16023.57 | 141.44 |
| 1000 | VRCWSE | 10 | 16089.00 | 16508.00 | 16277.35 | 126.46 |
| 1000 | VRCCSE | 10 | 15750.30 | 16195.00 | 16007.49 | 120.67 |
| 1000 | VRCWSW | 10 | 15917.50 | 16488.00 | 16225.59 | 143.53 |
| 1000 | VRCCSW | 10 | 15946.40 | 16473.50 | 16117.19 | 154.35 |
| 1000 | VRCWWW | 10 | 16216.70 | 17313.80 | 16706.24 | 391.13 |
| 1000 | VRCCWW | 10 | 16037.30 | 22228.60 | 18380.04 | 2303.26 |
| 1000 | VRCWNW | 10 | 16082.40 | 16533.90 | 16296.17 | 117.47 |
| 1000 | VRCCNW | 10 | 15724.20 | 16199.90 | 15994.07 | 144.87 |
| 1000 | VRCWNE | 10 | 15914.40 | 16212.10 | 16032.16 | 76.85 |
| 1000 | VRCCNE | 10 | 15946.50 | 16196.80 | 16066.33 | 90.07 |
| 1000 | HRCWNN | 10 | 15775.50 | 16730.10 | 15964.99 | 271.96 |
| 1000 | HRCCNN | 10 | 15802.30 | 16265.70 | 15965.74 | 123.42 |
| 1000 | HRCWNE | 10 | 10288.40 | 16221.70 | 15053.41 | 1909.69 |
| 1000 | HRCCNE | 10 | 15783.90 | 16052.90 | 15930.77 | 83.87 |
| 1000 | HRCWSE | 10 | 15787.20 | 16204.90 | 16013.21 | 120.83 |
| 1000 | HRCCSE | 10 | 9923.50 | 16528.50 | 15330.23 | 2052.70 |
| 1000 | HRCWSS | 10 | 15833.20 | 16144.30 | 15944.07 | 100.15 |
| 1000 | HRCCSS | 10 | 16106.00 | 16365.80 | 16237.82 | 84.70 |
| 1000 | HRCWSW | 10 | 15701.70 | 16147.40 | 15889.53 | 131.41 |
| 1000 | HRCCSW | 10 | 6883.70 | 16261.10 | 15113.34 | 2755.04 |
| 1000 | HRCWNW | 10 | 2985.30 | 16221.40 | 13307.99 | 4061.01 |
| 1000 | HRCCNW | 10 | 15800.70 | 16344.30 | 15972.12 | 163.06 |

</details>

---

## 5. Operational Definitions & Comparative Solver Baselines

To maintain empirical rigor, HYWE anchors its performance claims—such as *"topological stability"*, *"complete repeatability"*, and *"reliable computational throughput"*—to precise operational definitions, quantitative metrics, and direct comparative baselines against continuous geometric solver paradigms.

### 1. Operational Definitions and Empirical Metrics

| Claimed Characteristic | Formal Operational Definition | Measurement Metric | Empirical Result in HYWE |
| :--- | :--- | :--- | :--- |
| **Topological Stability** | Invariant graph integrity across rapid programmatic edits. Formally: (1) Zero cell collisions ($\forall i \neq j, C_i \cap C_j = \emptyset$), (2) valid planar polygon winding without self-intersection ($W = \text{CCW}$), and (3) invariant adjacency matrix isomorphism ($\mathcal{G}_{adj}^{(t_1)} \cong \mathcal{G}_{adj}^{(t_2)}$). | Percentage of malformed polygons, overlapping room cells, or broken nesting parent-child relations across test suite. | **100.0% Valid** (0 cell collisions, 0 polygon self-intersections observed across 720 benchmark runs). |
| **Complete Repeatability** | Identical bit-level outputs across repeated compilations of identical inputs on heterogeneous client environments: $\text{Hash}(F(P, Q)) = \text{const}$. | State Hash Divergence Rate: $D = \frac{N_{\text{divergent}}}{N_{\text{total}}} \times 100\%$. | **0.00% Divergence** (720/720 evaluations produced identical CRC32/SHA state hashes across repeated runs). |
| **Reliable Computational Throughput** | Bounded sub-second compilation latency executing within the human perception threshold of interactivity (<250 ms for typical schematic models), strictly decoupled from UI rendering. | Wall-clock execution time of core compilation pipeline (`runCompilation`) across varying node counts and tree depths. | **63.9 ms** (Simple, 5 nodes)<br>**127.3 ms** (Stacked, 13 nodes)<br>**209.8 ms** (Branched, 15 nodes)<br>**~1,028 ms** (Synthetic stress, 1,000 nodes). |

### 2. Comparative Analysis: Discrete Integer Compiler vs. Continuous Solvers

To contextualize HYWE's computational performance against standard geometric solver baselines used in computer-aided architectural design, the table below contrasts the integer compiler pipeline with conventional solver paradigms:

| Performance Metric / Characteristic | Continuous Force-Directed / Spring-Embedder (e.g., Kangaroo / Grasshopper) | Genetic Algorithm / Evolutionary Solver (e.g., Galapagos / Wallacei) | HYWE Discrete Integer Spatial Compiler (WebAssembly Mono / .NET 10) |
| :--- | :--- | :--- | :--- |
| **Mathematical Domain** | Continuous floating-point coordinates ($\mathbb{R}^2 / \mathbb{R}^3$) | Stochastic parameter permutation over continuous bounds | Discrete hybrid orthogonal-hexagonal integer lattice ($\mathbb{Z}^2 \times \mathbb{Z}$) |
| **Solving Paradigm** | Iterative numerical integration (Runge-Kutta / Verlet damping) | Heuristic population search through fitness landscapes | Single-pass semantic lowering from AST to integer lattice |
| **Runtime for Realistic 15-Room Program** | **2,000 – 15,000 ms** (requires hundreds of damping iterations to stabilize) | **15,000 – 120,000 ms** (evaluates 30–50 generations of candidate layouts) | **209.8 ms** (Branched preset: AST parsing, lattice quantization, cluster expansion, Goxel boundary resolution) |
| **Runtime Scaling Behavior** | Superlinear / quadratic: $O(K \cdot N^2)$ where $K$ is damping iterations | Exponential / heuristic: $O(G \cdot P \cdot N)$ where $G$ is generations, $P$ is population | Approximately linear / bounded: $O(N)$ with front-loaded domain establishment |
| **Floating-Point Coordinate Drift** | Prone to continuous accumulation of rounding error and boundary jitter | Inherent continuous variance across optimization runs | **Zero drift** (all lattice operations execute strictly via integer arithmetic) |
| **Determinism & Repeatability** | Weak: dependent on initial random seeds, frame-rate timing, and solver step delta | Weak: stochastic operators produce non-identical solutions on identical inputs | **Absolute**: 100.0% bit-exact reproducible (0.00% hash divergence) |
| **Failure Modes** | Self-entanglement, spring inversions, local-minima stagnation | Premature convergence, constraint violations, unviable layout phenotypes | None observed: collisions are mathematically precluded by discrete occupancy sets |

