# Performance
Empirical stress-testing of the compilation pipeline across multiple inputs and iterations.

### Benchmark Environment
- **CPU**: 20 Cores
- **Operating System**: Microsoft Windows 10.0.26200
- **Runtime**: .NET 10.0.11
- **Build Configuration**: Development / Debug
- **WebAssembly**: N/A (Native .NET execution)
- **JIT Warm-up**: None (Cold start included in first iteration)
- **First Run Included**: Yes

| Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | Total Time (ms) |
|----------|------------|------------------|------------------|------------------|-----------------|
| VRCWEE | 100 | 15.56 | 86.59 | 27.36 | 2735.73 |
| VRCCEE | 100 | 15.31 | 46.42 | 26.49 | 2649.16 |
| VRCWSE | 100 | 15.07 | 45.62 | 25.15 | 2514.94 |
| VRCCSE | 100 | 14.38 | 46.51 | 26.68 | 2668.39 |
| VRCWSW | 100 | 14.69 | 37.99 | 23.81 | 2380.95 |
| VRCCSW | 100 | 14.42 | 42.48 | 25.38 | 2538.46 |
| VRCWWW | 100 | 14.70 | 46.39 | 25.70 | 2569.59 |
| VRCCWW | 100 | 14.49 | 44.22 | 25.34 | 2533.83 |
| VRCWNW | 100 | 14.61 | 45.31 | 25.08 | 2507.95 |
| VRCCNW | 100 | 14.34 | 38.87 | 25.81 | 2581.14 |
| VRCWNE | 100 | 14.37 | 44.31 | 22.89 | 2288.81 |
| VRCCNE | 100 | 14.39 | 44.10 | 24.62 | 2462.45 |
| HRCWNN | 100 | 14.63 | 51.91 | 26.14 | 2613.77 |
| HRCCNN | 100 | 14.44 | 43.26 | 23.50 | 2349.93 |
| HRCWNE | 100 | 14.14 | 44.10 | 25.00 | 2500.11 |
| HRCCNE | 100 | 14.47 | 40.61 | 24.49 | 2448.82 |
| HRCWSE | 100 | 14.68 | 47.48 | 25.74 | 2574.03 |
| HRCCSE | 100 | 14.17 | 36.81 | 25.11 | 2511.38 |
| HRCWSS | 100 | 14.53 | 44.69 | 25.19 | 2518.73 |
| HRCCSS | 100 | 14.61 | 42.12 | 24.85 | 2484.95 |
| HRCWSW | 100 | 14.39 | 48.43 | 25.31 | 2530.62 |
| HRCCSW | 100 | 14.80 | 41.14 | 24.79 | 2479.11 |
| HRCWNW | 100 | 14.48 | 35.58 | 24.78 | 2477.53 |
| HRCCNW | 100 | 14.25 | 45.49 | 24.56 | 2455.52 |
