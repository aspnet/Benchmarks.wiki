All these samples assume your current directory in `/src/BenchmarksDriver`

## Plaintext on the Linux physical server

This will run the Plaintext scenario defined in `src/BenchmarksDriver/benchmarks.plaintext.json`.

```
dotnet run -- --server http://asp-perf-lin:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext
```

> This scenario returns `"Hello World"` strings from the `/plaintext` endpoint using the `wrk` load generator for 15 seconds warmup and 15 seconds actual measurement.

## Plaintext on the Windows physical server

The only difference is to use a different `--server` argument.

```
dotnet run -- --server http://asp-perf-win:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext
```

## Run Plaintext several times

The `-i` argument allows to run the same scenario multiple times. The results are averaged.
The `-x` argument allows to exclude the extremes results.

```
dotnet run -- --server http://asp-perf-win:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext `
-i 5 -x `
```

> The scenario is run 5 times, then the higher and lower results are excluded in the results.
