# Running Automated Tests

The Hywe automated test suite (including Conformance, Performance Benchmarking, and Scaling experiments) is natively compiled into the live WebAssembly app. 

This ensures that the algorithms are tested directly in the environment they run in production, bypassing traditional headless CLI constraints.

## How to execute tests
1. Navigate to the live app at [hywe.in](https://hywe.in) (or your local environment).
2. Open the browser Developer Tools (F12).
3. Open the **Console** tab.
4. Run any of the following JS Interop commands:

``javascript
// Run the main Performance Benchmark (Benchmark B)
DotNet.invokeMethodAsync('Hywe.Web', 'RunPerformanceBenchmark');

// Run algorithmic integrity checks (Integer Constancy and Absolute Determinism)
DotNet.invokeMethodAsync('Hywe.Web', 'RunConformanceTests');

// Run the Quality Score benchmarks (Compactness and Adjacency)
DotNet.invokeMethodAsync('Hywe.Web', 'RunQualityBenchmarks');

// Run the Scaling benchmarks (Latency vs Node Count)
DotNet.invokeMethodAsync('Hywe.Web', 'RunScalingBenchmarks');
``

The .NET WebAssembly runtime will execute the full F# test loop natively and print formatted Markdown tables and pass/fail assertions straight to your console.
