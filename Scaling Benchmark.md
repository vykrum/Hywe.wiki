# Scaling Benchmark
Performance as spatial problem complexity grows.

### Benchmark Environment — Scaling Tests

- **Note**: Evaluates compilation latency as a function of spatial node count.
- **CPU**: 20 Cores
- **RAM**: 32415 MB
- **Operating System**: Microsoft Windows 10.0.26200
- **Runtime**: .NET 10.0.11
- **Build Configuration**: Development / Debug

| Scale (Nodes) | Operator | Iterations | Min Latency (ms) | Max Latency (ms) | Avg Latency (ms) | SD (ms) |
|---------------|----------|------------|------------------|------------------|------------------|---------|
| 10 | VRCWEE | 10 | 35.68 | 106.48 | 50.69 | 19.36 |
| 50 | VRCWEE | 10 | 240.66 | 334.50 | 311.14 | 27.53 |
| 100 | VRCWEE | 10 | 668.31 | 723.78 | 689.95 | 18.10 |
| 200 | VRCWEE | 10 | 575.92 | 727.10 | 667.52 | 44.88 |
