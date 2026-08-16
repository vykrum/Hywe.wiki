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

| Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | Total Time (ms) |
|----------|------------|------------------|------------------|------------------|-----------------|
| VRCWEE | 100 | 14.69 | 68.71 | 29.31 | 2931.41 |
| VRCCEE | 100 | 14.80 | 42.08 | 24.38 | 2438.30 |
| VRCWSE | 100 | 14.85 | 49.65 | 26.34 | 2634.04 |
| VRCCSE | 100 | 14.79 | 45.61 | 27.15 | 2714.78 |
| VRCWSW | 100 | 14.48 | 44.97 | 26.00 | 2600.29 |
| VRCCSW | 100 | 14.38 | 48.03 | 25.10 | 2509.95 |
| VRCWWW | 100 | 15.34 | 57.26 | 29.97 | 2997.01 |
| VRCCWW | 100 | 14.73 | 50.44 | 27.90 | 2789.78 |
| VRCWNW | 100 | 14.51 | 45.34 | 26.59 | 2658.68 |
| VRCCNW | 100 | 14.94 | 47.86 | 26.54 | 2653.90 |
| VRCWNE | 100 | 14.37 | 46.41 | 24.77 | 2476.88 |
| VRCCNE | 100 | 14.47 | 45.38 | 26.07 | 2606.91 |
| HRCWNN | 100 | 14.41 | 45.59 | 25.87 | 2587.26 |
| HRCCNN | 100 | 14.22 | 45.80 | 24.21 | 2421.23 |
| HRCWNE | 100 | 14.36 | 44.03 | 24.49 | 2448.92 |
| HRCCNE | 100 | 14.25 | 48.97 | 25.91 | 2590.61 |
| HRCWSE | 100 | 14.38 | 46.20 | 23.98 | 2397.91 |
| HRCCSE | 100 | 14.20 | 49.08 | 26.94 | 2693.57 |
| HRCWSS | 100 | 14.18 | 45.11 | 26.52 | 2651.58 |
| HRCCSS | 100 | 14.00 | 43.57 | 23.58 | 2358.23 |
| HRCWSW | 100 | 14.15 | 46.60 | 23.62 | 2361.87 |
| HRCCSW | 100 | 14.41 | 39.93 | 23.75 | 2375.14 |
| HRCWNW | 100 | 14.60 | 44.46 | 25.18 | 2517.98 |
| HRCCNW | 100 | 14.93 | 44.43 | 26.16 | 2616.30 |

### Performance Summary

The benchmark comprised 24 canonical operators executed for 100 iterations each, producing 2400 compilation runs. Observed mean latency across all runs was approximately 25.85 ms, with individual run latencies ranging from 14.00 ms to 68.71 ms. 21 of the 24 operators exhibited maximum observed latency below 50 ms. The highest observed latency (68.71 ms) occurred for VRCWEE.

