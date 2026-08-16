# Scaling Benchmark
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
