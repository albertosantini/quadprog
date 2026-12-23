# Benchmark Baseline

Baseline captured on 2026-06-27 with Node.js 24.18.0 on Windows, using:

```powershell
npm run benchmark
```

The benchmark reports warmup-controlled clone, solve, and total timings. Use
the `solve mean` column as the primary runtime comparison for solver changes.

| Case | Iterations | Warmup | Clone mean ms | Solve mean ms | Total mean ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| barbiggs | 1000 | 100 | 0.0079 | 0.8410 | 0.5882 |
| fifth | 1000 | 100 | 0.0027 | 0.0360 | 0.0506 |
| first | 1000 | 100 | 0.0034 | 0.0046 | 0.0062 |
| fourth | 1000 | 100 | 0.0017 | 0.0054 | 0.0083 |
| second | 1000 | 100 | 0.0016 | 0.0339 | 0.0416 |
| second-fact | 1000 | 100 | 0.0019 | 0.0397 | 0.0479 |
| sixth | 1000 | 100 | 0.0010 | 0.0153 | 0.0130 |
| third | 1000 | 100 | 0.0009 | 0.0348 | 0.0461 |
| synthetic-n25-q100 | 100 | 20 | 0.0113 | 0.9672 | 1.1330 |
| synthetic-n50-q200 | 100 | 20 | 0.0164 | 5.4844 | 5.6377 |

For targeted CPU profiling on the synthetic large cases, run:

```powershell
npm run benchmark:profile
```

## JavaScript and WebAssembly comparison

An experimental AssemblyScript port of the complete `qpgen2` routine was
compared with the JavaScript solver on 2026-12-23 using Node.js 26.15.1 on
Windows. Each synthetic comparison used 50 warmup runs and 50 measured runs.
The table reports the median of eight repeated benchmark invocations. The
end-to-end measurement includes copying the input and calling the solver.

| Case | JS solve ms | JS end-to-end ms | Full Wasm solve ms | Full Wasm end-to-end ms |
| --- | ---: | ---: | ---: | ---: |
| synthetic-n25-q100 | 1.38 | 1.32 | 1.32 | 1.19 |
| synthetic-n50-q200 | 6.75 | 6.56 | 6.98 | 6.86 |

The full Wasm port matched the JavaScript solver across all eight bundled
fixtures and both synthetic cases, including the factorized fixture. The
measured performance was effectively comparable. Wasm was slightly faster on
the smaller synthetic case and slightly slower on the larger one. Variation
between runs was material, so these results do not establish a stable speedup.

The flat `Float64Array` experiment stored matrices contiguously and exposed
rows through compatibility proxies for the current nested-array solver API.
Its median solve times were 8.80 ms and 60.77 ms on the two synthetic cases.
Those measurements include proxy access overhead and do not represent a solver
implemented with direct flat-array indexing.

The Wasm prototype was removed after the comparison. The project remains on
the JavaScript implementation.
