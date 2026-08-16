# Performance Benchmark
Performance benchmarking of the compilation pipeline across multiple inputs and iterations.

### Benchmark A — Development / Debug

- **Note**: Development/Debug builds with cold start. Release benchmark (Benchmark B) to be added.
- **CPU**: 20 Cores
- **RAM**: 32415 MB
- **Operating System**: Microsoft Windows 10.0.26200
- **Runtime**: .NET 10.0.11
- **Build Configuration**: Development / Debug
- **WebAssembly**: N/A (Native .NET execution)
- **JIT Warm-up**: None (Cold start included in first iteration)
- **First Run Included**: Yes

| Layout | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) | Total Time (ms) |
|--------|----------|------------|------------------|------------------|------------------|---------|-----------------|
| Simple | VRCWEE | 10 | 21.21 | 53.70 | 36.71 | 8.69 | 367.08 |
| Simple | VRCCEE | 10 | 20.89 | 47.60 | 37.67 | 8.23 | 376.69 |
| Simple | VRCWSE | 10 | 21.13 | 47.04 | 35.07 | 7.68 | 350.66 |
| Simple | VRCCSE | 10 | 21.34 | 38.40 | 27.58 | 5.35 | 275.85 |
| Simple | VRCWSW | 10 | 20.17 | 42.92 | 30.10 | 8.23 | 301.01 |
| Simple | VRCCSW | 10 | 21.04 | 47.99 | 36.65 | 8.15 | 366.54 |
| Simple | VRCWWW | 10 | 21.20 | 35.39 | 26.42 | 5.36 | 264.23 |
| Simple | VRCCWW | 10 | 21.46 | 38.40 | 26.64 | 5.31 | 266.36 |
| Simple | VRCWNW | 10 | 20.45 | 44.57 | 33.04 | 9.31 | 330.37 |
| Simple | VRCCNW | 10 | 22.15 | 52.67 | 36.02 | 9.43 | 360.21 |
| Simple | VRCWNE | 10 | 21.68 | 44.73 | 37.46 | 6.64 | 374.58 |
| Simple | VRCCNE | 10 | 20.75 | 43.67 | 31.60 | 10.07 | 316.00 |
| Simple | HRCWNN | 10 | 21.55 | 47.62 | 36.25 | 8.42 | 362.53 |
| Simple | HRCCNN | 10 | 21.15 | 38.22 | 25.49 | 5.22 | 254.91 |
| Simple | HRCWNE | 10 | 20.92 | 44.72 | 29.58 | 9.71 | 295.81 |
| Simple | HRCCNE | 10 | 21.30 | 43.81 | 33.01 | 8.49 | 330.10 |
| Simple | HRCWSE | 10 | 23.89 | 44.48 | 38.15 | 5.83 | 381.53 |
| Simple | HRCCSE | 10 | 21.28 | 42.57 | 33.53 | 9.10 | 335.29 |
| Simple | HRCWSS | 10 | 29.32 | 46.23 | 38.88 | 4.30 | 388.79 |
| Simple | HRCCSS | 10 | 22.49 | 45.60 | 33.31 | 8.37 | 333.09 |
| Simple | HRCWSW | 10 | 20.38 | 45.10 | 36.08 | 7.14 | 360.82 |
| Simple | HRCCSW | 10 | 21.57 | 43.80 | 36.42 | 6.54 | 364.19 |
| Simple | HRCWNW | 10 | 24.79 | 47.73 | 38.09 | 7.34 | 380.90 |
| Simple | HRCCNW | 10 | 21.19 | 41.59 | 32.47 | 7.84 | 324.75 |
| Branched | VRCWEE | 10 | 59.34 | 93.65 | 82.13 | 8.55 | 821.32 |
| Branched | VRCCEE | 10 | 54.11 | 123.64 | 84.62 | 16.73 | 846.17 |
| Branched | VRCWSE | 10 | 63.05 | 101.71 | 80.59 | 11.71 | 805.92 |
| Branched | VRCCSE | 10 | 51.07 | 97.09 | 70.31 | 14.03 | 703.06 |
| Branched | VRCWSW | 10 | 65.89 | 98.82 | 80.90 | 9.18 | 809.00 |
| Branched | VRCCSW | 10 | 60.27 | 91.76 | 71.95 | 9.60 | 719.45 |
| Branched | VRCWWW | 10 | 61.72 | 94.15 | 73.84 | 9.82 | 738.45 |
| Branched | VRCCWW | 10 | 69.78 | 108.31 | 84.48 | 10.65 | 844.79 |
| Branched | VRCWNW | 10 | 49.13 | 93.50 | 79.20 | 13.32 | 792.02 |
| Branched | VRCCNW | 10 | 62.12 | 91.37 | 76.33 | 9.18 | 763.26 |
| Branched | VRCWNE | 10 | 68.99 | 98.70 | 83.61 | 9.04 | 836.07 |
| Branched | VRCCNE | 10 | 61.92 | 104.29 | 81.75 | 13.21 | 817.47 |
| Branched | HRCWNN | 10 | 75.46 | 101.15 | 86.11 | 6.72 | 861.15 |
| Branched | HRCCNN | 10 | 48.91 | 87.25 | 70.02 | 11.98 | 700.16 |
| Branched | HRCWNE | 10 | 61.70 | 115.97 | 79.75 | 15.15 | 797.55 |
| Branched | HRCCNE | 10 | 56.13 | 92.64 | 77.85 | 11.90 | 778.51 |
| Branched | HRCWSE | 10 | 58.23 | 88.05 | 74.62 | 9.83 | 746.24 |
| Branched | HRCCSE | 10 | 61.23 | 111.00 | 82.88 | 14.48 | 828.81 |
| Branched | HRCWSS | 10 | 50.81 | 86.85 | 69.25 | 13.45 | 692.49 |
| Branched | HRCCSS | 10 | 45.03 | 94.40 | 73.36 | 13.55 | 733.58 |
| Branched | HRCWSW | 10 | 57.18 | 98.13 | 77.79 | 13.74 | 777.87 |
| Branched | HRCCSW | 10 | 59.46 | 97.97 | 78.03 | 12.79 | 780.33 |
| Branched | HRCWNW | 10 | 60.63 | 95.51 | 83.17 | 10.68 | 831.67 |
| Branched | HRCCNW | 10 | 49.25 | 93.34 | 73.07 | 14.12 | 730.71 |
| Stacked | VRCWEE | 10 | 43.22 | 89.73 | 65.23 | 16.87 | 652.27 |
| Stacked | VRCCEE | 10 | 49.12 | 79.97 | 59.52 | 9.04 | 595.23 |
| Stacked | VRCWSE | 10 | 39.88 | 69.48 | 55.80 | 7.69 | 558.04 |
| Stacked | VRCCSE | 10 | 42.26 | 76.04 | 59.73 | 13.03 | 597.32 |
| Stacked | VRCWSW | 10 | 44.79 | 85.80 | 60.83 | 11.66 | 608.27 |
| Stacked | VRCCSW | 10 | 42.74 | 80.93 | 61.25 | 14.46 | 612.55 |
| Stacked | VRCWWW | 10 | 43.72 | 72.31 | 61.51 | 8.67 | 615.07 |
| Stacked | VRCCWW | 10 | 40.85 | 78.59 | 57.05 | 12.44 | 570.47 |
| Stacked | VRCWNW | 10 | 40.89 | 78.67 | 57.68 | 11.99 | 576.82 |
| Stacked | VRCCNW | 10 | 42.15 | 75.30 | 59.66 | 11.89 | 596.60 |
| Stacked | VRCWNE | 10 | 42.50 | 91.57 | 62.26 | 14.78 | 622.61 |
| Stacked | VRCCNE | 10 | 43.71 | 70.96 | 58.20 | 9.31 | 582.02 |
| Stacked | HRCWNN | 10 | 41.17 | 76.10 | 58.57 | 10.84 | 585.70 |
| Stacked | HRCCNN | 10 | 41.02 | 66.96 | 48.96 | 7.03 | 489.60 |
| Stacked | HRCWNE | 10 | 42.17 | 93.04 | 59.47 | 15.72 | 594.70 |
| Stacked | HRCCNE | 10 | 42.41 | 84.25 | 60.99 | 13.18 | 609.95 |
| Stacked | HRCWSE | 10 | 41.75 | 90.33 | 65.49 | 16.30 | 654.90 |
| Stacked | HRCCSE | 10 | 44.11 | 92.41 | 60.85 | 13.37 | 608.50 |
| Stacked | HRCWSS | 10 | 47.97 | 96.09 | 60.70 | 13.38 | 606.95 |
| Stacked | HRCCSS | 10 | 53.39 | 94.64 | 72.22 | 13.44 | 722.23 |
| Stacked | HRCWSW | 10 | 42.17 | 87.23 | 60.09 | 14.75 | 600.91 |
| Stacked | HRCCSW | 10 | 44.17 | 80.09 | 64.10 | 12.30 | 641.00 |
| Stacked | HRCWNW | 10 | 41.82 | 97.74 | 68.62 | 19.21 | 686.16 |
| Stacked | HRCCNW | 10 | 42.60 | 91.10 | 67.83 | 14.61 | 678.34 |

### Performance Summary

Across 720 compilation runs, mean latency was 57.62 ms, with all tested configurations completing in under 124 ms. Latency varied systematically with layout complexity, with Branched configurations generally exhibiting higher execution times than Simple and Stacked configurations.

