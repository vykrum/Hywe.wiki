# Performance Benchmark
Performance benchmarking of the compilation pipeline across multiple inputs and iterations.

### Benchmark A â€” Development / Debug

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
| Simple | VRCWEE | 10 | 21.66 | 45.89 | 37.06 | 7.68 | 370.57 |
| Simple | VRCCEE | 10 | 22.78 | 48.36 | 35.95 | 9.37 | 359.46 |
| Simple | VRCWSE | 10 | 21.95 | 48.33 | 31.67 | 8.24 | 316.73 |
| Simple | VRCCSE | 10 | 36.26 | 51.94 | 41.17 | 5.04 | 411.72 |
| Simple | VRCWSW | 10 | 24.29 | 53.55 | 37.31 | 9.81 | 373.09 |
| Simple | VRCCSW | 10 | 21.96 | 41.27 | 32.76 | 7.56 | 327.60 |
| Simple | VRCWWW | 10 | 23.71 | 45.38 | 31.49 | 7.87 | 314.91 |
| Simple | VRCCWW | 10 | 21.45 | 46.27 | 32.64 | 9.17 | 326.42 |
| Simple | VRCWNW | 10 | 22.70 | 41.51 | 34.98 | 6.52 | 349.83 |
| Simple | VRCCNW | 10 | 22.25 | 44.12 | 32.15 | 8.24 | 321.47 |
| Simple | VRCWNE | 10 | 21.17 | 46.35 | 35.78 | 7.65 | 357.78 |
| Simple | VRCCNE | 10 | 21.04 | 41.64 | 32.35 | 8.25 | 323.51 |
| Simple | HRCWNN | 10 | 37.01 | 41.29 | 39.43 | 1.25 | 394.31 |
| Simple | HRCCNN | 10 | 21.71 | 46.15 | 32.83 | 8.08 | 328.33 |
| Simple | HRCWNE | 10 | 21.86 | 50.50 | 30.12 | 8.73 | 301.24 |
| Simple | HRCCNE | 10 | 20.43 | 41.83 | 28.01 | 6.93 | 280.14 |
| Simple | HRCWSE | 10 | 20.14 | 47.22 | 30.68 | 8.26 | 306.78 |
| Simple | HRCCSE | 10 | 21.18 | 45.44 | 31.90 | 8.93 | 318.97 |
| Simple | HRCWSS | 10 | 21.45 | 53.23 | 34.22 | 10.55 | 342.17 |
| Simple | HRCCSS | 10 | 22.03 | 47.48 | 34.26 | 10.92 | 342.55 |
| Simple | HRCWSW | 10 | 21.15 | 46.44 | 34.22 | 7.51 | 342.20 |
| Simple | HRCCSW | 10 | 19.79 | 42.44 | 31.38 | 7.86 | 313.76 |
| Simple | HRCWNW | 10 | 20.17 | 43.37 | 31.83 | 8.61 | 318.34 |
| Simple | HRCCNW | 10 | 20.62 | 41.18 | 30.36 | 7.40 | 303.64 |
| Branched | VRCWEE | 10 | 54.36 | 91.19 | 76.72 | 12.28 | 767.17 |
| Branched | VRCCEE | 10 | 55.56 | 93.03 | 76.37 | 13.11 | 763.68 |
| Branched | VRCWSE | 10 | 59.92 | 103.25 | 78.26 | 14.67 | 782.59 |
| Branched | VRCCSE | 10 | 49.29 | 100.10 | 80.48 | 13.66 | 804.84 |
| Branched | VRCWSW | 10 | 45.58 | 95.00 | 67.90 | 13.12 | 679.01 |
| Branched | VRCCSW | 10 | 65.00 | 107.75 | 81.48 | 14.08 | 814.82 |
| Branched | VRCWWW | 10 | 63.46 | 86.23 | 78.44 | 6.34 | 784.40 |
| Branched | VRCCWW | 10 | 61.40 | 87.10 | 71.30 | 9.10 | 713.00 |
| Branched | VRCWNW | 10 | 56.33 | 87.04 | 73.31 | 10.45 | 733.14 |
| Branched | VRCCNW | 10 | 59.69 | 99.19 | 79.51 | 12.57 | 795.05 |
| Branched | VRCWNE | 10 | 59.21 | 104.90 | 80.54 | 14.62 | 805.44 |
| Branched | VRCCNE | 10 | 54.45 | 94.42 | 74.54 | 11.52 | 745.40 |
| Branched | HRCWNN | 10 | 51.12 | 101.67 | 81.14 | 14.98 | 811.41 |
| Branched | HRCCNN | 10 | 62.64 | 95.04 | 82.57 | 8.94 | 825.67 |
| Branched | HRCWNE | 10 | 52.26 | 92.69 | 76.14 | 11.76 | 761.38 |
| Branched | HRCCNE | 10 | 55.82 | 94.47 | 81.16 | 14.39 | 811.59 |
| Branched | HRCWSE | 10 | 65.88 | 94.71 | 81.49 | 8.49 | 814.92 |
| Branched | HRCCSE | 10 | 60.16 | 97.96 | 80.01 | 11.49 | 800.10 |
| Branched | HRCWSS | 10 | 61.32 | 92.12 | 77.47 | 10.96 | 774.72 |
| Branched | HRCCSS | 10 | 59.19 | 103.61 | 85.56 | 11.16 | 855.59 |
| Branched | HRCWSW | 10 | 65.51 | 91.98 | 77.44 | 8.92 | 774.44 |
| Branched | HRCCSW | 10 | 48.40 | 81.92 | 71.40 | 10.61 | 713.99 |
| Branched | HRCWNW | 10 | 44.78 | 95.62 | 74.67 | 14.69 | 746.72 |
| Branched | HRCCNW | 10 | 62.13 | 93.98 | 80.42 | 12.22 | 804.15 |
| Stacked | VRCWEE | 10 | 42.43 | 73.41 | 58.86 | 8.91 | 588.61 |
| Stacked | VRCCEE | 10 | 48.70 | 92.42 | 63.38 | 13.13 | 633.84 |
| Stacked | VRCWSE | 10 | 42.29 | 79.16 | 61.54 | 13.51 | 615.43 |
| Stacked | VRCCSE | 10 | 43.72 | 82.60 | 62.79 | 13.26 | 627.95 |
| Stacked | VRCWSW | 10 | 44.88 | 96.41 | 63.04 | 17.49 | 630.44 |
| Stacked | VRCCSW | 10 | 44.59 | 69.28 | 58.24 | 7.91 | 582.45 |
| Stacked | VRCWWW | 10 | 42.86 | 68.96 | 57.03 | 9.08 | 570.30 |
| Stacked | VRCCWW | 10 | 47.77 | 95.00 | 61.04 | 12.58 | 610.41 |
| Stacked | VRCWNW | 10 | 41.07 | 81.52 | 60.55 | 13.48 | 605.47 |
| Stacked | VRCCNW | 10 | 40.33 | 83.53 | 54.59 | 12.84 | 545.90 |
| Stacked | VRCWNE | 10 | 42.26 | 65.25 | 53.44 | 7.44 | 534.37 |
| Stacked | VRCCNE | 10 | 42.40 | 81.87 | 57.22 | 13.85 | 572.24 |
| Stacked | HRCWNN | 10 | 43.19 | 75.77 | 58.53 | 9.45 | 585.30 |
| Stacked | HRCCNN | 10 | 50.59 | 92.65 | 66.66 | 13.80 | 666.60 |
| Stacked | HRCWNE | 10 | 41.44 | 85.81 | 62.58 | 13.70 | 625.77 |
| Stacked | HRCCNE | 10 | 42.78 | 80.18 | 56.18 | 10.67 | 561.84 |
| Stacked | HRCWSE | 10 | 43.56 | 80.46 | 61.18 | 11.87 | 611.77 |
| Stacked | HRCCSE | 10 | 52.30 | 85.33 | 63.28 | 9.51 | 632.79 |
| Stacked | HRCWSS | 10 | 53.79 | 75.94 | 62.90 | 6.24 | 629.00 |
| Stacked | HRCCSS | 10 | 42.60 | 80.11 | 58.33 | 10.56 | 583.26 |
| Stacked | HRCWSW | 10 | 42.44 | 83.11 | 63.60 | 12.43 | 636.03 |
| Stacked | HRCCSW | 10 | 42.02 | 87.53 | 56.94 | 13.25 | 569.37 |
| Stacked | HRCWNW | 10 | 42.93 | 68.01 | 55.25 | 8.57 | 552.52 |
| Stacked | HRCCNW | 10 | 41.38 | 91.58 | 62.95 | 15.20 | 629.45 |

### Performance Summary

Across 720 compilation runs, mean latency was 57.12 ms, with all tested configurations completing in under 108 ms. Latency varied systematically with layout complexity, with Branched configurations generally exhibiting higher execution times than Simple and Stacked configurations.


### Benchmark B — Production / WebAssembly (hywe.in)

- **Note**: Release build. Metrics gathered via browser execution on WebAssembly.
- **Client System**: [To be filled]
- **Browser**: [To be filled]
- **Runtime**: WebAssembly
- **Build Configuration**: Release (AOT status: [To be filled])

| Layout | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) | Total Time (ms) |
|--------|----------|------------|------------------|------------------|------------------|---------|-----------------|
| Simple | VRCWEE   | 10         | TBD              | TBD              | TBD              | TBD     | TBD             |
| Simple | VRCCEE   | 10         | TBD              | TBD              | TBD              | TBD     | TBD             |

*(Note: Additional operators omitted for brevity. Please populate these values by measuring compilation latency directly in the browser console when running on https://hywe.in.)*
