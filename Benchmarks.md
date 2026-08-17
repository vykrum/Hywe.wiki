# Benchmarks

- **Runtime**: WebAssembly (Mono)
- **Build Configuration**: Release

### Performance Benchmark
Latency and standard deviation metrics for generating canonical topological presets.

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


### Repeatability Benchmark
Validation of exact reproducibility of topology signatures for canonical inputs across repeated executions.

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

## Scaling Benchmark
Performance as spatial problem complexity grows.

### Benchmark Environment — Scaling Tests

- **Note**: Evaluates compilation latency as a function of spatial node count.
- **CPU**: 20 Cores
- **RAM**: 32415 MB
- **Operating System**: Microsoft Windows 10.0.26200
- **Runtime**: .NET 10.0.11
- **Build Configuration**: Development / Debug

| Scale (Nodes) | Operator | Iterations | Valid | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) |
|---------------|----------|------------|-------|------------------|------------------|------------------|---------|
| 10 | VRCWEE | 25 | 25/25 | 31.02 | 98.26 | 44.30 | 13.63 |
| 25 | VRCWEE | 25 | 25/25 | 92.93 | 159.10 | 125.16 | 18.23 |
| 50 | VRCWEE | 25 | 25/25 | 271.00 | 374.70 | 318.45 | 20.42 |
| 75 | VRCWEE | 25 | 25/25 | 483.77 | 588.44 | 531.26 | 29.22 |
| 100 | VRCWEE | 25 | 25/25 | 618.39 | 736.53 | 670.86 | 28.50 |
| 150 | VRCWEE | 25 | 25/25 | 592.60 | 720.10 | 656.60 | 31.09 |
| 200 | VRCWEE | 25 | 25/25 | 591.73 | 712.66 | 653.26 | 33.84 |
| 300 | VRCWEE | 25 | 25/25 | 594.65 | 742.00 | 674.22 | 39.37 |
| 500 | VRCWEE | 25 | 25/25 | 622.53 | 760.06 | 703.42 | 34.34 |
| 1000 | VRCWEE | 25 | 25/25 | 637.42 | 763.25 | 707.17 | 32.16 |


