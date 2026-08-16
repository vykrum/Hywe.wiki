# Performance Benchmark
Performance benchmarking of the compilation pipeline across multiple inputs and iterations.

### Benchmark Environment
- **CPU**: 20 Cores
- **RAM**: 32415 MB
- **Operating System**: Microsoft Windows 10.0.26200
- **Runtime**: .NET 10.0.11
- **Build Configuration**: Development / Debug
- **WebAssembly**: N/A (Native .NET execution)
- **JIT Warm-up**: None (Cold start included in first iteration)
- **First Run Included**: Yes

| Layout | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | Total Time (ms) |
|--------|----------|------------|------------------|------------------|------------------|-----------------|
| Simple | VRCWEE | 10 | 54.73 | 114.89 | 68.20 | 681.97 |
| Simple | VRCCEE | 10 | 29.83 | 70.07 | 48.79 | 487.89 |
| Simple | VRCWSE | 10 | 29.04 | 61.96 | 43.37 | 433.72 |
| Simple | VRCCSE | 10 | 33.05 | 63.30 | 46.67 | 466.72 |
| Simple | VRCWSW | 10 | 29.70 | 66.08 | 44.04 | 440.42 |
| Simple | VRCCSW | 10 | 28.05 | 65.99 | 42.23 | 422.32 |
| Simple | VRCWWW | 10 | 22.87 | 49.68 | 35.89 | 358.89 |
| Simple | VRCCWW | 10 | 21.22 | 62.97 | 30.65 | 306.46 |
| Simple | VRCWNW | 10 | 22.75 | 43.43 | 37.29 | 372.94 |
| Simple | VRCCNW | 10 | 24.23 | 54.26 | 38.83 | 388.31 |
| Simple | VRCWNE | 10 | 23.31 | 46.31 | 37.30 | 373.05 |
| Simple | VRCCNE | 10 | 33.41 | 44.43 | 39.66 | 396.56 |
| Simple | HRCWNN | 10 | 20.83 | 43.45 | 31.50 | 315.02 |
| Simple | HRCCNN | 10 | 22.48 | 47.18 | 36.22 | 362.21 |
| Simple | HRCWNE | 10 | 21.18 | 42.24 | 32.51 | 325.10 |
| Simple | HRCCNE | 10 | 19.95 | 42.22 | 31.29 | 312.86 |
| Simple | HRCWSE | 10 | 20.01 | 42.52 | 32.78 | 327.84 |
| Simple | HRCCSE | 10 | 20.18 | 41.23 | 27.44 | 274.43 |
| Simple | HRCWSS | 10 | 21.98 | 47.51 | 32.50 | 324.98 |
| Simple | HRCCSS | 10 | 20.62 | 44.49 | 27.22 | 272.20 |
| Simple | HRCWSW | 10 | 20.66 | 48.60 | 36.24 | 362.37 |
| Simple | HRCCSW | 10 | 20.84 | 42.17 | 32.05 | 320.54 |
| Simple | HRCWNW | 10 | 21.14 | 45.53 | 36.57 | 365.68 |
| Simple | HRCCNW | 10 | 20.67 | 41.39 | 31.08 | 310.80 |
| Branched | VRCWEE | 10 | 74.45 | 106.50 | 86.58 | 865.80 |
| Branched | VRCCEE | 10 | 51.28 | 95.74 | 77.67 | 776.65 |
| Branched | VRCWSE | 10 | 66.03 | 86.79 | 76.40 | 764.05 |
| Branched | VRCCSE | 10 | 55.95 | 86.71 | 69.59 | 695.93 |
| Branched | VRCWSW | 10 | 59.41 | 97.91 | 79.06 | 790.56 |
| Branched | VRCCSW | 10 | 55.29 | 84.51 | 71.54 | 715.44 |
| Branched | VRCWWW | 10 | 48.81 | 101.06 | 73.74 | 737.42 |
| Branched | VRCCWW | 10 | 51.74 | 98.71 | 77.60 | 776.00 |
| Branched | VRCWNW | 10 | 46.78 | 90.59 | 68.50 | 685.00 |
| Branched | VRCCNW | 10 | 44.91 | 94.58 | 76.84 | 768.42 |
| Branched | VRCWNE | 10 | 42.81 | 92.49 | 73.61 | 736.12 |
| Branched | VRCCNE | 10 | 50.51 | 80.73 | 67.69 | 676.87 |
| Branched | HRCWNN | 10 | 63.70 | 106.78 | 84.63 | 846.29 |
| Branched | HRCCNN | 10 | 56.68 | 93.01 | 74.78 | 747.81 |
| Branched | HRCWNE | 10 | 56.92 | 98.56 | 76.53 | 765.32 |
| Branched | HRCCNE | 10 | 49.76 | 90.58 | 74.70 | 747.02 |
| Branched | HRCWSE | 10 | 56.89 | 102.13 | 78.21 | 782.05 |
| Branched | HRCCSE | 10 | 57.99 | 93.08 | 80.28 | 802.81 |
| Branched | HRCWSS | 10 | 63.02 | 99.99 | 80.76 | 807.59 |
| Branched | HRCCSS | 10 | 59.23 | 91.57 | 79.66 | 796.61 |
| Branched | HRCWSW | 10 | 52.20 | 90.42 | 70.18 | 701.79 |
| Branched | HRCCSW | 10 | 49.40 | 81.35 | 70.54 | 705.40 |
| Branched | HRCWNW | 10 | 53.17 | 98.18 | 76.08 | 760.81 |
| Branched | HRCCNW | 10 | 66.12 | 107.38 | 80.00 | 800.02 |
| Stacked | VRCWEE | 10 | 42.39 | 76.40 | 60.20 | 601.95 |
| Stacked | VRCCEE | 10 | 41.47 | 81.94 | 59.35 | 593.50 |
| Stacked | VRCWSE | 10 | 44.30 | 82.48 | 66.82 | 668.20 |
| Stacked | VRCCSE | 10 | 42.69 | 90.81 | 65.45 | 654.46 |
| Stacked | VRCWSW | 10 | 44.20 | 74.00 | 60.48 | 604.83 |
| Stacked | VRCCSW | 10 | 41.65 | 74.67 | 58.83 | 588.32 |
| Stacked | VRCWWW | 10 | 43.25 | 77.94 | 62.26 | 622.61 |
| Stacked | VRCCWW | 10 | 42.24 | 80.09 | 59.47 | 594.68 |
| Stacked | VRCWNW | 10 | 45.96 | 86.82 | 64.53 | 645.28 |
| Stacked | VRCCNW | 10 | 52.78 | 92.77 | 68.16 | 681.60 |
| Stacked | VRCWNE | 10 | 42.68 | 66.83 | 52.68 | 526.76 |
| Stacked | VRCCNE | 10 | 48.93 | 77.32 | 62.54 | 625.39 |
| Stacked | HRCWNN | 10 | 42.88 | 80.62 | 59.84 | 598.37 |
| Stacked | HRCCNN | 10 | 46.39 | 90.62 | 66.66 | 666.55 |
| Stacked | HRCWNE | 10 | 48.41 | 78.23 | 62.99 | 629.87 |
| Stacked | HRCCNE | 10 | 43.03 | 91.28 | 68.58 | 685.80 |
| Stacked | HRCWSE | 10 | 43.09 | 92.01 | 61.20 | 611.96 |
| Stacked | HRCCSE | 10 | 45.01 | 82.42 | 60.71 | 607.12 |
| Stacked | HRCWSS | 10 | 52.56 | 88.55 | 67.05 | 670.52 |
| Stacked | HRCCSS | 10 | 49.66 | 94.00 | 69.19 | 691.94 |
| Stacked | HRCWSW | 10 | 44.16 | 89.82 | 66.93 | 669.33 |
| Stacked | HRCCSW | 10 | 51.07 | 93.86 | 73.25 | 732.50 |
| Stacked | HRCWNW | 10 | 43.60 | 94.01 | 65.42 | 654.17 |
| Stacked | HRCCNW | 10 | 43.25 | 79.16 | 59.03 | 590.33 |

### Performance Summary

The benchmark comprised 72 layout-operator combinations executed for 10 iterations each, producing 720 compilation runs. Observed mean latency across all runs was approximately 58.99 ms, with individual run latencies ranging from 19.95 ms to 114.89 ms. 16 of the 72 combinations exhibited maximum observed latency below 50 ms. The highest observed latency (114.89 ms) occurred for Simple - VRCWEE.

