# Setup
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19042
AMD Ryzen 7 5800X, 1 CPU, 16 logical and 8 physical cores
.NET Core SDK=5.0.104
  [Host]     : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X86 RyuJIT
  x64 .NET 5 : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X64 RyuJIT
  x86 .NET 5 : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X86 RyuJIT

Toolchain=.NET Core 5.0  IterationCount=3  LaunchCount=1
WarmupCount=3

# Results

## Parallel Enabled

### Vanilla

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 3.744 ms | 0.0666 ms | 0.0036 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 6.916 ms | 0.6800 ms | 0.0373 ms |

### BasisProvider

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 2.631 ms | 0.1761 ms | 0.0097 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 3.709 ms | 0.3036 ms | 0.0166 ms |

## No Parallel

* Parallel.Foreach → foreach
* Remove lock statement and object

### Vanilla

|          Method |        Job | Platform |     Mean |    Error |   StdDev |
|---------------- |----------- |--------- |---------:|---------:|---------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 15.88 ms | 0.424 ms | 0.023 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 34.94 ms | 2.511 ms | 0.138 ms |

### BasisProvider

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 6.727 ms | 0.0593 ms | 0.0033 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 8.441 ms | 0.8294 ms | 0.0455 ms |


## Vector

* Many changes

### BasisProvider + Float + Vector

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 4.448 ms | 0.2683 ms | 0.0147 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 8.354 ms | 0.1691 ms | 0.0093 ms |