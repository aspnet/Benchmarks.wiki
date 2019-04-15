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

## Repeating a scenario

The `-i` argument allows to run the same scenario multiple times. The results are averaged.
The `-x` argument allows to exclude the extremes results.

```
dotnet run -- --server http://asp-perf-win:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext `
-i 5 -x `
```

> The scenario is run 5 times, then the higher and lower results are excluded in the results.

## Using locally built assemblies

The `--outputFile` argument allows to use a local version of a specific assembly. The argument can be used several times on the same command, and also accepts wildcard matches.

```
dotnet run -- --server http://asp-perf-win:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext `
--outputFile "c:\code\corefx\System.Collections.dll
```

## Benchmarking a custom local application

The `--source` argument allows to upload a local application for benchmarking.

```
dotnet run -- --server http://asp-perf-win:5001 --client http://asp-perf-load:5002 `
--source c:\code\mysolutions --projectfile ./mvsolution/Api/Api.csproj --path /my-route --port 8080
```

## Targeting specific versions

The `--aspnetcoreversion` and `--runtimeversion` allow to specify which shared framework versions should be used. If not set the latest `master` branches are used. Specific values like `2.2.*`, `2.2.3`, `3.0.0-preview4-27034` can be used.

```
dotnet run -- --server http://asp-perf-lin:5001 --client http://asp-perf-load:5002 `
-j ../Benchmarks/benchmarks.plaintext.json -n Plaintext `
--aspnetcoreversion `2.2.3` --runtimeversion `2.2.3`
```
